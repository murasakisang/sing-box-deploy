# sing-box Hysteria2 部署

Oracle 上运行的节点使用 sing-box 1.14.6，单个 Hysteria2 入站、TLS 1.3、本机 DNS 和直连出站。本仓库提供 Linux 上可复用的示例。示例使用 UDP 8443，新部署请生成自己的密码和证书。

## 部署到新机器

1. 从 [sing-box 官方发布页](https://github.com/SagerNet/sing-box/releases) 下载与你的 Linux 架构匹配的版本。参考 [官方安装文档](https://sing-box.sagernet.org/installation/package-manager/)，将二进制放在 `/usr/local/bin/sing-box`。配置在 1.14.6 上验证。
2. 将节点域名解析到新机器，准备匹配该域名的 TLS 证书链和私钥。在主机防火墙和云安全组放行 **UDP 8443**，或你填在 `listen_port` 的 UDP 端口。

在新机器上从仓库根目录执行：

```bash
getent group sing-box >/dev/null || sudo groupadd --system sing-box
id -u sing-box >/dev/null 2>&1 || sudo useradd --system --gid sing-box --shell /usr/sbin/nologin sing-box
sudo install -d -m 0750 -o root -g sing-box /etc/sing-box /etc/sing-box/tls
sudo install -m 0640 -o root -g sing-box config.example.json /etc/sing-box/config.json
sudo install -m 0640 -o root -g sing-box /path/to/fullchain.pem /etc/sing-box/tls/fullchain.pem
sudo install -m 0640 -o root -g sing-box /path/to/privkey.pem /etc/sing-box/tls/privkey.pem
sudoedit /etc/sing-box/config.json
```

将 `/path/to/` 换成你的证书文件路径。用 `openssl rand -hex 32` 生成新密码，替换配置中的占位符。按需修改 `listen_port`。仅提供 IPv4 的主机可把 `listen` 改为 `0.0.0.0`。若用受信任 CA 签发的证书，续期时也需要更新 sing-box 使用的证书文件并重启服务。

```bash
sudo -u sing-box /usr/local/bin/sing-box check -c /etc/sing-box/config.json
sudo install -m 0644 sing-box.service /etc/systemd/system/sing-box.service
sudo systemctl daemon-reload
sudo systemctl enable --now sing-box
sudo systemctl status sing-box --no-pager
sudo journalctl -u sing-box -n 25 --no-pager
```

## 客户端

选择 Hysteria2，填新机器的节点域名、UDP 端口和同一个密码。TLS SNI 填证书覆盖的域名，开启证书校验。如果用自签证书，需在客户端明确配置信任该公开证书或使用证书指纹验证。私钥仅存放在服务端。

参考 [Hysteria2 入站配置](https://sing-box.sagernet.org/configuration/inbound/hysteria2/) 和 [TLS 配置](https://sing-box.sagernet.org/configuration/shared/tls/)。
