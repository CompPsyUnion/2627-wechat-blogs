# HTTPS and SSL Certificates: Give Your Website a Secure Connection

You send a friend the website you just built, but the browser says “Not Secure.” The page opens fine, so what's missing? Let's start with that message and explore HTTPS and SSL certificates.

> `unnc.online` is a personal test domain. **It is not affiliated with the University of Nottingham Ningbo China (UNNC) and is not an official university domain.**

## 1. What is HTTPS, and why does a website need it?

Imagine logging in to a website over a cafe's Wi-Fi. Your password passes through routers and other equipment before reaching the server. Ordinary HTTP is like sending a postcard: someone who can see the data along the way might read what you entered or replace the buttons and links the website sends back.

> **Tip: check the address before filling out a form.** If the form sends your entries to an `http://` address, passwords and phone numbers are like words on a postcard: someone along the way could read or change them. Choose HTTPS websites for this information. If your browser warns you or stops the submission, pause before choosing “Continue.”

HTTPS is like putting the postcard in a locked box with a tamper-evident seal. TLS is the set of rules that protects this journey. Before sending a webpage, the browser and server prepare: they agree on how to protect the data, and the browser checks the website's identity. This preparation is called a “handshake.” For a typical first TLS 1.3 connection, think of it like this:

1. **Check who is on the other end.** The browser checks the website's certificate, a bit like checking an ID. The website must also prove it has the matching secret key. Copying the certificate alone cannot pass this check.
2. **Agree on keys for this connection.** Each side keeps its own secret and shares public information calculated from it. Combining its own secret with the information received, each side can work out a shared secret and then the keys for this connection. An observer is missing those secrets and cannot do the same. The keys themselves do not need to be sent directly over the network.
3. **Check whether anything was changed.** As well as locking the contents, the sender uses the agreed key to calculate a kind of “tamper seal.” The receiver checks it. If it does not match, the connection stops and the data is not used.

This protects your forms, search terms, the small records that keep you signed in (cookies), and the pages sent back. **The protection covers the journey between the browser and the server providing HTTPS.** The website still opens the contents to process them. Someone watching the connection may also see the IP address you connect to.

## 2. What does an SSL certificate do?

A certificate lists the website's domain names, its validity dates, and a key that can be shared openly (the public key). It also carries the issuer's digital “stamp.” The browser checks the address, dates, and stamp, then follows the issuing relationships back to an authority it trusts. This series of checks is called the certificate chain.

The website keeps another key secret (the private key). In the TLS 1.3 handshake described above, it uses that private key to make a proof for this connection. The browser checks the proof with the public key. Someone who copies the certificate but lacks the private key cannot make that proof.

**The public and private keys establish the website's identity; the temporary keys worked out for this connection lock the webpage and form contents.** The private key must stay safe on the server.

SSL is the older protocol. HTTPS now uses TLS, while “SSL certificate” is the name that stuck.

The diagram below puts those two jobs together. Still, **a secure connection does not guarantee trustworthy content or an honest business**. An impersonation site can get a certificate for its own domain too, so look closely at the address.

![How certificate checks and TLS encryption work together](img/https-connection-en.png)

## 3. What should you prepare before requesting a certificate?

Have a domain and server you can manage, with permission to edit DNS records so the domain points to the server's address.

**Don't forget to check where the server is hosted.** A website on a mainland China server needs an ICP filing and the current hosting provider's required access procedures completed first. **Without the required filing, website access is blocked even if DNS is already working.** HTTP-01 validation can fail for the same reason. What matters here is the server's location, not the visitor's.

Next, think about the addresses your friend might type. Certificates pay attention to names too. A single-domain certificate covers one name, while a multi-domain certificate puts several together. A wildcard such as `*.example.com` covers immediate subdomains like `www.example.com` and `api.example.com`.

The asterisk only replaces one level, though. In the diagram below, **it doesn't cover `example.com` itself or `a.b.example.com`.** Include the base domain separately if you want it covered too.

![Coverage of single-domain, multi-domain, and wildcard certificates](img/certificate-scope-en.png)

Before issuing the certificate, the issuer checks that you really manage the domain. Two common ways to check are:

- **HTTP-01:** fetching a specified temporary file through the website's public port 80.
- **DNS-01:** querying a TXT text record you add as instructed. The website doesn't need port 80 open for this validation. Let's Encrypt uses this method for wildcard certificates.

## 4. Configure HTTPS on the same server

We're using a server running Ubuntu 24.04 with 2 CPU cores and 2 GB of RAM. Nginx serves the page, Let's Encrypt issues a free certificate, and Certbot helps with the request and configuration.

The website uses `test.unnc.online`; the wildcard request covers `unnc.online` and `*.unnc.online`. Point the `test` A record under your own domain to the server's **public IPv4 address**. This example uses IPv4 only, so remove unused AAAA records to avoid sending the browser to an unconfigured IPv6 address. Allow TCP ports 80 and 443 through the inbound rules and firewall.

**Run these tested steps in a root terminal on the server.** Substitute your own domains and paths. Snap is already installed here; skip the Nginx or Certbot installation if you already have it.

### Ordinary names: let Certbot lend a hand

Install Nginx, then check whether it is running:

```bash
apt update
apt install nginx
systemctl status nginx --no-pager
```

Enter `Y` if asked. Once the status shows `active (running)`, open your HTTP address and check for the welcome page.

**Back up any existing file with the same name; this will overwrite it.** Copy the whole block to create the test site configuration:

```bash
cat > /etc/nginx/conf.d/test.unnc.online.conf <<'EOF'
server {
    listen 80;
    server_name test.unnc.online;

    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;
}
EOF
```

`cat` writes the content between the `EOF` markers into the specified file. `listen` is the port, `server_name` is the domain, `root` is the web directory, and `index` lists default pages.

Check and reload the configuration:

```bash
nginx -t && systemctl reload nginx
```

The `&&` lets Nginx read the new configuration only after the check passes. Reading it again is called a “reload.” Next, install Certbot:

```bash
snap install --classic certbot
```

Once installed, check its version:

```bash
/snap/bin/certbot --version
```

With the tools ready, try a certificate request first:

```bash
/snap/bin/certbot certonly --nginx --dry-run -d test.unnc.online
```

`--dry-run` uses the test environment without saving a certificate. Once you see `The dry run was successful.`, back up Nginx's configuration:

```bash
cp -a /etc/nginx "/etc/nginx.before-https-$(date +%s)"
```

Then request the production certificate:

```bash
/snap/bin/certbot --nginx --redirect -d test.unnc.online
```

`--nginx` obtains and installs the certificate, `--redirect` sends HTTP traffic to HTTPS, and `-d` specifies the domain. Follow the email prompt, then read and accept the terms.

The middle of the screenshot shows issuance, paths, and the expiration date, with deployment below. **An issued certificate still needs to be installed on the website.**

![Actual output confirming ordinary certificate issuance and deployment](img/certbot-nginx-success.png)

### Wildcards: complete DNS validation manually

If this is the only website you need to protect, the ordinary certificate is enough. Curious about wildcards? Continue with:

```bash
/snap/bin/certbot certonly --manual --preferred-challenges dns \
  --cert-name wildcard-unnc-online \
  -d unnc.online -d '*.unnc.online'
```

Here, `certonly` only obtains the certificate, `--manual` means manual validation, and `--preferred-challenges dns` selects DNS. `--cert-name` sets its local management name. Keep the quotes so the shell doesn't expand the asterisk.

The terminal gives you a TXT name and value. The screenshot uses `_acme-challenge.unnc.online`; for your own domain, follow the terminal's prompt. If the DNS panel appends the domain, enter `_acme-challenge` as the name and copy **the value generated in your current request**. **Hold off on Enter until public DNS returns the record.**

If a second value appears, that's fine too. The base domain and wildcard may each need validation. In the first two rows below, both TXT records use the same name. Add the second and keep the first until all validation is finished, then clean them up.

![Two TXT validation values retained at the same record name](img/wildcard-dns-records.png)

The middle of the next screenshot shows the file paths. Below, a reminder explains that this manually requested certificate won't renew automatically.

![Wildcard certificate issuance and the manual-renewal notice](img/wildcard-certificate-issued.png)

Now switch `test.unnc.online` to the wildcard certificate. Back up the site file first:

```bash
cp -a /etc/nginx/conf.d/test.unnc.online.conf \
  "/etc/nginx/conf.d/test.unnc.online.conf.bak-$(date +%s)"
```

Then replace the certificate and private key directory in the configuration:

```bash
sed -i 's|/etc/letsencrypt/live/test\.unnc\.online/|/etc/letsencrypt/live/wildcard-unnc-online/|g' \
  /etc/nginx/conf.d/test.unnc.online.conf
```

Finally, check the configuration and reload if it passes:

```bash
nginx -t && systemctl reload nginx
```

`sed` only replaces the certificate directory; the website domain stays `test.unnc.online`. In that directory, `fullchain.pem` contains the certificate and intermediate chain. `privkey.pem` is the private key, so keep it safe. New subdomains still need DNS records and site configuration too.

## 5. How do you confirm the configuration worked?

Let's head back to the browser. Open your own HTTPS test address (`https://test.unnc.online` in the screenshot) in an incognito window and select the site information icon to the left of the address. **Connection is secure**, shown below, means the browser accepts this connection.

![The browser reports a secure connection](img/https-browser-secure.png)

Open the certificate details to check its validity period, then select **Certificate Subject Alternative Name (SAN)**, the item listing the covered domain names, on the Details tab. At the bottom of the screenshot below, Field Value lists `*.unnc.online` and `unnc.online`. Our address, `test.unnc.online`, fits under the first one.

![The wildcard certificate received by the browser and its covered names](img/wildcard-certificate-san.png)

Want to check whether HTTP sends visitors over to HTTPS? Try:

```bash
curl -I http://test.unnc.online
```

This request returned `301`, with `Location` pointing to HTTPS. The redirect checks out too.

If it does not work, take it one symptom at a time. If the domain does not match, check the names on the certificate. If you replaced it but still see an expiry warning, check whether the website is using the old certificate. If visitors pass through a service such as a CDN before reaching your server, check that service's certificate too. If the site will not open at all, check port 443 and the filing status. A browser may also refuse to load HTTP images or scripts inside an HTTPS page.

## 6. What happens when the certificate expires?

A certificate is also like a pass with an expiration date. Domains can change hands, and a certificate might be issued wrongly. If someone steals the private key, they may also use the certificate to pose as the website. **The expiry date puts a time limit on using that certificate this way.** Checking again and issuing a fresh certificate from time to time keeps that proof of identity up to date.

After expiry, the browser warns that the certificate has expired. If the private key really has leaked, replace the key straight away and ask the issuer to cancel the old certificate (called “revocation”). Do not wait for it to expire. Start with a renewal test for the ordinary certificate:

```bash
/snap/bin/certbot renew --cert-name test.unnc.online --dry-run
```

Then check whether automatic checks are scheduled:

```bash
systemctl status snap.certbot.renew.timer --no-pager
```

The screenshot below shows the ordinary certificate's renewal test before we switched to the wildcard. `--dry-run` is just a test and doesn't replace the production certificate. An `enabled`, `active (waiting)` timer means regular checks are scheduled.

![A successful simulated renewal of the ordinary certificate](img/certbot-renewal-dry-run.png)

**The wildcard certificate obtained by entering TXT records manually will not renew itself just because a scheduled task exists.** Before expiry, repeat the request, enter the new TXT values, and have Nginx read the new certificate. To avoid the manual work, use a plugin that can update DNS records for you and arrange a reload after renewal.

After the update, check the new expiration date in the browser. If an old certificate is no longer needed, wait until no site references it, then let Certbot remove it.

## References

1. Certbot, Nginx on Linux: https://certbot.eff.org/instructions?ws=nginx&os=snap
2. Certbot, User Guide: https://eff-certbot.readthedocs.io/en/stable/using.html
3. Let's Encrypt, Challenge Types: https://letsencrypt.org/docs/challenge-types/
4. Let's Encrypt, FAQ: https://letsencrypt.org/docs/faq/
5. Nginx, Configuring HTTPS Servers: https://nginx.org/en/docs/http/configuring_https_servers.html
6. Ubuntu, Install Nginx: https://ubuntu.com/server/docs/how-to/web-services/install-nginx/
7. IETF, Service Identity in TLS: https://www.rfc-editor.org/rfc/rfc9525.html
8. MIIT, Administrative Measures for the Filing of Non-commercial Internet Information Services (2024 revision, Chinese; reprinted by MOFCOM): https://policy.mofcom.gov.cn/claw/clawContent.shtml?id=100058
9. Tencent Cloud, Website/App Blocking FAQ (Chinese): https://cloud.tencent.cn/document/faq/243/20220
10. Let's Encrypt, Certificate Lifetime Rationale and Plans: https://letsencrypt.org/docs/cert-lifetimes/
11. MDN, Transport Layer Security (TLS): https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Transport_Layer_Security
12. IETF, The Transport Layer Security (TLS) Protocol Version 1.3: https://www.rfc-editor.org/rfc/rfc8446.html
13. MDN, Sending form data: https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Sending_and_retrieving_form_data
