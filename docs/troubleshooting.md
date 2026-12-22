[回到 README](../README.md)

# 疑難排解與安全

## 疑難排解

**`docker compose up` 顯示 `bind source path does not exist`**

`.env` 裡的 `OVPN_CONFIG_PATH` 或 `SSH_KEY_PATH` 指到不存在的檔案。檢查路徑，把檔案放好再啟動。Windows 上的 Docker Desktop 不會報這個錯，而是在那個路徑建一個空資料夾，接著就會遇到下一項。

**`openvpn` 日誌出現 `No tls-client or tls-server option`，`openvpn/client.ovpn` 變成資料夾**

啟動時檔案不存在，Docker 自動建了一個同名的空資料夾。刪掉這個資料夾，放好 `.ovpn` 再啟動。

**`openvpn` 日誌出現 `can't ask for 'Enter Auth Username:'`**

你的 VPN 要帳號密碼（`.ovpn` 裡有 `auth-user-pass`），但容器裡沒辦法輸入。目前的 `docker-compose.yml` 只掛載 `.ovpn` 一個檔案。要用這種 VPN，得自己多掛載一個帳密檔，並讓 `auth-user-pass` 指向它（這個做法本專案沒有實測）。

**`tunnel` 日誌出現 `remote port forwarding failed for listen port 2080`**

遠端主機的 SSH 伺服器不允許轉發，或那個埠已經被佔用。檢查遠端的 `/etc/ssh/sshd_config` 裡的 `AllowTcpForwarding`，或換一個 `REMOTE_PORT`。`tunnel` 會自己重啟再試。

**`tunnel` 日誌出現 `Network unreachable` 或 `Connection refused`**

VPN 還沒連上或斷線了，或 `REMOTE_HOST` 不在 `.ovpn` 的 `route` 網段裡。先看 `docker compose logs openvpn`，再檢查 `route` 那幾行。

**`tunnel` 日誌出現 `Permission denied (publickey…)`**

遠端主機不認得這把金鑰。確認公鑰加進了 `REMOTE_USER` 這個帳號的 `~/.ssh/authorized_keys`。

**`openvpn` 重啟或 VPN 斷線之後，代理多久會恢復**

不用做任何事，會自己恢復。實測的時間：

- `docker restart` openvpn，或容器當掉後被 Docker 重啟：大約 1 秒。這種短暫中斷，SSH 連線不會斷。
- VPN 斷了 45 秒：VPN 恢復後 30 秒內，因為 autossh 最多隔 30 秒就重試一次（實測 2 到 12 秒）。這時 SSH 已經放棄舊連線，會重新登入一次。
- 重啟 Docker 本身（跟重開機一樣，所有容器一起重啟）：大約 10 秒。

VPN 剛恢復時，`tunnel` 日誌如果出現 `remote port forwarding failed for listen port 2080`，代表遠端主機的 SSH 伺服器還沒放掉舊連線。autossh 會繼續重試，等舊連線放掉就會接上。

`openvpn` 日誌出現 `removing leftover network interface tun0` 也是正常的。OpenVPN 用核心加速（DCO）時，如果上一次被強制結束，`tun0` 會留下來；啟動前會先把它清掉。

**透過 VPN 直接連代理（例如 `10.8.0.2:1080`）連不上了**

代理現在預設只聽 `127.0.0.1`。在 `.env` 加上 `PROXY_BIND=0.0.0.0`，再執行 `docker compose up -d`。

改了 `.env` 之後，請用 `docker compose up -d` 套用到整個專案，不要只寫 `docker compose up -d proxy`。只指定一個服務時，Compose 可能會重建 `netns`，卻沒有一起重建 `openvpn` 和 `tunnel`，它們就會卡在舊的網路裡（測試裡遇過）。

**代理連得上，但網站打不開**

`.ovpn` 可能少了 `route-nopull`，對外流量被 VPN 接走了。照[第 3 步](setup.md#3-放好-openvpn-設定檔加上路由設定)加上路由設定。

想看每個經過代理的連線，可以用 `docker compose logs -f proxy`。

## 安全注意事項

- **代理沒有帳號密碼，預設只聽 `127.0.0.1`。** 只有走 SSH 通道進來的連線用得到。如果設成 `PROXY_BIND=0.0.0.0`，同一個 VPN 裡連得到你的機器的主機，以及同一個 Docker 網路上的容器，都能直接使用這個代理，測試裡確認過。
- **遠端的 `2080` 只給遠端主機自己用。** SSH 伺服器預設只在本機開這個埠（`GatewayPorts no`），內網的其他主機連不到。除非你清楚會有誰連進來，不要打開 `GatewayPorts`。
- **第一次連線不檢查遠端主機的身分。** `tunnel` 用了 `StrictHostKeyChecking no`。平常連線走在 VPN 裡，風險比較低。但 VPN 斷線時，連到 `REMOTE_HOST` 的封包會改走你的機器原本的網路（測試裡看得到），所以仍然要知道有這件事。
- **金鑰和 VPN 設定不要進 git。** SSH 私鑰沒有密碼保護。`.env`、`keys/`、`openvpn/` 已經寫在 `.gitignore` 裡。建議在遠端主機開一個專用的帳號給這把金鑰。
