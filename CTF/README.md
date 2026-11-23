---
status: 占用
updated: 2026-11-23
ttl: permanent
tags: [CTF, 索引]
---

# CTF

> 比赛题解与套路沉淀。一题一篇，判据是「下次碰到同类型，不看这篇也能自己拆」。

## 怎么用这个目录

- **一题一篇 md**，文件名用「考点-题目简称」，例如 `web请求头伪造-SYCSecret.md`
- **每篇必带「结果 + 链路 + 通用套路」三块**。只贴 flag 的题解下次读等于没读
- **判据写具体的**：「加了 X 头就过」能复用，「这题考的是信息收集」不能复用

## 已有

| 笔记 | 考点 | 关键手法 |
|---|---|---|
| [请求头伪造三关](CTF-web请求头伪造-三关.md) | Web / HTTP 头信任 | `Referer` 严格相等 · `User-Agent` 包含匹配 · `X-Forwarded-For: 127.0.0.1` |

## 常用连接方式备忘

靶机给的是 TLS 端口时，三个等价客户端：

```powershell
# openssl（Git 自带，本机不在 PATH）
& "C:\Program Files\Git\usr\bin\openssl.exe" s_client -connect HOST:PORT -servername HOST -quiet

# ncat（本机在 PATH）
ncat --ssl --ssl-servername HOST HOST PORT
```

```python
from pwn import remote
remote("HOST", PORT, ssl=True, sni="HOST")
```

**连上没反应不等于连不上**：HTTP 是客户端先开口的协议，得自己先把请求发出去。
