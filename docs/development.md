[回到 README](../README.md)

# 測試與專案結構

## 測試

不需要真的 VPN 或伺服器，也能把整條路跑一遍：

```bash
sh tests/e2e/run.sh
```

這個測試會用 Docker 架一台臨時的 OpenVPN 伺服器，它同時也是 SSH 主機，而且只能從 VPN 連到。接著把真的 `docker-compose.yml` 指過去，然後確認：

- 那台主機透過 `127.0.0.1:2080` 連得到 `https://example.com`，SSH 確實走 VPN。
- 代理預設只給 SSH 通道用，VPN 和 Docker 網路上的其他主機連不到；設了 `PROXY_BIND=0.0.0.0` 才連得到。
- `openvpn` 被重啟、被強制結束、斷線 45 秒之後，代理都會在限定時間內自己恢復。
- `openvpn` 映像檔裡已經有 OpenVPN，啟動時沒有安裝任何套件。

整個過程大約兩分半鐘，跑完會刪掉所有容器和臨時產生的憑證，不會讀取或修改你的 `.env`、`keys/`、`openvpn/`。

GitHub Actions 在每次 push 和 PR 都會跑這個測試，另外還會重啟 Docker 本身，確認像重開機那樣全部重啟之後也會恢復。

## 專案結構

```text
.
├── docker-compose.yml   四個服務：netns、openvpn、tunnel、proxy
├── .env.example         設定範例，複製成 .env 再改
├── vpn/Dockerfile       OpenVPN 映像檔（netns 也用它）
├── proxy/               pproxy 映像檔，版本在 requirements.txt
├── tunnel/Dockerfile    autossh 映像檔
├── .github/             CI 和 Dependabot 設定
├── tests/e2e/           不需要真的 VPN 的端到端測試
├── docs/                文件；images/ 是 README 的流程圖，原始 HTML 在 images/src/
├── keys/                放 SSH 金鑰，不進 git
└── openvpn/             放 .ovpn，不進 git
```
