# 歐洲 Linux KVM NVMe VPS (芬蘭與德國)：機房位置、價格與付款方式

當台灣、香港或其他繁體中文區的開發者與維運團隊考慮租用歐洲 Linux KVM VPS 時，下單前通常需要先確認兩件實際事項：從東亞連往歐洲的網路延遲是否符合應用需求，以及首次購買是否能直接結帳而無須預先儲值帳戶餘額。本文彙整 MOTSELL 目前的歐洲機房位置、公開美元計價、結帳金流與自主管理條款。

## 僅提供芬蘭與德國機房，無台灣、香港或亞太節點

MOTSELL 的伺服器僅部署於 Hetzner 位於歐洲的三座資料中心：德國紐倫堡 (`nbg1`)、德國法爾肯施泰因 (`fsn1`) 與芬蘭赫爾辛基 (`hel1`)。台灣、香港以及亞太區 (APAC) 均無任何伺服器節點。

從台北、高雄或香港連往歐洲必須經過長距離跨洲海纜，來回延遲 (round-trip latency) 明顯高於台灣本地、香港、東京或新加坡主機。這批歐洲主機適合全天候運作的 Telegram 機器人、Python 背景工作程式、排程任務、串接歐洲 API 的 Docker Compose 服務，或主要服務歐洲使用者的網站與後端；若專案需要對台灣或香港終端使用者維持低延遲互動或即時對戰連線，則不建議選用歐洲節點。下單前可透過瀏覽器從目前的網路環境直接測試路由：

- [測試連線至芬蘭 (`hel1`)](https://motsell.com/en/vps-finland?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme#route-check)
- [測試連線至德國 (`nbg1` 與 `fsn1`)](https://motsell.com/en/vps-germany?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme#route-check)

瀏覽器測試會連向各 Hetzner 區域 (`hel1`、`nbg1`、`fsn1`) 的公開測試節點，協助你判斷電信業者目前的跨洲路徑狀況，但不保證付款開通後實際分配到的個別實體主機毫秒數。完整機房說明請見 [motsell.com/en/locations](https://motsell.com/en/locations?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme)。

## KVM NVMe 規格與公開美元價格

三個方案皆採用 Linux KVM 虛擬化與 NVMe SSD 儲存空間，配置共享 vCPU 核心與不保證最低頻寬的共享 10 Gbit/s 網路連接埠。主機僅提供 CPU 運算，不含 GPU，並依各區域可用位址範圍配發 IPv4 與 IPv6。依據 [公開目錄](https://motsell.com/catalog.json) 的 1、3、6 與 12 個月美元定價如下：

| 方案 | vCPU | 記憶體 | NVMe SSD | 1 個月 | 3 個月 | 6 個月 | 12 個月 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| VPS 2 CPU / 4 GB RAM | 2 | 4 GB | 40 GB | $10.90 | $32.70 | $65.40 | $130.80 |
| VPS 4 CPU / 8 GB RAM / 80 GB SSD | 4 | 8 GB | 80 GB | $16.90 | $50.70 | $101.40 | $202.80 |
| VPS 8 CPU / 16 GB RAM / 160 GB SSD | 8 | 16 GB | 160 GB | $32.90 | $98.70 | $197.40 | $394.80 |

2 CPU、4 GB 記憶體與 40 GB NVMe 足以運行小型 Docker Compose 服務群組與 PostgreSQL、Django 或 FastAPI 應用、Telegram 機器人及私人 Minecraft Java 伺服器。4 CPU、8 GB 記憶體與 80 GB NVMe 為本機資料庫備份檔、建置快取與多容器並行預留空間。8 CPU、16 GB 記憶體與 160 GB NVMe 則適合較大型資料庫或高並行處理工作負載。

## 首購無須預存餘額與 Digiseller 16 種付款方式

在公開目錄中，`requiresMotsellBalanceBeforeFirstOrder` 設定為 `false`，因此首次購買不需要預先儲值 MOTSELL 帳戶餘額。結帳由 Digiseller (`id_d=2988381`) 處理，目前列出 16 種可用金流管道：

- 信用卡與本地付款：`Card` 銀行卡 (`BNK` 與 `CL1`)、`Alipay` (`PSN`)、`PIX` (`PSC`)、`PhonePe (UPI)` (`FPY`)、`SberPay` (`SMS`)、`Faster Payments System` (`ATM`)、`Gift Card` (`GCT`)
- 加密貨幣與電子錢包：`Binance Pay` (`CCR`)、`USDT` (`TRC`)、`Bitcoin` (`BTC`)、`Litecoin` (`LTC`)、`Ethereum` (`GMH`)、`WebMoney` (`WMT`)、`PAYMER` (`PPZ`)、`Digiseller` (`PRZ`)

實際在您所在地區與幣別下可選用的付款通道與最終應付金額，會在確認付款前的結帳畫面顯示。本文不預先假設匯率或手續費，請在結帳頁核對最終總額後再行付款。

## 排隊開通機制與自主管理責任

下單前請先留意 [VPS 總覽頁](https://motsell.com/en/vps-vds?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme) 與 [常見問題](https://motsell.com/en/faq?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme) 中的兩項營運規則：

1. 主機採自主管理 (self-managed)：作業系統、安全性更新、防火牆規則、DNS 設定、TLS 憑證與資料備份均由使用者自行維護。
2. 若選定城市當下容量暫時額滿，訂單將進入開通排隊佇列，已支付的租期僅自伺服器實際交付時起算。

## 遷移 Docker Compose、Python 與遊戲伺服器前檢查

若要精準控管 40 GB 或 80 GB 磁碟用量並降低搬遷至新主機後的設定落差，可搭配以下工具與參考文件：

- `@motsell/compose-check@0.2.1` (需 Node.js >= 22，零外部相依套件，[GitHub 儲存庫](https://github.com/motsell/compose-check)) 可在本機比對新舊兩份 Compose 設定檔再部署。此工具僅在偵測到 `'important'` 層級變更 (`VOLUME_PHYSICAL_NAME_CHANGED`、`NETWORK_PHYSICAL_NAME_CHANGED`、`MOUNT_MISSING`、`SERVICE_MISSING`) 時回傳結束碼 `1`；若為 `'review'` 提醒 (`IMAGE_CHANGED`、`PORTS_CHANGED`) 則回傳 `0`；輸入格式錯誤則回傳 `2`。此工具不會檢查 `restart` 原則，亦非弱點掃描工具。磁碟容量估算方式請見 [Docker VPS](https://motsell.com/en/vps-docker?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme#migration-disk-fit)、[Django VPS disk budget](https://github.com/motsell/motsell/blob/main/notes/django-vps-disk-budget.md) 與瀏覽器工具 [Compose Check](https://motsell.com/tools/motsell-compose-check-en.html?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme)。
- Python 應用程式與 Telegram 機器人的遷移步驟請參考 [Python VPS](https://motsell.com/en/vps-python?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme#order) 與 [Telegram Bot Migration](https://motsell.com/en/telegram-bot-migration?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme)。
- 歐洲 Java 版遊戲主機規格整理於 [Minecraft VPS](https://motsell.com/en/vps-minecraft?utm_source=github&utm_medium=referral&utm_campaign=buyer_wave29_20261231&utm_content=zh_tw_kvm_nvme#order)。此項目為 MOTSELL 獨立提供的 VPS 主機服務，並非官方 Minecraft 服務，亦未獲得 Mojang 或 Microsoft 核准或與其關聯。

若需確認即時容量狀態或查詢排隊中的訂單，請來信至 [support@motsell.com](mailto:support@motsell.com)，切勿在信件中夾帶任何密碼、存取權杖或私鑰。
