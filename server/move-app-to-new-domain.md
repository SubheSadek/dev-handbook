[← Back to index](../README.md)

# 🔀 nginx + pm2: move an app to a new domain

Moves a Node app that runs under **pm2** behind **nginx** from one domain to another, for example `old.example.com` → `new.example.com`, with no downtime. The examples use a Socket.IO server, but the steps work for any app behind nginx.

## 🧭 How it works

```mermaid
flowchart LR
    C["🌐 Browsers and apps"]
    B["⚙️ Backend<br/>(same server)"]
    subgraph S["🖥️ Server"]
        N["nginx<br/>one server block per domain<br/>each with its own certificate"]
        P["pm2 → Node app<br/>127.0.0.1:4000"]
    end
    C -->|"https://old.example.com"| N
    C -->|"https://new.example.com"| N
    N -->|"proxy_pass"| P
    B -->|"http://127.0.0.1:4000<br/>(skips nginx)"| P
```

The app doesn't know its own domain. nginx picks a server block by the domain name in the request and forwards it to the app's local port. So the move is:

1. Add a **second** nginx server block for the new domain, pointing at the same port.
2. Move the clients over one at a time.
3. Remove the old block weeks later.

```mermaid
flowchart LR
    A["<b>Before</b><br/>clients → old"] --> B["<b>During</b><br/>old and new both live<br/>clients move one by one"] --> D["<b>After</b><br/>clients → new<br/>old domain removed"]
```

Both domains reach the same app the whole time. Nothing goes down, and every step can be undone on its own.

## ⚡ Quick reference

| Task | Command |
|---|---|
| 🔍 Show the config nginx actually loaded | `sudo nginx -T` |
| ✅ Test the nginx config | `sudo nginx -t` |
| 🔄 Reload nginx (no downtime) | `sudo systemctl reload nginx` |
| 🔐 Get a certificate without editing nginx | `sudo certbot certonly --nginx -d new.example.com` |
| 📜 List certificates | `sudo certbot certificates` |
| 🧾 Show how pm2 runs the app | `pm2 describe my-app` |
| ♻️ Restart the app | `pm2 restart my-app` |
| 💾 Keep the pm2 list after a reboot | `pm2 save` |

## 🗺️ The plan

| Phase | What | Downtime |
|---|---|---|
| 0 | Set the values and check the server | none |
| 1 | DNS record for the new domain | none |
| 2 | nginx block and certificate | none |
| 3 | Test the new domain | none |
| 4 | Check the allowed origins (CORS) | about 1 s, only if changed |
| 5 | Point the clients at the new domain | none |
| 6 | Release apps that have the URL built in | none |
| 7 | Retire the old domain, weeks later | none |
| 8 | Optional: rename the pm2 process | 1–2 s |

Do the phases in order. Don't start the next one until the current one passes.

## 0️⃣ Set the values and check the server

Set these once at the start of your SSH session. Every command below uses them, so you can paste the blocks unchanged.

```bash
OLD=old.example.com
NEW=new.example.com
PORT=4000              # the app's local port (the check below confirms it)
APP=my-app             # the pm2 name, from `pm2 list`
APP_DIR=/var/www/my-app
```

> [!NOTE]
> Shell variables last only as long as the terminal. If you reconnect, set them again.

Then run these read-only checks:

```bash
dig +short $NEW                  # must print this server's IP (empty = add the DNS record first)
curl -s ifconfig.me; echo        # this server's public IP, to compare
sudo nginx -T 2>/dev/null | grep -E "# configuration file|server_name|proxy_pass"
sudo ss -ltnp | grep node        # ports that Node is listening on
pm2 describe $APP                # script, folder and node args (how .env is loaded)
sudo certbot certificates        # existing certificates
curl -s http://127.0.0.1:$PORT/healthz; echo     # the app answers locally
```

Read the `nginx -T` output like this:

```text
# configuration file /etc/nginx/sites-enabled/old.example.com:   ← the old site's file
        server_name old.example.com;
            proxy_pass http://127.0.0.1:4000;                     ← the app's port
```

The `proxy_pass` port must match one of the ports from `ss` and answer `/healthz`. If it doesn't, you have the wrong app. A server often runs several Node apps, each on its own port.

> [!WARNING]
> Don't search `/etc/nginx/sites-enabled/` with `grep -r`. The files there are symlinks, and `grep -r` skips symlinks. Wrapped in `$(...)`, the empty result makes the outer `grep` wait for keyboard input, so the command seems to hang. `nginx -T` prints the real config, so symlinks don't matter.

**Find every client that uses the old domain:**

```bash
sudo grep -rIl --exclude-dir={node_modules,vendor,storage,.git} "$OLD" /var/www 2>/dev/null
```

This covers files on the server. Also run `git grep "$OLD"` in the repo of every **desktop or mobile app**. Those apps have the URL built into their installers, which the server search skips.

## 1️⃣ DNS

At your DNS provider, add an `A` record for the new name, pointing at the server's IP:

| Type | Name | Value |
|---|---|---|
| A | `new` | `203.0.113.10` (the server's IP) |

Wait until `dig +short $NEW` prints that IP.

> [!TIP]
> On Cloudflare, set the record to **DNS only** (grey cloud) until certbot has issued the certificate.

## 2️⃣ Add the new domain in nginx

Copy the old site's config instead of writing a new one. A copy keeps every setting the old domain has: the WebSocket headers, timeouts and extra `location` blocks.

```bash
# 1. Get the certificate only. This doesn't edit any nginx files.
sudo certbot certonly --nginx -d $NEW

# 2. Copy the old site and swap the domain everywhere, certificate paths included.
#    Also remove ipv6only=on (see the note below).
sudo cp /etc/nginx/sites-available/$OLD /etc/nginx/sites-available/$NEW
sudo sed -i "s/$OLD/$NEW/g; s/ ipv6only=on//g" /etc/nginx/sites-available/$NEW

# 3. Review. Only the domain and ipv6only should differ.
diff /etc/nginx/sites-available/$OLD /etc/nginx/sites-available/$NEW

# 4. Enable, test, reload
sudo ln -s /etc/nginx/sites-available/$NEW /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

The `diff` should show only lines like these:

```text
<     server_name old.example.com;
>     server_name new.example.com;
<     ssl_certificate /etc/letsencrypt/live/old.example.com/fullchain.pem; # managed by Certbot
>     ssl_certificate /etc/letsencrypt/live/new.example.com/fullchain.pem; # managed by Certbot
<     listen [::]:443 ssl ipv6only=on; # managed by Certbot
>     listen [::]:443 ssl; # managed by Certbot
```

> [!NOTE]
> **Why remove `ipv6only=on`?** Certbot writes it on the first site's IPv6 line. nginx allows it on only **one** server block per address and port, so a copy that keeps it fails with `duplicate listen options for [::]:443`. Removing it changes nothing, because `ipv6only` is on by default.

> [!IMPORTANT]
> If `nginx -t` fails, `&&` stops the reload and the live sites keep running. But the broken file is still enabled, so **don't restart nginx or reboot** until it's fixed. To back out, run `sudo rm /etc/nginx/sites-enabled/$NEW`.

> [!TIP]
> Check that the new certificate will renew by itself: `sudo certbot renew --dry-run`.

<details>
<summary><b>No old block to copy? Start from this one.</b></summary>

Create `/etc/nginx/sites-available/new.example.com`:

```nginx
server {
    listen 80;
    server_name new.example.com;

    location / {
        proxy_pass http://127.0.0.1:4000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;       # these two lines
        proxy_set_header Connection "upgrade";        # make WebSockets work
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 120s;
    }
}
```

```bash
sudo ln -s /etc/nginx/sites-available/$NEW /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d $NEW      # adds HTTPS and the http → https redirect to the file
```

</details>

## 3️⃣ Test the new domain

```bash
curl -i https://$NEW/healthz
# expect: status 200 and {"status":"ok",...}

curl -s "https://$NEW/socket.io/?EIO=4&transport=polling"; echo
# expect: 0{"sid":"...","upgrades":["websocket"],...}

curl -i --http1.1 --max-time 3 \
  -H "Connection: Upgrade" -H "Upgrade: websocket" \
  -H "Sec-WebSocket-Version: 13" -H "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
  "https://$NEW/socket.io/?EIO=4&transport=websocket"
# expect: HTTP/1.1 101 Switching Protocols
#         It then stops after 3 s with "Operation timed out". That's normal.
```

| You get | It means |
|---|---|
| 200 with JSON from `/healthz` | ✅ nginx reaches the app |
| `101 Switching Protocols` | ✅ WebSockets work through nginx |
| `502 Bad Gateway` | The app is down or `proxy_pass` has the wrong port. Run `pm2 logs $APP --lines 30`. |
| nginx's HTML `404 Not Found` page on `/healthz` | The new block isn't forwarding that path. Compare its `location` blocks with the old file. |
| Anything other than `101` on the last test | The `Upgrade` and `Connection` headers are missing from the block |
| Certificate warning | The certificate paths still name the old domain, or nginx wasn't reloaded |

> [!NOTE]
> Opening `https://new.example.com/` in a browser and getting **404 Not Found / nginx** is normal for an API or socket server. It has no home page, and nginx only forwards the paths the app serves. Test `/healthz` instead.

## 4️⃣ Check the allowed origins (CORS)

`ALLOWED_ORIGINS` lists the **websites that connect** to the app, not the app's own domain. Change it only if a front-end site is new or missing.

```bash
cd $APP_DIR
grep ALLOWED_ORIGINS .env          # look before changing
cp .env .env.bak                   # backup for rollback
sed -i 's#^ALLOWED_ORIGINS=.*#ALLOWED_ORIGINS=https://app.example.com,https://admin.example.com#' .env
grep ALLOWED_ORIGINS .env
pm2 restart $APP
curl -s http://127.0.0.1:$PORT/healthz; echo     # expect {"status":"ok",...}
```

Rules for each origin:
- Include the scheme: `https://app.example.com`, not `app.example.com`.
- No trailing slash and no path.
- List `www.` and the bare domain separately if both are used.

> [!IMPORTANT]
> The app reads `.env` only when it starts, so restart after every change. `pm2 describe $APP` shows how the file gets loaded:
> - `--env-file=.env` under *interpreter args*: `pm2 restart $APP` is enough.
> - An ecosystem file: `pm2 restart ecosystem.config.cjs --update-env`.

If `/healthz` doesn't answer after the restart, run `pm2 logs $APP --lines 30`. An app that validates its settings refuses to start with a bad value. To undo, run `cp .env.bak .env && pm2 restart $APP`.

## 5️⃣ Point the clients at the new domain

Each client keeps the URL somewhere different:

| Client | Where the URL lives | How it picks up the change |
|---|---|---|
| Web app with a runtime config | A file on the server, for example `shared/config.js` | The user's next page load |
| Web app with a build-time env var | `.env` at build time (`VITE_*`, `NEXT_PUBLIC_*`) | A rebuild and deploy |
| Backend that calls the app | The backend's `.env` | Config cache and a worker restart |
| Desktop or mobile app | Built into the installer | A new release, then each user updates (phase 6) |

**Example: web app with a runtime config.** `-i.bak` keeps a copy of the file for rollback.

```bash
sed -i.bak "s#https://$OLD#https://$NEW#" /var/www/app.example.com/shared/config.js
grep -H socketUrl /var/www/*/shared/config.js      # every line should show the new domain
```

**Example: backend.** If the backend's `.env` has `http://127.0.0.1:4000`, **leave it alone**. It talks to the app directly on the same server, without nginx, so the domain doesn't matter. Change it only if it has the old domain:

```bash
cd /var/www/api.example.com
grep -H SOCKET_URL .env
sed -i "s#^SOCKET_URL=.*#SOCKET_URL=https://$NEW#" .env
php artisan config:cache
php artisan queue:restart
```

**Check in the browser:**

1. Open the web app and hard-reload (<kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>R</kbd>).
2. Open devtools (<kbd>Cmd</kbd> + <kbd>Opt</kbd> + <kbd>I</kbd>) → **Network**, and type `socket.io` in the filter.
3. The requests should go to `new.example.com`, and the row of type `websocket` should show status **101**.
4. Trigger a live update, such as changing a record in another tab. It should appear without a refresh.

## 6️⃣ Release apps that have the URL built in

For desktop and mobile apps, change the URL in the repo and publish a new version through the usual release process. Every installed copy keeps using the **old domain until it updates**.

> [!IMPORTANT]
> This is why the old domain stays live. Don't start phase 7 until every install is on the new release.

## 7️⃣ Retire the old domain (weeks later)

**1. Check whether anything still uses it.** If the old site has no `access_log` line of its own, add one inside its `listen 443` server block:

```bash
sudo nano /etc/nginx/sites-available/$OLD
#   access_log /var/log/nginx/old.example.com.access.log;
sudo nginx -t && sudo systemctl reload nginx
sudo tail -f /var/log/nginx/old.example.com.access.log
```

**2. Remove it** once the log has stayed quiet for several days, apart from bots:

```bash
sudo rm /etc/nginx/sites-enabled/$OLD
sudo nginx -t && sudo systemctl reload nginx
sudo certbot delete --cert-name $OLD
```

Disable the site **before** deleting the certificate. In the other order, `nginx -t` fails because the certificate files are gone.

**3. Delete the old DNS record.**

> [!CAUTION]
> Don't replace the old block with a 301 redirect to the new domain. WebSocket clients don't follow redirects, so they just fail.

## 8️⃣ Optional: rename the pm2 process

pm2 has no rename command. Instead, delete the process and start it again with the same settings and a new name:

```bash
pm2 describe $APP          # note the script path, folder and interpreter args
cd $APP_DIR
pm2 delete $APP
pm2 start dist/main.js --name $NEW --node-args="--enable-source-maps --env-file=.env"
pm2 save
pm2 describe $NEW          # interpreter args should show both flags again
APP=$NEW
```

> [!IMPORTANT]
> - **The process gets a new id.** From now on, use its **name** in every command, script and note. `pm2 restart 1` gives `Process 1 not found` once the id has changed.
> - **Run `pm2 save`.** Without it, a reboot brings back the old process from pm2's saved list.
> - **Keep the folder name** even if it shows the old domain. nginx connects by port, and renaming the folder breaks your deploy path.

## ↩️ Rollback

The old domain stays live until phase 7, so each phase can be undone on its own. Undo in **reverse order**: clients first, nginx last.

| Undo | Command |
|---|---|
| Phase 5 (web config) | `mv /var/www/app.example.com/shared/config.js.bak /var/www/app.example.com/shared/config.js` |
| Phase 4 (origins) | `cd $APP_DIR && cp .env.bak .env && pm2 restart $APP` |
| Phase 2 (nginx) | `sudo rm /etc/nginx/sites-enabled/$NEW && sudo nginx -t && sudo systemctl reload nginx` |

> [!WARNING]
> Use rollback **only to undo a phase that failed**. If you run it after a successful move, it switches everything back. If you disable nginx (phase 2) while any client still points at the new domain, that client loses its connection.

## 🧯 Troubleshooting

### ❌ `duplicate listen options for [::]:443`

The new file kept certbot's `ipv6only=on`. Remove it from the **new** file only:

```bash
sudo sed -i 's/ ipv6only=on//g' /etc/nginx/sites-available/$NEW
sudo nginx -t && sudo systemctl reload nginx
```

### ❌ A `grep` command hangs and does nothing

A `grep` inside `$(...)` found no files, so the outer `grep` is waiting for keyboard input. Press <kbd>Ctrl</kbd> + <kbd>C</kbd>. Use `sudo nginx -T` to read the nginx config.

### ❌ `curl http://127.0.0.1:3000/...` returns another app's HTML 404 page

Wrong port. Another app is listening there. Use the port from the old block's `proxy_pass` line.

### ❌ `Process 1 not found`

The pm2 process was recreated and has a new id. Run `pm2 list` and use the **name**.

### ❌ Browser shows `404 Not Found` from nginx at `https://new.example.com/`

Normal. There's no home page. Test `https://new.example.com/healthz` (phase 3).

### ❌ `502 Bad Gateway`

The app isn't running, or `proxy_pass` points to the wrong port:

```bash
pm2 list
pm2 logs $APP --lines 30
sudo ss -ltnp | grep node
```

### ❌ Browser console: `blocked by CORS policy`

The site's origin is missing from `ALLOWED_ORIGINS`. Add it, then restart (phase 4).

### ❌ The app won't start after editing `.env`

Run `pm2 logs $APP --lines 30` to find the bad value, or put the backup back: `cp .env.bak .env && pm2 restart $APP`.

### 💡 The curl output runs into the next prompt

`curl` doesn't print a newline after the response body. Add `; echo` to the end of the command.

## ✅ Final checklist

- [ ] `dig +short $NEW` prints the server's IP
- [ ] `https://$NEW/healthz` returns 200
- [ ] The WebSocket test returns `101`
- [ ] `sudo grep -rIl "$OLD" /var/www` finds no live config
- [ ] Browser devtools: `socket.io` requests go to the new domain, and the WebSocket row shows `101`
- [ ] `pm2 save` has been run
- [ ] Apps with the URL built in are released, and the old domain stays live until every install has updated
- [ ] Weeks later: old site disabled, certificate deleted, DNS record removed
