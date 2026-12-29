# 永久恶意 IP 黑名单 / Permanent Malicious-IP Blacklist

> 仅包含已封禁的恶意 IP，不含任何受信任/管理/私网 IP；发布前自动逐条过滤与校验。

## 本次快照 / Snapshot

- **截止时间日期 / Cutoff date**: **2026-12-29 23:18 CST**（2026-12-29 15:18 UTC）
- **封禁数量 / Total banned IPs**: **5055**（IPv4 5055 / IPv6 0）
- **同步频率 / Update cadence**: 按需手动同步（Web 管理后台“同步 GitHub”）
- 受信任 IP、私网、回环、链路本地与元数据网段已排除（发布前二次校验）；数据来自本机 nftables 永久黑名单。

## 文件 / Files
- `blacklist.txt`：每 IP 一行（IPv4 + IPv6），文件头含截止时间日期与封禁数量
- `nftables-blacklist.conf`：可直接执行的 nftables `add element` 命令，文件头同样含截止时间与数量

## 使用方法 / How to use
```sh
curl -fsSL https://raw.githubusercontent.com/leangjia/waf-nginx-fail2ban-blacklist/main/blacklist.txt -o /tmp/blacklist.txt
head -3 /tmp/blacklist.txt   # 查看截止时间日期与封禁数量
grep -v '^#' /tmp/blacklist.txt | while read -r ip; do [ -n "$ip" ] && blacklist-ctl add "$ip"; done
```
或仅用 nftables：`nft -f nftables-blacklist.conf`（需已预先建立对应 set）。
