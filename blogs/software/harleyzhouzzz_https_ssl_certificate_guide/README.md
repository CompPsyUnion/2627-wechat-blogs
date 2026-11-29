# HTTPS 和 SSL 证书：让自己的网站用上安全连接

自己刚搭好的网站发给朋友，浏览器却写着“不安全”。页面能打开，哪里还没准备好呢？这次聊聊 HTTPS 和 SSL 证书。

> 文中的 `unnc.online` 是自备的测试域名，**与宁波诺丁汉大学（UNNC）无关，也不是学校的官方域名**。

## 1. HTTPS 是什么，为什么网站需要它？

假设你连着咖啡店的 Wi-Fi 登录网站。密码要经过路由器等设备，才能到达服务器。普通 HTTP 像寄明信片：路上能看到这些数据的人，可能读到你填的内容，甚至把网站发回的按钮、链接换掉。

> **小贴士：填表前先看一眼网址。** 如果表单把内容发到 `http://` 地址，密码、手机号就像写在明信片上，途中可能被人偷看或改掉。填这类信息时，尽量选择 HTTPS 网站；遇到浏览器提醒不安全或拦住提交，先别急着点“继续”。

HTTPS 则像把明信片放进上锁、带防拆封条的盒子。TLS 就是给这段传输加保护的那套规则。传网页前，浏览器和服务器会先做准备：约好怎样保护数据，并让浏览器确认网站身份。这个过程叫“握手”。以常见的首次 TLS 1.3 连接为例，可以这样理解：

1. **先认清对面是谁。** 浏览器检查网站的证书，就像核对一张“身份证”。网站还得证明自己握着配套的秘密钥匙。别人只复制证书，过不了这一关。
2. **约好这次用的钥匙。** 双方各留一份秘密，再交换由它算出的公开信息。结合自己的秘密和收到的信息，两边能算出共同的秘密，再得到这次传数据用的钥匙；旁人缺少秘密，无法照着算出来。钥匙本身不用直接在网上传给对方。
3. **检查内容有没有被改。** 发数据时，除了加锁，还会用约好的钥匙算出一份“防拆标记”。收到的一方会检查标记：对不上就停止连接，不再继续使用这份数据。

你填的表单、搜索词、保持登录状态的小记录（Cookie），以及网站发回的网页，都会受到保护。**保护的是浏览器与提供 HTTPS 的服务器之间这一路。** 网站收到后仍要解开内容才能处理；别人也可能看见你连接的 IP 地址。

## 2. SSL 证书在其中做什么？

证书上写着网站域名、有效期和一把可公开的钥匙（公钥），还带着发证机构的“签章”。浏览器会核对网址、日期和签章，顺着签发关系查到自己信任的机构。这种一层层核对的关系，就叫证书链。

网站另外保管一把不公开的钥匙（私钥）。在上述 TLS 1.3 握手里，它用私钥为这次连接做个证明，浏览器用公钥检查。证书可以复制，私钥没拿到，这个证明就做不出来。

**公钥和私钥负责确认网站身份；这次连接临时得到的钥匙，负责给网页和表单加锁。** 私钥要留在服务器上保管好。

SSL 是早期协议，现在 HTTPS 使用 TLS，“SSL 证书”是沿用的叫法。

下图把这两件事连起来。不过，**连接安全不代表网站内容或商家可信**：仿冒网站也能给自己的域名申请证书，还是得看清网址哦。

![证书核对与 TLS 加密通信的关系](img/https-connection.png)

## 3. 申请证书前要准备什么？

准备好域名和服务器，并能修改 DNS 解析记录。

**服务器在中国大陆时，网站须先完成 ICP 备案和接入商手续。未完成，即使解析生效也会被拦截**，还可能让 HTTP-01 验证失败。看的是服务器所在地，与访客位置无关。

证书也“认名字”：单域名覆盖一个名字，多域名可列多个；`*.example.com` 覆盖 `www.example.com`、`api.example.com` 这类一级子域名。

星号只替代一层。如下图，**它不包含 `example.com` 本身和 `a.b.example.com`**；根域名要单独列入证书。

![单域名、多域名和通配符证书的覆盖范围](img/certificate-scope.png)

发证之前，还得确认这个域名确实归你管理，常见办法有两种：

- **HTTP-01**：从网站的公网 80 端口读取指定临时文件。
- **DNS-01**：查询你按要求添加的 TXT 文本记录。无需网站开放 80 端口，Let’s Encrypt 的通配符证书使用这种验证。

## 4. 在同一台服务器上配置 HTTPS

这次用一台运行 Ubuntu 24.04 的 2 核、2 GB 内存服务器：Nginx 提供网页，Let’s Encrypt 免费签发证书，Certbot 帮忙申请和配置。

网站用 `test.unnc.online`，通配符用 `unnc.online` 和 `*.unnc.online`。让 `test` A 记录指向服务器**公网 IPv4**；本例只用 IPv4，请移除不用的 AAAA 记录，避免连到未配置的 IPv6 地址。入站规则和防火墙也要放行 TCP 80、443。

**在服务器的 root 终端按实测步骤运行。** 跟做时替换域名和路径。本机已有 Snap；已装 Nginx 或 Certbot，可跳过对应安装。

### 普通域名：让 Certbot 帮个忙

先装 Nginx，再看运行状态：

```bash
apt update
apt install nginx
systemctl status nginx --no-pager
```

安装询问时输入 `Y`；显示 `active (running)` 后，打开 HTTP 网址，应能看到欢迎页。

创建测试站点配置。**已有同名文件先备份，下面会覆盖它。** 整块复制：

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

`cat` 把 `EOF` 之间的内容写进指定文件。`listen` 是端口，`server_name` 是域名，`root` 是网页目录，`index` 是默认页面。

保存好，检查并让 Nginx 读取新配置：

```bash
nginx -t && systemctl reload nginx
```

`&&` 表示检查通过后才继续读取新配置，这个操作叫“重载”。接下来安装 Certbot：

```bash
snap install --classic certbot
```

确认版本号：

```bash
/snap/bin/certbot --version
```

先试跑申请：

```bash
/snap/bin/certbot certonly --nginx --dry-run -d test.unnc.online
```

`--dry-run` 用测试环境，不保存证书。看到 `The dry run was successful.` 后，备份 Nginx 配置：

```bash
cp -a /etc/nginx "/etc/nginx.before-https-$(date +%s)"
```

然后正式申请：

```bash
/snap/bin/certbot --nginx --redirect -d test.unnc.online
```

`--nginx` 帮忙申请并部署，`--redirect` 让 HTTP 转到 HTTPS，`-d` 指定域名。按提示填写邮箱、阅读并确认条款即可。

下图中部是签发结果、路径和到期日，下方确认部署成功。

![普通证书签发和部署成功的实测输出](img/certbot-nginx-success.png)

### 通配符：手动完成 DNS 验证

只保护这个网站，前面就够了。再试试通配符：

```bash
/snap/bin/certbot certonly --manual --preferred-challenges dns \
  --cert-name wildcard-unnc-online \
  -d unnc.online -d '*.unnc.online'
```

这里 `certonly` 只申请，`--manual` 是手动验证，`--preferred-challenges dns` 选择 DNS。`--cert-name` 给证书起个本机管理名称；引号留着，避免星号被终端展开。

按终端提示添加 TXT。本例名称是 `_acme-challenge.unnc.online`；面板自动补全域名时填 `_acme-challenge`，值复制**本次终端生成的内容**。**等公共 DNS 查到记录，再回车。**

第二个值也别慌：根域名和通配符可能各需验证，新增一条同名 TXT 即可。如下图，两条可同时存在，第一条留到全部验证结束再清理。

![同一主机记录下保留两个 TXT 验证值](img/wildcard-dns-records.png)

下图中部是文件路径，下面提醒手动申请的证书不会自动续期。

![通配符证书签发结果与手动续期提示](img/wildcard-certificate-issued.png)

接着给 `test.unnc.online` 换上通配符证书。先备份站点文件：

```bash
cp -a /etc/nginx/conf.d/test.unnc.online.conf \
  "/etc/nginx/conf.d/test.unnc.online.conf.bak-$(date +%s)"
```

再替换配置里的证书和私钥目录：

```bash
sed -i 's|/etc/letsencrypt/live/test\.unnc\.online/|/etc/letsencrypt/live/wildcard-unnc-online/|g' \
  /etc/nginx/conf.d/test.unnc.online.conf
```

最后检查，通过后重新加载：

```bash
nginx -t && systemctl reload nginx
```

`sed` 只换证书目录，域名仍是 `test.unnc.online`。`fullchain.pem` 含证书及中间证书链，`privkey.pem` 是私钥，需保管好。新增子域名仍需解析和站点配置。

## 5. 怎么确认配置成功？

用无痕窗口打开 HTTPS 测试网址（图中是 `https://test.unnc.online`），点地址栏左侧的网站信息。下图的 **Connection is secure** 表示浏览器认可这次连接。

![浏览器显示连接安全](img/https-browser-secure.png)

再看证书有效期，并到 Details 页选 **Certificate Subject Alternative Name（SAN，列出适用域名的一项）**。下图底部 Field Value 列着 `*.unnc.online` 和 `unnc.online`，`test.unnc.online` 正好被前者覆盖。

![浏览器收到的通配符证书及其覆盖范围](img/wildcard-certificate-san.png)

想看看 HTTP 有没有自动转过去，也可以运行：

```bash
curl -I http://test.unnc.online
```

这次返回了 `301`，`Location` 指向 HTTPS，跳转也对上了。

没成功也别急。域名对不上，先看证书列的域名；已经换证却还说过期，就查网站是否仍在用旧证书。如果访客先经过 CDN 等中转服务，再到服务器，也要检查中转处的证书。完全打不开，再查 443 端口和备案；HTTPS 网页里仍用 HTTP 图片或脚本，浏览器也可能不让加载。

## 6. 证书到期后怎么办？

证书也像有期限的通行证。域名可能换主人，证书也可能发错；如果私钥被偷走，别人还可能拿它冒充网站。**到期日给这种冒充设了个时间上限。** 隔一段时间重新检查、换发证书，也能及时更新这份身份证明。

到期后，浏览器会提示证书过期。真发现私钥泄露，就要马上换钥匙，并请发证机构让旧证书作废（这叫“吊销”），不能等它自然过期。下面先试跑普通证书的续期：

```bash
/snap/bin/certbot renew --cert-name test.unnc.online --dry-run
```

再看有没有安排自动检查：

```bash
systemctl status snap.certbot.renew.timer --no-pager
```

下图是换通配符前的普通证书续期测试。`--dry-run` 不更换正式证书；定时器显示 `enabled`、`active (waiting)`，表示已安排定期检查。

![普通证书模拟续期成功](img/certbot-renewal-dry-run.png)

**手动填 TXT 的通配符证书，有定时任务也不会自己续期。** 到期前要重跑申请命令、填新 TXT，再让 Nginx 读取新证书。想省去手动操作，可以用能自动修改 DNS 记录的插件，并安排换证后的重新加载。

更新后核对浏览器显示的到期日；确认无站点引用旧证书后，再用 Certbot 清理。

## 参考资料

1. Certbot, Nginx on Linux: https://certbot.eff.org/instructions?ws=nginx&os=snap
2. Certbot, User Guide: https://eff-certbot.readthedocs.io/en/stable/using.html
3. Let’s Encrypt, Challenge Types: https://letsencrypt.org/docs/challenge-types/
4. Let’s Encrypt, FAQ: https://letsencrypt.org/docs/faq/
5. Nginx, Configuring HTTPS Servers: https://nginx.org/en/docs/http/configuring_https_servers.html
6. Ubuntu, Install Nginx: https://ubuntu.com/server/docs/how-to/web-services/install-nginx/
7. IETF, Service Identity in TLS: https://www.rfc-editor.org/rfc/rfc9525.html
8. 工业和信息化部，《非经营性互联网信息服务备案管理办法》（2024 修订，商务部转载）：https://policy.mofcom.gov.cn/claw/clawContent.shtml?id=100058
9. 腾讯云，网站/APP 阻断相关：https://cloud.tencent.cn/document/faq/243/20220
10. Let’s Encrypt, Certificate Lifetime Rationale and Plans: https://letsencrypt.org/docs/cert-lifetimes/
11. MDN, Transport Layer Security (TLS): https://developer.mozilla.org/en-US/docs/Web/Security/Defenses/Transport_Layer_Security
12. IETF, The Transport Layer Security (TLS) Protocol Version 1.3: https://www.rfc-editor.org/rfc/rfc8446.html
13. MDN, Sending form data: https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Forms/Sending_and_retrieving_form_data
