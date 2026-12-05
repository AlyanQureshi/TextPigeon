# Deploying TextPigeon on a Raspberry Pi 5 (minikube + Cloudflare Tunnel)

How this setup works:

```
Visitor ──HTTPS──▶ Cloudflare edge ──encrypted tunnel (Pi dials OUT)──▶ cloudflared (Pi host)
           (HTTP → 301 to HTTPS)                                              │
                                                     http://192.168.49.2:30080 (only reachable from the Pi)
                                                                               ▼
                                   minikube (2 GB cap):  [pod 1: web = nginx + node]  ──▶  [pod 2: postgres]
```

## Rules for keeping your IP private (follow these through every step)

1. **Never create an `A` or `AAAA` DNS record** for your domain. The tunnel creates the only records you need, and they point at Cloudflare.
2. **Never open or forward ports on your router.** The tunnel connects outward from the Pi, so nothing needs to come in.
3. **Buy the domain with WHOIS privacy turned on.** Cloudflare Registrar does this automatically.
4. **Don't use the domain for anything else that points home**, such as `ssh.yourdomain.com` or `home.yourdomain.com`.
5. **Email can reveal your IP.** See Phase 11 before going live.

**When to buy the domain:** in Phase 8, *after* the app is running on the Pi and *before* you create the tunnel. Buying it earlier is harmless, as long as you never add DNS records yourself.

---

## Phase 0: On your dev machine, push the code

```bash
cd ~/TextPigeon
git add k8s textpigeon/nginx.conf textpigeon/Dockerfile Backend/Dockerfile DEPLOY.md
git commit -m "Add Kubernetes deployment for Pi 5"
git push
```

None of these files contain secrets. Both `.env` files are gitignored, and you'll copy them to the Pi separately in Phase 2.

---

## Phase 1: Prepare the Pi (one time)

SSH in from your dev machine: `ssh <pi-user>@<pi-lan-ip>`

### 1.1 Confirm the OS is 64-bit
```bash
uname -m                      # must print: aarch64
dpkg --print-architecture     # must print: arm64
cat /etc/os-release | head -3 # Debian 12 "bookworm" or newer is expected
```
If `dpkg` prints `armhf`, the OS is 32-bit and you'll need to reinstall with **Raspberry Pi OS (64-bit)**. Docker and minikube won't work otherwise.

### 1.2 Update
```bash
sudo apt update && sudo apt full-upgrade -y
sudo apt install -y git curl openssl dnsutils whois
```

### 1.3 Turn on memory cgroups (Kubernetes needs these)
`cmdline.txt` must stay a **single line**, so we append to the end of it:
```bash
CMDLINE=/boot/firmware/cmdline.txt; [ -f $CMDLINE ] || CMDLINE=/boot/cmdline.txt
sudo cp $CMDLINE $CMDLINE.bak
grep -q cgroup_memory=1 $CMDLINE || sudo sed -i '1 s/$/ cgroup_enable=memory cgroup_memory=1/' $CMDLINE
cat $CMDLINE                  # check: still one line, ending with the two new options
sudo reboot
```
After it reboots, SSH back in and check:
```bash
cat /sys/fs/cgroup/cgroup.controllers    # must include the word: memory
```

### 1.4 Install Docker
```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
exit                          # log out and SSH back in so the group change applies
```
```bash
docker run --rm hello-world   # should print "Hello from Docker!"
```

### 1.5 Install minikube and kubectl (ARM64 builds)
```bash
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-arm64
sudo install minikube-linux-arm64 /usr/local/bin/minikube && rm minikube-linux-arm64

curl -LO "https://dl.k8s.io/release/$(curl -Ls https://dl.k8s.io/release/stable.txt)/bin/linux/arm64/kubectl"
sudo install kubectl /usr/local/bin/kubectl && rm kubectl

minikube version && kubectl version --client
```

---

## Phase 2: Get the code and `.env` files onto the Pi

On the **Pi**:
```bash
git clone <your-repo-url> ~/TextPigeon
```

On your **dev machine**, copy the two gitignored env files over:
```bash
cd ~/TextPigeon
scp Backend/.env    <pi-user>@<pi-lan-ip>:~/TextPigeon/Backend/.env
scp textpigeon/.env <pi-user>@<pi-lan-ip>:~/TextPigeon/textpigeon/.env
```

Back on the **Pi**, lock them down:
```bash
chmod 600 ~/TextPigeon/Backend/.env ~/TextPigeon/textpigeon/.env
```

---

## Phase 3: Start minikube with a memory cap

These settings leave about 5.5 GB of the Pi's 8 GB for the OS and your curtain service.
```bash
minikube config set driver docker
minikube config set cpus 2
minikube config set memory 2048
minikube start
```
The first start downloads about 1 GB and takes a few minutes. Then check:
```bash
kubectl get nodes             # minikube   Ready
minikube ip                   # usually 192.168.49.2; write it down, you'll need it in Phase 8
```

---

## Phase 4: Build the images and load them into minikube

The images are built with the Pi's own Docker, so the React build (about 1.5 GB of RAM for a few minutes) doesn't count against minikube's 2 GB.
```bash
cd ~/TextPigeon
set -a; source Backend/.env; source textpigeon/.env; set +a   # load your values into this shell

docker build -t textpigeon-backend:1.0 ./Backend
docker build -t textpigeon-frontend:1.0 \
  --build-arg REACT_APP_STREAM_API_KEY="$REACT_APP_STREAM_API_KEY" ./textpigeon

minikube image load textpigeon-backend:1.0
minikube image load textpigeon-frontend:1.0
minikube image ls | grep textpigeon      # both should be listed
```
The frontend build takes roughly 3–8 minutes on a Pi 5.

---

## Phase 5: Create the secret and deploy

Run this in the **same shell** as Phase 4, so the `.env` values are still loaded:
```bash
kubectl apply -f k8s/00-namespace.yaml

kubectl create secret generic textpigeon-secrets -n textpigeon \
  --from-literal=DB_PASSWORD="$(openssl rand -hex 24)" \
  --from-literal=STREAM_APP_ID="$STREAM_APP_ID" \
  --from-literal=STREAM_API_KEY="$STREAM_API_KEY" \
  --from-literal=STREAM_SECRET="$STREAM_SECRET" \
  --from-literal=EMAIL="$EMAIL" \
  --from-literal=EMAIL_PASS="$EMAIL_PASS"

kubectl apply -f k8s/
kubectl get pods -n textpigeon -w
```
Wait until you see the following, then press `Ctrl+C`:
```
postgres-0          1/1   Running
web-xxxxxxxxx-xxxxx 2/2   Running
```

Notes:
- The database password is random and you never need to know it. Postgres and the backend both read it from the same secret.
- The database uses `textpigeon` as its user and database name (set in `k8s/01-config.yaml`). The `localhost` and `pigeon_*` values in your `Backend/.env` are only used when running locally.

---

## Phase 6: Test it on the Pi

```bash
# 1. The database table exists
kubectl exec -n textpigeon postgres-0 -- psql -U textpigeon -d textpigeon -c '\dt'
#    → lists the table: pigeons

# 2. nginx serves the React app
curl -s http://$(minikube ip):30080 | grep -o '<title>.*</title>'

# 3. nginx → backend → Stream all work (this also checks your new Stream keys)
curl -s -X POST http://$(minikube ip):30080/api/auth/login \
  -H 'Content-Type: application/json' -d '{"username_email":"nobody_here","password":"x"}'
#    → {"message":"Username or Email not found."}
#    A long error mentioning api key / signature means the Stream keys in the secret are wrong.
```

### Optional: try it in your browser before buying a domain
Because the NodePort is only reachable from the Pi, use an SSH tunnel from your dev machine:
```bash
ssh -L 8080:192.168.49.2:30080 <pi-user>@<pi-lan-ip>    # use your minikube ip if it's different
```
Then open **http://localhost:8080** on your dev machine. Sign up, add a friend, and send a message. Press `Ctrl+C` in the SSH window when you're done.

---

## Phase 7: Start minikube automatically on boot

```bash
sudo tee /etc/systemd/system/minikube.service >/dev/null <<EOF
[Unit]
Description=minikube
After=docker.service network-online.target
Wants=network-online.target
Requires=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
User=$USER
Environment=HOME=$HOME
ExecStart=/usr/local/bin/minikube start
ExecStop=/usr/local/bin/minikube stop
TimeoutStartSec=600

[Install]
WantedBy=multi-user.target
EOF
sudo systemctl daemon-reload
sudo systemctl enable minikube
```
Test it now:
```bash
sudo reboot
# wait about 2 minutes, then SSH back in:
systemctl status minikube --no-pager     # active (exited) is normal for this service
kubectl get pods -n textpigeon           # both pods Running again (may take another minute)
```

---

## Phase 8: Buy the domain (now is the time)

### 8.1 Create a Cloudflare account
1. Sign up at https://dash.cloudflare.com/sign-up
2. **Turn on two-factor authentication right away** (profile icon → My Profile → Authentication). Whoever controls this account controls your site.

### 8.2 Buy through Cloudflare Registrar (recommended)
1. Dashboard → **Domain Registration → Register Domains**.
2. Search for a name and pick an available one (`.com`, `.net`, `.dev`, `.app`, …). Cloudflare charges the wholesale price with no markup.
3. Fill in the registrant contact details. ICANN requires real information, but **Cloudflare redacts it from public WHOIS automatically**. Then pay.
4. The domain appears in your account with Cloudflare DNS already active, so there are no nameservers to change.
5. Open the domain → **DNS → Records**. It should be **empty**. Delete anything that's there, and **do not add records**.

### 8.3 Only if you buy somewhere else
If Cloudflare doesn't sell the ending you want, use another registrar (for example Porkbun or Namecheap):
1. When buying, make sure **WHOIS privacy / redaction is on**. It's free at most registrars.
2. **Don't add any DNS records at that registrar.** If it has **DNSSEC** turned on, turn it off for now.
3. In Cloudflare: **Add a domain** → enter it → choose the **Free** plan.
4. Cloudflare imports existing records. **Delete all of them.**
5. Copy the two Cloudflare nameservers shown (for example `xxx.ns.cloudflare.com`).
6. At your registrar, replace its nameservers with those two.
7. Wait for Cloudflare's email saying the domain is **Active**. This usually takes minutes but can take up to 24 hours.

---

## Phase 9: Create the Cloudflare Tunnel

### 9.1 Create it in the dashboard
1. Cloudflare dashboard → **Zero Trust**. The first time, it asks you to pick a team name and the **Free** plan. It may ask for a card even though the cost is $0.
2. **Networks → Tunnels → Create a tunnel**. Choose **Cloudflared** and name it `textpigeon-pi`, then save.
3. On the **Install and run a connector** screen, choose **Debian** and **arm64**. It shows commands that include a long token (`eyJ...`). Copy the `sudo cloudflared service install eyJ...` line.

### 9.2 Install the connector on the Pi
```bash
sudo mkdir -p --mode=0755 /usr/share/keyrings
curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' \
  | sudo tee /etc/apt/sources.list.d/cloudflared.list
sudo apt update && sudo apt install -y cloudflared

sudo cloudflared service install <PASTE-YOUR-TOKEN>     # installs a systemd service that starts on boot
systemctl status cloudflared --no-pager                  # active (running)
```
In the dashboard, the connector should show **Connected** and the tunnel **Healthy**. Click **Next**.

**Keep the token private.** Anyone who has it can run your tunnel. If it leaks, rotate it in the dashboard.

### 9.3 Route your domain to the app
On the **Public Hostname** step (newer dashboards call it **Published application routes**):

| Field | Value |
|---|---|
| Subdomain | *(leave blank)* |
| Domain | `yourdomain.com` |
| Path | *(blank)* |
| Service type | `HTTP` (if the form has this field) |
| URL | `http://192.168.49.2:30080` (your `minikube ip`). Newer dashboards require the `http://` prefix. Use `http`, **not** `https`, because nginx only listens on plain HTTP and the tunnel already encrypts the connection |

Save it, then add a second route with **Subdomain `www`** and everything else the same.

Cloudflare creates the DNS records automatically. They're **CNAME** records pointing at `<id>.cfargotunnel.com` with the orange cloud (Proxied) on. They don't contain your IP.

---

## Phase 10: Redirect HTTP to HTTPS

All of this is in the Cloudflare dashboard for your domain.

### 10.1 Certificate and redirect settings
**SSL/TLS → Edge Certificates**:
- **Universal SSL** should show **Active**. This is your certificate, and Cloudflare renews it automatically.
- **Always Use HTTPS: On.** Every `http://` request gets a 301 redirect to the same `https://` address. The redirect happens at Cloudflare, so plain HTTP never reaches the Pi.
- **Minimum TLS Version: TLS 1.2**
- **HSTS:** optional but recommended. Enable it with max-age 6 months and include subdomains. After one visit, browsers go straight to HTTPS without trying HTTP first. Only turn it on once HTTPS works.

### 10.2 Make sure nothing blocks HTTP
If you created a `Block plain HTTP` / `(not ssl)` rule earlier (**Security → WAF → Custom rules**, or **Security → Security rules**), delete it or switch it off. Otherwise HTTP may get a 403 instead of the redirect.

### 10.3 Test it (from any machine)
```bash
curl -sI http://yourdomain.com | grep -iE '^HTTP|^location'
#   HTTP/1.1 301 Moved Permanently
#   Location: https://yourdomain.com/
curl -sI https://yourdomain.com     | head -1    # HTTP/2 200
curl -sI https://www.yourdomain.com | head -1    # HTTP/2 200
```
Then open `http://yourdomain.com` in a browser. It should land on `https://yourdomain.com` with the padlock showing. Sign up and chat.

---

## Phase 11: Check that your IP is hidden

Run on the Pi:
```bash
MYIP=$(curl -s https://ifconfig.me); echo "home IP: $MYIP"
for h in yourdomain.com www.yourdomain.com; do echo "$h → $(dig +short $h | tr '\n' ' ')"; done
dig +short yourdomain.com | grep -q "$MYIP" && echo "LEAK: domain resolves to home IP" || echo "OK: DNS does not show home IP"
whois yourdomain.com | grep -iE 'registrant|redact' | head
```
- The DNS results should be Cloudflare addresses (`104.x.x.x`, `172.64–71.x.x`, or IPv6 `2606:4700:...`), never your home IP.
- WHOIS should show `REDACTED` or a privacy service instead of your name or address.
- In Cloudflare **DNS → Records**, only the tunnel CNAMEs should exist, all Proxied (orange cloud).
- On your **router**: there should be no port forwards. Turning **UPnP off** stops devices on your network from opening ports by themselves.

### Email: the one remaining leak
The backend sends verification codes through **Gmail SMTP** (nodemailer). When an app connects to `smtp.gmail.com`, Gmail usually writes that machine's IP into the email's `Received:` header. That means anyone who signs up could open "Show original" on the verification email and see your home IP.

**Test it:** sign up with an email address you own, open the verification email, use **Show original** (Gmail) or **View source**, and search the headers for your home IP (`$MYIP` above).

**If it appears**, switch the backend from Gmail SMTP to a transactional email service's HTTPS API, such as Resend or Brevo. Those send from the provider's own servers, so your IP isn't in the email. It's a small change in `Backend/controllers/auth.js`.

---

## Maintenance

### Deploy new code
Use a new tag every time; the same tag won't reload.
```bash
cd ~/TextPigeon && git pull
set -a; source Backend/.env; source textpigeon/.env; set +a

# backend
docker build -t textpigeon-backend:1.1 ./Backend
minikube image load textpigeon-backend:1.1
kubectl set image -n textpigeon deployment/web backend=textpigeon-backend:1.1

# frontend
docker build -t textpigeon-frontend:1.1 --build-arg REACT_APP_STREAM_API_KEY="$REACT_APP_STREAM_API_KEY" ./textpigeon
minikube image load textpigeon-frontend:1.1
kubectl set image -n textpigeon deployment/web frontend=textpigeon-frontend:1.1

kubectl rollout status -n textpigeon deployment/web
docker image prune -f          # free disk space on the Pi
```
If you change anything in `k8s/*.yaml`, also update the image tags there to match, then run `kubectl apply -f k8s/`.

### Change a secret (for example a new Stream key)
```bash
kubectl delete secret textpigeon-secrets -n textpigeon
```
This deletes the **database password** too, so read it back first and reuse it:
```bash
DBPW=$(kubectl get secret textpigeon-secrets -n textpigeon -o jsonpath='{.data.DB_PASSWORD}' | base64 -d)
# then delete the secret, re-create it with --from-literal=DB_PASSWORD="$DBPW" and the new values, and run:
kubectl rollout restart -n textpigeon deployment/web
```

### Logs and status
```bash
kubectl get pods -n textpigeon
kubectl logs -n textpigeon deploy/web -c backend -f
kubectl logs -n textpigeon deploy/web -c frontend -f
kubectl logs -n textpigeon postgres-0
sudo journalctl -u cloudflared -f
free -h && docker stats --no-stream minikube
```

### Database backups
```bash
mkdir -p ~/backups
kubectl exec -n textpigeon postgres-0 -- pg_dump -U textpigeon textpigeon > ~/backups/textpigeon-$(date +%F).sql
```
To run a backup every night at 3am, run `crontab -e` and add:
```
0 3 * * * /usr/local/bin/kubectl exec -n textpigeon postgres-0 -- pg_dump -U textpigeon textpigeon > $HOME/backups/textpigeon-$(date +\%F).sql 2>/dev/null
```
**Never run `minikube delete` without a backup.** It deletes the database's disk.

---

## Troubleshooting

| What you see | Cause and fix |
|---|---|
| `ErrImageNeverPull` | The image isn't inside minikube, or the tag doesn't match. Run `minikube image load <image>:<tag>` |
| `CreateContainerConfigError` | The secret is missing. Check with `kubectl get secret -n textpigeon` and re-run Phase 5 |
| `web` stuck at `1/2` | One container is failing. Run `kubectl logs -n textpigeon deploy/web -c backend` (and `-c frontend`) |
| `postgres-0` stuck `Pending` | Storage isn't available. Run `minikube addons enable storage-provisioner && minikube addons enable default-storageclass` |
| `pigeons` table missing | `init.sql` only runs on an empty volume. On a fresh install with no data: `kubectl delete -f k8s/02-postgres.yaml && kubectl delete pvc -n textpigeon data-postgres-0 && kubectl apply -f k8s/` |
| `npm ci` fails in docker build | `package-lock.json` is out of sync. Run `npm install` in that folder on your dev machine, commit the lockfile, and pull on the Pi |
| Cloudflare **502 / Bad gateway** | The tunnel works but can't reach the app. minikube may be stopped or its IP changed. Check `minikube status`, `minikube ip`, and the tunnel route URL |
| Cloudflare **error 1033** | The tunnel is down. Run `sudo systemctl restart cloudflared` |
| `minikube start` mentions memory cgroup | Redo step 1.3 and reboot |
| Pi running low on memory | Check `free -h`. Lower the pod limits in `k8s/*.yaml`, or recreate minikube with `--memory=1792` after taking a backup |
