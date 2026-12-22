[回到 README](../README.md)

# 安裝與設定

## 升級注意（2026-11）

代理現在預設只聽 `127.0.0.1`，只有 SSH 通道用得到。如果你原本透過 VPN 直接連代理（例如 `10.8.0.2:1080`），在 `.env` 加一行 `PROXY_BIND=0.0.0.0` 就會恢復舊的行為。

這一版也多了一個 `netns` 容器，`openvpn` 改用 repo 裡的映像檔，所以更新後要重新 build 一次：`docker compose up -d --build`。遠端主機也不再需要空出 `20000` 埠。

## 需要準備的東西

**你的機器**（跑這個專案的那台）

- Linux，例如 Raspberry Pi OS 或 Ubuntu，裝好 Docker 和 Docker Compose v2（`docker compose version` 要能跑）。
- `/dev/net/tun`，OpenVPN 要用，一般的 Linux 都有。
- 能上網：第一次 build 要下載映像檔和套件。之後啟動時不會再安裝任何東西。
- 一份 OpenVPN 客戶端設定檔（`.ovpn`）。連上 VPN 之後，要能連到遠端主機。

**遠端主機**（要借網路出去的那台）

- 開著 SSH 伺服器，而且允許連接埠轉發（`AllowTcpForwarding yes`，Ubuntu 和 Debian 預設就是）。
- 一個可以用金鑰登入的帳號，範例是 `ubuntu`。
- 本機的 `2080` 埠沒被佔用，這是給程式用的代理埠（`REMOTE_PORT`）。

## 安裝與啟動

### 1. 下載專案

```bash
git clone https://github.com/NatLee/proxy-forward-server.git
cd proxy-forward-server
```

### 2. 產生 SSH 金鑰，把公鑰放到遠端主機

金鑰不要設密碼，因為 autossh 要能自己登入：

```bash
mkdir -p keys
ssh-keygen -t ed25519 -f ./keys/key-to-aws.pem -N ""
cat ./keys/key-to-aws.pem.pub
```

把印出來的那一行，加到遠端主機上該帳號的 `~/.ssh/authorized_keys` 最後面。

### 3. 放好 OpenVPN 設定檔，加上路由設定

```bash
mkdir -p openvpn
cp /path/to/your.ovpn openvpn/client.ovpn
```

接著在 `openvpn/client.ovpn` 裡加上這幾行，網段依你的環境調整：

```nginx
# 不套用 VPN 伺服器推過來的路由
route-nopull

# VPN 本身的網段
route 10.8.0.0 255.255.255.0 vpn_gateway

# 遠端主機所在的網段，REMOTE_HOST 一定要在這裡面
route 172.31.0.0 255.255.0.0 vpn_gateway
```

為什麼要這樣設：

- **`route-nopull`**：有些 VPN 伺服器會要求「所有流量都走 VPN」。如果照做，代理出去的流量就會改從 VPN 那一端出去，甚至完全連不出去，失去借用你的機器網路的意義。加上這行之後，只有下面列出的網段走 VPN，其他流量照常走你的機器原本的網路。
- **兩行 `route`**：把需要的網段加回 VPN。`REMOTE_HOST` 不在這些網段裡的話，SSH 會走你的機器原本的網路，連不到內網的遠端主機。
- 如果你的 `.ovpn` 會執行外部腳本（`up`、`down` 之類），還要加上 `script-security 2`。

### 4. 設定 `.env`

```bash
cp .env.example .env
```

打開 `.env`，至少改掉 `REMOTE_HOST` 和 `REMOTE_USER`。每個欄位的意思見下面的[設定參考](#設定參考)。

### 5. 啟動

```bash
docker compose up -d --build
```

## 確認能用

在你的機器上，先看四個容器都在跑（`netns`、`openvpn`、`tunnel`、`proxy`），VPN 也連上了：

```bash
docker compose ps
docker compose logs openvpn | grep "Initialization Sequence Completed"
docker compose logs tunnel
```

`tunnel` 會一直重試，直到 VPN 連上、登入遠端主機為止。剛啟動時日誌出現幾次連線失敗是正常的；連上之後，除了第一次連線時的 `Permanently added '…' to the list of known hosts`，不應該一直出現錯誤。

接著到遠端主機上，確認代理埠開了，再實際走一次代理：

```bash
ss -tln | grep 2080      # 應該看到 127.0.0.1:2080

curl -x socks5h://127.0.0.1:2080 https://api.ipify.org   # SOCKS5，印出你的機器的對外 IP
curl -x http://127.0.0.1:2080 https://api.ipify.org      # HTTP 代理，結果應該一樣
```

想讓遠端主機上大部分的程式都走代理，可以設環境變數：

```bash
export http_proxy=http://127.0.0.1:2080
export https_proxy=http://127.0.0.1:2080
```

代理支援這幾種協定，都在同一個埠上：

- **HTTP**，包括 HTTPS 網站（用 `CONNECT`）。
- **SOCKS5**。建議用 `socks5h://`，讓網址也交給你的機器去查，這樣只有你的區網查得到的名稱也能用。
- **SOCKS4**，只能給 IP。不支援 SOCKS4a，也就是不能直接給網址。

## 設定參考

`.env` 裡前六個欄位都要有值，`docker-compose.yml` 沒有預設值。少了的話，Compose 會警告 `The "…" variable is not set`。`PROXY_BIND` 可以不填，預設是 `127.0.0.1`。

| 欄位 | 範例值 | 用途 |
|---|---|---|
| `REMOTE_HOST` | `172.31.67.145` | 遠端主機的 IP。要在 `.ovpn` 的 `route` 網段裡 |
| `REMOTE_USER` | `ubuntu` | 遠端主機上的 SSH 帳號 |
| `REMOTE_PORT` | `2080` | 遠端主機上給程式用的代理埠，只在遠端本機開放 |
| `SSH_KEY_PATH` | `./keys/key-to-aws.pem` | SSH 私鑰，相對於 `docker-compose.yml` |
| `OVPN_CONFIG_PATH` | `./openvpn/client.ovpn` | OpenVPN 設定檔 |
| `PROXY_PORT` | `1080` | pproxy 在你的機器上（容器裡）聽的埠 |
| `PROXY_BIND` | `127.0.0.1` | pproxy 聽的位址。預設只有 SSH 通道用得到；`0.0.0.0` 是舊版的行為，VPN 和 Docker 網路上的主機也能直接用。要包含 `127.0.0.1`，SSH 通道才連得到 |

這些是寫死在 `docker-compose.yml` 裡的設定：

- 容器名稱：`pi-netns`、`pi-openvpn-client`、`pi-tunnel-worker`、`pi-pproxy`。
- 共用網路用的 DNS：`8.8.8.8`、`1.1.1.1`（設在 `netns`）。
- 斷線偵測：SSH 每 10 秒確認一次遠端還在，30 秒沒回應就斷開重連（`ServerAliveInterval 10`、`ServerAliveCountMax 3`）。autossh 不另外占用監控埠（`-M 0`）。
- 重試：連不上時 autossh 會一直重試，連第一次也一樣（`AUTOSSH_GATETIME=0`）。每次連線最多等 10 秒（`ConnectTimeout 10`），兩次重試最多隔 30 秒（`AUTOSSH_POLL=30`）。
- 所有服務都設了 `restart: always`，開機或當掉之後 Docker 會自動重啟。
- 固定的版本：Alpine 3.24.3（OpenVPN、autossh 都從這版安裝）、Python 3.12.16、pproxy 2.7.9。更新由人工進行，改完跑 `tests/e2e/run.sh`。Python 先停在 3.12：pproxy 2.7.9（2024 年的最新版）在 Python 3.14 以上會因為 `There is no current event loop` 當掉。
