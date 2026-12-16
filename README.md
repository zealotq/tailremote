# tailremote

Tailnet 远程访问工具集：节点状态巡检、TS-SSH 验证、MagicDNS 解析与可达性探测。

## master 侧入口（2026-12-16 实测）

- tailscale 1.106.4 · `RunSSH=True` · `CorpDNS=True`
- MagicDNS：`zealotq-master.tail0ad71c.ts.net` → `100.88.107.112`
- 双路径远程进入：tailnet → TS-SSH（none 认证，用户名由 ACL 决定）/ LAN → sshd publickey
- 端到端验证：`ssh -o BatchMode=yes zealotq@100.88.107.112`

## TS-SSH 节点矩阵

开启 RunSSH 的节点：master / p910 / winmini / 旧 erhai；mini 自身 RunSSH=True 但系统 sshd inactive（tailnet :22 纯 none 认证）。

## 巡检配方

```bash
tailscale status                      # 节点在线状态
tailscale debug prefs                 # 本机 RunSSH / CorpDNS
tailscale ping -c 2 <ts-ip>           # tailnet 层可达性（direct / relay）
for p in 22 8022 8081; do
  timeout 2 bash -c "</dev/tcp/<ts-ip>/$p" 2>/dev/null && echo "$p open"
done
```