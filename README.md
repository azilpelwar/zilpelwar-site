# zilpelwar.com

Landing page for Ankur Zilpelwar's apps. One static HTML file (`site/index.html`) served by `nginx:alpine`
behind Nginx Proxy Manager on the Hetzner server.

## First deploy

1. **DNS (Cloudflare):** `A` record `zilpelwar.com` → server IP, and `CNAME` `www` → `zilpelwar.com`.
   Start with "DNS only" (grey cloud) so Let's Encrypt can issue the certificate.
2. **On the server:**
   ```sh
   sudo git clone https://github.com/azilpelwar/zilpelwar-site /opt/zilpelwar-site
   cd /opt/zilpelwar-site
   # Only if the proxy's network is not nginx-proxy_default:
   #   docker inspect nginx-proxy-app-1 --format '{{range $k, $v := .NetworkSettings.Networks}}{{$k}} {{end}}'
   #   echo PROXY_NETWORK=<name> > .env
   docker compose up -d
   docker compose ps          # → site is "healthy" after ~1 min
   ```
3. **Nginx Proxy Manager → Proxy Hosts → Add:**
   - Domain names: `zilpelwar.com`, `www.zilpelwar.com`
   - Scheme `http`, forward hostname `zilpelwar-site`, port `80`
   - Block common exploits: on
   - SSL tab: request a new Let's Encrypt certificate, Force SSL on, HTTP/2 on, HSTS on
4. Open https://zilpelwar.com.

## Update the page

```sh
cd /opt/zilpelwar-site && git pull
```

The folder is mounted read-only into the container, so the new page is live immediately. No restart needed.

## Check it

```sh
curl -sI https://zilpelwar.com | grep -iE 'HTTP/|content-security|x-content-type'
# → HTTP/2 200 plus the security headers
```
