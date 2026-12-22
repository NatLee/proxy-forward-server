# Proxy Forward Server

<p align="center">
  <a href="https://github.com/NatLee/proxy-forward-server/actions/workflows/test.yml"><img src="https://github.com/NatLee/proxy-forward-server/actions/workflows/test.yml/badge.svg" alt="Test"></a>
</p>

讓內網裡的一台主機（例如 AWS VPC 裡的 EC2），借用你手上另一台機器（例如家裡或辦公室的 Raspberry Pi）的網路連出去。

遠端主機上的程式只要把代理設成 `127.0.0.1:2080`，流量就會從你的機器出去。所有元件都跑在 Docker 裡，一行 `docker compose up` 就能啟動；你的機器不用開任何對外的埠，VPN 和 SSH 連線都是它主動連出去的。

## 什麼時候用得到

- 內網的主機不能直接上網，例如在沒有 NAT 的私有子網裡，但需要下載套件或呼叫外部 API。
- 想讓請求從你的機器的 IP 出去，例如對方只允許辦公室的 IP 連線。
- 遠端主機需要連到你的機器所在的區網，例如 `192.168.x.x` 上的服務。

## 特色

- **HTTP 和 SOCKS5 都行**：同一個埠，HTTPS 網站也可以，[支援的協定](docs/setup.md#確認能用)寫在文件裡。
- **斷線會自己恢復**：VPN 重啟、容器當掉或整台重開機，連線都會自己接回來。
- **預設不對外**：代理只聽 `127.0.0.1`，只有走 SSH 通道進來的連線用得到。
- **不用真的 VPN 也能測**：端到端測試會用 Docker 架一台臨時的 OpenVPN 伺服器，把整條路跑一遍。

## 運作方式

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/flow-dark.png">
    <img src="docs/images/flow-light.png" alt="流程圖：遠端主機上的程式連到 127.0.0.1:2080，經過走在 OpenVPN 通道裡的 SSH 反向通道，回到你的機器上的 pproxy（127.0.0.1:1080），再用你的機器的網路連到網際網路或區網">
  </picture>
</p>

一個請求會經過這四步：

1. 遠端主機上的程式連到 `127.0.0.1:2080`（`REMOTE_PORT`）。這個埠是遠端的 SSH 伺服器為反向通道開的，只在遠端主機本機開放。
2. SSH 伺服器把連線送進 SSH 反向通道。這條 SSH 連線是你的機器上的 `tunnel` 容器（autossh，斷線會自動重連的 SSH）主動建立的，而且走在 OpenVPN 通道裡。
3. 連線回到你的機器，交給 `proxy` 容器裡的 pproxy（`127.0.0.1:1080`，`PROXY_PORT`）。
4. pproxy 用你的機器原本的網路連到目的地，所以對方看到的是你的機器的 IP。

`openvpn`、`tunnel`、`proxy` 三個容器共用同一個網路，這個網路由一個什麼都不做的 `netns` 容器持有（`network_mode: service:netns`）。所以：

- `tunnel` 的 SSH 連線會照 VPN 的路由進到內網。
- `tunnel` 用 `127.0.0.1` 就找得到 `proxy`，代理不用對其他人開放。
- `openvpn` 重啟或當掉時，這個網路還在，`tunnel` 和 `proxy` 不用跟著重啟，連線會自己恢復。

## 快速開始

你的機器要是裝好 Docker 的 Linux，並且有一份連得到遠端主機的 OpenVPN 設定檔（`.ovpn`）；遠端主機要開著 SSH。

```bash
git clone https://github.com/NatLee/proxy-forward-server.git
cd proxy-forward-server

# SSH 金鑰：把印出來的公鑰加到遠端主機的 ~/.ssh/authorized_keys
mkdir -p keys openvpn
ssh-keygen -t ed25519 -f ./keys/key-to-aws.pem -N ""
cat ./keys/key-to-aws.pem.pub

# OpenVPN 設定檔和環境設定
cp /path/to/your.ovpn openvpn/client.ovpn
cp .env.example .env
```

接著改兩個檔案：

1. `openvpn/client.ovpn`：加上 `route-nopull` 和內網的 `route`，[要加哪幾行、為什麼](docs/setup.md#3-放好-openvpn-設定檔加上路由設定)。少了這步，代理出去的流量會被 VPN 接走。
2. `.env`：至少改掉 `REMOTE_HOST` 和 `REMOTE_USER`。

啟動，再到遠端主機上確認：

```bash
docker compose up -d --build                             # 在你的機器上
curl -x socks5h://127.0.0.1:2080 https://api.ipify.org   # 在遠端主機上，會印出你的機器的對外 IP
```

> [!IMPORTANT]
> - 代理沒有帳號密碼。把 `PROXY_BIND` 改成 `0.0.0.0` 或打開 `GatewayPorts` 之前，請先看[安全注意事項](docs/troubleshooting.md#安全注意事項)。
> - 從 2026-11 以前的版本升級，或原本透過 VPN 直接連代理的話，請先看[升級注意](docs/setup.md#升級注意2026-11)。

## 文件

| 文件 | 內容 |
|---|---|
| [安裝與設定](docs/setup.md) | 需要準備什麼、每個步驟、怎麼確認能用、`.env` 每個欄位、升級注意 |
| [疑難排解與安全](docs/troubleshooting.md) | 常見的錯誤訊息、斷線後多久恢復、安全注意事項 |
| [測試與專案結構](docs/development.md) | 端到端測試確認哪些事、每個資料夾放什麼 |
