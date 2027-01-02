# Awesome Bambu Lab [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![Awesome Bambu Lab](assets/banner.png)

[![Entries](https://img.shields.io/badge/entries-521-blue)](#目錄) [![Last updated](https://img.shields.io/badge/last_updated-2027--01--01-brightgreen)](https://github.com/hypery11/awesome-bambu-lab/commits/main/) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE) [![Link check](https://github.com/hypery11/awesome-bambu-lab/actions/workflows/links.yml/badge.svg)](https://github.com/hypery11/awesome-bambu-lab/actions/workflows/links.yml)

[English](README.md) | 繁體中文

> 精選 Bambu Lab 3D 印表機開源生態：區網控制、Home Assistant、韌體、切片、農場、線材與鏡頭。

**狀態：** 2026-10 整理，歡迎貢獻。

**免責聲明：** 非官方，與 Bambu Lab 無關。自製韌體與硬體改裝**可能使保固失效**並損壞機器；部分韌體專案有授權疑義，請自行查閱。風險自負。

---

## 從這裡開始

別人會轉發的是這幾個。下面是圍繞它們的地圖，不是產品目錄。

- **[X1Plus](https://github.com/X1Plus/X1Plus)** — X1／X1 Carbon 社群自製韌體。
- **[bambuddy](https://github.com/maziggy/bambuddy)** — 自架、免雲端的 Bambu 印表機控制中心。
- **[ha-bambulab](https://github.com/greghesp/ha-bambulab)** — Bambu Lab 的 Home Assistant 整合。
- **[OpenBambuAPI](https://github.com/Doridian/OpenBambuAPI)** — 社群整理的 Bambu API 文件。
- **[RFID-Tag-Guide](https://github.com/Bambu-Research-Group/RFID-Tag-Guide)** — 讀取 Bambu 線材 RFID 標籤的指南。

---

## 本週新增

2026-12-26 至 2027-01-01 新增的條目（依 git 紀錄整理）。

- **[Bambu Beacon](https://github.com/georgievKristiyan/bambu-beacon)** — 在你的 Linux 電腦上轉發印表機的本機探索廣播（Python 或 Docker，MIT），讓位於其他子網路或 VLAN 的 Bambu Lab 印表機出現在 Bambu Studio 中；之後 Studio 直接連線印表機，列印流量不經過它。 _(區網模式、API 與函式庫)_
- **[bambu (Go)](https://github.com/sivchari/bambu)** — 在區網操作 Bambu Lab 印表機的 Go 函式庫（MIT），不需雲端帳號：狀態、控制、SD 卡與內部儲存檔案、鏡頭截圖、印表機探索，以及測試用的模擬印表機；控制功能需開啟開發者模式，作者目前只在 P2S 上試過。 _(區網模式、API 與函式庫)_
- **[BambuTagger-Gateway](https://github.com/VID-PRO/BambuTagger-Gateway)** — ESP32-S3 韌體（GPL-3.0），為 Bambu Lab 印表機中繼 MQTT、鏡頭與 FTPS，讓超過三個客戶端同時連線，內建網頁介面可設定、OTA 更新與看日誌；所有流量都留在區網內。 _(區網模式、API 與函式庫)_
- **[bambu-files](https://github.com/aadegtyarev/bambu-files)** — 以 curl 為基礎的 Bash 腳本（AGPL-3.0），用存取碼透過區網 FTPS 管理 Bambu Lab 印表機上的檔案：上傳切片檔、列出、重新命名、刪除與建立或移除資料夾，並附給 AI 代理用的技能；永遠不會啟動列印。作者在插有 USB 隨身碟的 P2S 上測試過。 _(區網模式、API 與函式庫)_
- **[Bambu Control (ha-bambu-control)](https://github.com/bitosome/ha-bambu-control)** — Home Assistant 整合（MIT），沿用 ha-bambulab 整合既有的連線加上印表機指令，不讀取也不儲存存取碼：重新列印已存檔案、各噴嘴溫度、切換噴嘴、進退料、校正，以及回應印表機錯誤。專為 H2D 設計，其他機型只有感測器；指令目前只在模擬印表機上試過。 _(Home Assistant 與自動化)_
- **[ESPHome Firmware for Panda Status P2](https://github.com/davidc/esphome-panda-status-p2)** — 適用於 BIQU（BIGTREETECH）Panda Status P2 燈條的開源 ESPHome 韌體（GPL-3.0），可自行調整，由 Home Assistant 原生控制，並附有可選用的 Bambuddy 藍圖。 _(韌體與硬體改裝)_
- **[bambu-filament-preset](https://github.com/OMGitsLone/bambu-filament-preset)** — 適用 Claude、ChatGPT / Codex 與 Gemini 的 Agent Skill（Python，MIT），可在 macOS、Windows、Linux 上為 Bambu Studio 建立並安裝自訂使用者耗材預設，內含以 Bambu Studio 內建基礎設定為依據的 16 個耗材品牌調校目錄與顏色色票。 _(切片、設定檔與 G-code)_
- **[MeshLib Repair for Bambu Studio](https://github.com/Guyanonymous-x/BambuStudio-MeshLib-Repair)** — 非官方的 Windows 附加元件（AGPL-3.0），在 Bambu Studio 的右鍵選單加入以 MeshLib 修復損壞 STL 與 3MF 模型的功能：可自動修復，或完整掃描並列出所有問題。 _(切片、設定檔與 G-code)_
- **[Mobile Slicer](https://github.com/SvenCarstensen/Mobile-Slicer)** — 獨立、非官方的免費切片 App（MIT，Flutter），支援 Apple Silicon iPad 與 64 位元 ARM Android 平板；與 OrcaSlicer 或 Bambu Lab 無關。 _(切片、設定檔與 G-code)_

<details>
<summary>本週另外新增 22 條</summary>

- **[slicer-embed](https://github.com/xuhao1/slicer-embed)** — 非官方專案（AGPL-3.0），把從 Bambu Lab 原始碼編譯成 WebAssembly 的完整 Bambu Studio 以 iframe 嵌入你自己的網頁：訪客在瀏覽器裡切片，按下列印後 `.gcode.3mf` 交給外層頁面處理；伺服器只提供靜態檔案，也可透過你的伺服器連接印表機，不把位址與存取碼交給瀏覽器。 _(切片、設定檔與 G-code)_
- **[TagMySpool](https://github.com/masgar/TagMySpool)** — 用 ESP32 加 RC522 讀卡器與 macOS 或 Windows App（GPL-3.0）讀取 Bambu Lab 線材 RFID 標籤，並寫入空白標籤，讓 AMS 把第三方線材辨識成最接近的 Bambu 材料與顏色；附韌體與可列印外殼。 _(線材、AMS 與 RFID)_
- **[micro-tools-free](https://github.com/carmancorm-sys/micro-tools-free)** — Chrome 擴充功能與瀏覽器計算器（MIT，無追蹤），可估算 Bambu Lab AMS 換料廢料與擦拭塔的成本，以及整體 3D 列印成本與列印農場的批次需求。 _(線材、AMS 與 RFID)_
- **[Spoolio for OrcaSlicer](https://github.com/danm1989/spoolio-orcaslicer)** — 受 Bambu Lab 啟發的 OrcaSlicer 線材管理外掛：從自架 Spoolman 伺服器或 Bambu Cloud 帳號讀取線材，顯示每台印表機裝載的線材，即時追蹤列印並把用量記回 Spoolman。 _(線材、AMS 與 RFID)_
- **[bambu (filament CLI)](https://github.com/marc-schuetze/bambu-filament-cli)** — Bambu Lab 雲端線材管理（Bambu Studio 與 Handy 中的線材庫存）的命令列工具（MIT），也能查看印表機、即時狀態、AMS 槽位與列印紀錄；變更會立即反映在 Studio 與 Handy。 _(線材、AMS 與 RFID)_
- **[Porthole for Bambu](https://github.com/byassin/porthole-for-bambu)** — Windows 與 Mac 的桌面浮動小工具（MIT），顯示 Bambu Lab 印表機的即時鏡頭畫面以及列印進度、溫度與 AMS；直接透過區網連線印表機，不需雲端或帳號。 _(鏡頭與縮時)_
- **[itzStats](https://github.com/Wambo-20/itzstats)** — Bambu Lab 印表機的本機列印統計（Go，GPL-3.0；README 為德文）：列印時間、工作數、成功率與估計耗材用量，另有連續紀錄、獎章與年度回顧。可在 Windows 上記錄，或由常駐的 Home Assistant / NAS、Raspberry Pi、舊 Android 手機記錄；不需雲端或帳號。測試版。 _(儀表板、螢幕與 App)_
- **[BambuStatus](https://github.com/balse64/BambuStatus)** — 以 Rust 與 GTK 4 撰寫的原生監看程式（GPL-3.0），適用 KDE Plasma 與 Wayland 上的 Bambu Lab 印表機：視窗顯示列印進度與溫度，滑鼠移到系統匣圖示可看剩餘時間；介面支援英、德、法、義、西語。 _(儀表板、螢幕與 App)_
- **[Bambu Monitor (e-ink)](https://github.com/TheFilipcom4607/bambu-monitor)** — 以 CircuitPython 打造的桌上監看器，使用 Waveshare 2.13 吋電子紙與 Seeed XIAO ESP32-S3，讀取印表機的區網 MQTT（不經雲端），顯示狀態、進度、剩餘時間、層數、溫度與目前使用的 AMS 槽位；未附授權檔。 _(儀表板、螢幕與 App)_
- **[Bambu Status](https://github.com/Tiwas/bambu-status)** — 輕量的 Windows 原生系統匣監看程式（Rust + Win32 + Direct2D，MIT），可透過區網或雲端顯示一台或多台 Bambu Lab 印表機的即時狀態，不必開著 Bambu Studio。 _(儀表板、螢幕與 App)_
- **[3DPrintAccess](https://github.com/behofer/3DPrintAccess)** — 非官方 Windows App（Python，早期開發，德文與英文），讓視障使用者以螢幕閱讀器操作 Bambu Lab 印表機：朗讀狀態變化與印表機訊息、暫停或取消列印、用 Bambu Studio 設定檔切片 STL/3MF 並送出列印；控制印表機需開啟開發者模式。 _(儀表板、螢幕與 App)_
- **[BambuLab-Discord-RPC](https://github.com/SimeonYTRoot/BambuLab-Discord-RPC)** — Python 腳本（GPL-3.0），把目前的 Bambu Lab 列印工作名稱與進度顯示為 Discord Rich Presence 狀態。 _(儀表板、螢幕與 App)_
- **[Thingport](https://github.com/Thingport/Thingport)** — 自架 Docker 的 3D 列印模型庫（TypeScript，AGPL-3.0），可從 MakerWorld 匯入模型及其列印設定檔、持續同步 MakerWorld 收藏集、將 3MF 檔轉成適合 Bambu Studio、OrcaSlicer 等切片軟體的副本並開啟，也能把自己的模型發佈到 MakerWorld。 _(儀表板、螢幕與 App)_
- **[Capa](https://github.com/marxo983/bambu-widget-mac)** — 原生 macOS 選單列 App 與桌面小工具（GPL-3.0），透過區網顯示 Bambu Lab 印表機的列印進度、剩餘時間與定時鏡頭截圖。 _(儀表板、螢幕與 App)_
- **[Spark Printer](https://github.com/sparkoslab/spark-printer)** — 在本機執行的網頁應用（MIT，只需 Python），在關閉雲端的情況下監看與操控 Bambu Lab 印表機：即時鏡頭、進度、溫度、AMS 料盤、暫停／繼續、速度、風扇與燈光，另有透過智慧插座斷電的火災監控，以及處理 AMS 誤判卡料的防護；內建示範印表機。 _(儀表板、螢幕與 App)_
- **[ESP32 Bambu Printer Monitor](https://github.com/alessandrohalabi113-dotcom/ESP32-Bambu-Printer-Monitor)** — ESP32-S3 觸控螢幕桌上監看器（MIT），透過自家 Wi-Fi 顯示 Bambu Lab P2S 與 A1 的狀態，例如進度與剩餘時間，附製作、設定與疑難排解文件。 _(儀表板、螢幕與 App)_
- **[Bambu Studio connector for Claude](https://github.com/Gurkenglas1/bambu-studio-connector)** — 非官方的本機 MCP 伺服器（Python，MIT，測試版），讓 Claude 用你自己的 Bambu Studio 切片 3D 模型、查看 Bambu Lab 印表機狀態，並在你允許時開始列印。 _(橋接與 AI 代理)_
- **[bambu-3mf (Claude Code skill)](https://github.com/woolimi/bambu-3mf)** — Claude Code 技能，把 STL 零件轉成可直接列印的 Bambu Studio `.3mf` 專案，適用各款 Bambu Lab 印表機：依每個零件選擇設定，並以 Bambu Studio 本身的命令列寫入、檢查與切片，附上列印時間、重量與成本。 _(橋接與 AI 代理)_
- **[pi-3d-printing](https://github.com/mitsuhiko/pi-3d-printing)** — Pi Roam 外掛，讓使用者與 AI 代理共用參數化 OpenSCAD 模型（即時 3D 檢視與滑桿），用 Bambu Studio 為專案中的印表機切片並查看印表機即時狀態；目前僅支援 macOS，且大多未經測試。 _(橋接與 AI 代理)_
- **[GridfinityTool](https://gridfinitytool.com)** — 閉源的瀏覽器工具，可產生 Gridfinity 收納盒與底板，將過大的底板以燕尾榫切割成適合 Bambu Lab A1 mini（180 mm）和 P1S／X1C（256 mm）列印平台的大小，並匯出 STL 與多板 3MF 檔案。 _(閉源／商業（對照用）)_
- **[PlotBed Studio](https://plot.deepfundai.com/)** — 閉源的瀏覽器工具，可將 SVG 與 Hershey 單線文字轉成筆繪 G-code（關閉加熱與出料），提供多款 Bambu Lab 機型的預設值，並檢查印表機上不應繪圖的區域。 _(閉源／商業（對照用）)_
- **[AI3DMesh](https://ai3dmesh.com/3mf-to-stl)** — 閉源且部分功能需付費的瀏覽器工具，可將 MakerWorld 與 Bambu Studio 的 3MF 檔轉成 STL；瀏覽器預覽免費，登入後有 2 次免費匯出額度，之後的匯出方案每包 19 美元起。 _(閉源／商業（對照用）)_

</details>

---

## 目錄

- [一覽比較](#一覽比較)
- [官方開源（bambulab）](#官方開源bambulab)
- [區網模式、API 與函式庫](#區網模式api-與函式庫)
- [Home Assistant 與自動化](#home-assistant-與自動化)
- [韌體與硬體改裝](#韌體與硬體改裝)
- [切片、設定檔與 G-code](#切片設定檔與-g-code)
- [列印農場與佇列](#列印農場與佇列)
- [線材、AMS 與 RFID](#線材ams-與-rfid)
- [鏡頭與縮時](#鏡頭與縮時)
- [儀表板、螢幕與 App](#儀表板螢幕與-app)
- [橋接與 AI 代理](#橋接與-ai-代理)
- [閉源／商業（對照用）](#閉源商業對照用)
- [相關列表](#相關列表)
- [貢獻](#貢獻)
- [授權](#授權)

---

## 一覽比較

### 區網還是雲端？

各工具是在區網直接連印表機，還是經過 Bambu Cloud，依各專案 README 或文件所寫（2026-10-21）。Bambu 韌體更新可能改變第三方工具能做的事，使用前請以專案本身為準。

| 專案 | 區網（LAN） | Bambu Cloud |
|---|---|---|
| [ha-bambulab](https://github.com/greghesp/ha-bambulab) | 可以：LAN Mode 設定，填印表機 IP 與存取碼 | 可以：[設定文件](https://github.com/greghesp/ha-bambulab/blob/main/docs/setup.mdx)建議用雲端帳號以取得最多功能 |
| [bambuddy](https://github.com/maziggy/bambuddy) | 可以：開發者模式，可離線使用 | 選用：透過 Bambu Cloud 登入管理設定檔 |
| [bambu-gateway](https://github.com/leolobato/bambu-gateway) | 可以：預設模式，需開發者模式 | 選用：實驗性的雲端模式 |
| [PrintGlance](https://github.com/talic/PrintGlance) | 可以：唯讀，用存取碼走 Wi-Fi | 不需要，免帳號 |
| [bambu-connect](https://github.com/mattcar15/bambu-connect) | 可以：印表機 IP 與存取碼 | 未提及 |
| [bambu-proxy](https://github.com/disconn3ct/bambu-proxy) | 可以：本地 MQTT 中繼，讓多個客戶端共用一台印表機 | 未提及 |
| [bambu-farm](https://github.com/ellenhp/bambu-farm) | 可以：為 LAN 模式而做 | 以自架服務取代；README 表示尚未適合一般使用 |

## 官方開源（bambulab）

- **[BambuStudio](https://github.com/bambulab/BambuStudio)** — 官方切片軟體（開源）。

## 區網模式、API 與函式庫

- **[OpenBambuAPI](https://github.com/Doridian/OpenBambuAPI)** — API 文件。
- **[bambulabs_api](https://github.com/BambuTools/bambulabs_api)** — 非官方 Python API。
- **[bambulabs_api](https://github.com/torbenconto/bambulabs_api)** — 非官方 Go 綁定。
- **[bambulab](https://github.com/markhaehnel/bambulab)** — Rust API 客戶端。
- **[pybambu](https://github.com/greghesp/pybambu)** — HA 整合所用的 Python 函式庫。
- **[bambu-printer-manager](https://github.com/synman/bambu-printer-manager)** — 純 Python 印表機管理函式庫。
- **[bambu-connect](https://github.com/mattcar15/bambu-connect)** — 讀取狀態、控制與鏡頭。
- **[Bambu-Lab-Cloud-API](https://github.com/coelacant1/Bambu-Lab-Cloud-API)** — Bambu 雲端 API 分析。
- **[open-bamboo-networking](https://github.com/ClusterM/open-bamboo-networking)** — 取代 Bambu Studio 專有網路外掛的開源實作。
- **[bambu-farm](https://github.com/ellenhp/bambu-farm)** — 可自架的 Bambu Cloud 替代。
- **[bamboo-network-plugin](https://github.com/persano/bamboo-network-plugin)** — OrcaSlicer 開源網路外掛：雲端列印、遠端鏡頭、AMS 同步。
- **[bambu-proxy](https://github.com/disconn3ct/bambu-proxy)** — MQTT 代理，讓多個客戶端共用一台 Bambu 印表機連線。
- **[bambulab-virtual-printer](https://github.com/tbc0309/bambulab-virtual-printer)** — 本地 Bambu 印表機與 AMS MQTT 模擬器，附網頁管理介面，不需真機即可測試客戶端。
- **[bambu-lan-cli](https://github.com/zxy8060/bambu-lan-cli)** — 實驗性 Python 命令列工具，可檢查檔案、用 Bambu Studio CLI 切片、查區網狀態，並搭配 AMS 或外掛料架送出簽章列印；簽章身分需自備且經授權。
- **[Bambu-A1-Skip-Object](https://github.com/TDX33029/Bambu-A1-Skip-Object)** — 從 Bambu Handy 安卓版逆向「列印中跳過物件」協定，替 A1 在電腦端重新實作的工具，可走雲端或區網 MQTT；列印中跳過的端到端實測尚待複測，README 為中文。
- **[bambu.local](https://github.com/drkostas/bambu.local)** — 不需任何相依套件的 Python 函式庫，不用雲端帳號、直接在自家網路與印表機溝通：透過 MQTT 讀取完整狀態與送出指令，並透過 FTPS 上傳、列出與刪除檔案。
- **[bambu-harness](https://github.com/Halfypoo/bambu-harness)** — 零相依的 Node.js CLI，透過 LAN Only 與開發者模式控制 A1 mini：用 OrcaSlicer 切片，再經 FTPS 與 MQTT 上傳並列印，輸出 JSON 方便寫腳本。
- **[bambu-ctl & bambu-exporter](https://github.com/polarn/bambu)** — 以 Go 撰寫的 Bambu 雲端工具：可同時供 Waybar 模組使用的 CLI，以及在 Kubernetes 上執行的 Prometheus exporter；兩者都以帳號 token 連線雲端 MQTT broker，印表機維持雲端模式。已在 P2S 上測試。
- **[@printhive/bambu-models](https://github.com/PrintHive/bambu-models)** — 零相依的 TypeScript 型號資料表，收錄 Bambu Lab 各機型與硬體規格，可用 SSDP 型號代碼、序號或 MQTT printer_type 查詢，每一項資料都附來源與出處。
- **[BambuLAN](https://github.com/gonzalop/bambulan)** — 給 Bambu Lab 印表機用的 Go 函式庫、CLI 與即時網頁儀表板，完全走區網（狀態、控制、鏡頭、FTPS 檔案），並可選透過 MQTT Discovery 接到 Home Assistant。
- **[beambam](https://github.com/tribixbite/beambam)** — 純 Python、區網優先的堆疊，為較新韌體（X2D／H2D／P2S 與 2025 年 1 月之後）橋接簽章 MQTT，含 daemon、網頁 UI、Home Assistant discovery、MCP 工具與 Prometheus 指標；執行時不依賴雲端。
- **[bambu-moonraker-shim（Shambu）](https://github.com/justinh-rahb/bambu-moonraker-shim)** — 實驗性區網橋接，把 Bambu Lab 印表機包裝成 Moonraker API，讓 Mainsail 或 Fluidd 可透過 MQTT 與 FTPS 操作，不必安裝 Klipper；以 P1S 開發。
- **[bambu-lan-bridge](https://github.com/ddr56/bambu-lan-bridge)** — 只在區網運作的 Docker 代理：把每台印表機變成一台虛擬的區網模式裝置，用你自己提供的 Bambu Studio 應用程式憑證替高權限指令簽章，讓綁雲端的印表機不必開開發者模式也能接受 Bambu Studio、OrcaSlicer、Bambuddy 或 Home Assistant 等用戶端；不需要 Bambu 帳號。
- **[bambu-swift](https://github.com/troglodisme/bambu-swift)** — 無外部相依的 Swift 套件，透過區網 MQTT 讀取印表機即時狀態（工作、進度、層數、溫度、風扇、線材、錯誤），附一個小型 Mac 範例 App；只讀狀態，不送指令。
- **[Thicket](https://github.com/elitk1919/Thicket)** — 單一檔案的 Python 命令列工具：在區網中尋找拓竹印表機（X1C、P1P、A1）、顯示狀態、追蹤列印直到完成，並可上傳切片檔來開始、暫停、繼續或停止列印，不需雲端帳號；列印控制需開啟 LAN Only 模式與開發者模式。
- **[bambu-lan-connector](https://github.com/FreitasCSpace/bambu-lan-connector)** — 開源的原生 aarch64 替代實作，取代 Bambu Studio 閉源的網路與鏡頭外掛，讓 ARM64 Linux 上的 Studio flatpak 能在區網模式連線印表機、送出列印並顯示即時鏡頭。
- **[bambu-lan](https://github.com/canndurmaz/bambu-lan)** — 純 Python 的伺服器與命令列工具，讓拓竹印表機完全離線，同時透過 Tailscale 從任何地方監看與控制：網頁儀表板含即時鏡頭、列印控制、可對應 AMS 的檔案上傳、溫度、風扇與 AMS 狀態；為 X2D 打造，另有 15 款拓竹印表機的機型設定檔。
- **[Bambu Controller](https://github.com/mrquentin/bambu-controller)** — 小型自架網頁 App，以本機帳號在 LAN-only 模式下監看與控制 Bambu Lab 印表機：SSDP 探索、即時鏡頭（JPEG 或透過 ffmpeg 的 RTSPS）、溫度、風扇、燈光、速度檔位、軸移動與暫停／繼續／停止、AMS 進退料、HMS 警示、可從 `.3mf` 直接開印的 FTPS 檔案瀏覽器，以及 G-code 主控台；協定說明由 LanBu Android App 逆向整理而來。
- **[bambu-lan-plugin-aarch64](https://github.com/cyrinux/bambu-lan-plugin-aarch64)** — 非官方的開源原生 aarch64 實作，重寫 Bambu 閉源且只有 x86-64 版的網路外掛（`libbambu_networking.so`、`libBambuSource.so`）中的區網部分，讓 arm64 Linux 上的 Bambu Studio 與 OrcaSlicer 能使用印表機探索、裝置分頁、區網列印與即時鏡頭；印表機需為 LAN-only 模式並開啟開發者模式，目前只在 A1 上實測過。
- **[Orcbro](https://github.com/blankkit/orcbro)** — 自架的容器，透過簡單的 HTTPS/JSON API 把區網模式的 Bambu Lab 印表機橋接到 iOS App Bambro：經 MQTT 讀取狀態與控制、用 OrcaSlicer 命令列與官方 Bambu 設定檔切片 STL、OBJ、STEP 與 3MF，以及送出列印，不需 Bambu 雲端帳號。
- **[null-bambu-cli](https://github.com/GOROman/null-bambu-cli)** — 給*未*開啟 LAN Only Mode 的 Bambu Lab 印表機用的 Python 命令列工具（`nbc`）：以 SSDP 探索印表機並釘選憑證指紋，透過區網 MQTT 讀取狀態與 AMS／料架線材，並經區網列出、上傳或刪除內部或外部儲存空間上的切片檔。
- **[bambu-cli (Sunwood-ai-labs)](https://github.com/Sunwood-ai-labs/bambu-cli)** — 結合 Bambu Studio 無頭切片 CLI 與 `bambulabs-api` 的 Python 命令列工具：切片 `.stl`／`.3mf`、透過區網 FTPS（990）上傳並以 MQTT（8883）開始列印，另有狀態 JSON、暫停／繼續／停止、燈光與原始 G-code 指令；作者在 LAN Only 模式的 A1 mini 上驗證；README 另有日文版。
- **[BARMbu Studio Helper](https://github.com/amruthwo/barmbu)** — 非官方 App，讓 ARM64 Linux 電腦（Apple Silicon 上的 Asahi Linux、Raspberry Pi 5、Snapdragon 開發板）也能送出列印、使用鏡頭與裝置分頁：在 FEX-Emu 下（16K 分頁核心則放進 muvm）另外架一份 x86_64 版 Bambu Studio，搭配從 Bambu 伺服器下載、未經修改的官方網路外掛；原本的 Bambu Studio 不受影響。
- **[clambu](https://github.com/pveugen/clambu)** — macOS 終端機工具（Swift），用 Bambu Studio 自己的切片引擎與設定檔切片、送出列印並追蹤進度與溫度，在開啟 LAN Only 模式與開發者模式下直接與印表機溝通，不必開 Bambu Studio 視窗。
- **[bambu-lan-rename](https://github.com/allixsenos/bambu-lan-rename)** — Node.js 命令列工具，對區網模式（已開啟開發者模式）的 Bambu Lab 印表機本機 MQTT broker 送出一則未公開的訊息來改名，讓兩台同型號印表機在切片軟體裡容易分辨，不必先綁定雲端帳號；非官方，不連雲端。
- **[Bambu Nextcloud Sync](https://github.com/stefanwendelmann/bambu-nextcloud-sync)** — Docker 容器，以 FTPS（990 埠、區網存取碼）讀取 Bambu Lab 印表機的本機儲存空間，透過 rclone 與 WebDAV 把 `.3mf` 專案檔單向複製到 Nextcloud 資料夾；只讀取印表機、絕不刪除任何檔案，並略過縮時影片、縮圖與 G-code。早期版本，尚未有實機測試紀錄。
- **[bambu-cloud-cli](https://github.com/Ozdotdotdot/bambu-cloud-cli)** — Linux x86_64 命令列工具，可在印表機維持一般雲端模式（不需 LAN-only 或開發者模式）下查看狀態、開始、暫停、繼續與停止列印：以 FTPS 上傳檔案，並驅動已登入 Bambu Studio 所用的官方網路外掛來簽署開始指令，因此 Bambu Handy 照常可用。
- **[bambu-mqtt (Layerdeck)](https://github.com/layerdeck/bambu-mqtt)** — 僅限區網的 Go 套件，由 bambu-timelapse 與 Layerdeck CLI 共用：TLS 上的 MQTT 遙測與指令、將回報解析為具型別的狀態、印表機的 FTPS 檔案存取，以及連線檢查（是否可連線、存取碼是否正確、LAN Only Liveview 是否開啟）。
- **[BamDummy](https://github.com/vasilky3/BamDummy)** — 以 Python 模擬沒有 AMS、處於區網模式的 Bambu Lab A1 mini 印表機，用來在沒有實機時測試 Bambuddy：每台替身各有序號、存取碼與 IP，支援 TLS 上的 MQTT（8883）、隱式 FTPS（990）、JPEG 鏡頭（6000）與 SSDP，會保存上傳的 3MF 並模擬列印時間；附 Windows 回送網卡腳本，可在一台電腦上跑多台。
- **[bambu-lan-plugin](https://github.com/Robokan/bambu-lan-plugin)** — 開源、只走區網的 Bambu Studio 網路外掛替代品，給 Bambu 只提供 x86-64 閉源外掛而無法使用的 ARM Linux（aarch64）：印表機開 LAN 模式（較新韌體還要開發者模式）時，Studio 可以搜尋印表機、用存取碼登入、使用裝置分頁、透過 FTPS 與 MQTT 列印或傳到印表機儲存空間，以及看 RTSP 鏡頭；不支援雲端、印表機檔案瀏覽與 P1／A1 的 JPEG 鏡頭；已在 Ubuntu 24.04 上以 Bambu Studio 2.9.2.65（Flathub aarch64）搭配 H2D Pro 測試。
- **[bambuctl](https://github.com/sat0ken/bambuctl)** — Go 命令列工具（MIT，README 為日文），不用開 Bambu Studio 就能對同一區網的 Bambu 印表機列印，以 A1 mini 為主要對象：先透過 MQTT 確認狀態，列印中就不送出，再以 FTPS 上傳並用 MQTT 開始列印；已切片的 `.gcode.3mf` 直接送出，未切片的專案 3MF 或 STL／OBJ／STEP 會先呼叫本機 Bambu Studio CLI 切片；需要 LAN Only 與開發者模式。
- **[bambuprint](https://github.com/ui-hater/bambuprint)** — Rust 命令列工具，透過 Bambu Cloud 切片並在 Bambu Lab 印表機上列印，雲端連線用 Bambu 自家的網路外掛（`libbambu_networking.so`），切片用 Bambu Studio 的無介面 CLI；引導式設定會選擇區域（全球或中國）、用瀏覽器登入、選預設印表機並設定 AMS 配對方式。
- **[bambino](https://github.com/vena/bambino)** — 非同步 Rust 函式庫（AGPL-3.0，開發中），在區網內連接 Bambu Lab 印表機、不經 Bambu Cloud：SSDP 探索、MQTT 控制與遙測、FTPS 與 port 6000 檔案通道（SD 卡與內部儲存），以及鏡頭用戶端，可編譯到桌面、ESP32（ESP-IDF）與裸機 Embassy 目標。
- **[platecli](https://github.com/DLANSAMA/platecli)** — 非官方、完全本地的 Bambu Lab 印表機 CLI（MIT，已上 PyPI）：貼上 Printables 連結或檔案，`plate go` 會下載模型、擺放方向、用 OrcaSlicer 切片並透過區網送到印表機，不需雲端帳號；支援 Linux、macOS 與 Windows，也設計給腳本與 AI 代理操作。
- **[bambu-p2s-cli](https://github.com/MIt9/bambu-p2s-cli)** — 非官方 CLI（MIT），用 Bambu Studio 為 Bambu Lab P2S 切片，並透過區網 MQTT 讀取印表機狀態，輸出 JSON，附代理技能與 Telegram 流程；執行中指令與開始列印預設關閉，需設定安全開關才會啟用。
- **[bambu (Bambu Lab cloud CLI)](https://github.com/jgalea/bambu-cli)** — 單一檔案、無相依套件的 macOS Python CLI（MIT），透過非官方 api.bambulab.com API 管理 Bambu Lab 雲端帳號：線材庫、印表機、AMS 槽、列印紀錄與 MakerWorld 收藏，另可搜尋 MakerWorld 與 Printables 模型並下載 MakerWorld 模型。
- **[Bambu CLI (YumengBao)](https://github.com/YumengBao/bambu-printer-cli)** — 在區網內查詢與控制 Bambu 印表機的命令列工具（Apache-2.0），內含 Eyalm321/bambu-mcp 與其 MCP SDK：設定精靈與 `doctor` 檢查，狀態、溫度、AMS、HMS 警告與檔案列表，上傳並列印、暫停／繼續／停止、燈光、速度、G-code 與相機截圖，支援 JSON 輸出、操作預檢、確認與本機稽核日誌；接受 P1S/P1P/P2S/X1/X1C/X1E/H2D，提供一行指令的 macOS 安裝程式。README 為中文。
- **[bambu-js](https://github.com/AndrewLemons/bambu-js)** — TypeScript/JavaScript 函式庫（Node.js，MIT），用來透過區域網路控制並與 Bambu Lab 3D 列印機互動。
- **[BambuKit](https://github.com/mthole/BambuKit)** — Swift 6 套件（MIT），提供 Bambu Lab H2C 區域網路遙測、線材追蹤、事件與指令支援，供 Clawprint Server 使用。
- **[bambu-discovery-relay](https://github.com/theatrus/bambu-discovery-relay)** — 小型 Rust 轉送程式（Apache-2.0），在路由器或同時連接兩個網路的主機上重新廣播 Bambu Lab 印表機的公告封包（UDP 2021），讓 Bambu Studio、OrcaSlicer 與 Bambu Handy 找得到位於其他 VLAN 的印表機。
- **[Bambu Beacon](https://github.com/georgievKristiyan/bambu-beacon)** — 在你的 Linux 電腦上轉發印表機的本機探索廣播（Python 或 Docker，MIT），讓位於其他子網路或 VLAN 的 Bambu Lab 印表機出現在 Bambu Studio 中；之後 Studio 直接連線印表機，列印流量不經過它。
- **[bambu (Go)](https://github.com/sivchari/bambu)** — 在區網操作 Bambu Lab 印表機的 Go 函式庫（MIT），不需雲端帳號：狀態、控制、SD 卡與內部儲存檔案、鏡頭截圖、印表機探索，以及測試用的模擬印表機；控制功能需開啟開發者模式，作者目前只在 P2S 上試過。
- **[BambuTagger-Gateway](https://github.com/VID-PRO/BambuTagger-Gateway)** — ESP32-S3 韌體（GPL-3.0），為 Bambu Lab 印表機中繼 MQTT、鏡頭與 FTPS，讓超過三個客戶端同時連線，內建網頁介面可設定、OTA 更新與看日誌；所有流量都留在區網內。
- **[bambu-files](https://github.com/aadegtyarev/bambu-files)** — 以 curl 為基礎的 Bash 腳本（AGPL-3.0），用存取碼透過區網 FTPS 管理 Bambu Lab 印表機上的檔案：上傳切片檔、列出、重新命名、刪除與建立或移除資料夾，並附給 AI 代理用的技能；永遠不會啟動列印。作者在插有 USB 隨身碟的 P2S 上測試過。

## Home Assistant 與自動化

- **[ha-bambulab](https://github.com/greghesp/ha-bambulab)** — HA 整合。
- **[ha-bambu-lab-p1-spaghetti-detection](https://github.com/nberktumer/ha-bambu-lab-p1-spaghetti-detection)** — 炒麵偵測整合。
- **[Bambu-HomeAssistant-Flows](https://github.com/WolfwithSword/Bambu-HomeAssistant-Flows)** — HA 儀表板與 Node-RED 流程。
- **[printwatch-card](https://github.com/drkpxl/printwatch-card)** — 監控印表機的 HA 卡片。
- **[SpoolmanSync](https://github.com/gibz104/SpoolmanSync)** — 透過 HA 自動同步 Spoolman。
- **[HA-Panda-PWR](https://github.com/62fixolab/HA-Panda-PWR)** — BIGTREETECH Panda PWR 智慧插座的 Home Assistant 整合。
- **[homeassistant-app-bambuddy](https://github.com/Spegeli/homeassistant-app-bambuddy)** — 把 BamBuddy 包成 Home Assistant App（Supervisor）。
- **[ha-bambulab-blueprints](https://github.com/pleasantone/ha-bambulab-blueprints)** — Home Assistant 藍圖：濾網耗損追蹤、自動斷電、腔室加熱安全與列印通知。
- **[universal-3d-cards](https://github.com/Rein033/universal-3d-cards)** — 支援 Bambu Lab 等印表機的 Home Assistant 儀表板卡片，有繪製的印表機、即時鏡頭與實際顏色的 AMS 線軸。
- **[3d-printdash](https://github.com/Freaky-Jay-22/3d-printdash)** — 以 Home Assistant App 或 Docker 執行的本地儀表板，並排管理 Bambu Lab 與 Klipper 印表機，內建線材管理、鏡頭與列印紀錄。
- **[bambuddy-dragonbreath](https://github.com/rmonk/bambuddy-dragonbreath)** — 依 Bambuddy 的列印事件開關 Panda Breath 艙溫加熱器（DragonBreath 韌體），並依該次列印實際使用的耗材決定溫度。
- **[bambu-dashboard-card](https://github.com/kai-wei-kfuse/bambu-dashboard-card)** — 以 ha-bambulab 為基礎的多台印表機 Home Assistant 儀表板卡片，含鏡頭、控制、AMS 線材與專案瀏覽；已發布首個公開版本 v0.1.0，仍屬早期階段。
- **[3D Print Cost](https://github.com/ZoziLaMalice/ha-3d-print-cost)** — Home Assistant 整合，計算每一次 Bambu Lab 列印實際花掉的電費與線材成本。
- **[bambu-printer-card](https://github.com/Ergorock/bambu-printer-card)** — 給 ha-bambulab 整合印表機用的 Lovelace 卡片：即時鏡頭、進度、HMS 錯誤、溫度、風扇、AMS 與列印控制，可選配智慧插座電源。
- **[SpoolSync](https://github.com/Telo87/ha-spoolsync)** — Home Assistant add-on，在 Spoolman 與 Bambu Lab 雲端線材庫之間雙向同步線材，並依列印任務扣除用量；依賴未公開的雲端 API。
- **[Bambu Printer Notifications](https://github.com/dabo53ck/bambu-printer-notifications-blueprint)** — 搭配 ha-bambulab 整合的 Home Assistant 藍圖，列印完成或故障時發送附鏡頭快照的手機通知，快照在熱床下降前拍攝。
- **[Bambu Lab Printer Card](https://github.com/bitosome/3d-printer-card)** — Home Assistant Lovelace 卡片，含即時鏡頭、AMS 料槽、溫度、耗電與每次列印的電費，並有逐次列印的費用紀錄。
- **[Bambu Lab for Gladys Assistant](https://github.com/guim31/gladys-bambulab)** — Gladys Assistant 的整合，透過區網 MQTT 支援 X1、P1、A1、H2 與 P2S，含 SSDP 探索、暫停／繼續、HMS 錯誤與儀表板小工具；不走雲端，尚未在實體印表機上測試。
- **[Bambu Lab A1 Card](https://github.com/hudsonbrendon/bambu-a1-card)** — 畫出 A1 與 AMS lite 的動態 Home Assistant Lovelace 卡片，搭配 bambulab_local 或 ha-bambulab 整合使用；可透過 HACS 以自訂儲存庫安裝。
- **[mqtt_purifier](https://github.com/3dfarmers/mqtt_purifier)** — ESP32 韌體：透過區網 MQTT 監看 Bambu Lab 印表機，ABS／ASA 列印時開啟小米空氣清淨機，結束後關閉；不需雲端或 Home Assistant。
- **[BambuDeck-HA](https://github.com/demonkazuya/BambuDeck-HA)** — 給 2.8 吋 CYD（ESP32-2432S028R）的觸控面板，透過 Home Assistant 與 ha-bambulab 而非直連印表機 MQTT 來顯示與控制 Bambu 印表機：即時數據、封面縮圖、AMS 槽位與 HMS 錯誤對話框，支援網頁 OTA。
- **[Bambu Printer Card](https://github.com/ossilampe/bambu-printer-card)** — 搭配 ha-bambulab 的 Home Assistant 卡片，把印表機和最多四台 AMS 畫成一張圖並在圖中顯示即時數值，料盤以真實線材顏色呈現，另有可暫停／繼續／停止、開燈與看鏡頭的詳細頁；英文與德文介面。
- **[ioBroker.bambulab](https://github.com/DrozmotiX/ioBroker.bambulab)** — ioBroker 轉接器，用印表機的 IP、存取碼與序號在區網直接連線，不經雲端。
- **[Bambulab2Lox](https://github.com/ricten/Bambulab2Lox)** — LoxBerry 外掛：透過印表機的本機 MQTT 讀取 Bambu Lab 狀態、進度、溫度、AMS 與錯誤並轉發到 Loxone，另有預設鎖定的指令（燈光、暫停、繼續、速度、停止）；不經雲端，Beta 版僅在 H2C 上測過，README 為德文。
- **[AMS Graphic Card](https://github.com/spikekai/ha-ams-graphic-card)** — 搭配 `bambu_lab` 整合的 Home Assistant Lovelace 卡片，把每個 AMS 槽位畫成真實線軸（顏色、剩餘線材、多色分段）並標示正在送料的工具頭；支援 AMS、AMS 2 PRO、AMS HT 與 AMS-3H，型號由裝置資訊自動判斷。
- **[BambuDiscordStatus](https://github.com/kmoeta/BambuDiscordStatus)** — Vencord 使用者外掛，透過 WebSocket 從 Home Assistant（ha-bambulab）即時讀取拓竹印表機狀態並顯示為 Discord Rich Presence：列印名稱、進度、層數、線材與剩餘時間，並在列印完成或失敗時通知；電腦上不需另跑腳本。
- **[PrintHub for ha-bambulab (formerly Filament Stock)](https://github.com/matata86/printhub)** — 建立在 ha-bambulab 之上的 HACS 整合、Home Assistant 附加元件與 Garmin 手錶 App（MIT）：以公克記錄線材庫存，每次列印後依 AMS 槽用量扣除，支援低庫存警示、條碼、NFC 與儀表板卡片；附加元件可在 Home Assistant 裡切片 MakerWorld 模型或上傳的 3MF／STL，經你確認後開始列印；Connect IQ 手錶 App 可看進度、鏡頭截圖並暫停／繼續／停止。主要針對 LAN Only 模式加開發者模式設計；庫存功能在連雲端的印表機上也能用。
- **[bambu-print-guard](https://github.com/noskillor/bambu-print-guard)** — 透過 Home Assistant（ha-bambulab）為 LAN-only + 開發者模式的拓竹印表機做本機、免費的 AI 失敗偵測：用開源 Obico 模型盯著鏡頭找炒麵、脫落與結塊，並推播附標註照片、失敗起始層與 Z 高度、最後完好層，以及暫停／繼續按鈕的通知；不需雲端、訂閱或 GPU。
- **[Bambu Lab Cards (CzechTropi)](https://github.com/CzechTropi/bambulab-card)** — 建立在 ha-bambulab 之上的三張極簡 HACS 儀表板卡片：印表機卡（鏡頭、進度、溫度、錯誤）、仿 Bambu Studio 風格的 AMS 卡，以及外掛線軸卡，全部可在視覺化編輯器設定，並提供模擬資料來源，沒有印表機也能試用。
- **[Bambu Filament Manager (Trunks1982)](https://github.com/Trunks1982/ha-bambu-filament-manager)** — 在 Home Assistant 裡管理 Bambu 印表機線材庫存的 HACS 整合，底層使用 ha-bambulab：仿 Bambu Studio 風格的 AMS 卡片、可一鍵載入槽位的 NFC 貼紙、即時用量追蹤、AMS 烘乾與濕度警示、每次列印成本與通知；要把設定送到 AMS 需使用區網模式並開啟開發者模式。
- **[Bambu AI Guard](https://github.com/bibouinc/bambu-ai-guard)** — HACS 整合：在檢查點（第 1 層，之後每隔幾層或幾分鐘）擷取 Bambu 印表機鏡頭畫面送到 Google Gemini API，判斷炒麵、翹曲與零件脫落並自動暫停列印；可透過區網獨立運作，也能直接沿用 `ha-bambulab` 裡的印表機。
- **[Filament Planner](https://github.com/anonymouse-labs/ha-filament-planner)** — Home Assistant 整合，從 Bambu Lab 雲端唯讀讀取你的線材捲，依 Google Drive 資料夾中已切片的 `.gcode.3mf` 檔算出每種顏色需要的線材量，顯示各顏色庫存減需求的餘額，並在 ha-bambulab 追蹤到每次列印後自動扣除；需要 Bambu Lab 帳號。
- **[MakerWorld Stats](https://github.com/TheModSmith/makerworld-stats)** — Home Assistant 自訂整合（以 HACS 自訂儲存庫安裝），追蹤你的 MakerWorld 創作者數據：點數餘額、下載數、按讚數、收藏、追蹤者、收到的 Boost 與可用 Boost 代幣，每小時更新；不依賴 Bambu 印表機整合，使用非官方 API。
- **[Sir prints-a-lot](https://github.com/pittishgunner/sir-prints-a-lot)** — Home Assistant App，把一台 Bambu Lab 印表機分享給家人朋友：即時鏡頭、目前列印、歷史與成本、線材庫存，以及共用的「下一個」佇列，每人有自己的帳號與角色（觀看、排隊、列印、管理），另有可選的 PC／Mac 橋接程式透過 Bambu Studio 送出排隊的列印；為配 AMS 的 P2S 製作，依現況分享。
- **[Filament Tracker for Home Assistant](https://github.com/joeyjojo747/ha-filament-tracker)** — Home Assistant App：為搭配一台 AMS 的拓竹印表機記錄每捲線材（不限品牌）剩下幾克；它讀取 ha-bambulab 整合的實體（從不直接連印表機），每次列印後從用到的那捲扣掉用量。
- **[SymconBambuLab](https://github.com/reblade69/SymconBambuLab)** — IP-Symcon 模組（為 H2C 開發，也支援 H2D、X1、P1 與 A1），透過區網 MQTT（TLS，8883 埠）直接讀取印表機狀態，不經拓竹雲端；預設只顯示狀態，印表機維持雲端模式、Bambu Handy 照常可用；README 有德文與英文。
- **[MakerWorld Stats for Home Assistant (peggleg)](https://github.com/peggleg/ha-makerworld-stats)** — Home Assistant 自訂整合，設計上與 ha-bambulab 互補：追蹤 MakerWorld 禮品卡進度、以所選幣別顯示的可兌換金額、7 天點數累積速度，以及各模型的下載、列印、按讚與 boost 數。
- **[Bambu Lab X2D Auto-Off](https://github.com/LMS235/bambu-x2d-autooff)** — 以區網 MQTT 唯讀監看 Bambu Lab X2D，附德／英文網頁儀表板（進度、溫度、AMS、錯誤），並透過 Tasmota 智慧插座安全自動斷電：僅在列印完成、機器冷卻且閒置後才關閉（韌體更新或 AMS 烘乾期間絕不斷電）；可選用 Pushover 通知。
- **[P1S Print Monitor](https://github.com/1c3m4n/p1s-print-monitor)** — Home Assistant App（AGPL-3.0，amd64／aarch64），透過既有的 Bambu Lab 整合監看 Bambu P1S 機箱鏡頭：以本機 Obico 模型偵測炒麵狀失敗，完成鏡頭校正後還會把各零件與切片工作已完成的層數比對；發出警示事件、問題二元感測器並附自動化藍圖，推論在 CPU 上執行，影像留在本機。
- **[Tessera Bambu Lab printer plugin](https://github.com/Slenderman-OHK/tessera-bambu-printer)** — Tessera 螢幕用的外掛（MIT），顯示 Bambu 印表機的狀態、任務、進度、剩餘時間、溫度與層數，並有卡片可暫停、繼續或停止列印、切換機箱燈與改列印速度；為 P1P 製作，作者表示 P1S、A1、A1 mini 與 X1 Carbon 用法相同，它讀取並控制 ha-bambulab Home Assistant 整合的實體，本身不直接連印表機。
- **[Bambu Print Deck (danlambert1988)](https://github.com/danlambert1988/Bambu_Print_Deck)** — 建立在 ha-bambulab 之上的 Home Assistant 整合（MIT），新增一個涵蓋所有印表機的列印室側邊欄頁面：即時狀態（含 AMS 槽與濕度）、控制、依顏色追蹤線材庫存與補貨、成本、保養、列印紀錄與現成自動化；本身從不直接連印表機。
- **[Stockroom](https://github.com/SagisawaTsubasa/Stockroom)** — Home Assistant 自訂整合（MIT，HACS），為 FDM 線材與螺絲等五金件做虛擬庫存盤點：動態實體、庫存服務、低庫存感測器與事件，並在 Bambu Lab 列印完成後依 AMS 各槽克數自動扣料；README 為中文。
- **[Bambu Filtration Controller](https://github.com/mohdnr/bambu-bento-controller)** — 自架 Docker 應用（MIT），依 Bambu Lab 印表機的區網 MQTT 狀態，透過 Shelly 智慧插座開關機殼過濾風扇（例如 Bento Box）：準備、列印或暫停時開啟，列印後依材質延長運轉，可手動運轉，顯示功耗並累計濾網使用時間；不需雲端、Home Assistant 或另架 broker。已在 P1S 上測試。
- **[3D print calendar for Home Assistant](https://github.com/taschauer1/ha-print-calendar)** — 自訂整合（MIT），把 Bambu Lab 印表機的每一次列印記成 Home Assistant 行事曆事件，並提供每月列印次數、列印時數與線材用量感測器；它讀取 ha-bambulab 的實體而不直接連印表機，實體與屬性名稱固定為德文。
- **[Bambu Buddy (Home Assistant)](https://github.com/andijegg/ha-bambu-buddy)** — 社群製作的 Home Assistant 整合（MIT，需 Home Assistant 2026.10 以上），所有印表機資料都從 Bambuddy 伺服器讀取而不直接連印表機：在 UI 中以 Bambuddy 帳號或 API 金鑰設定，建立 Bambuddy、其印表機與 AMS 的裝置，提供列印階段與英德文 HMS 訊息、即時 WebSocket 連線，以及 `bambu-buddy-card` 儀表板卡片。
- **[Filament Manager cards for Home Assistant](https://github.com/juju35/ha-filament-card)** — 給 Filament Manager 附加元件用的 Lovelace 卡片（MIT，HACS）：讀取附加元件的感測器，顯示線材庫存、快用完的線材、沒有對應線材的 AMS 槽、待確認用量的列印、印表機狀態，以及含重量、成本與耗電的列印紀錄。
- **[ha-bambulab-cards](https://github.com/greghesp/ha-bambulab-cards)** — 搭配 `ha-bambulab` Home Assistant 整合使用的專屬 Lovelace 卡片組（TypeScript）。
- **[Bambu Lab Fleet Studio](https://github.com/everyday3d/bambu-fleet-studio)** — 卡片式 Home Assistant Lovelace 儀表板與自訂卡片（MIT，HACS），具備對應機型圖示、即時鏡頭畫面、條件式 AMS 面板與多機管理。
- **[Filament stock (Home Assistant)](https://github.com/mwevromans/filament-stock)** — Home Assistant 整合與儀表板卡片（MIT，HACS），自動從 Bambu Lab AMS 同步線材庫存，並追蹤未開封、使用中與已訂購的線軸。
- **[Bambu Printer Notification Blueprint](https://github.com/HallyAus/homeassistant-bambu-blueprints)** — Home Assistant 自動化藍圖（CC0-1.0），為 Bambu Lab 印表機提供可自訂的狀態與進度通知。
- **[3D Printer Card](https://github.com/juju35/ha-3d-printer-card)** — Home Assistant 的 Lovelace 卡片（MIT），透過你既有的整合顯示並控制 Bambu Lab、Klipper、OctoPrint、PrusaLink、Creality 等印表機：預覽圖或即時鏡頭、進度、溫度、AMS 線材、列印成本，以及暫停／繼續／停止。
- **[Bambu Control (ha-bambu-control)](https://github.com/bitosome/ha-bambu-control)** — Home Assistant 整合（MIT），沿用 ha-bambulab 整合既有的連線加上印表機指令，不讀取也不儲存存取碼：重新列印已存檔案、各噴嘴溫度、切換噴嘴、進退料、校正，以及回應印表機錯誤。專為 H2D 設計，其他機型只有感測器；指令目前只在模擬印表機上試過。

## 韌體與硬體改裝

- **[X1Plus](https://github.com/X1Plus/X1Plus)** — X1／X1C 自製韌體。
- **[Bambu-Lab-Klipper-Conversion](https://github.com/ChazLayyd/Bambu-Lab-Klipper-Conversion)** — 換掉主板改跑 Klipper。
- **[BMCU-C-PJARCZAK](https://github.com/jarczakpawel/BMCU-C-PJARCZAK)** — 給 A1／A1 mini／P1S 的 BMCU 韌體。
- **[Bambu-Bus](https://github.com/Bambu-Research-Group/Bambu-Bus)** — Bambu Bus 工具與文件。
- **[x1-expander](https://github.com/jwise/x1-expander)** — X1 Carbon 擴充板。
- **[OpenBL](https://github.com/opensourcemanufacturing/OpenBL)** — 印表機軟硬體探索。
- **[bambu-cuts](https://github.com/unrelatedlabs/bambu-cuts)** — A1 mini 切割與繪圖。
- **[BambuScribe](https://github.com/Animesh-Varma/BambuScribe)** — 把 Bambu 印表機安全變成筆式繪圖機，產生自訂 G-code。
- **[P1S Pen Plotter](https://github.com/gtls64/p1s-pen-plotter)** — 把 P1S 變成筆式繪圖機：在熱床上排列 SVG，匯出 .gcode.3mf 從 Bambu Studio 列印，每種顏色之間暫停換筆；仍在開發中，只在一台機器上測試過。
- **[BambuScribe Write](https://github.com/ICEIU-I/BambuScribe-Write)** — 桌面應用程式，把文字、公式、表格與圖片排成手寫稿讓裝筆的 A1 書寫，產生 G-code 並透過區網上傳；README 為中文。
- **[Bambu-Poop-Conveyor-ESP32](https://github.com/t0nyz0/Bambu-Poop-Conveyor-ESP32)** — ESP32 廢料輸送帶。
- **[PandaStatusOS](https://github.com/jeremykenedy/PandaStatusOS)** — BIGTREETECH Panda Status P2 燈條的 clean-room 開源韌體。
- **[ReBLLED](https://github.com/brossow/ReBLLED)** — BLLED ESP32 燈條控制器的替代韌體，自動點亮機箱並顯示列印狀態。
- **[A1 Mini Pen Plotter](https://github.com/Hansolox80/a1-mini-pen-plotter)** — 跨平台桌面程式，把 SVG 轉成適合 Bambu Lab A1 Mini 筆繪的優化 G-code。
- **[BMCU A1 Lite](https://github.com/kolengri/bmcu-a1-lite)** — 實驗性的 BMCU 370C 韌體，替韌體 01.08.01.00 的 A1 實作 AMS Lite 協定，搭配原版 Bambu Studio 使用；目前只有作者自己的板子回報成功印過一次雙色件。
- **[A1 hotend sensor board RE](https://github.com/rjacobs1969/bambulab_a1_filament_sensor)** — Bambu Lab A1 噴頭感測板的逆向工程筆記：8-pin 排線腳位、電路圖、三顆霍爾感測器（有無線材、切刀位置、纏線）、實測電壓，以及轉接 EBB42 的轉接板。
- **[Panda State](https://github.com/ImSammyTTV/Panda-State)** — BIQU ESP32-C3 Panda 燈板（P2S/X2D 用的 Panda Status P2 等）的開源替代韌體，增加燈效，並支援透過 MQTT 接 Home Assistant 與開放 HTTP API。
- **[ESPHome Firmware for Panda Status P2](https://github.com/davidc/esphome-panda-status-p2)** — 適用於 BIQU（BIGTREETECH）Panda Status P2 燈條的開源 ESPHome 韌體（GPL-3.0），可自行調整，由 Home Assistant 原生控制，並附有可選用的 Bambuddy 藍圖。
- **[BamButton-IDF](https://github.com/FLsmaier/BamButton-IDF)** — Bambutton 的純 ESP-IDF 移植版，用於 ESP32-C3 Super Mini：實體按鈕會輪詢 Bambuddy，在印表機等待清空列印板時閃爍 LED，按下後透過 Bambuddy API 送出清板確認；透過板子自己的熱點進行設定。
- **[bambu-a1-exhaustfan（fanctl）](https://github.com/ginbourbonwhisky/bambu-a1-exhaustfan)** — XIAO ESP32C3 外掛裝置：透過區網 MQTT 讀取拓竹 A1 mini 的噴頭與熱床溫度，自動調整 120 mm 4-pin PWM 排氣風扇（列印中強、冷卻前弱、溫度更低就停），另有按鈕可手動切換風速；附韌體、電路圖、PCB 與 3D 列印外殼；只讀取資料，不會操作印表機；README 為日文。
- **[SeizuCutter](https://github.com/seizu/seizuCutter)** — 桌面 App（Windows、macOS、Linux），在列印頭裝上彈簧式拖刀配件後，把 Bambu Lab 印表機當成切割機使用：匯入 SVG 或扁平 STL、擺到熱床上、校正後切割轉印貼紙、熱轉印膜、紙張或模板膜，全程透過區網、不需 Bambu Studio 或雲端；切割時印表機不加熱也不擠出。
- **[Bambu Fan Portal](https://github.com/skyatgit/bambu-fan-portal)** — ESP32-C3 韌體（README 為中文），透過區網 MQTT over TLS 讀取 Bambu Lab A1 Mini 的列印狀態，經 MOS 管開關封箱排風扇：列印時開啟、停止後再延時排風五分鐘，Wi-Fi 或 MQTT 短暫斷線不會立刻停轉；內建強制門戶熱點，可用手機修改 Wi-Fi 與印表機設定；未附授權檔。
- **[Bambu P1 offline update outside China](https://github.com/blackjw1212/bambu-p1-offline-update-outside-china)** — 教學與 Node.js 腳本（MIT，繁體中文，附英文摘要），說明如何在中國大陸境外，用 Bambu Lab 原廠簽章韌體更新大陸版 P1 系列印表機，不需帳號，也不用退出 LAN-only 模式；在一台 P1S 上實測過。

## 切片、設定檔與 G-code

- **[OrcaSlicer](https://github.com/OrcaSlicer/OrcaSlicer)** — 對 Bambu 支援完整的開源切片。
- **[OrcaSlicer-bambulab](https://github.com/FULU-Foundation/OrcaSlicer-bambulab)** — 聚焦 Bambu 的 OrcaSlicer 版本。
- **[OrcaStudio](https://github.com/jarczakpawel/OrcaStudio)** — 合入 OrcaSlicer 改動的 Bambu Studio 分支。
- **[bambulab-studio-orca-slicer-presets](https://github.com/DRIgnazGortngschirl/bambulab-studio-orca-slicer-presets)** — 社群設定檔集合。
- **[Bambu_CustomGCode](https://github.com/eukatree/Bambu_CustomGCode)** — 自訂 G-code。
- **[Filament_Calibration_Wizard](https://github.com/Django1982/Filament_Calibration_Wizard)** — 線材校正精靈。
- **[Bricklayers](https://github.com/TengerTechnologies/Bricklayers)** — 磚式層疊後處理腳本。
- **[StudioBridge](https://github.com/Rdiger-36/StudioBridge)** — 把其他帳號的印表機加入 Bambu Studio。
- **[docker-orcaslicer](https://github.com/linuxserver/docker-orcaslicer)** — 可用瀏覽器開的 OrcaSlicer 容器。
- **[docker-bambustudio](https://github.com/linuxserver/docker-bambustudio)** — 可用瀏覽器開的 Bambu Studio 容器。
- **[obs-bambustudio](https://github.com/ciroiriarte/obs-bambustudio)** — 非官方的 Bambu Studio 原生套件，供 openSUSE 與其他 Linux 發行版使用，在 openSUSE Build Service 上從上游原始碼建置，新版發布時自動重建。
- **[layer-rescue](https://github.com/EmirhanSyl/layer-rescue)** — 從任意層續印失敗作品的 Bambu Studio 後處理腳本。
- **[preset-porter](https://github.com/OMRITGM/preset-porter)** — 瀏覽器工具，修復換印表機後在 Bambu Studio 變成「不支援」的線材預設。
- **[shambu](https://github.com/Shavvimal/shambu)** — 建立、檢查與修補 Bambu Studio .3mf 專案並無頭切片的 CLI 與 Claude Code 外掛。
- **[PausePalette](https://github.com/DanaLeeTech/PausePalette)** — 規劃顏色順序並插入換線暫停，讓列印顏色數超過 AMS 槽位數。
- **[pandy-slicer](https://github.com/gccammelli/pandy-slicer)** — 把 Bambu Studio 命令列切片包成 Home Assistant add-on 或 Docker 容器，讓 Pandy App 在 LAN-only 模式列印 MakerWorld 模型。
- **[Bambuddy for OrcaSlicer](https://github.com/nobodyguy/orca-bambuddy)** — OrcaSlicer 外掛，把切好的盤面送到 Bambuddy 伺服器直接列印、排入佇列或存檔，並在切片軟體裡顯示 Bambuddy 管理的印表機。
- **[slicers.wasm](https://github.com/boolean3d/slicers.wasm)** — 非官方的 Bambu Studio、OrcaSlicer 與 PrusaSlicer WebAssembly 版本，在瀏覽器分頁中執行並於本機切片，另附連線區網印表機的輔助程式。
- **[BambuStudio Import for OrcaSlicer](https://github.com/Flexicano/orcaslicer-bambustudio-import)** — OrcaSlicer 2.5 外掛，把你在 Bambu Studio 的線材、列印參數與印表機使用者設定檔匯入，匯入前會標出哪些可以用。
- **[SlicerBridge](https://github.com/UnicornGraveyard/SlicerBridge)** — 把 Bambu Studio、OrcaSlicer 或廠商分支做的多色 3MF 專案，轉成 34 款印表機各自可用的檔案，保留上色與列印設定。
- **[QuickLook 3MF Viewer](https://github.com/Natlab3d/QuickLook.Plugin.ThreeMFViewer)** — Windows 的 QuickLook 外掛，以 3D 預覽 3MF 與 Bambu Studio 專案，顯示檔案中儲存的線材顏色與上色區域。
- **[PrintLater](https://github.com/rgerr/printlater)** — Windows 工具，在已切片的 .gcode.3mf 開頭加入冷機等待段落，讓列印在指定時間才開始，仍可使用 Bambu Handy 與雲端列印；不需開發者模式、LAN-only 模式或改韌體。
- **[bambu2prusa](https://github.com/charliejgallo/bambu2prusa)** — 轉換 Bambu Studio 3MF 專案讓 PrusaSlicer 能開啟，每個列印板輸出一個檔案，保留負體與修改器；測試仍有限。
- **[3MF Colour Converter](https://github.com/haglundmorten-code/3mf-colour-converter)** — 在瀏覽器中把已上色的多色專案在 Bambu Studio / OrcaSlicer 與 PrusaSlicer 之間轉換，不用重新上色，並保留零件與修改器；檔案不會上傳。
- **[OrcaSlicer Nonplanar](https://github.com/fich-l/orcaslicer-nonplanar)** — OrcaSlicer 2.4.2 的測試版，讓 12° 以內的緩坡頂面以非平面方式列印，每段非平面移動都會對照噴頭模型檢查；社群實測 A1、A1 mini、P1S、P2S、X1C、X2D、H2D 可用。官方建置僅支援 Apple Silicon 的 macOS。
- **[slicer-engine-wasm](https://github.com/gantry3d/slicer-engine-wasm)** — 把 Bambu Studio 的切片引擎（不含 GUI）編譯成 WebAssembly 的建置腳本與修補，可以在手機上或 Node 底下離線切 3MF；發行版附 engine.wasm 與校驗碼。AGPL-3.0，與 Bambu Lab 無關。
- **[bambu-auto-wipe](https://github.com/langkuo/bambu-auto-wipe)** — Bambu Studio 後處理腳本，依累計擠出長度自動插入擦嘴動作，只在填充段觸發，內建 H2D、A1／A1 mini、P1P／P1S 與 X1／X1C 設定。
- **[Preset Doctor](https://github.com/smehl86/preset-doctor)** — 離線 Windows 工具，找出 Bambu Studio 或 OrcaSlicer 更新後因父設定檔改名而消失的自訂線材、製程與印表機設定檔，並加以修復。
- **[bambu-studio-wasm](https://github.com/3dfarmers/bambu-studio-wasm)** — 把 Bambu Studio v02.09.01.70 的命令列切片器與 libslic3r 編譯成 WebAssembly，讓網頁能在訪客自己的電腦上切 Bambu Studio 專案；實驗性質，AGPL-3.0。
- **[Slicer Router](https://github.com/PrintHive/slicer-router)** — Rust 函式庫、CLI 與 macOS／Windows 的 Tauri App，讀取 .3mf 的中繼資料，用建立它的切片軟體（Bambu Studio、OrcaSlicer、Snapmaker Orca 或 PrusaSlicer）開啟。
- **[U1 Converter](https://github.com/kitkat0981/u1-converter)** — 在瀏覽器中轉換 Bambu Studio 線材設定檔與 .3mf 專案，讓它們能在 Snapmaker Orca 上給 Snapmaker U1 使用；檔案不會上傳，可用 Docker 自架。 已失效（404，檢查日期 2026-12-14）。
- **[VertexSlicer](https://github.com/cybertech99/VertexSlicer)** — 給 H2D 用的 Rust 混合層高切片器（外牆與填充可用不同層高，也可分區設定），讀取你的 Bambu Studio 設定檔，輸出 Bambu Studio 能預覽和傳送的 .gcode.3mf。
- **[X2D mixed nozzle sizes](https://github.com/sebo2000/x2d-mixed-nozzle)** — 非官方、實驗性的腳本與小型 GUI：用 Bambu Studio 自帶的命令列切片器重新切片專案，讓 X2D 在同一盤上左右兩側使用不同噴嘴尺寸（例如主噴頭 0.2 mm、輔助噴頭 0.4 mm）。
- **[Bambu Filament Library for Fusion](https://github.com/mtenemy2/fusion-bambu-filament-library)** — Autodesk Fusion 腳本，把每個 Bambu Lab 線材顏色加成外觀、每條產品線依官方技術資料表加成物理材質，並會從 Bambu 官方色表自動更新。
- **[bambu-filament-profiles](https://github.com/skornehl/bambu-filament-profiles)** — 從開放線材資料庫（在你的電腦上抓取最新版）產生依品牌分類的 Bambu Studio 線材設定檔（而不是全部擠在「Generic」底下），並安裝到本機 Bambu Studio（Linux、Flatpak、Windows、macOS），附可搜尋與安裝的本機輔助 App；目標機型為 P1S 搭 0.4 mm 噴嘴。
- **[MakerWorld Settings Importer for OrcaSlicer](https://github.com/FleeceFlames/Orca_makerworld_importer)** — OrcaSlicer 2.5 以上的 Python 外掛，把 MakerWorld 的 `.3mf`（通常為拓竹印表機切好）轉換到你目前使用的印表機：只把原作者相容的列印參數疊加到你自己的印表機、列印板與線材預設上，並輸出變更紀錄。
- **[bambu-slice-mcp](https://github.com/ZHT0711/bambu-slice-mcp)** — MCP 伺服器，透過命令列無頭執行 Bambu Studio／OrcaSlicer 自己的切片引擎，並可對某個參數（層高、支撐閾值、填充…）連續掃描數組，回報每組實測的列印時間與耗材用量；也會攤平命令列不會處理的預設繼承鏈。
- **[NoCali](https://github.com/HanSur94/nocali)** — 給 X1 Carbon／X1 用的小型本機網頁：從切好的檔案移除震動（共振）校正，把處理後的檔案交給 Bambu Connect 開印，並即時顯示印表機狀態（進度、溫度、風扇、AMS 線材、以白話呈現的 HMS 錯誤、鏡頭）；印表機維持一般雲端模式。
- **[BatchSlicer](https://github.com/drak42/batch_slicer)** — 支援 Linux、Windows 與 macOS 的命令列工具（`pipx install batchslicer`），用 Bambu Studio、OrcaSlicer 或 Creality Print 自己的命令列與你已設定好的印表機、線材與製程預設，切片單一模型或整個資料夾：把套件零件排到列印板上、複製多份、填好多色 3MF 的每個線材槽、在 G-code 裡加入預覽圖，並支援可作為背景服務執行的監看資料夾；直接傳送只支援 Klipper 與 OctoPrint，不支援 Bambu 印表機。
- **[EmberCheck](https://github.com/drewrobinso/embercheck)** — 在本機執行、類似 Helio 的 Bambu Studio G-code 後處理工具：逐層熱檢查並產生 HTML 熱度圖報告，再把過熱的層放慢、把較冷的層的內牆與填充加速，修正懸垂與橋接的風扇設定、找出缺少的回抽，並重排空跑路徑；提供 Windows 安裝程式，macOS 與其他系統有預覽版 Python 版本。
- **[MakerWorld tab for OrcaSlicer](https://github.com/Royrdan/orca-makerworld-tab)** — OrcaSlicer 2.5 以上的 Python 外掛，新增 MakerWorld 分頁，可搜尋、瀏覽模型（登入 Bambu Lab 帳號還可看收藏、按讚與下載紀錄）並下載選定的列印設定檔；一鍵在執行中的 OrcaSlicer 開啟目前只支援 Linux Flatpak 版。
- **[PocketSlice](https://github.com/pavel0009/PocketSlice)** — Android 切片與印表機控制 App（AGPL-3.0），在手機上用 Bambu Studio 自己的引擎（libslic3r）與其印表機設定檔切片，再透過區網（FTPS + MQTT）送到 Bambu Lab 印表機，支援自動尋找、AMS 槽位與 A1／P1 鏡頭，也能送到 Klipper/Moonraker、OctoPrint 與 PrusaLink 印表機；獨立專案。
- **[BambuPrintColorCheck](https://github.com/zouxiao7777/BambuPrintColorCheck)** — 獨立的 macOS 輔助程式，搭配 Bambu Studio 使用：讀取目前盤的切片路徑與發送視窗中的 AMS 線材卡，用各槽位顏色繪製可縮放、可旋轉的 3D 模型，讓你在發送前確認每種線材會印在哪個部位；測試版，README 為簡體中文並附英文版。
- **[nudl](https://github.com/breadslicer-app/nudl)** — 開發初期、以 Rust 撰寫的 Bambu Lab 印表機 FDM 切片軟體，先從 A1 開始：讀取 Bambu Studio 設定檔、輸出 `.gcode.3mf` 封裝，並內建 G-code 的印表機安全檢查與比對工具；第一個目標是以快很多的速度做到與 Bambu Studio 相同的品質（AGPL-3.0）。
- **[Print Doctor Tuner](https://github.com/andrea-cirillo/acwing-mw-tools)** — 單頁瀏覽器工具：依 Print Doctor 校正板（v1 或 Mini）的卡尺量測與目視檢查結果，對你的 Bambu Studio 製程預設（載入預設 `.json` 或切好的 `.3mf`）提出調整建議；完全在瀏覽器內執行，提供英文與義大利文介面。
- **[BambuStudio ARM64 (Windows)](https://github.com/mattalter2024/BambuStudio-arm64)** — 非官方的 Bambu Studio Windows ARM64／ARM64EC 建置（v02.09.02.62／master），給 Snapdragon X2 Elite 筆電使用，以 release zip 發布。
- **[print-preflight](https://github.com/sstangle73/print-preflight)** — 命令列工具，在送出前比對切好的 Bambu `.gcode.3mf` 與你的印表機（G-code 完整性、目標機型與其換色動作、噴嘴、列印板、線材、熱床溫度、沖刷量、brim、零件位置），並產生一張供人核准的檢查卡；為 GitLab 專案的 GitHub 鏡像。
- **[Bambu Studio Plate Bridge](https://github.com/icelanderus/bambu-studio-plate-bridge)** — Windows 10/11 浮動工具列（Copy Plate／Paste Plate／Clear），疊在 Bambu Studio 視窗上，可把整個列印板從一個 Bambu Studio 視窗複製到另一個，保留物件、板上位置、上色、修改器、組件與列印板設定。
- **[No-AMS-Swaplist](https://github.com/dev-nick421/no-ams-swaplist)** — 拖入 Bambu Studio 切好的 `.gcode.3mf` 或 `.gcode`，即可列出沒有 AMS 時多色列印的每一次手動換料，點選即可勾除；單一檔案網頁、可離線使用，也能以 Docker 自架。
- **[SliceMate](https://github.com/ssssonnyyyy/SliceMate)** — Bambu Studio 的 Windows 輔助程式與 MCP 伺服器（介面為德文，可切換為英文）：檢查 3MF/STL 是否易傾倒、薄壁與懸垂，建議設定與填充，在背景以 Bambu Studio 實際切片取得精確時間與克數，並保留有評分的列印紀錄；Claude 功能為選用。
- **[Bambu Print Wizard](https://github.com/FinixW/bambu-print-wizard)** — 非官方的單一檔案網頁精靈（簡體中文介面），給新手使用：回答印表機、列印物、受力與使用環境等問題後，產生繼承對應官方 Standard 預設的 Bambu Studio 工藝（process）使用者預設 `.json`，並提供擺放方向、線材建議與手動參數對照表。
- **[A1 Dancer — Dance Maker](https://github.com/koichirosugiyama/a1-dancer)** — 瀏覽器工具（英／日文），讓 A1 Dancer 人偶在 Bambu Lab A1 上跳舞：載入歌曲、逐小節編排舞步並預覽，再依你的印表機 Z 值輸出只移動 X 與 Z 的跳舞專用 G-code（不擠料、加熱關閉），存檔前會通過安全檢查。
- **[Bambu Lab M1006 Sound & Melody G-code Generator](https://github.com/rjt4455/bambu-m1006-sound-generator)** — 單一檔案、無相依套件的網頁應用，可將內建的旋律與主題曲或標準 `M300` 序列轉成 Bambu Lab 印表機用的三聲道 `M1006` 列印結束 G-code，並可在瀏覽器內試聽。
- **[Bambu Multi-Plate Sequencer](https://github.com/103Kangaroos/bambu-multiplate-sequencer)** — Windows 上的 Python 工具（瀏覽器介面、Tk 視窗或命令列），把多列印板的 Bambu Studio 3MF 合成一個 `.gcode.3mf` 任務：起始 G-code 只跑一次，列印板之間（也可在物件之間）暫停讓你清空熱床，之後每次重新加熱並列印清料線；列印板與檔案可重複、重排或略過，附熱床預覽與碰撞檢查。
- **[Start G-code Tuner (Bambu Studio patch)](https://github.com/dww2-lab/start-gcode-tuner)** — 非官方、AGPL-3.0 的 Bambu Studio 02.09.02.62 原始碼修補，在側邊欄與傳送列印對話框加入「起始 G-code」面板，透過註解掉 `machine_start_gcode` 中對應區塊，真正關閉 A1／A1 mini 的流量校準、熱床調平與校準線（傳送對話框的勾選在這兩款機型上不會略過）；README 為中文。
- **[Bambu Native PA for OrcaSlicer](https://github.com/hyyz17200/OrcaSlicer-Bambu-Native-PA)** — 單檔 OrcaSlicer 切片流程外掛（GPL-3.0），把 Orca 的線性壓力提前指令 `M900 K… L1000 M10` 改寫成 Bambu 原生的 `M900 K…`，讓以 Bambu 流量動態校準量得、填在線材預設中的 K 值依印表機自己的 PA 模型套用，並在該次列印覆蓋料槽中的數值。
- **[Bambu Studio Unofficial Arabic Localization](https://github.com/suhail09s/BambuStudio-Unofficial-Arabic-Localization)** — 社群製作的 Bambu Studio Windows 版阿拉伯文介面（已在 02.09.02.63 與 02.09.01.70 x64 測試），以執行期附加元件安裝、不更動原本已簽章的執行檔，並讓 3D 文字工具支援阿拉伯字母連寫與由右至左排版，術語可自訂；README 為阿拉伯文，附英文概述。
- **[bambu-studio-pkg](https://github.com/nofuturekid/bambu-studio-pkg)** — 非官方的 Bambu Studio Arch Linux 套件，從原始碼建置並加入上游尚未發布的當機修正：GitHub Actions 追蹤上游發行版，在 Arch 容器中建置，並以 GitHub release 發布 `bambu-studio` 與 `bambu-studio-beta` 套件及 SHA256 校驗值。
- **[Bambu Studio on a Raspberry Pi 5](https://github.com/WesHodder/bambu-studio-raspberry-pi5)** — 逐步指南（已在 X2D 上端到端測試），在 Raspberry Pi 5（Raspberry Pi OS trixie、aarch64 Flatpak）上原生執行 Bambu Studio 2.9.2，搭配 open-bamboo-networking 外掛，在 Pi 上切片並透過區網直接開始列印；說明直接開印需要 LAN Only 模式加開發者模式，這段期間該台印表機會脫離 Bambu Cloud，切回後即恢復。
- **[Filament Studio](https://github.com/halr9000/filament-studio)** — 在本機瀏覽器執行的 App（AGPL-3.0，可用 Pinokio 安裝），把照片或插畫做成分層的線材畫：試不同線材顏色與外框、預覽成品，再把模型與換色排程交給 Bambu Studio 的 P1S、X1 Carbon、A1 或 A1 mini 預設（0.4 mm、PLA、紋理 PEI），以 AMS 換色或手動暫停；經測試的是 Windows 上的 P1S。
- **[First Layer Pattern Lab](https://github.com/jazzcat007/first-layer-pattern-lab)** — 離線網頁 App 與獨立 HTML，用 87 種 Hero Patterns 設計雙色首層嵌花，尺寸與位置以公釐設定：可匯出填色 SVG，或開啟已存的 Bambu Studio `.3mf`，輸出把圖樣加成網格修改器的新專案副本；也支援 OrcaSlicer（含外掛）與 Creality Print，檔案在瀏覽器中處理。
- **[sliceup](https://github.com/youdontknowwork/sliceup)** — 在瀏覽器中執行的非平面路徑產生器（AGPL-3.0，公開測試版，架在 sliceup.xyz）：不切 STL，而是畫出側面輪廓、外形、扭轉與圖樣，直接寫出一條連續的線，有 Still、Sinus、Vortex、Wave 模式，為 Bambu Lab 印表機輸出 `.gcode.3mf`（A1、A1 mini、A2L 與 X2D 左噴嘴已實際列印確認），也可輸出給 Klipper 的 G-code。
- **[Handoff for Bambu Connect](https://github.com/Beiri/bambu-connect-plugin)** — OrcaSlicer 外掛（MIT，只用 Python 標準函式庫），提供一個「Send to Bambu Connect」動作：必要時先切片目前的列印板、匯出已切片的 `.gcode.3mf`，再透過官方文件中的 `bambu-connect://import-file` 連結在 Bambu Connect 開啟，由你選印表機並開始列印；適用於採用授權控制韌體的印表機，需要 OrcaSlicer 2.6 以上（目前為 nightly 版）。
- **[Image & Text to 3MF + GLB](https://github.com/tejassparky2/Image-Text-to-3mf-Glb)** — 免費的 Python 工具（MIT），把圖片、標誌或名字做成多色列印檔，用於鑰匙圈、名牌與標示：在 Bambu Studio 與 OrcaSlicer 開啟時已上好色、可直接用 AMS 列印的 3MF，給 PrusaSlicer 與 Cura 的每色一個 STL，以及上色的 GLB 預覽；在本機執行，不用 AI 模型也不上傳。
- **[PallasCluster](https://github.com/PallasCat311/PallasCluster)** — 在 Linux 電腦與透過 USB 連接的 Android ARM64 手機之間分散切片 Bambu Studio 專案並共同渲染 OpenSCAD，也可只用其中一台裝置（MIT，俄文介面）：提供 amd64 的 DEB 套件、搭配的 Android 節點 App、即時圖表與量測結果 CSV 匯出。
- **[bambu-retrofit](https://github.com/afimpel/bambu-retrofit)** — 在 Docker 中以你 CPU 的 `-march` 從原始碼編譯最新官方 Bambu Studio，給沒有 AVX2 的 x86-64 CPU（Xeon E5 v1/v2、Sandy/Ivy Bridge）使用；每個版本啟用前都會先測試（包含實際切片），一個指令即可更新（MIT），並與 Flatpak 共用資料。README 為西班牙文，另有英文版。
- **[Adaptive Purge Tower](https://github.com/dwright/adaptive-purge-tower)** — 實驗性的 OrcaSlicer 2.5+ G-code 後處理外掛（MIT），把 Bambu 多色 G-code 中換料時的沖料從廢料槽改印進你在列印板上標記的物件，依各物件容量分配為額外填充，必要時自動放置一座小塔；已用 OrcaSlicer 為搭配 AMS 的 Bambu Lab A1 切片測試。
- **[bambu-switch](https://github.com/hulryung/bambu-studio-switch)** — 非官方 macOS 工具（MIT），讓 Bambu Studio 在多個 Bambu Lab 帳號之間切換而不必重新登入：把 BambuStudio 資料夾改成指向各帳號設定檔的符號連結，並共用 plugins、HMS 與 log 資料夾；README 另有韓文版。
- **[BambuProfiles (Doridian)](https://github.com/Doridian/BambuProfiles)** — 社群整理的 Bambu Studio 線材、印表機與製程設定檔集合（CC0-1.0），附匯入與匯出預設的說明，並請投稿者為每個設定檔附上測試列印照片。
- **[Snapmaker U1 BambuStudio Compatibility Pack](https://github.com/VitasGuo/BambuStudio-SnapmakerU1-Compat)** — 相容套件（GPL-3.0），讓 Bambu Studio 能為 Snapmaker U1 切片並列印：印表機設定檔，加上本地 Bridge 伺服器與修補過的 print host，以原生列印確認對話框在區網直接列印，也可透過 Tailscale 遠端列印；支援 Windows 或 Linux，README 有中英文。
- **[BERETS Plot](https://github.com/ebergovin-ui/berets-plot)** — 本地瀏覽器應用（MIT），讓裝上筆、麥克筆或鉛筆夾具的 Bambu Lab 印表機寫字與繪圖：文字、單線與手寫字型、匯入 TXT／DOCX／SVG／圖片、刀具路徑預覽與 G-code 匯出，透過本地程式送到印表機；支援 Ubuntu 與 Windows，另有線上編輯器。
- **[OrcaStudio p6 LAN build (TimTini)](https://github.com/TimTini/OrcaStudio)** — 以 OrcaStudio v02.08.01.55-p6 為基礎的社群 Windows x64 版本（AGPL-3.0），加入區網相機修正、BMCU 支援與部分 Bambu Studio 02.09.02.65 的回移植，並為區網送印加上重試與復原機制；需要 WSL 2。README 為越南文。
- **[BambuDraw](https://github.com/Samy-O/BambuDraw)** — 桌面 App（MIT；Windows、Apple 晶片 macOS、Linux），透過區網讓 Bambu Lab A1 用筆繪製 SVG：選擇圖層與位置、預覽後，把它自己產生的 G-code（不吐料、不調平、不加熱）上傳到 SD 卡並開始執行，並顯示進度與暫停、繼續、停止控制。
- **[SwitchBambu](https://github.com/AtaiDaniel/SwitchBambu)** — 非官方 Windows 系統匣工具（MIT），為每個 Bambu Lab 帳號各保留一份 Bambu Studio 設定，一鍵切換帳號，不必登出再登入。
- **[Scale-rich infill for Bambu Studio](https://github.com/alishersuyunov/Infill-Scale-Rich-Metamaterials)** — Bambu Studio 後處理腳本（MIT），把 Both 等人（Nature，2026）的尺度豐富網路超材料生長模型改寫成 FDM 填充：以長度差異極大的直線支桿網路取代單一重複單元；與論文作者無關。
- **[printkit](https://github.com/shetty4l/printkit)** — 可重現的命令列工作框架（MIT，macOS）：用 build123d Python 檔設計參數化零件，把設計意圖存在提交到 git 的 USD stage，以 Bambu Studio 命令列與已提交的預設切片，再經區網上傳到 Bambu Lab 印表機的 USB 儲存裝置。
- **[Export to Bambu](https://github.com/bmelton/export-to-bambu)** — OrcaSlicer 外掛（AGPL-3.0），在 Orca 專案旁另存一份已設定成你所選 Bambu Lab 印表機的 Bambu Studio 副本，不必先把專案從你實際使用的印表機改掉，就能在 Bambu Studio 開啟或上傳到 MakerWorld；保留混合線材、多盤配置，並把你改過的設定疊在 Bambu Studio 原生預設之上；與 Bambu Lab 無關。
- **[CalibRing-HaYTooL](https://github.com/HaYToKoRaZ/CalibRing-HaYTooL)** — 離線的單一 HTML 檔工具（Windows 與 Linux，README 有英文與土耳其文），產生可直接列印的四物件 `.3mf` 校正盤，每個物件都已為 OrcaSlicer 與 Bambu Studio 設好 X-Y 孔洞補償與輪廓補償；未附授權檔。已失效（404，檢查日期 2026-12-22）。
- **[String Art Winder](https://github.com/gelepdesign/string-winder)** — 給 Bambu Lab A1、A1 mini 或 A2L 使用的瀏覽器 G-code 產生器、現成工作檔與說明：印表機先印出帶釘的框架、暫停，再用夾在工具頭上的針自動繞出線繪；已在 A1 上測試，A1 mini 與 A2L 的檔案依官方 Bambu Studio 設定檔產生，尚未在實機測試；未附授權檔。
- **[PrintBill](https://github.com/PrintBill/PrintBill-rs)** — 本機 Windows 列印記帳 App（MIT，Rust）：讀取切好的 Bambu Studio `.gcode.3mf` 檔（包括 Bambu 線材設定檔與 AMS／料捲資訊），計算每次列印的線材、電費、機器費與其他費用，並輸出 PDF 費用明細；離線使用，不需雲端或帳號。
- **[blendsvg](https://github.com/drak42/blendsvg)** — Blender 4.5 以上版本的外掛與命令列工具（GPL-3.0），把 SVG 圖案切進模型表面，做成與表面齊平的嵌入件供多色列印：圖案像貼紙一樣貼合曲面，下方一定保留最小壁厚；輸出的 3MF 每種 SVG 顏色各是一個零件，在 OrcaSlicer 中已各自分配好線材，在 Bambu Studio 中則要自行為每個零件指定線材；早期版本（0.1）。
- **[stljoiner](https://github.com/drak42/stljoiner)** — Python 工具（MIT，`pipx install stljoiner`），提供本機網頁介面與命令列，依切割面把分割列印的零件拼回原位（包括插銷、階梯式切割與鳩尾榫），並存成一個水密實體，或在 3MF 中保留為獨立物件以供多色列印；可讀寫 STL、3MF、OBJ、PLY、OFF 與 GLB。
- **[Bambu X2D Quiet Vibration Calibration (No Skip)](https://github.com/Brakedirt/Bambu-X2D-Quiet-Vibration-Calibration-No-Skip-)** — 切片／G-code 修改方案，在 Bambu Lab X2D 上還原早期較安靜的震動校準流程，不關閉輸入整形也不跳過震動掃描。
- **[Bambu Studio Debian Package](https://github.com/gymZJ/bambu-studio-deb)** — GitHub Actions 打包流程（MIT），從上游原始碼建置原生 Debian 13 `.deb` 套件的 Bambu Studio。
- **[Filamend](https://github.com/filamend/filamend)** — 針對 Bambu Lab H3C 的 Bambu Studio 設定檔產生器（Python，AGPL-3.0），依線材與列印風格對照表自動生成。
- **[@flatsolid/svg-to-mesh](https://github.com/FlatSolid/svg-to-mesh)** — MIT 授權的 TypeScript 函式庫，可在瀏覽器與 Node.js 執行，把 SVG 路徑轉成經驗證為水密的二進位 STL 與多色 3MF（浮雕模式，或用於正面朝下貼著列印板列印的齊平嵌花），供 Bambu Studio AMS 與 PrusaSlicer 使用；檔案都在本機處理。
- **[novtau-filament-profiles](https://github.com/JongLeeP/novtau-filament-profiles)** — MIT 授權的 NOVTAU 線材預設檔：8 種線材可直接匯入 Bambu Studio 與 OrcaSlicer 的 JSON 預設檔，適用 Bambu Lab 印表機（A1 mini、A1、P1P、P1S、X1、X1 Carbon、X1E、H2D），另附 PrusaSlicer 與 Cura 設定檔，以及 61 種線材規格的 JSON 與 CSV 資料集。
- **[Bambu Smart Tuner](https://github.com/kcn771105/bambu-smart-tuner)** — 獨立桌面調參工具（Python），讀取 Bambu Studio 的 `.3mf` 專案，依機型、耗材、噴嘴、模式與模型幾何自動最佳化切片工藝參數並另存新 `.3mf`，不更動機器幾何與耗材物性設定。
- **[3D-Printed Lenticular Sheet](https://github.com/nosy-b/3d-printed-lenticular)** — STL 模型與 Bambu Studio 製程／線材設定檔（給裝有 0.8 mm 噴嘴的 Bambu Lab A1 Mini 與烘乾透明 PETG 使用），只需兩層即可 3D 列印裸視 3D 光柵透鏡片；未附授權檔。
- **[bambu-3mf](https://github.com/robwiss/bambu-3mf)** — 命令列工具與代理技能（AGPL-3.0），從 Bambu Studio 儲存的 `.3mf` 範本出發來建置、編輯、檢查、驗證與擷取專案檔，僅替換幾何模型與變更的設定，保留印表機、線材、單一物件設定、修改器與塗色資料。
- **[Platewright Studio](https://github.com/OnQuill/Platewright-Studio)** — Windows 桌面工具，開啟來自 MakerWorld／Bambu Studio、OrcaSlicer 與 PrusaSlicer 的可編輯 `.3mf` 專案，轉換給 Snapmaker U1 與 Flashforge Creator 5、AD5X、Adventurer 5M 使用，並在儲存前先以目標切片軟體試切驗證；未附授權檔。
- **[Katana](https://github.com/portlandhodl/katana)** — 給 X1 Carbon 的早期原生 Linux 切片軟體（Rust，未附授權檔），以 OrcaSlicer 引擎切 STL 與 3MF、3D 預覽 G-code，並透過區網列印、不需雲端帳號，支援選擇 AMS 槽位與即時鏡頭畫面。
- **[threemf](https://github.com/guanchzhou/threemf)** — macOS 的 Quick Look 外掛（Swift，MIT），在 Finder 裡預覽 `.3mf`、`.stl` 與 `.gcode` 檔：內嵌縮圖、互動式 3D 檢視，並可用圖層滑桿預覽 Bambu／Orca 切好盤面的刀具路徑，另附選用的命令列工具。
- **[Non-planar OrcaSlicer plugin](https://github.com/AnteDfff5/Non-Planar-OrcaSlicer-Plugin)** — 切片流程外掛（Python，AGPL-3.0），替原版 OrcaSlicer 2.5 以上加入非平面列印：曲面頂層、傾斜／圓錐／螺旋圖層與免支撐懸空，並依你量測的列印頭間隙檢查；附 Bambu Lab A1 指南。
- **[h2c-preload](https://github.com/SK360/h2c-preload)** — H2C 專用的實驗性 Bambu Studio 後處理腳本（Python，MIT），在啟動階段就為右側所有 Vortek 熱端預先進料，列印途中首次使用各顏色時只需快速換頭；使用取自原廠 G-code 的未公開指令。
- **[PlateTemps](https://github.com/halfdome/PlateTemps)** — 原生 macOS 工具（Swift，MIT，預覽版），在一張表格中批次編輯 Bambu Studio 各線材預設的列印板溫度，可與預設值比對、備份與還原；會直接修改 Bambu Studio 的設定檔。
- **[BlobGuard](https://github.com/FrittenFritz/blobguard)** — 瀏覽器工具（MIT，beta），為已切片的 Bambu Lab `.gcode.3mf` 加入定時噴嘴清潔，支援單噴嘴與雙噴嘴；檔案不會離開你的裝置。作者建議第一次清潔時在旁看顧。
- **[bambu-filament-preset](https://github.com/OMGitsLone/bambu-filament-preset)** — 適用 Claude、ChatGPT / Codex 與 Gemini 的 Agent Skill（Python，MIT），可在 macOS、Windows、Linux 上為 Bambu Studio 建立並安裝自訂使用者耗材預設，內含以 Bambu Studio 內建基礎設定為依據的 16 個耗材品牌調校目錄與顏色色票。
- **[MeshLib Repair for Bambu Studio](https://github.com/Guyanonymous-x/BambuStudio-MeshLib-Repair)** — 非官方的 Windows 附加元件（AGPL-3.0），在 Bambu Studio 的右鍵選單加入以 MeshLib 修復損壞 STL 與 3MF 模型的功能：可自動修復，或完整掃描並列出所有問題。
- **[Mobile Slicer](https://github.com/SvenCarstensen/Mobile-Slicer)** — 獨立、非官方的免費切片 App（MIT，Flutter），支援 Apple Silicon iPad 與 64 位元 ARM Android 平板；與 OrcaSlicer 或 Bambu Lab 無關。
- **[slicer-embed](https://github.com/xuhao1/slicer-embed)** — 非官方專案（AGPL-3.0），把從 Bambu Lab 原始碼編譯成 WebAssembly 的完整 Bambu Studio 以 iframe 嵌入你自己的網頁：訪客在瀏覽器裡切片，按下列印後 `.gcode.3mf` 交給外層頁面處理；伺服器只提供靜態檔案，也可透過你的伺服器連接印表機，不把位址與存取碼交給瀏覽器。

## 列印農場與佇列

- **[bambuddy](https://github.com/maziggy/bambuddy)** — 自架控制中心。
- **[bambu-farm](https://github.com/TFyre/bambu-farm)** — 多台印表機網頁介面。
- **[fdm-monster](https://github.com/fdm-monster/fdm-monster)** — 印表機農場管理平台。
- **[print-farm-manager](https://github.com/joeltelling/print-farm-manager)** — 多品牌自架農場管理。
- **[bambu-gateway](https://github.com/leolobato/bambu-gateway)** — 自架區網網頁與 REST API，監看並送印 Bambu 印表機。
- **[fabrica](https://github.com/wsturner88/fabrica)** — 本地多品牌列印農場儀表板，含鏡頭、AMS 線材控制與給 AI 代理的 MCP 工具。
- **[BambuStand](https://github.com/cliffom/bambustand)** — 透過 Bambu Cloud 監看 Bambu Lab 列印農場的終端機與本機網頁儀表板：印表機狀態、進度、剩餘時間、溫度、AMS 線材與錯誤（原名 bambu-tui）。
- **[Printer Farmlord](https://github.com/levleon13/printer-farmlord)** — 自架的區網儀表板，集中管理一整間 Bambu 印表機的鏡頭、AMS 線材、自動烘乾與列印控制；可跑在閒置 Android 手機、Mac 或 Linux 上。
- **[BamDude](https://github.com/kainpl/bamdude)** — 給 Bambu Lab 印表機的自架列印封存、管理與自動化系統；Bambuddy 的硬分叉，加入 Telegram 機器人、多聊天室驗證與烏克蘭文介面。
- **[Print Handy](https://github.com/catduckgnaf/print-handy)** — 本機優先的助手：從 Discord、Telegram 或 Matrix 貼上模型連結，切片、對應線材、確認後列印，並用鏡頭監看 Bambu 等印表機的意麵失敗。
- **[ODIN](https://github.com/HughKantsime/runsodin)** — 自架 3D 列印農場管理（MES／SCADA 風格），支援 Bambu Lab、Klipper、Prusa 與 Elegoo，不需雲端。
- **[PrintFarm Assistant](https://github.com/Bronove/printfarm-assistant)** — 非官方的 Windows 桌面切片工作台，給使用 Bambu Studio 的列印農場：批次匯入、改參數、切片、擺盤與輸出檢查集中在本機工作區；基礎程式碼為 MIT，部分最佳化元件閉源；README 為中文。
- **[PF PrintFloor](https://github.com/pomeroyfamily/pf-printfloor)** — 自架、只顯示狀態的網頁儀表板，把混合印表機群（Bambu Lab、Snapmaker U1／Klipper 與 Elegoo Centauri Carbon）放在同一頁；不會啟動、暫停或更改列印，只能切換智慧插座與鏡頭串流。早期版本。
- **[Panda Connect](https://github.com/Skaronator/panda-connect)** — 給自架 Prusa Connect 伺服器用的本機 Bambu Lab 印表機驅動，讓混合機隊能在同一處管理：在區網模式下直接透過 MQTT/TLS 與印表機連線，不需要 Bambu 帳號或雲端；H3C 的控制功能已經實機驗證，其他機型先以唯讀監控啟用。
- **[printfarm-planner](https://github.com/projectbin07-stack/printfarm-planner)** — 為混合印表機群（Bambu Lab P1S、A1、A1 Mini 或自訂機型）規劃生產排程，考量操作人員在場時段、AMS、材料與噴嘴限制，輸出排程、稼動率數據與可在瀏覽器開啟的甘特圖。
- **[InvenTree Bambuddy](https://github.com/nemccarthy/inventree-bambuddy)** — 透過 Bambuddy 列印零件的 InvenTree 外掛：把零件連到切片檔，按下 Print 即建立製造工單並把列印板排入 Bambuddy 佇列（暫不開印），印完後把良品入庫；也可在庫存低於下限時自動排印。
- **[bambu-autoeject](https://github.com/marcosz190/bambu-autoeject)** — 把多個切好的列印板合併成一個 Bambu Lab A1 任務：每印完一件就讓熱床降溫、用噴頭把零件從前方推下，再開始下一件，不需額外硬體或改韌體；目前為 alpha 版，尚未在實機上測試。
- **[kanbambu](https://github.com/akilea/kanbambu)** — 自架的列印專案看板（FastAPI + SQLite，Docker）：拖入 .gcode.3mf 即可讀出列印時間、每色克數與預覽圖，並追蹤份數、列印板、成功與失敗及重印紀錄；不連 Bambu 雲端也不連印表機。README 為法文。
- **[Plate Relay (Bambu Lab Team Print Queue)](https://github.com/rxdage/bambu-lab-team-print-queue)** — 自架的多人列印佇列（Docker Compose 或 Python），給共用一台 Bambu Lab 印表機的團隊：每人用自己的帳號提交 `.3mf` 或 `.gcode.3mf`，看得到輪到誰、確認清盤後交接給下一單，並可按零件記錄實物結果；實際開印仍在 Bambu Studio 進行。README 以簡體中文為主。
- **[Plateful](https://github.com/YwVeEiS/Plateful)** — 自架網頁 App（AGPL-3.0，另有 Mac 與 Android App），以 OrcaSlicer 引擎在瀏覽器中切片，並傳送檔案與控制家中印表機（含 LAN 模式的拓竹 P1S／X1C），提供即時鏡頭、佇列、線材捲與統計。
- **[FoxTrack Bridge](https://github.com/FoxesRCool1/FoxTrack-Bridge)** — 自架、免帳號的儀表板（MIT；Windows、macOS、Linux、Docker、Raspberry Pi），把 Bambu Lab（區網模式經 MQTT，或實驗性的雲端模式）、Klipper、OctoPrint 與 PrusaLink 印表機並排顯示，附鏡頭、手機通知、縮時、每次列印的成本紀錄，以及在你確認熱床已清空後才開始下一個檔案的列印佇列。
- **[Printhub](https://github.com/YoruDev-Ryland/printhub)** — 自架儀表板（AGPL-3.0，一個 Docker 容器加鏡頭轉送），給朋友間共用的小型混合機隊：透過區網連 Bambu Lab H2C 與 P2S，以及 Klipper／Moonraker 印表機；提供僅限邀請的帳號、每台印表機的檢視者／操作者／擁有者角色與稽核紀錄、即時控制與鏡頭、檔案檢查與料槽對應、需擁有者核准並確認熱床已清空的佇列、遠端站點代理程式，以及 ntfy 或 Discord 通知。
- **[printfarm](https://github.com/graabror/printfarm)** — 本機網頁 App（AGPL-3.0），管理由 Bambu Lab（開發者模式下的本機介面）與 Prusa（PrusaLink）印表機組成的農場，不需雲端帳號或網路：機架式狀態牆與電視檢視、會檢查機型／噴嘴／材料的檔案庫、錯開開印時間並在出狀況時暫扣印表機的佇列、可選的 OrcaSlicer 切片服務、線材與備品庫存、備份與電源繼電器；介面有英文、挪威文與烏克蘭文。
- **[Print Farm OS](https://github.com/projectbin07-stack/print-farm-os)** — 本機優先的列印農場管理系統（MIT），在印表機所在網路的一台電腦上執行，不需雲端帳號：透過 WebSocket 推送每台 Bambu 印表機的即時狀態、AMS 料槽與 HMS 錯誤，SSDP 自動探索、檔案分析、含份數／優先順序／交期的工作佇列、以甘特圖呈現的機群排程、與 AMS 槽綁定的線材庫存、失敗紀錄、保養、訂單與成本報表；README 說明 Bambu 區網整合目前只在內建模擬器上測試過，尚未在實機 P1S、A1 或 A1 mini 上驗證。
- **[MakerOps](https://github.com/EduardoSoutello/makerops)** — 本地 Windows 桌面應用（MIT，Electron + React + SQLite），用於經營 3D 列印工作室：以公克記錄線材庫存、耗材、每度電成本、定價與報價，以及會扣除庫存的列印工作；整合 Bambu Studio（開啟 3MF、監看匯入資料夾），並以區網 MQTT 連接 Bambu Lab 印表機、對應 AMS 槽並在列印完成時扣除線材。README 為葡萄牙文。
- **[Farmchestra](https://github.com/kuzubov/farmchestra)** — 開源（AGPL-3.0）的 3D 列印農場管理工具，適用任何規模與混合品牌，包括 Bambu Lab 與 Klipper/Moonraker：在 Windows 或 Linux 上跑一個小伺服器，監看每台印表機、維護列印佇列、切片並送出下一盤、提示需要人手處理的事項，並記錄線材、成本、時數與失敗；安裝後完全離線運作。
- **[Mars Printer Hub](https://github.com/Marsdlc/mars-printer-hub)** — 自架的拓竹印表機、AMS 槽位、線材庫存、列印任務與訂單管理系統（MIT）：React 19 前端與 Spring Boot 服務打包成單一 Docker 映像、只用一個 HTTP 埠，資料存在 SQLite（預設）或 MySQL，工作階段存在 Redis；提供 amd64 與 arm64 映像。README 為中文。
- **[Bambu Hub (jangtrinh)](https://github.com/jangtrinh/design-os-h3c-hub)** — 本機優先的 Bambu Lab 多台印表機監控與控制中心（H3C、H2 系列、A2L、X2D／X1C、P 系列、A1），以單一 FastAPI + React 程序跑在本機，透過區網 MQTT、FTPS 與鏡頭串流提供網頁介面與無介面命令列；未附授權檔。
- **[BFM-Export](https://github.com/jbeardon/BFM-Export)** — PowerShell 腳本（GPL-3.0），把 Bambu Farm Manager 的列印檔案庫連同真實檔名與資料夾結構匯出，可直接匯入 Bambuddy 或當作 zip 備份；只讀取 BFM 並複製檔案，作者不提供支援。
- **[Parsec](https://github.com/matdemers1/parsec)** — 自架大型多零件 Bambu Lab 列印專案追蹤工具（TypeScript，AGPL-3.0），管理列印盤、切片、佇列與區網／雲端列印機狀態。
- **[etsy-to-bambuddy](https://github.com/JoooostB/etsy-to-bambuddy)** — 小型自架 Go 服務（MIT），把已付款、未出貨的 Etsy 訂單排進 Bambuddy 列印佇列；對 Etsy 只讀取訂單、不儲存買家資料，工作預設需手動開始。

## 線材、AMS 與 RFID

- **[RFID-Tag-Guide](https://github.com/Bambu-Research-Group/RFID-Tag-Guide)** — 讀取線材標籤。
- **[Bambu-Lab-RFID-Library](https://github.com/queengooborg/Bambu-Lab-RFID-Library)** — 線材標籤掃描資料庫。
- **[OpenSpool](https://github.com/spuder/OpenSpool)** — 開源線材 RFID。
- **[openspoolman](https://github.com/drndos/openspoolman)** — 結合 Bambu NFC 的 Spoolman。
- **[bambu-spoolman](https://github.com/mrkirby153/bambu-spoolman)** — Spoolman 的 Bambu 整合。
- **[HaspelSync](https://github.com/Rdiger-36/HaspelSync)** — 追蹤線材用量。
- **[flipper-bambu](https://github.com/uzyn/flipper-bambu)** — Flipper Zero 線材 NFC 解析。
- **[bambu-spoolman-bridge](https://github.com/Yarasarda/bambu-spoolman-bridge)** — 不必切成純區網模式即可把第三方線材用量同步到 Spoolman。
- **[TigerTag-Studio-Manager](https://github.com/TigerTag-Project/TigerTag-Studio-Manager)** — TigerTag 開源 NFC 標準的桌面印表機與線材管理。
- **[TigerSpool-RFID](https://github.com/TigerTag-Project/TigerSpool-RFID)** — ESP32＋PN532 線材 RFID 掃描器，掃完對應到印表機槽位。
- **[bambu-ams-spool-sync](https://github.com/demonkazuya/bambu-ams-spool-sync)** — Home Assistant 整合，把 Spoolman Sync 的線材指派推送到 Bambu AMS 槽位。
- **[bambu-spoolman-autoadd](https://github.com/Satal/bambu-spoolman-autoadd)** — 小型服務，線材一放進 AMS 槽位就透過 Home Assistant 的 ha-bambulab 在 Spoolman 自動建立 Bambu RFID 線材；雲端模式也能用，不必開區網模式。
- **[BridgeBox](https://github.com/J0eB0l/BridgeBox)** — 小型電路板，透過 AFC-Klipper-Add-On 把原廠 Bambu AMS（AMS 1、AMS 2 Pro、AMS HT、AMS Lite）接到 Klipper 印表機，不必拆開 AMS 或改韌體。
- **[Bambu Filament Companion](https://github.com/IATolk/Bambu-Filament-Companion)** — 非官方的 Windows 排程工作，把每次完成列印用掉的線材從 Bambu Studio 雲端 Filament Manager 的線材重量扣除；為搭配 AMS Lite 的 A1 打造。
- **[bambu-hando](https://github.com/john-crouch/bambu-hando)** — 從 SpoolmanDB 或自訂 JSON 載入線材資料，產生 Bambu Studio 自訂線材預設（Linux、macOS），並在 SpoolEase 註冊對應的線材與線軸。
- **[Bambu Lab to Spoolman Bridge](https://github.com/andreas-fe/bambu-spoolman-plus)** — Docker 服務，透過區網把 A1、P1、X1 的線材用量記入 Spoolman：經 FTPS 讀取切片檔中各槽位克數，經 MQTT 追蹤使用中的料槽；README 為德文。
- **[Bambu AMS RFID Filament Tracker](https://github.com/Aleitao2/bambu-ams-rfid)** — 給 P1S + AMS 搭配第三方線材的 ESP32 韌體與 Home Assistant 自動化：透過 SPI 借用 AMS 原廠 RFID 板（另加 PN532）讀取 NFC 貼紙，到 Spoolman 查詢後在 Bambuddy 把線材指派到對應料槽。
- **[FilMaNH](https://github.com/NikolausH76/FilMaNH)** — Bambu Lab 印表機的本機線材與料卷管理工具，支援 macOS、Windows 與 Android：在家用網路中跟著印表機，記錄每次列印的用量與成本，不需雲端也不必改印表機設定；README 為德文並附英文版。
- **[BambuPalette](https://github.com/xwnxzz/BambuPalette)** — 離線 Windows 程式：管理線材顏色、計算任意兩捲 81 種混色比例，並匯出給 Bambu Studio 的多色底板 3MF／OBJ；README 為中文。已失效（404，檢查日期 2026-11-24）。
- **[3MF Katalog Manager](https://github.com/Bexxs75/3mf-katalog-manager)** — 本機桌面程式，整理 3MF／STL／STEP／OBJ 模型庫，並管理線材捲與 AMS 槽；支援 Linux、Windows、macOS，介面有英、德、西、法文。
- **[Bambu Filament Manager for Home Assistant](https://github.com/alex1255/bambu-filament-manager)** — Home Assistant 整合：替每捲線材編號建立庫存、指定放在哪個 AMS 槽，列印完成後依 Bambu Lab 整合回報的各槽用量自動扣重；目前是從 P1S 環境出來的第一個測試版，README 為德文。
- **[Spoolbook](https://github.com/Infraviored/spoolbook)** — Home Assistant 整合，追蹤 Bambu Lab AMS 裡的每一捲線材（包含第三方線材），提供 AMS 總覽、列印時即時用量、秤重與 QR 標籤。
- **[Bambu Filament Scanner](https://github.com/talla83/bambu-filament-scanner)** — Android App（8.0 以上），讀取原廠拓竹線材盤上的 MIFARE Classic 1K NFC 標籤，顯示材料、類型、顏色（含拓竹色名）、線徑、重量、長度、溫度、烘乾與生產日期，並在本機保存掃描紀錄；只讀不寫，手機需支援 MIFARE Classic。README 為德文。
- **[simplyusage](https://github.com/wendsell/simplyusage)** — 從 Bambu Studio 或 Orca 送出的 Bambu 列印結束時，讀取列印檔中各顏色的實際用量，並從用到的每個 AMS 槽對應的 SimplyPrint 線材扣除，補上 SimplyPrint 不會替非它自己啟動的列印扣料的缺口。
- **[Spool Inventory](https://github.com/sfandetti/panda-command-3d-desktop)** — 在自己電腦上執行的本機 App，透過區網連線 Bambu Lab 印表機，顯示每個 AMS 槽裝了什麼、每捲還剩多少，並管理架上庫存：可用 Flipper Zero 掃描 Bambu 線材再透過 USB 同步、讓線材經過 AMS 時自動加入，或手動新增其他品牌。
- **[Bambu NFC](https://github.com/faraztp/bambu-nfc)** — 在 macOS 上用 PN532 讀卡機處理 Bambu Lab 線軸 MIFARE Classic 1K RFID 標籤的 Python 工具：診斷標籤、顯示線材資料、傾印內容，並改寫成標準 NDEF 標籤（網址、文字、Wi-Fi 憑證或原始位元組），金鑰由 UID 推導。
- **[PixxelSpool](https://github.com/pixxelhoff/PixxelSpool)** — 給 Bambu Lab 使用者的自架線材倉儲，可在樹莓派、Mac 或 Windows 電腦上執行：把線材放上 NFC 讀卡機（或放進 AMS）就能看到它是什麼、該放哪裡、還剩多少；會與 AMS 同步、檢查列印任務與 3MF 檔，並能從照片找出顏色，不需帳號或雲端。目前為 beta 版。
- **[Bambu Filament Guard](https://github.com/parthalon025/bambu-filament-guard)** — Bambu Studio 的 Windows 輔助工具：每次切片後算出這次列印每種線材需要幾公克（含換色沖刷與擦拭塔），向印表機查詢扣掉正在進行的列印後每捲還剩多少，並在開印前警告哪一捲會不夠。
- **[bambu-reference（原 bambu-bus-reference）](https://github.com/heavydms/bambu-reference)** — 非官方、標明資料來源的 Bambu 印表機與 AMS 之間 RS-485 匯流排參考文件，以 X2D 搭配 AMS 2 Pro 實測：訊框格式、訊息類型、時序與第 5／6 腳的緩衝器訊號，附邏輯分析儀擷取繪成的圖，以及用來擷取的 ESP32-S3 橋接／解析韌體與工具。
- **[Toona](https://github.com/dmellok/toona)** — 桌面 App，把 Open Filament Database 裡的第三方線材加進 Bambu Studio（依品牌、材質與名稱瀏覽，或掃描線材捲條碼），每個設定檔都以 Studio 自己的預設為基礎，因此會出現在「自訂」與 AMS 清單中，每次寫入前都會先備份；目前為早期預覽版，提供未簽署的 macOS Apple Silicon 版本。
- **[Bambu Auto Filament Organiser](https://github.com/spikerHC/bambu-auto-filament-organiser)** — Home Assistant 整合（已在 HACS 預設商店），為配 AMS 的 Bambu Lab 印表機管理線材庫存：每次列印後扣掉用掉的克數、某個顏色快用完時提醒，並會發現放進 AMS 卻沒登記在庫存裡的線材；附儀表板卡片與側邊面板，支援十種語言。
- **[3DFP AMS Sync](https://github.com/macdat-git/3dfp-ams-sync)** — Windows 工具（只用 Python 標準函式庫），透過區網 MQTT 讓你在 3dfilamentprofiles.com 上的線材位置與 Bambu Lab AMS 實際裝的線材保持一致，換下的線材會移到暫放架；支援 RFID 與手動設定的線材，需要 3DFP API 金鑰。與作者的 OrcaSlicer 3DFP 外掛搭配使用。
- **[Bambu RFID Tag Manager](https://github.com/lawyerinspace/mac-bambu-rfid-tag-manager)** — macOS App（Filament Tags）：用 Proxmark3 把社群 Bambu-Lab-RFID-Library 裡的拓竹線材 RFID 標籤複製到 MIFARE Classic 1K 魔術卡（Gen 4 FUID／UFUID）；可依材質、類型與顏色瀏覽、記錄已複製的標籤，並把原廠標籤排入佇列以 pull request 回饋社群。
- **[Spool Reader for Bambu Lab](https://github.com/Deadfox-maker/spool-reader-for-bambu-lab)** — 非官方 Android App：用手機 NFC（需支援 MIFARE Classic）讀取拓竹線材捲的 RFID 標籤，顯示線材類型、顏色、重量、線徑、溫度、烘乾設定、長度與生產日期，並可存成裝置上可搜尋的線材庫；只讀不寫、不需網路權限；提供德文與英文。
- **[HueJob printer helper](https://github.com/HusbandoMax/huejob-printer-helper)** — 小型 Windows 程式，在 HueJob（Kromacut 的分支）製作的分色分層列印期間，於家用網路監看 Bambu Lab 印表機（以區網存取碼走 TLS 上的 MQTT 與 FTPS）：從列印檔讀取換料表、逐一比對 AMS 各槽位、在第一層前暫停直到你確認線材，並在每次換料時發出警示音。
- **[BAMBUddy Kiosk](https://github.com/sepffuzzball/bambuddy-kiosk)** — 以條碼掃描器操作的 Bambuddy 線材管理 kiosk 前端（Debian arm64 樹莓派上的 Chromium kiosk，或以 Docker 執行 Flask 應用），另附在 Niimbot B1 列印線材標籤的本機代理程式；它只轉發到 Bambuddy 後端，從不直接控制印表機。
- **[Bambu Spool Scan (Flipper Zero)](https://github.com/Biggoan1/flipper-bambu-spool)** — Flipper Zero App（MIT），可快速掃描 Bambu Lab 線材捲的 RFID 標籤，在裝置上由 UID 推導該標籤的 MIFARE Classic 金鑰，顯示線材種類、顏色、重量、長度與生產日期，並在 SD 卡的 CSV 中新增一列；附取出 CSV 並合併成庫存的腳本。
- **[Bambu RFID Manager for Flipper Zero](https://github.com/tommydino/bambu-rfid-manager)** — 給官方韌體的 Flipper Zero App（GPL-3.0），掃描 Bambu 線材標籤（MIFARE Classic 1K）並存進本機線材庫，顯示材質細節與顏色名稱，可匯入內建 NFC App 的傾印檔，並有受保護、實驗性的資料區塊寫入功能，只寫入 UID 相同的目標；不會產生已簽章的標籤資料。
- **[Spool SnapTap（原 Bambu SnapTap）](https://github.com/PnutCN/spool-snaptap)** — 離線 Android App，用相機拍攝無標示或第三方線材，透過裝置端 OCR 與取色比對官方 Bambu 色票，並把結果寫入空白 MIFARE Classic 1K 標籤供 AMS 與 AMS Lite 使用；不連雲端，也不需 Google Play 服務；README 為英文與簡體中文。
- **[Spooly](https://github.com/lostwizards/spooly)** — 以 Rust 撰寫的原生 macOS 與 Windows App（MIT），追蹤 Bambu Lab 印表機的線材捲：每捲剩餘克數、每次列印用了哪一捲（來自 Bambu Cloud 紀錄與你切好的 `.3mf` 檔）、每次與每月花費、待列印清單，以及線材不足通知；支援英文與義大利文。
- **[HackOn Spool Reader](https://github.com/Hackenon/hackon-spool-reader)** — Android App（AGPL-3.0），以手機 NFC 讀取 Bambu Lab 線軸 RFID 標籤，使用移植成 Kotlin 的 Bambu Research Group 金鑰推導與標籤格式，顯示線材種類、顏色、溫度、重量、長度與原始區塊，並維護線軸庫存（整捲或部分剩餘，無標籤的可手動新增）；需要能讀 MIFARE Classic、採 NXP NFC 晶片的手機。
- **[AMS AutoSpool](https://github.com/Domotixz/AMS-AutoSpool)** — Home Assistant 設定方案（MIT），把 Home Assistant 的 NFC 標籤對應到 Spoolman 中的個別線軸：掃描標籤後 60 秒內把線軸放進空的 AMS 槽，就會依該線軸設定材質、顏色與噴嘴溫度範圍，Spoolman 同時記錄位置；每次列印後扣除 Bambu Studio 估算用量，另有可選的 AMS 儀表板與實驗性 QR 標籤（DYMO、macOS；Java 標籤管理程式）。參考環境：P2S 搭配 AMS 2 Pro。
- **[Bambu Lab spool reader (devlabo)](https://github.com/matlu05-oss/lecteur-bobine-bambu)** — ESP32-C3 + PN532 NFC 讀取器（README 為法文），把 Bambu Lab 線材捲放到 3D 列印底座上就會讀取並解密晶片，在序列埠輸出線材種類、顏色、重量與捲軸 ID，可再接上自己的螢幕、Wi-Fi 或庫存軟體；以 Bambu Research Group 的 RFID 標籤指南為基礎，底座檔案放在 MakerWorld。
- **[Yuliang](https://github.com/Lycus0321/yuliang)** — 給 Bambu Lab 使用者的線材秤重工具（MIT）：輸入整盤總重，扣除空盤皮重與其他重量，並把剩餘淨重同步回 Bambu Lab 雲端的線材紀錄；以同一套 Expo 程式碼輸出 PWA 與 Android APK，使用社群整理的非公開 API。README 為中文。
- **[bambu-nfc](https://github.com/mengqy2022/bambu-nfc)** — HarmonyOS App（MIT，ArkTS），只用手機內建 NFC 就能把拓竹耗材盤的 RFID 標籤改造成可重複寫入的 NDEF 標籤（用來開網址、顯示文字或連 Wi-Fi），內建備份與還原；寫入不可逆，寫入後印表機將不再辨識該料盤。README 為中文。
- **[Spoolroom](https://github.com/ReFxFrank/spoolroom)** — 自架的線材追蹤工具（MIT）：掃描登錄線材、即時讀取 Bambu Lab AMS、記錄每次列印用掉的克數、維護購物清單與警示，可在手機上安裝成支援離線的 PWA，還能在 Roku 電視上顯示儀表板。
- **[bambu-spoolbridge](https://github.com/deamos/bambu-spoolbridge)** — 自架的 Docker 線材監看與庫存橋接工具，連接 Bambu Lab 印表機（X1、P1、A1、H2 與 H3 系列）與 Spoolman：透過區網 MQTT 或 Bambu Cloud 自動偵測 AMS、AMS Lite、AMS 2 Pro、AMS HT 與外掛料架，以 tray UUID 連結官方 RFID 線材，偵測第三方線材的更換，在列印中途 AMS 自動續料時分攤用量，並可重新指派過去的列印紀錄。
- **[AMS-Touch](https://github.com/MrKayveman/ams-touch)** — 以觸控為主的控制面板（AGPL-3.0，早期預覽版），可用舊平板或電腦上的完整儀表板更改 Bambu Lab P1S 四槽 AMS 的線材設定檔與顏色；只在一台印表機上測試過。
- **[SpoolPulse](https://github.com/BugraSarac1/SpoolPulse)** — 自架的線材、AMS 與列印成本追蹤工具（MIT），給 Bambu Lab 印表機使用，可在 Windows、macOS、Linux 或 Docker 上執行，資料存在本機 SQLite：即時印表機儀表板、每台 AMS 與外掛料捲都對應到庫存料捲、每次列印後從正確的料捲扣除用量，並有列印紀錄與專案成本計算；以區網為優先、支援 SSDP 探索，連不到時改用 Bambu Cloud；非官方。
- **[Filament Flipper](https://github.com/allixsenos/filament-flipper)** — Flipper Zero App（MIT），讀取 Bambu Lab 線材料捲上的 RFID 標籤，並從內建目錄查出線材名稱，顯示顏色、列印與烘乾溫度、重量、長度與生產日期；由標籤 UID 推導 MIFARE Classic 金鑰，可開啟 `.nfc` 檔並儲存完整傾印；只讀，從不寫入標籤。
- **[Bambuddy NFC Touchscreen Station](https://github.com/null0-labs/Bambuddy-NFC-Reader)** — 給 4.3 吋 ESP32-S3 觸控螢幕（Hosyond ES3C43P）搭配 PN532 NFC 模組的 ESPHome 設定，作為 Bambuddy 的線材工作站：感應 `SPOOL:<id>` NTAG215 標籤即可查看線材資訊、兩下點擊把線材指派到任一 Bambu Lab AMS 槽位、即時查看 AMS 料槽，並能用螢幕鍵盤寫入新的線材標籤。
- **[RFID Spool Manager for Bambu](https://github.com/AI-Infused-Anarchy/RFID-Spool-Manager-for-Bambu)** — Windows 11 桌面 App（C#，GPL-3.0，公開測試版），搭配 Proxmark3 讀卡機管理自己的 Bambu Lab 線材 RFID 標籤：掃描線材、依材質、顏色或 UID 搜尋、依生產日期比對掃描結果、收藏常用項目，並把設定檔存在本機。
- **[LUPZN SpoolCore](https://github.com/lupzn/spoolcore)** — 建立於 Spoolman 之上的自架線材庫存管理系統（MIT），依 AMS 槽位自動記錄每次列印用量，並支援用手機讀取 Bambu Lab 線軸 NFC 標籤。
- **[SpoolTag](https://github.com/iboros445/spooltag)** — Android 應用程式（Kotlin，GPL-3.0），可將 Bambu Lab 線材 RFID 標籤資料寫入空白 CUID MIFARE Classic 1K 貼紙，讓 AMS／AMS Lite 辨識第三方線軸。
- **[h3c-p3c-ams-slot-rules](https://github.com/yingjieapple2026-tech/h3c-p3c-ams-slot-rules)** — 機器可讀的 JSON 槽位拓撲、JavaScript 驗證規則、單元測試與 2026 Swaptek 基準資料（MIT），整理 Bambu Lab H3C（AMS 3H）與 P3C（AMS 3P）實體線材槽位規則。
- **[3DPrint-Filament-RFID-Tool](https://github.com/m0h31h31/3DPrint-Filament-RFID-Tool)** — Android 應用程式（Kotlin），直接透過手機 NFC（Mifare Classic）讀取、複製與管理 Bambu Lab、Creality 與 Snapmaker 耗材 RFID 標籤，無需額外硬體。
- **[AMS Tag Writer](https://github.com/VolksRat71/bambu-ams-tag-ui)** — 逐步教學與 Mac App（MIT，Apple 晶片），用 Proxmark3 Easy 寫入 RFID 標籤，讓 AMS 辨識第三方線材的類型與顏色；寫入的是既有 Bambu 標籤的複本，因此無法自訂顏色。在搭配一台 AMS 的 P1S 上測試過。
- **[TagMySpool](https://github.com/masgar/TagMySpool)** — 用 ESP32 加 RC522 讀卡器與 macOS 或 Windows App（GPL-3.0）讀取 Bambu Lab 線材 RFID 標籤，並寫入空白標籤，讓 AMS 把第三方線材辨識成最接近的 Bambu 材料與顏色；附韌體與可列印外殼。
- **[micro-tools-free](https://github.com/carmancorm-sys/micro-tools-free)** — Chrome 擴充功能與瀏覽器計算器（MIT，無追蹤），可估算 Bambu Lab AMS 換料廢料與擦拭塔的成本，以及整體 3D 列印成本與列印農場的批次需求。
- **[Spoolio for OrcaSlicer](https://github.com/danm1989/spoolio-orcaslicer)** — 受 Bambu Lab 啟發的 OrcaSlicer 線材管理外掛：從自架 Spoolman 伺服器或 Bambu Cloud 帳號讀取線材，顯示每台印表機裝載的線材，即時追蹤列印並把用量記回 Spoolman。
- **[bambu (filament CLI)](https://github.com/marc-schuetze/bambu-filament-cli)** — Bambu Lab 雲端線材管理（Bambu Studio 與 Handy 中的線材庫存）的命令列工具（MIT），也能查看印表機、即時狀態、AMS 槽位與列印紀錄；變更會立即反映在 Studio 與 Handy。

## 鏡頭與縮時

- **[BambuP1Streamer](https://github.com/slynn1324/BambuP1Streamer)** — P1 的 MJPEG 串流。
- **[bambu-go2rtc](https://github.com/synman/bambu-go2rtc)** — go2rtc 串流。
- **[BambuSource2Raw](https://github.com/hisptoot/BambuSource2Raw)** — X1／P1P 原始鏡頭串流。
- **[BambuCAM](https://github.com/BangerTech/BambuCAM)** — 多台鏡頭監看網頁。
- **[print-guard](https://github.com/Servation/print-guard)** — 實驗性的 Windows 程式，透過區網 MQTT 與鏡頭監看 P1S，用義大利麵偵測器為畫面評分，遇到失敗列印時暫停或停止；提供只通知不動作的試跑模式。
- **[scrypted-bambu](https://github.com/tetra-fox/scrypted-bambu)** — Scrypted 外掛，把 Bambu 印表機鏡頭（P1/A1 為 6000 埠 JPEG，X1/H2/P2 為 RTSP）接入 HomeKit 或 NVR，另附腔室燈開關。
- **[PrintView](https://github.com/claude-cowork-unofficial/printview)** — 給 LAN-only + 開發者模式 P1S 用的 Raspberry Pi 5 服務：即時鏡頭、控制、本機炒麵偵測、逐層縮時與 Arduino 熱床繼電器，可從手機網頁 App、Android App 或公開連結操作。
- **[Bambu X2D OBS overlay](https://github.com/chatcode-lab/bambu-overlay)** — 本機架設、唯讀的 OBS 疊加層，用於直播 X2D 列印：以六種版面顯示進度、溫度、盤面預覽、線材與 AMS 槽位，另能自動平移鏡頭裁切並顯示音量表；打包成 macOS App。
- **[PrintBot camera](https://github.com/paulnorthup/ha-printbot-camera)** — 給 Bambu Lab H2S 用的 Home Assistant 鏡頭，透過 Home Assistant 內建的 go2rtc 以 WebRTC 播放印表機 1080p/30 fps 即時畫面，只對印表機保持一條連線，避免儀表板的 HLS 與 WebRTC 播放器互相干擾而卡頓。
- **[Obico failure detection (ml_api)](https://github.com/TheSpaghettiDetective/obico-server/tree/master/ml_api)** — obico-server 的開源列印失敗偵測伺服器，以單一 Docker 容器執行：透過 HTTP 傳入鏡頭快照的網址，就會回傳畫面中義大利麵、結塊或零件脫落的位置。提供 64 位元 x86 與 ARM CPU、NVIDIA GPU 及 Jetson 的映像檔；執行後不需要帳號或網路連線。
- **[P1 LAN cameras for OrcaSlicer](https://github.com/RJAudas/orcaslicer-lan-cameras)** — OrcaSlicer 腳本外掛，在「裝置」旁開一個可調整大小的視窗，以區網即時鏡頭方塊顯示 P1S／P1P 印表機，每格附印表機名稱、工作、列印狀態、進度與剩餘時間；另有設定工具可匯入 OrcaSlicer 已儲存的印表機。
- **[Bambu Timelapse Manager](https://github.com/zachi40/bambu-timelapse-manager)** — 單一 Docker 容器，透過 MQTT 追蹤每台 Bambu Lab 印表機，列印結束時下載縮時影片（依列印名稱、日期與結果命名，每台印表機一個資料夾），並提供可搜尋、篩選、打包 ZIP 下載與活動紀錄的網頁影片庫；從印表機刪除影片須自行開啟，且只在確認下載完成後才刪。介面支援英文與希伯來文。
- **[PlateSentry](https://github.com/OnurCem/platesentry)** — 在本機執行的拓竹列印失敗監看工具：透過 Ollama 跑視覺語言模型（預設 `gemma3:4b`），搭配列印工作 3MF 的切片預覽與印表機 MQTT 狀態檢查內建鏡頭畫面，找出炒麵、零件脫落與懸空列印，再以 macOS 通知或 ntfy 提醒，在 LAN-only + 開發者模式下可自動暫停。
- **[Print Autopsy](https://github.com/csherm08/print-autopsy)** — Node 程式：在區網內監看拓竹印表機，從 LAN 即時影像擷取每一層的畫面（沒有時改從 FTP 抓印表機自己的縮時影片），再用你的 Anthropic API 金鑰請 Claude 解釋失敗或取消的列印出了什麼問題。
- **[bambu-print-live-viewer](https://github.com/jiminy-macca/bambu-print-live-viewer)** — 自架、唯讀的網頁，給 LAN-only 模式的拓竹印表機用：由 mediamtx 把 RTSPS 鏡頭重新封裝成 HLS（不轉碼），再由無相依套件的 Node 伺服器搭配 MQTT 的列印工作、進度、溫度與 AMS 線材一起顯示；存取碼只留在主機上，且只在有列印工作時才提供鏡頭畫面。
- **[Bambu Lab Print Progress Overlay for OBS](https://github.com/Vincius-Lemos/bambu-lab-obs-print-progress)** — 在 Windows 本機執行的 Python 橋接程式，讀取印表機的區網 MQTT 狀態（LAN Only 模式），提供透明的 OBS 瀏覽器來源，顯示剩餘時間、百分比、層數、溫度、目前階段與預估完成時間，並可選擇在開始、完成與失敗時驅動 USB 警示燈。
- **[Bambu Twitch Liveview](https://github.com/LordEisenfaust/bambu-twitch-liveview)** — 在直播電腦上執行的 Node.js App，把印表機變成 OBS 場景（1920×1080 瀏覽器來源），顯示鏡頭、列印進度與設計頁面，只與區網內的印表機通訊；每台印表機各有一個場景網址，由本機控制頁管理。
- **[PrinterCam Wallpaper](https://github.com/patchikins/printercam-wallpaper)** — 小型 macOS 選單列 App，把 Bambu Lab P1 系列或 A1 印表機的即時鏡頭畫面設為每個螢幕與桌面空間的桌布；使用印表機 IP 與區網存取碼（存在鑰匙圈），需開啟區網即時影像。
- **[Bambu Lab A1 print watchdog](https://github.com/drenderyga-del/bambu-a1-print-watchdog)** — Mac 上的程式（MIT），透過區網、不經雲端監看 Bambu Lab A1：每隔幾分鐘把鏡頭畫面與模型預覽交給 Codex CLI 判斷，遇到明顯失敗（炒麵、零件脫落、噴嘴結塊）就自動暫停並傳 Telegram 通知，聊天室裡的置頂卡片顯示即時狀態，列印完成後會從線軸扣除用量；機器人介面為俄文。
- **[A1 Print Monitor (A1 mini)](https://github.com/iwata-n/a1-mini-monitor)** — 日文的 Mac 服務（也支援 Linux／WSL），透過區網監看 A1 mini：依設定間隔檢查鏡頭，只把清晰的畫面送到 OpenAI（以 ChatGPT 登入的 Codex CLI 或 OpenAI API）判斷列印異常，懷疑出問題時執行事先選好的動作，並提供含即時影像、機器資料、事件時間軸與 Slack 通知的本機網頁介面。
- **[3d-print-monitor](https://github.com/kdmukAI-bot/3d-print-monitor)** — 以存取碼在自家網路上為 Bambu Lab P1S 做列印失敗偵測（MIT）：監控程式請 Claude 判讀機艙鏡頭截圖，另有可選的非 AI 檢查，把每張截圖與該工作的 G-code 比對，找出倒下的零件或不該出現的線材，並以 Telegram 附圖通知、可自動暫停列印。
- **[Bambu Lab printers → UniFi Protect](https://github.com/MrWoot11/bambu-unifi-protect-kit)** — Docker 套件（go2rtc + ONVIF），把每台 Bambu Lab 印表機的內建相機以第三方攝影機加入 UniFi Protect，並把即時列印狀態（進度、層數、剩餘時間、暫停、閒置、離線）燒進畫面；需要開啟 LAN Only Liveview，每台印表機需要一個空閒 IP，不需 Home Assistant 或雲端。
- **[Printcam](https://github.com/Transfo1919/printcam)** — 給 LAN 模式 Bambu Lab A1 使用的 Raspberry Pi Zero 2 W 加 Camera Module 3 方案（MIT，README 為法文）：列印開始後每層拍一張照片，結束時組成 MP4，並透過 MediaMTX 提供 WebRTC 即時畫面、透過 Tailscale 遠端存取。
- **[Spoolwatch](https://github.com/aaravghub/spoolwatch)** — 使用印表機內建鏡頭的列印失敗偵測工具（MIT）：在 CoreXY 機型上比對畫面與該工作的 G-code 範圍並可暫停列印，另以 ONNX 分類器為所有機型的畫面評估炒麵情形；可作為 Home Assistant 附加元件、Docker 或 Python 執行。
- **[Porthole for Bambu](https://github.com/byassin/porthole-for-bambu)** — Windows 與 Mac 的桌面浮動小工具（MIT），顯示 Bambu Lab 印表機的即時鏡頭畫面以及列印進度、溫度與 AMS；直接透過區網連線印表機，不需雲端或帳號。

## 儀表板、螢幕與 App

- **[BambuHelper](https://github.com/Keralots/BambuHelper)** — ESP32 桌面監看器。
- **[PrintSphere](https://github.com/cptkirki/PrintSphere)** — 圓形 ESP32-S3 狀態顯示。
- **[CYD-Klipper](https://github.com/suchmememanyskill/CYD-Klipper)** — 無線狀態螢幕。
- **[BambUI](https://github.com/fidoriel/BambUI)** — 區網模式開源 UI。
- **[openbu](https://github.com/cygnusx-1-org/openbu)** — 開發者模式 Android App。
- **[panda-be-free](https://github.com/MiguelSchulz/panda-be-free)** — 開源 iOS 儀表板。
- **[BambuBoard](https://github.com/t0nyz0/BambuBoard)** — 近即時網頁儀表板。
- **[Bambulabs-Exporter](https://github.com/Aetrius/Bambulabs-Exporter)** — Prometheus exporter。
- **[xtouch](https://github.com/xperiments-in/xtouch)** — 控制與監看 Bambu Lab 印表機的 ESP32 觸控螢幕韌體。
- **[Bambu OLED Info](https://github.com/Asimmirzac/bambu-oled-info)** — ESP32-C3 桌上小裝置，用小 OLED 與旋鈕透過區網 MQTT 或 Bambu 帳號顯示即時列印狀態；只讀取不控制。
- **[PrintGlance](https://github.com/talic/PrintGlance)** — Mac 選單列 App，區網顯示 Bambu 列印進度與暫停／失敗原因。
- **[toothpeek](https://github.com/loicbisiere/toothpeek)** — Mac 選單列 App，區網顯示 Bambu 印表機即時鏡頭、列印進度與通知。
- **[print-heatmap](https://github.com/artemnovichkov/print-heatmap)** — 把 Bambu 列印紀錄畫成 GitHub 風格熱度圖，放在個人 README 或釘選 gist。
- **[BambuBar](https://github.com/GuoDaiYi/BambuBar)** — 原生 macOS 選單列監看工具，透過 Bambu 雲端帳號顯示進度、層數、剩餘時間與溫度。作者已封存（唯讀）。
- **[PrintCtrl](https://github.com/VoidedKN0X/PrintCtrl)** — 無遙測的 Android App，連線自架的 Bambuddy 與 Spoolman 伺服器，管理 Bambu 印表機與耗材線軸。
- **[Tiger Touch](https://github.com/TigerTag-Project/Tiger-Touch)** — 免費開源韌體，把 BIGTREETECH Panda Touch／K-Touch 變成同時控制 Bambu Lab 與其他品牌印表機（含 Klipper、OctoPrint）的觸控螢幕。
- **[xTouch-CN](https://github.com/tbc0309/xTouch-CN)** — 獨立維護的 xtouch 多語言分支，支援 ESP32-2432S028R 與微雪 ESP32-S3／P4 主板，可網頁刷寫、管理 AMS，S3／P4 支援鏡頭。
- **[BambuDeck](https://github.com/Ripwords/BambuDeck)** — 自架的行動版 PWA，管理區網模式的 Bambu 印表機：列印、鏡頭、逐層路徑預覽、檔案瀏覽、AMS 線材與 Home Assistant MQTT Discovery，可用 Docker 執行。
- **[Layerwatch](https://github.com/d01/layerwatch)** — Android App，直接在自家網路監看與控制 Bambu 印表機，含即時鏡頭與鎖定畫面通知；不需雲端帳號、無廣告與追蹤。
- **[BambuBar](https://github.com/kopytjuk/bambubar)** — macOS 選單列 App，透過區網 MQTT 顯示即時列印進度、剩餘時間、溫度與 AMS 濕度。
- **[Bambu Bar](https://github.com/clever-mechanisms/bambu-bar)** — 透過區網監看 Bambu Lab 印表機的原生桌面程式（MIT）：macOS 上是 Swift／SwiftUI 選單列 App 與小工具，Windows 10／11 上是系統匣 App，Linux 有原生套件（Ubuntu GNOME、Kubuntu KDE Plasma、Omarchy），提供進度、溫度、AMS 剩餘克數、浮動即時鏡頭、多台印表機狀態、列印控制與通知；Cloud 模式與 LAN Only 模式皆可用，不需帳號或雲端。已簽章的 macOS 與 Windows 預建版本需付費 Supporter 授權；Linux 套件在 GitHub Releases。
- **[Bambu Bar for Windows](https://github.com/bhex/bambu-bar-windows)** — Bambu Bar 的原生 Windows 系統匣移植版，支援 P2 系列，透過印表機 MQTT 顯示即時狀態與 AMS 線材，並可暫停、繼續、停止與調整速度；不需雲端或帳號。
- **[bambu-monitor](https://github.com/koevetmc/bambu-monitor)** — 輕量的 Linux 系統匣監看工具，透過本地 MQTT 提供桌面通知與暫停、繼續、停止、燈光控制；不需雲端或帳號。
- **[BambuDroid](https://github.com/kuaner/bambuDroid)** — 原生 Android 區網列印看板，專為非觸控螢幕與藍牙遙控器設計；不需雲端帳號。
- **[PrintWatch LAN](https://github.com/MJNProjekts/printwatch-lan)** — 透過你自己的 Telegram 機器人，為僅區網模式的 Bambu P1/A1 提供通知、鏡頭快照與遠端控制；公開測試版。
- **[Mission Control for Bambu Lab](https://github.com/sthal/bambu-dash)** — 任務控制中心風格的本地儀表板，可監看一台或多台印表機：原生畫質鏡頭並可選擇 RTMP 轉播、進度、溫度、AMS、列印紀錄與成本；不需雲端，介面為英文與俄文。
- **[AMS-Screen](https://github.com/r3db/AMS-Screen)** — 透過區網為 Raspberry Pi 提供專用的 AMS 狀態螢幕（也可在 PC 或 Mac 上執行），MakerWorld 上有可列印的支架；非常早期的原型。
- **[Gantry](https://github.com/parametryczny/Gantrybar)** — macOS、Windows、Linux 的選單列／系統匣監看器，一次追蹤 Bambu Lab、Klipper/Creality、Prusa 與 Snapmaker 印表機群，含即時狀態、AMS、鏡頭與自動化；以本地為優先。
- **[Bambu Widget](https://github.com/davidkompan/bambuwidget)** — Windows 桌面與 Android 主畫面小工具，透過 Bambu Cloud 顯示一個或多個 Bambu Lab 帳號下的所有印表機，並提供通知。
- **[bambulab-exporter](https://github.com/D13410N3/bambulab-exporter)** — 以 Go 撰寫的唯讀 Prometheus exporter，透過區網 MQTT 讀取印表機狀態；已在 A1 上測試。
- **[P2S print station](https://github.com/airbornedan/p2s-print-station)** — 給 P2S 的區網網頁：選檔、擺放、切片、預覽、列印與監看，不需 Bambu Studio 介面或 Handy；控制列印需開啟 LAN 與開發者模式。已失效（404，檢查日期 2026-12-29）。
- **[Bambu Dashboard](https://github.com/RealWarrior03/bambu-dashboard)** — 以 Docker 自架的區網網頁儀表板：即時狀態、HMS 訊息、MJPEG 鏡頭，可控制燈光、溫度、風扇與速度，並可編輯 AMS／AMS lite／AMS HT／AMS 2 Pro 線材，支援多台印表機；README 為德文。
- **[iDotMatrix × Bambu Lab](https://github.com/tbc0309/idotmatrix-bambulab)** — ESP32-S3 控制器，把列印狀態以動畫顯示在 iDotMatrix 32×32 藍牙像素屏上，可走區網或中國／國際區 Bambu 雲端，附線上刷機頁與瀏覽器後台；僅顯示狀態、不控制列印；README 為中文並附英文版。
- **[Bambu Monitor](https://github.com/Jolly-J/BambuMonitor)** — Android App：用硬體解碼播放印表機區網 RTSPS 鏡頭串流，並透過區網 MQTT 切換速度模式、開關燈、暫停／停止，顯示溫度、風扇與 AMS 溫濕度和槽位；README 為中文。
- **[Pandy](https://github.com/gccammelli/pandy)** — 給 LAN-only 模式 Bambu 印表機用的非官方 Android／iOS 助手：狀態、控制、AMS、瀏覽 MakerWorld 並透過 pandy-slicer 切片列印，可選搭配 Home Assistant。
- **[bambu-decloud](https://github.com/vpavlin/bambu-decloud)** — 給 A1 的去雲端組合：一個負責監看、鏡頭、AMS 與切片的 Android App，一個在區網主機上以小型 HTTP API 包起來的無頭 Bambu Studio，以及把模型送去排隊切片的 FreeCAD 巨集。
- **[BambuDash](https://github.com/tunianbututou/BambuDash)** — macOS、Windows 與 Android 的唯讀多台印表機監看工具，登入 Bambu 雲端後顯示狀態、進度、層數、剩餘時間與溫度，有歷史紀錄和置頂小視窗；不送任何控制指令；README 為中英文。
- **[bambu-printer-hub](https://github.com/NextBG/bambu-printer-hub)** — 小型自架遠端儀表板：區網橋接程式只對你的伺服器發出對外連線，由伺服器提供狀態、鏡頭、暫停／繼續／停止與速度控制給手機或電腦，HMS 錯誤碼自動翻成中文。
- **[Bambu printer for Omarchy](https://github.com/jespermakes/omarchy-bambu)** — Omarchy 狀態列外掛，透過自家網路直接連印表機：進度、溫度、料盤、腔內鏡頭、通知，以及暫停、停止、燈光與速度控制，另附 bambu 指令；不需雲端或帳號。
- **[BambuMonitor](https://github.com/ou0826/bambu-monitor)** — Windows 桌面監看工具，列印完成、失敗、暫停、需換料或 HMS 故障時跳出提醒，可走區網直連或 Bambu 雲端中轉；README 為中文，另附英文版。
- **[Bambu 3DPrint Dashboard for eWeLink CUBE](https://github.com/freezingzz/ewelink-cube-addon-bambu-3dprint-dashboard)** — 唯讀的 eWeLink CUBE 外掛，從 Bambu 雲端取得印表機狀態、AMS 線材與工作封面，顯示在 CUBE 卡片和 CAST 螢幕上；目前以單台 H2C 為主，中英文介面。
- **[SDGoods Bambu Monitor](https://github.com/YeatsLiao/sdgoods-bambu-monitor)** — 給 SDGoods ESP32-S3 圓形螢幕裝置的 ESP-IDF 韌體，透過區網顯示印表機進度、剩餘時間、溫度與線材，有 18 款可切換造型；README 為中文。
- **[printWatcher (BambuWatch)](https://github.com/yaturner/printWatcher)** — Android 手機 App 加 Wear OS 手錶 App：在動態磚、錶面複雜功能與進行中圖示上顯示拓竹印表機進度，並同步列印完成、暫停、失敗與 HMS 錯誤等警示；由手機透過區網 MQTT 橋接，不需雲端帳號或第三方伺服器。
- **[MMM-BambuLab-BODK](https://github.com/BravoOscarDK/MMM-BambuLab-BODK)** — 可自訂的 MagicMirror² 模組，經 MQTT/TLS 在區網顯示 Bambu Lab 印表機狀態：工作、進度、預計完成時間、層數、溫度、風扇與 AMS 槽位，可多台；唯讀，不送任何控制指令。
- **[webhook-p2s](https://github.com/Chris-Lzy/webhook-p2s)** — 輕量 Docker 服務，透過本機 MQTT 監看 Bambu Lab 印表機，把開始、完成、失敗、暫停與進度等事件推送到釘釘群機器人，附鏡頭快照與網頁設定頁；不需註冊雲端服務。
- **[MyBambuddy](https://github.com/Michael3DPrint/mybambuddy)** — 非官方 Android App，透過你自架的 Bambuddy 伺服器（純 HTTP）監控與控制拓竹印表機；作者為單台 X2D 撰寫的個人專案，已對 Bambuddy 1.3.0 測試，建議只在家用網路或 VPN 內使用。
- **[Bambu Deck](https://github.com/web-workers-com/bambu-deck)** — 純區網的 Stream Deck 外掛，最多支援四台 Bambu 印表機，顯示進度、AMS 線材、溫度與控制鍵，列印完成或需要處理時會佔滿整個面板；介面目前為德文。
- **[bambu-dash](https://github.com/zwmwei/bambu-dash)** — 只走區網的拓竹印表機即時看板，有網頁、Android APK 與 NAS Docker 三種形態：進度、溫度與 5 分鐘曲線、AMS 料盤、風扇、HMS 警示、鏡頭（RTSPS 轉 MJPEG）、艙內燈與暫停／繼續／停止（需開發者模式），可自動發現印表機；在 P2S 上開發與實測。README 為簡體中文。
- **[Pygmy](https://github.com/danderik88/pygmy)** — 自架的 Docker App，不經雲端就能在手機上操作僅區網的 Bambu Lab 與 Klipper 印表機：即時鏡頭、控制、通知、炒麵偵測、一鍵列印，以及給 AI 代理用的 MCP；目前為早期預覽版。
- **[BambuBar for Omarchy](https://github.com/tripex/omarchy-bambubar)** — Omarchy 狀態列小工具與面板，顯示 Bambu Lab 印表機的進度、剩餘時間、溫度（H2D/X2D 顯示雙噴頭），以及每台 AMS 的線材實際顏色與濕度，列印結束時會通知；起源於 macOS 版 BambuBar 的 Omarchy 移植。
- **[Bambu for UltraBar Studio](https://github.com/qlerup/ultrabar-bambu)** — 給 CoreBAR 顯示器用的 Bambu 區網印表機小工具，在電腦上的 UltraBar Studio 設定，會釘選每台印表機的 TLS 憑證，並把即時讀數與控制傳到顯示器上。
- **[Bambu Monitor for Flexbar](https://github.com/UpKiry/flexbar-bambu-monitor)** — 唯讀的 FlexDesigner 外掛，在 Flexbar 上顯示 Bambu Lab 印表機的雲端狀態（狀態、任務、進度、剩餘時間、層數、溫度、AMS 槽位），透過本機瀏覽器頁面登入，不需填區網 IP 與存取碼；支援中國大陸與全球帳號。README 為簡體中文。
- **[BambuPresence](https://github.com/ryanpcorg/BambuPresence)** — 輕量的純 Go 桌面 App，透過區網 MQTT 連線 Bambu Lab 印表機，把即時列印狀態顯示為 Discord Rich Presence：機型圖片、預估完成或已耗時間、層數、溫度、使用中的 AMS 線軸、HMS 錯誤解碼，另有 Windows 通知。
- **[Printvault](https://github.com/emphyri0/printvault)** — 自架的列印紀錄庫（照片、模型檔、線材、列印時間、設定、筆記、保養工作），透過唯讀的區網 MQTT 連線自動記錄每次 Bambu 列印，雲端模式照常可用；可從 MakerWorld 連結或切好的 3MF／G-code 匯入，並加入鏡頭快照、溫度圖表與 HMS 錯誤碼。目前只在 P2S 上實機測試，且沒有登入機制，請只在信任的網路中使用。
- **[PRINT//TRACE](https://github.com/Zosuya/print-trace)** — 唯讀的即時 3D 看板，透過 FTPS 下載正在列印的檔案，依印表機的 MQTT 回報逐層畫出 G-code 路徑，可嵌入 OrcaSlicer 或 Bambu Studio 的「裝置」頁；在 A1 上實測，印表機需插 SD 卡。README 有繁體中文與英文。
- **[Bambuddy Panel](https://github.com/loidolt/bambuddy-panel)** — 獨立的 ESP32 觸控螢幕韌體（MIT、PlatformIO），透過 Wi-Fi 連到 Bambuddy 伺服器，顯示單台印表機的進度、剩餘時間、溫度與佇列，並可在螢幕上暫停／繼續、記錄列印結果、確認已清盤、指派線材捲與標記保養完成；ESP32-2432S028R 已實機測試，其他板型設定僅通過編譯檢查。
- **[BambuMonitor](https://github.com/Magiske/BambuMonitor)** — 只走區網的 Bambu Lab P1S 觸控監看與控制器，跑在 Guition JC8048W550C（ESP32-S3、5 吋 800×480）上：列印中 G-code 的 3D 側視圖、進度與溫度、鏡頭、控制與線材頁面；靈感來自 XTouch 與 Panda Touch。
- **[Bambu Print Sync](https://github.com/grissspy/obsidian-bambu-print-sync)** — Obsidian 外掛，把每次列印變成一則筆記：在佇列看板上規劃列印、從 Bambu Lab 雲端列印紀錄匯入實際時間、線材與結果、把列印連到線材並算出成本，用 Bases 表格呈現歷史與花費。
- **[Bambu Scan for Linux](https://github.com/Zhujingxi/Bambu-Scan-Flatpak)** — 非官方 Flatpak，透過 Wine 在 Linux 上執行 Bambu Lab 只有 Windows 版的 S1 3D 掃描器軟體 Bambu Scan，內含 NVIDIA GPU 橋接與 Wi-Fi 橋接；不含任何 Bambu Lab 軟體（需自備官方安裝檔），需要 NVIDIA 顯示卡。
- **[Bambu LAN Status](https://github.com/kedidie/bambu-lan-status)** — 精簡、唯讀的 Android App，給 LAN-only 模式的拓竹印表機：依印表機的網路廣播自動找到機器，透過區網 MQTT 顯示狀態、檔名、進度、層數、剩餘時間、溫度、風扇與 HMS 代碼，並可看 P1P／P1S（以及 A1／A1 mini）的機內鏡頭；從不送出列印或控制指令。
- **[NozzleWatch](https://github.com/Tiroxe/NozzleWatch)** — 單一檔案的本機儀表板（Go），透過區網 MQTT 連接拓竹印表機，不需帳號或雲端：狀態、AMS 線材、即時鏡頭、HMS 錯誤、含電費與線材成本的列印紀錄並可匯出 CSV／Excel、Windows 與 ntfy 通知、OBS 疊加畫面，以及以 PIN 保護的手機存取；介面有法、英、德、西文。
- **[PrintPeek](https://github.com/bossvwv/PrintPeek)** — 非官方、唯讀的 macOS 選單列 App（Swift），直接從區網顯示一台或多台拓竹印表機的進度與剩餘時間，另有工作名稱、層數、預計完成時間、溫度與錯誤；不需帳號或雲端。
- **[Print Panel](https://github.com/Ecomont/print-panel)** — Linux 頂端列（GNOME、Ubuntu）的 Rust 系統匣指示器，可同時追蹤多台印表機，顯示拓竹、Klipper、OctoPrint 與 PrusaLink 的即時進度、層數、溫度、警示與區網鏡頭；拓竹換 IP 後會依區網廣播重新找到；介面目前為西班牙文。
- **[Bambulab-Panel](https://github.com/bakedmatter/Bambulab-Panel)** — 透過一個小型 Windows 橋接程式，在自家網路用手機控制拓竹印表機，不需雲端帳號：進度、暫停／繼續／停止、鏡頭與燈光、噴嘴、熱床、風扇與速度、歸位與移動；不上傳檔案也不開始列印；以 A1 開發。
- **[Print HUD](https://github.com/NostraJames/printhud)** — 為 Omarchy 打造的拓竹印表機桌面監看程式，以 3D 旋轉顯示模型並隨列印進度填滿，周圍 HUD 顯示階段、工作名稱、溫度、進度與剩餘時間；直接透過家中網路連線，不需 LAN-only 模式。
- **[Layerline](https://github.com/GPTmadeit/layerline)** — Android App（Kotlin），控制區網內的 3D 印表機，包括 Elegoo、Klipper、OctoPrint、Prusa 以及 LAN 模式的拓竹 X1／P1／A1（MQTT over TLS 與 FTPS，標示為實驗性），提供即時鏡頭、檔案與列印紀錄。
- **[Bambuddy Share](https://github.com/gabrielalberton/bambuddy-share-android)** — 非官方 Android 周邊 App：從任何 App 分享 `.3mf` 或 `.stl`，即在背景透過 Bambuddy 的 HTTP API 直接上傳到你的 Bambuddy 檔案庫。
- **[BambuStatus for BUSY Bar](https://github.com/cassiodeveloper/bambu-status-busybar)** — BUSY Bar App，顯示 Bambu 印表機的進度、剩餘時間與狀態；資料來自隨附的 Node.js 周邊程式，它讀取印表機的區網 MQTT 狀態，需在保持喚醒的電腦上持續執行；已在 P2S 上測試。
- **[Bambu Controller](https://github.com/maestro3517/bambu-controller)** — 原生 macOS 選單列 App（以 A1 mini 開發），給手動換線材的使用者：顯示目前裝載的線材、下一個預定暫停點，以及每次暫停該換上哪一卷（透過 FTPS 讀取工作的 `.3mf`），狀態與 HMS 錯誤提示，並提供溫度、風扇、速度、燈光與移動軸的控制面板。
- **[Open Deck](https://github.com/mateomodar/Open-Deck)** — 在 7 吋 Waveshare ESP32-S3 觸控螢幕上執行的本機多台印表機儀表板，支援 Bambu Lab、Creality、Prusa 與 Klipper 印表機（含 Snapmaker U1）：進度、剩餘時間、預覽、溫度、線材、暫停與停止，不需雲端、Raspberry Pi 或 Home Assistant；可從瀏覽器安裝，MakerWorld 上有可列印的外殼。
- **[Meerkat Bambu printer plugin](https://github.com/nschmidt34/meerkat-plugin-bambu-printer)** — Meerkat（Linux）應用的「3D-Printer」小工具外掛，以 TLS 上的 MQTT 監看區網模式的 Bambu Lab 印表機：狀態列進度、溫度、風扇、線材、錯誤、機艙鏡頭與唯讀終端機；開啟開發者模式後可暫停、繼續、停止並調整速度、風扇與燈光，且只能透過你指定的程式開始列印，並會固定印表機憑證。
- **[Handy Printer](https://github.com/fearmikey/HandyPrinter)** — 開源（GPL-3.0）的 Bambu Lab Android 周邊 App，只透過區網運作：SSDP 探索、憑證綁定、即時狀態與 HMS 代碼、控制功能、X1/H2 與 P1/A1 鏡頭、AMS 料槽編輯，以及透過 FTPS 瀏覽、上傳與列印檔案，不需帳號或雲端。
- **[Bambu Lab Remote File Manager](https://github.com/VanillaNahida/BambuLab-remote-file-manager)** — PyQt6 桌面 App（已在 A1／A1 mini 實測），以雙欄介面透過區網 FTP 瀏覽 Bambu Lab 印表機的儲存空間：上傳檔案與資料夾、下載縮時影片與紀錄檔、批次下載與刪除、重新命名，以 SSDP 與連接埠掃描尋找印表機，並透過 MQTT 查看列印狀態；README 為中文。
- **[Bambu Companion for Omarchy](https://github.com/thetxeagle/omarchy-bambu-companion)** — 唯讀的 Omarchy 工具列外掛，適用多台連雲端的 Bambu Lab 印表機（不開 LAN Only），透過區網 MQTT 在同一面板顯示進度、預估完成時間、警告與 AMS 線材，並可在支援的機型上透過 RTSPS 開啟機箱即時畫面；已在兩台 H2S 上測試。
- **[Bambu Monitor (weslocke)](https://github.com/weslocke/Bambu-Monitor)** — 自架的監看與列印紀錄工具，由 Printvault 延伸開發，縮時下載方式取自 bambu-timelapse-sync：在一般雲端模式下透過區網追蹤印表機，每台一張卡片（鏡頭、進度、溫度、AMS 料槽），附隨列印成長的 3D 模型、每次列印的頁面、自動縮時、統計與保養；沒有登入機制，只適合在信任的網路使用。
- **[PrintPet Kindle](https://github.com/ericwubeta/printpet-kindle)** — 給已越獄 Kindle 電子墨水閱讀器的唯讀 Bambu Lab 列印進度與 AMS 顯示（已在 Kindle KT3 測試）：以 Bambu 帳號登入，最多顯示八台印表機、每頁四台，點選可看單台詳情；AGPL-3.0，以 Go 建置；README 為中文，另有英文版。
- **[Bambu Desk Widget](https://github.com/Fizzy-Ninja/bambu-desk-widget)** — 永遠置頂的 Windows 桌面小工具（MIT，Python），登入 Bambu Cloud 後顯示即時列印進度與列印板縮圖、X2D 雙噴嘴及熱床、機箱溫度、估算耗電與歷史圖表、AMS 料槽與濕度，以及連到 Wiki 的 HMS 錯誤，並在開始、完成、暫停、失敗與新錯誤時發出 Windows 通知。
- **[Paddy](https://github.com/JesseWebDotCom/paddy)** — 給 Bambu Lab 印表機的觸控螢幕（MIT）：網路上一個小型 Go 伺服器負責唯一的區網連線，M5Stack Tab5、舊手機或平板或任何瀏覽器都能當螢幕，提供狀態頁、暫停／繼續／停止等控制、檔案庫與列印佇列、手機通知，以及 AI Watch：把鏡頭快照送到 MaiPai Home 或任何相容 OpenAI 的伺服器，連續兩次判斷一致才警告；AI 代理可透過 MCP 加入。
- **[Upgraded P1S Screen](https://github.com/acebadge52/Upgraded-P1S-Screen)** — 可在 Mac、Windows、Linux 或 Raspberry Pi 上執行的 Node.js 伺服器，把舊 iPod Touch、手機或平板變成 Bambu Lab P1S 的 X1C 風格觸控螢幕：在瀏覽器中顯示即時溫度、控制、AMS、鏡頭、SD 卡檔案、列印紀錄與統計；註明 P1 韌體 01.08.02.00 起的授權控制會擋下它的控制指令，並附韌體降級說明。
- **[LayerLight H2D](https://github.com/milugotlost/layerlight-h2d)** — Windows 桌面小工具（README 為繁體中文，以 PowerShell 7 與 .NET Framework 4.8 從原始碼建置），輸入 IP 與存取碼後透過區網顯示 Bambu Lab H2D 的列印狀態、進度、層數與雙噴嘴資訊，畫面上的花瓶動畫隨回報層數長高，另有展示模式。
- **[PrintDesk](https://github.com/socquique/PrintDesk)** — 給 Waveshare ESP32-S3-Touch-LCD-4B 的 ESP-IDF + LVGL 韌體，有復古桌面與兩款可列印外殼：透過本機 MQTT、不經雲端顯示 Bambu Lab 狀態（工作、進度、層數、X2D／H2D 雙噴嘴、AMS 顏色與濕度、風扇、燈光與 HMS 警示），另有 Open-Meteo 天氣與番茄鐘。
- **[Bambu P1S T-Display-S3 Monitor](https://github.com/rhenancardoso/p1s-dash-display)** — 早期階段、唯讀的 Bambu Lab P1S 狀態螢幕，跑在 LilyGO T-Display-S3 上，以原生 ESP-IDF（C++17，三頁 LVGL）撰寫，透過 Bambu 雲端 MQTT 連線；依 README，介面、Wi-Fi／雲端與遙測解析已可建置，但尚未在實機或真實印表機上驗證。
- **[Print Deck](https://github.com/AlexMC/print-deck)** — Stream Deck+ 外掛（MIT，macOS），8-bit 街機風格的 Bambu Lab 印表機面板：一次看兩台印表機、正在列印的列印板、AMS 線材、噴嘴／熱床／機箱溫度與近期曲線、鏡頭，以及完成、失敗或需要處理時的提醒；在區網自動找印表機，不需帳號或雲端，暫停、停止、溫度、速度與風扇控制需要開發者模式。
- **[Bambu Deck (Ulanzi)](https://github.com/LogiC-LC/BambuDeck)** — 給 Windows 與 macOS 上 Ulanzi Deck 的唯讀 Bambu Lab 印表機監看外掛（MIT），有 12 個可自由排列的按鍵，顯示進度、剩餘時間、溫度、層數、任務與連線狀態，可走區網 MQTT 或 Bambu Cloud；README 有中文與英文，外掛介面跟隨 Ulanzi Studio 的語言。
- **[Printer Face](https://github.com/Grolla05/ESP32-Printer-Face)** — 給 Bambu Lab A1 的 ESP32 OLED 表情螢幕（MIT，Arduino C++，README 為葡萄牙文），在 LAN 模式下透過 MQTT/TLS 讀取印表機狀態並隨列印變換表情：斷線時睡覺、噴嘴加熱時冒汗、列印中專注並顯示進度與剩餘時間、完成時開心、失敗時難過；附 LTspice 電路圖與組裝指南。
- **[Print progress on a Tufty 2350](https://github.com/Leafgard/badgeware-deck)** — Pimoroni Tufty 2350 名牌用的 MicroPython App（MIT），以逐漸填滿的小機箱圖示顯示 Bambu 印表機的進度、剩餘時間、層數、溫度與階段，每 10 秒透過 Wi-Fi 讀取自架 Bambuddy 伺服器的狀態 API；Bambuddy 回報錯誤時進度條變紅。
- **[bambu-eink-bridge](https://github.com/linchuanXu/bambu-eink-bridge)** — 零相依的 Python 中繼程式（MIT，README 有中文與英文），訂閱 Bambu 印表機的區網 MQTT，再以精簡的 HTTP JSON 提供狀態給 Xteink X4 墨水屏上的「拓竹打印監控」輕應用，顯示進度、溫度、風扇、線材與 AMS 餘量；唯讀，資料只在你的區網內。
- **[BB-Printer](https://github.com/sabsteef/BB-Printer)** — iOS App（SwiftUI）加自架的 Docker 中繼（Go），在 LAN-only／開發者模式下不用 Bambu 帳號就能在家或外出使用 Bambu Lab H2D，透過 Cloudflare 通道連線：以 go2rtc 看即時鏡頭、AMS 控制與烘乾、上傳檔案與列印、可選擇在 NAS 上用 Bambu Studio 與 OrcaSlicer 切片、瀏覽 MakerWorld、列印紀錄與 ntfy 通知；一個中繼對應一台印表機。
- **[Bambu Retina](https://github.com/EDISON-SCIENCE-CORNER/BAMBU-RETINA)** — 給 Bambu Lab A1 的動畫機器人眼睛：裝在擠出頭列印外殼上的 Waveshare ESP32-S3 1.43 吋圓形 AMOLED 觸控螢幕，透過 Wi-Fi 唯讀連到印表機本機 MQTT 伺服器（不經雲端、從不送出指令），提供待機溫度、加熱、調平與校正步驟、列印進度、剩餘時間與層數、以線材實際顏色顯示的進退料動畫，以及完成／失敗畫面；附 Arduino 韌體、STL／3MF 檔與製作影片。
- **[PrintDeck (kasuken)](https://github.com/kasuken/PrintDeck)** — 原生 Windows 儀表板與工作室 App，直接透過區網連 Bambu Lab 印表機，不需雲端帳號、也不必開著 Bambu Studio：工作與層數進度、鏡頭、列印板縮圖、溫度曲線、風扇通道與 HMS 警示，SD 卡檔案傳輸與 MQTT／FTPS／鏡頭連線檢查，另有離線可用的列印規劃（含材料與電費成本）、線材庫存、列印紀錄與保養提醒；目前為 v0.1.0 Windows x64 預覽版。
- **[TuozhuRD (formerly XIYUANBambu)](https://github.com/o364304975/tuozhu-remote-desktop)** — 給 Waveshare ESP32-P4-WIFI6-Touch-LCD-7B（1024×600）的觸控看板韌體（MIT），顯示 Bambu Lab 印表機的進度、AMS 線材、溫度，相機版另可顯示雲端快照，介面支援簡體中文或英文，並可從 GitHub Releases 自動更新；以 BambuHelper 的 P4 分支為基礎，只做狀態顯示。README 為中文。
- **[P1S Touch Screen](https://github.com/yaturner/p1sTouchScreen-RPI)** — 給接觸控螢幕的 Raspberry Pi 用的 PySide6 介面（MIT），透過 bambulabs_api 以區網模式 MQTT／FTP 控制 Bambu Lab P1S，模擬 P1S 沒有的機上螢幕：主頁、含縮圖的列印檔案、附即時鏡頭的列印監看、4 槽 AMS 線材、移動／溫度控制與設定。
- **[StickS3 Bambu Monitor](https://github.com/ugurozer84/sticks3-bambu-monitor)** — M5Stack StickS3 用的 PlatformIO 韌體，在家用網路上直接連線 Bambu Lab 印表機，可在即時相機與列印狀態畫面（檔名、狀態、噴嘴溫度、進度、剩餘與完成時間）之間切換，印表機出錯時發出警報、列印完成時播放旋律，並用手機設定 Wi-Fi。README 有英文與土耳其文。
- **[PrintIsland](https://github.com/moszer/PrintIsland)** — 原生 macOS 選單列 App（GPL-3.0-or-later，Swift 6，macOS 14 以上），透過 Bambu Cloud 追蹤 Bambu Lab 印表機，在瀏海周圍以動態島風格的浮層顯示即時列印進度（沒有瀏海的 Mac 則是浮動膠囊），附層數、噴嘴與熱床儀表；登入資訊只存在 macOS 鑰匙圈。
- **[PrintCtrl for Linux phones](https://github.com/VoidedKN0X/PrintCtrl-Linux)** — PrintCtrl 配套 App 的原生 GTK4/libadwaita 版本（GPL-3.0，Rust），給 Linux 手機（postmarketOS/Alpine、Phosh）連接自架的 Bambuddy 與 Spoolman 伺服器；只和你的伺服器溝通、從不直接連印表機，也沒有遙測。
- **[3dprinter-dashboard](https://github.com/chrisbeach/3dprinter-dashboard)** — 透過區網 MQTT 讀取 Bambu Lab 印表機的即時壁掛儀表板（Apache-2.0）：經 go2rtc 轉送的機艙相機畫面並疊上工作的 G-code「全息圖」、工作進度與切片設定、附兩小時歷史的加熱器、風扇、AMS 線材、以 Bambu 原文顯示的故障，以及距離底板冷卻可取件的時間；除了請求狀態報告外為唯讀。
- **[bambu-status-panel](https://github.com/mynameisxiaobai/bambu-status-panel)** — 以 ESP32-S3 加 2.4 吋觸控螢幕做的拓竹印表機副屏（MIT）：透過區網 MQTT 直連印表機，以大字顯示溫度、進度與告警，可在螢幕上就地暫停，斷網也能使用。README 為中文。
- **[Print Lab (cellinlab)](https://github.com/cellinlab/bambu-print-lab)** — 在瀏覽器中以 3D 探索 14 款 Bambu Lab 印表機的 App（MIT，WebGL 2）：機器的爆炸圖、線材從料盤到噴嘴的路徑，以及逐層重播的換料過程（例如 H3C 與 H2C）；不需要印表機或帳號，介面為中文。
- **[Bambu TrafficMonitor plugin](https://github.com/GoodStudying/bambu-tm-plugin)** — TrafficMonitor 外掛，透過區網 MQTT 直連（不需拓竹雲帳號）在 Windows 工作列顯示 Bambu Lab 列印進度、剩餘時間與狀態，可輪播多台或鎖定一台；唯讀設計，從不向印表機發送指令；README 為中文。
- **[Printwatch](https://github.com/ander-systems/printwatch)** — 單一容器的自架即時儀表板（MIT，README 為德文），支援 Bambu Lab（A1、A1 mini、P1、X1）與 Klipper／Moonraker 印表機：進度、層數、剩餘時間、溫度、即時鏡頭與列印紀錄，並可在網頁設定頁掃描網路尋找印表機。
- **[Bambu TV](https://github.com/edgardoandresalvaradomartinez-sys/BambuTV)** — Android TV／電視盒 App（README 為西班牙文），在區網 Wi-Fi 內不經拓竹雲端，以全螢幕顯示最多六台 Bambu Lab 印表機：可同時顯示或單台放大輪播，含即時鏡頭與列印狀態；未附授權檔。
- **[Printer for BUSY Bar](https://github.com/fucx/busybar-printer)** — BUSY Bar App（MIT），透過 ha-bambulab 整合與 REST API 從 Home Assistant 讀取 Bambu Lab 印表機狀態，顯示工作名稱、速度模式、剩餘時間、完成時間，以及用目前線材顏色呈現的進度條；與 Bambu Lab 或 Home Assistant 無關。
- **[Bambu Monitor Portal](https://github.com/skyatgit/bambu-monitor-portal)** — 給 Bambu Lab A1 Mini 使用的獨立 ESP8266 韌體（README 為中文），透過區網 MQTT over TLS 在 240×240 ST7789 螢幕上顯示噴嘴與熱床溫度、進度、層數、剩餘時間與 `gcode_state`，並內建強制門戶熱點，可用手機修改 Wi-Fi 與印表機設定；未附授權檔。
- **[X1C monitor for HTC Explorer](https://github.com/maaz1991/bambu-x1c-htc-explorer-monitor)** — 把 2011 年的 HTC Explorer（A310e，CyanogenMod 9）變成 Bambu Lab X1C 狀態螢幕、控制器與即時鏡頭檢視器（MIT）：直接以 TLS MQTT 連線印表機的 Android App、選用的 Python MQTT 與 RTSPS 鏡頭橋接、ADB kiosk 腳本，以及 FreeCAD 設計的桌上支架外殼。
- **[Bambu Scan 6-DoF SpaceMouse bridge](https://github.com/dounix/bambuscan-6dof)** — Windows 注入工具，把 Bambu Scan 接上 3Dconnexion 的 NavLib，讓 SpaceMouse 不經滑鼠模擬、直接在 Bambu Scan 自己的渲染相機上同時進行 6 自由度導覽（環繞、平移與縮放），附一鍵啟動器並可乾淨卸載；只在物件模式下測試過；未附授權檔。
- **[Bambu Plate Checker](https://github.com/Enigma644/BambuPlateChecker)** — Windows App（C#，MIT），透過 Wi-Fi 從 Bambu Lab 印表機的 SD 卡讀取每次列印的第一層（使用區網存取碼；雲端模式也可用），畫出列印平台使用熱圖，協助診斷附著問題並判斷何時該清潔平台；首次執行後會快取各層資料。
- **[Bambu-Vscode](https://github.com/Longg249/bambu_MQTT)** — VS Code 與 Antigravity IDE 擴充套件（README 為越南文，純 Node.js、無相依套件），透過 MQTT 在編輯器狀態列與提示框顯示 Bambu Lab 印表機狀態（進度、層數、剩餘時間、溫度、HMS 錯誤），在家時直接走區網，否則改走 Bambu Cloud；內建 3D 網格檢視器與設定精靈。
- **[Clawprint Server](https://github.com/mthole/clawprint-server)** — Docker 化 Linux 伺服器（Swift，MIT），讓 Bambu Lab H2C 維持純區網模式同時提供原生 iPhone 監控、即時動態、推播警示，以及供瀏覽器與 Home Assistant 使用的共享鏡頭串流。
- **[NozzleCast](https://github.com/hibikipr/NozzleCast)** — 區域網路優先的 Bambuddy iOS／iPadOS 隨行 App（MIT），直接連線至自架 Bambuddy 伺服器，無需任何外部後端。
- **[PlateShelf](https://github.com/Schnuecks/plateshelf)** — 自架 Docker 3D 列印檔案庫（Python，AGPL-3.0），讀取 Bambu Studio、OrcaSlicer、PrusaSlicer 與 Cura 切片檔（板面、列印時間、耗材、成本與 3D 路徑預覽），並可直接從 Bambu Lab、Prusa、Klipper 與 OctoPrint 印表機匯入列印歷史與統計。
- **[BambuMonitorPro](https://github.com/daxiaamu/BambuMonitorPro)** — Android 橫屏觸控面板 App（Android 8.0 以上，無需 Root；README 為中文，未附授權檔），把舊手機或平板變成 Bambu Lab 印表機的區網控制面板：檢視列印進度、調整溫度與風扇、管理 AMS 與記憶卡列印，並支援接入米家／Home Assistant 感測器與前鏡頭喚醒。
- **[bambulab_metrics_exporter](https://github.com/TheBlackBush/bambulab_metrics_exporter)** — 唯讀的 Prometheus exporter（Python，GPL-3.0，Docker），透過區域網路或 Bambu Cloud 讀取印表機狀態，包括溫度、AMS 線材與錯誤，並附現成的 Grafana 儀表板。
- **[itzStats](https://github.com/Wambo-20/itzstats)** — Bambu Lab 印表機的本機列印統計（Go，GPL-3.0；README 為德文）：列印時間、工作數、成功率與估計耗材用量，另有連續紀錄、獎章與年度回顧。可在 Windows 上記錄，或由常駐的 Home Assistant / NAS、Raspberry Pi、舊 Android 手機記錄；不需雲端或帳號。測試版。
- **[BambuStatus](https://github.com/balse64/BambuStatus)** — 以 Rust 與 GTK 4 撰寫的原生監看程式（GPL-3.0），適用 KDE Plasma 與 Wayland 上的 Bambu Lab 印表機：視窗顯示列印進度與溫度，滑鼠移到系統匣圖示可看剩餘時間；介面支援英、德、法、義、西語。
- **[Bambu Monitor (e-ink)](https://github.com/TheFilipcom4607/bambu-monitor)** — 以 CircuitPython 打造的桌上監看器，使用 Waveshare 2.13 吋電子紙與 Seeed XIAO ESP32-S3，讀取印表機的區網 MQTT（不經雲端），顯示狀態、進度、剩餘時間、層數、溫度與目前使用的 AMS 槽位；未附授權檔。
- **[Bambu Status](https://github.com/Tiwas/bambu-status)** — 輕量的 Windows 原生系統匣監看程式（Rust + Win32 + Direct2D，MIT），可透過區網或雲端顯示一台或多台 Bambu Lab 印表機的即時狀態，不必開著 Bambu Studio。
- **[3DPrintAccess](https://github.com/behofer/3DPrintAccess)** — 非官方 Windows App（Python，早期開發，德文與英文），讓視障使用者以螢幕閱讀器操作 Bambu Lab 印表機：朗讀狀態變化與印表機訊息、暫停或取消列印、用 Bambu Studio 設定檔切片 STL/3MF 並送出列印；控制印表機需開啟開發者模式。
- **[BambuLab-Discord-RPC](https://github.com/SimeonYTRoot/BambuLab-Discord-RPC)** — Python 腳本（GPL-3.0），把目前的 Bambu Lab 列印工作名稱與進度顯示為 Discord Rich Presence 狀態。
- **[Thingport](https://github.com/Thingport/Thingport)** — 自架 Docker 的 3D 列印模型庫（TypeScript，AGPL-3.0），可從 MakerWorld 匯入模型及其列印設定檔、持續同步 MakerWorld 收藏集、將 3MF 檔轉成適合 Bambu Studio、OrcaSlicer 等切片軟體的副本並開啟，也能把自己的模型發佈到 MakerWorld。
- **[Capa](https://github.com/marxo983/bambu-widget-mac)** — 原生 macOS 選單列 App 與桌面小工具（GPL-3.0），透過區網顯示 Bambu Lab 印表機的列印進度、剩餘時間與定時鏡頭截圖。
- **[Spark Printer](https://github.com/sparkoslab/spark-printer)** — 在本機執行的網頁應用（MIT，只需 Python），在關閉雲端的情況下監看與操控 Bambu Lab 印表機：即時鏡頭、進度、溫度、AMS 料盤、暫停／繼續、速度、風扇與燈光，另有透過智慧插座斷電的火災監控，以及處理 AMS 誤判卡料的防護；內建示範印表機。
- **[ESP32 Bambu Printer Monitor](https://github.com/alessandrohalabi113-dotcom/ESP32-Bambu-Printer-Monitor)** — ESP32-S3 觸控螢幕桌上監看器（MIT），透過自家 Wi-Fi 顯示 Bambu Lab P2S 與 A1 的狀態，例如進度與剩餘時間，附製作、設定與疑難排解文件。

## 橋接與 AI 代理

- **[OctoPrint-OctoEverywhere](https://github.com/QuinnDamerell/OctoPrint-OctoEverywhere)** — 支援 Bambu 的遠端存取。
- **[OctoPrint-BambuPrinter](https://github.com/jneilliii/OctoPrint-BambuPrinter)** — 連接 Bambu Lab 印表機的 OctoPrint 外掛。
- **[bambu-printer-mcp](https://github.com/DMontgomery40/bambu-printer-mcp)** — Bambu 的 MCP server。
- **[bambu-mcp](https://github.com/griches/bambu-mcp)** — 多機控制 MCP server。
- **[bambu](https://github.com/voska/bambu)** — 從終端機切片、預檢、送印與監看的區網 CLI，適合 AI 代理。
- **[Kiln](https://github.com/codeofaxel/Kiln)** — 讓 AI 代理設計、切片並在 Bambu 等印表機列印的 MCP server。
- **[bamboozle](https://github.com/nxmxbbd/bamboozle)** — 僅用區網的 Apple Home 橋接，在 HomeKit 顯示 Bambu 印表機的進度、狀態與鏡頭，不需 Home Assistant 或 Homebridge。
- **[printshop-mcp](https://github.com/FireBall1725/printshop-mcp)** — Bambuddy 與 Spoolman 的 MCP 伺服器，讓 AI 代理查線材庫存、送出已切片 3MF 並追蹤列印。
- **[bambustudio-mcp](https://github.com/subhashdasyam/bambustudio-mcp)** — Bambu Studio 切片軟體的 MCP 伺服器，可從 Claude Code 或 Codex 檢視零件、設定已存的 3MF 專案並比較切片結果。
- **[bambu-sentinel-mcp](https://github.com/selcukgk29/bambu-sentinel-mcp)** — 僅用區網的 Bambu MCP 伺服器，提供即時控制、依線材分配多台印表機的列印佇列與列印監看。
- **[Bambu Lab printer pane for Claude Code](https://github.com/artemnovichkov/claude-code-bambu-lab)** — 非官方 Claude Code 外掛，在對話旁顯示 Bambu 印表機：列印設定、進度、溫度、AMS 線材、HMS 錯誤與列印板縮圖，並有燈光、暫停、繼續、停止與跳過物件按鈕；狀態來自 Bambu 雲端，僅支援 macOS。
- **[Bambu Studio Advisor MCP](https://github.com/JohanRouyer/BambuStudio-Advisor-MCP)** — 本機 MCP 伺服器，讓 Claude 分析 STL 或 3MF、用 Bambu Studio 引擎切出多種版本、比較時間與重量，最後交出可直接開啟的 .3mf 專案。
- **[Slicewise](https://github.com/gjlmotea/slicewise-mcp)** — 處理 Bambu Studio 設定檔與切片的 MCP 伺服器：攤平設定檔繼承，讓 CLI 切片結果和 GUI 一致，稽核哪些覆寫真的生效，並在切片前檢查可列印性；不控制印表機。
- **[Bambu Connect CLI](https://github.com/LockeAG/bambu-connect-cli)** — 給腳本與 AI 代理用的 Rust 命令列工具：尋找區網印表機、檢查切片好的 `.gcode.3mf`，再交給官方 Bambu Connect 匯入，由你確認列印；不儲存拓竹帳號憑證，也不更改印表機模式。已失效（404，檢查日期 2026-11-24）。
- **[bambu-mcp (smarthomeaf)](https://github.com/smarthomeaf/bambu-mcp)** — 自架的 Bambu Lab 印表機 MCP 伺服器，狀態、AMS 與鏡頭優先從 Home Assistant 的 ha-bambulab 整合讀取，上傳與列印指令則直接走區網（MQTT、FTPS、RTSPS）；支援多台印表機，任何實體動作都先預覽再確認、溫度有上限，每次列印前會做預檢；在 X1C 上測試。
- **[bambu-studio-mcp](https://github.com/alexnodeland/bambu-studio-mcp)** — 非官方 CLI 與 MCP 伺服器，可在 macOS 上操作 Bambu Studio：開啟、切片、預覽與傳送底板，並讀取印表機狀態與鏡頭。
- **[MakerWorld MCP V2](https://github.com/JohnnyTheTank/makerworld-mpc-v2)** — 非官方的 MakerWorld MCP 伺服器，讓 Claude、Cursor 或 VS Code 搜尋模型、比較列印設定檔、閱讀評分與留言、下載 3MF 檔案並管理自己的收藏。
- **[PrinterLink](https://github.com/JeremyPappas/printerlink)** — macOS 背景服務，以唯讀區網連線監看每台 Bambu Lab 印表機（狀態、工作、溫度、AMS、以白話說明的 HMS 錯誤），並提供給 Claude Desktop 與 Claude Code 的 MCP 伺服器；暫停、繼續、停止、速度與燈光等指令必須在 Mac 上點選確認對話框後才會送出，也能輸出狀態 `.md`／`.json` 檔。
- **[3d-printing-skills](https://github.com/himanshusaleria/3d-printing-skills)** — 六個為 Bambu Lab 印表機與 Bambu Studio 打造的 Claude Code 技能，來自真實列印紀錄：依照片與實際 G-code 診斷列印問題、列印前檢查模型、以 Bambu Studio 命令列搭配正確預設切片、可列印設計規則，以及列印日誌；已在搭配 AMS Lite 的 A1 上測試。
- **[CyberBrick Hardware Library](https://github.com/will-17173/cyberbrick-hardware-library)** — 獨立維護的 Agent Skill，協助在遙控模型、列印支架與外殼中使用 Bambu Lab CyberBrick 零件：含 36 筆的零件索引，以及指向官方 CAD 與規格的來源指南。
- **[PrintWarden](https://github.com/JMHManagement/printwarden)** — 在自家網路執行的自架控制器（MIT），適用 Bambu Lab A1 與 P1S：以 PIN 保護的網頁儀表板，附鏡頭與 3D 刀具路徑檢視；失敗監看（可選的 Obico 偵測器加上 Claude 檢視鏡頭）只會暫停、絕不取消失敗的列印；Claude 連接器可查看、暫停，或把模型連結切片後開始列印；另有線材追蹤、紀錄與縮時。
- **[OwO Print](https://github.com/OwO-Workshop/owo-print)** — Apache-2.0 授權、僅限區網的印表機控制工具，給 Apple Silicon Mac 使用，針對處於 LAN Only + 開發者模式的 Bambu Lab H2C：TLS 上的 MQTT 用戶端與 FTPS 上傳器、透過 OrcaSlicer／Bambu Studio 命令列的無介面切片、即時鏡頭與遙測 WebView，以及給程式碼代理的 MCP 伺服器；只接受私有網段位址。已失效（404，檢查日期 2026-12-15）。
- **[Bambu Lab Wiki MCP](https://github.com/Sh0oya/bambu-lab-mcp)** — 非官方 MCP 伺服器，讓 Claude、Cursor、VS Code 等助手搜尋並閱讀公開的 Bambu Lab Wiki，支援 Wiki 的各種語言（疑難排解、保養、任何格式的 HMS 錯誤碼、AMS、線材、Bambu Studio 與 Handy），以乾淨的 Markdown 逐段或分段回傳並附來源頁面連結；不需帳號、API 金鑰或印表機。
- **[bambu-retarget](https://github.com/pedro-angel/bambu-retarget)** — Claude Code 外掛，含三個代理與 Python 工具，把多零件、多列印板的 Bambu Studio 3MF 轉成給搭配 AMS 的 A1 的單一列印板已切片專案：逐物件列印、每個顏色交界只換一次料、不用擦料塔，可改層高、縮放到目標組裝高度並恢復接合間隙，再用 Bambu Studio CLI 切片並檢查 G-code。
- **[makerworld-listing](https://github.com/jessicaengel451/makerworld-listing-skill)** — Claude Code 技能加一般 Python 腳本（MIT），準備完整的 MakerWorld 上架資料：建立並切片 MakerWorld 要求的 Bambu Studio `.3mf`、依上傳順序產生尺寸正確的封面與圖片、模糊照片上可辨識身分的文字並移除 EXIF、加入 Blender 算圖、撰寫上架文字，並做出可複製貼上的本機上傳表單鏡像；不會替你上傳。
- **[P1S 3D Studio](https://github.com/Gray-0715/p1s-3d-studio)** — 給 AI 程式代理使用的工具組（透過 `AGENTS.md`／`GEMINI.md`），從一句英文描述、標誌或 STL 一路做到在 Bambu Lab P1S（0.4 mm 噴嘴、4 色 AMS）上印出成品：代理撰寫 CAD 程式或轉換圖片、驗證模型並產生四個角度的預覽，經你同意後切片並透過 Wi-Fi 傳到印表機。
- **[Bambu Studio CLI skill for Claude Code](https://github.com/ILikhacheva/claude-skill-bambu-studio)** — 非官方的 Claude Code skill 與外掛（MIT），在背景用你已安裝的 Bambu Studio 切片 STL／3MF，回報列印時間、各料槽克數、是否需要支撐與零件是否放得進你的印表機；因為 CLI 在好幾種錯誤結果下仍回報「Success.」，每次切片都會先經過驗收檢查。
- **[FlashForge Creator 5 × Bambu Studio](https://github.com/jhicken/flashforge-bambu-bridge)** — 橋接工具（AGPL-3.0，支援 macOS 與 Windows），讓你從 MakerWorld 在 Bambu Studio 開啟模型，再送到 FlashForge Creator 5 列印：提供機器、製程與線材預設、上傳並列印、仿 Bambu 風格的裝置分頁（即時鏡頭、溫度、控制與 4 槽料站），並在每次列印前確認哪個噴頭印哪個顏色。
- **[Bambu Studio Slicer MCP](https://github.com/Raff-dev/bambu-studio-slicer-mcp)** — macOS 上給 Bambu Studio 命令列用的本機 MCP 伺服器：可問 AI 助手模型會用多少線材、比較設定、排版並檢視擠出路徑；不需連線印表機或登入拓竹帳號；未附授權檔。
- **[bambustudio-mcp](https://github.com/SrijanCherupally/bambustudio-mcp)** — MCP 伺服器（MIT，44 個工具），讓 Claude 或任何 MCP 用戶端不開 Bambu Studio 介面就能匯入、擺放、上色、設定、切片並列印：使用無介面 Bambu Studio 命令列並直接編輯 .3mf，印表機則透過區網 MQTT、FTPS 與鏡頭快照控制。
- **[Bambu Cloud MCP](https://github.com/abdel-darwish-27/bambu-cloud-mcp)** — 讓印表機維持一般雲端模式的 MCP 伺服器（Bambu Handy 照常可用，不需開發者模式或擷取金鑰），透過拓竹自家網路外掛送出列印：MakerWorld 搜尋與下載、以自己的預設切片、底板預覽、懸垂檢查與鏡頭靜態影像；雲端模式下無法暫停／停止。
- **[Bambu A1 / A1 mini Print Prep](https://github.com/ashishgoyal1018/bambu-a1-print-prep)** — Claude 技能與 Claude Code 外掛（MIT），為 Bambu Lab A1 mini 與 A1 準備、切片並在列印前檢查下載來的模型；規則來自實際失敗或浪費線材的列印，讓 Claude 在交出檔案前先逐一檢查。
- **[bambu-printing (agent skill)](https://github.com/schuettc/bambu-printing)** — 用於 Bambu Lab A1 設定、唯讀監控與經驗證之 Bambu Studio 專案的 Agent Skill，可在 Claude Code 或其他助理中使用，也可直接執行其腳本；只有操作者本人能送出列印；未附授權檔。
- **[slice-master](https://github.com/piggypser-lgtm/slice-master)** — AI 技能（MIT，README 為中文），把你用一句話描述的列印需求轉成參數方案，經你確認後在背景呼叫本機 Bambu Studio 切片，支援可變層高、接縫繪製與多盤工程，交付可編輯的 3MF 與每盤 G-code。
- **[Photo to Bambu](https://github.com/sofice98/photo-to-bambu)** — Windows 版 Codex 技能（README 為簡體中文），從一張或多張參考照片建模：由 Codex 解讀圖片並建構幾何，Sculta MCP 伺服器負責檢查與預覽模型，最後由 Bambu Studio 匯出彩色 3MF 並驗證可以切片。
- **[bambu-color-partition](https://github.com/luyu-buce/bambu-color-partition-public)** — Codex 技能（MIT，README 為簡體中文，非官方），用來規劃公仔模型的分件與分色並核對組裝，附只用標準函式庫的 Python 腳本，讀取 Bambu Studio 3MF 專案與 G-code，核對列印組件並回報每個零件實際分配到的顏色。
- **[BamBuild（原 bam-agent）](https://github.com/dfrysinger/bambuild)** — 面向 AI 代理的命令列工具（`agentctl`，Python，MIT），透過 macOS 官方簽章版 Bambu Studio 控制 Bambu Lab 列印機（無需開啟開發者模式），並提供唯讀雲端狀態查詢。
- **[Bambu Studio MCP](https://github.com/SUKING-96/bambu-studio-mcp)** — 非官方 Windows 本機 Bambu Studio MCP 伺服器（Python，AGPL-3.0），可檢視 `.3mf` 設定、追蹤覆寫來源並比對切片路徑。
- **[Panda Panda Panda](https://github.com/mvanhorn/panda-panda-panda)** — 面向 Bambu Lab 多色 3D 列印的 prompt-to-print 工具組（Python，MIT），內含 HueForge 浮雕管線、確定性 `.3mf`／CAD／切片檢查閘門，以及適用於 Claude Code 與 Codex 的 AI 代理技能。
- **[Homebridge Bambu Lab](https://github.com/trinityhades/homebridge-bambu-lab)** — Homebridge 外掛（TypeScript，Apache-2.0），透過本機 MQTT 把一台或多台 Bambu Lab 印表機加入 Apple「家庭」：機箱燈、可選的暫停／繼續開關、列印速度滑桿，以及支援 HomeKit 安全錄影的鏡頭。
- **[Bambu Lab MCP Server (synman)](https://github.com/synman/bambu-mcp)** — 以 bambu-printer-manager 為基礎的 MCP 伺服器（Python，未附授權檔），讓 AI 代理透過區網監看與控制 Bambu Lab 印表機，同一個程序也提供 REST API 與即時鏡頭串流；會改變狀態的工具必須帶有明確的使用者許可才會執行。
- **[Bambu Studio connector for Claude](https://github.com/Gurkenglas1/bambu-studio-connector)** — 非官方的本機 MCP 伺服器（Python，MIT，測試版），讓 Claude 用你自己的 Bambu Studio 切片 3D 模型、查看 Bambu Lab 印表機狀態，並在你允許時開始列印。
- **[bambu-3mf (Claude Code skill)](https://github.com/woolimi/bambu-3mf)** — Claude Code 技能，把 STL 零件轉成可直接列印的 Bambu Studio `.3mf` 專案，適用各款 Bambu Lab 印表機：依每個零件選擇設定，並以 Bambu Studio 本身的命令列寫入、檢查與切片，附上列印時間、重量與成本。
- **[pi-3d-printing](https://github.com/mitsuhiko/pi-3d-printing)** — Pi Roam 外掛，讓使用者與 AI 代理共用參數化 OpenSCAD 模型（即時 3D 檢視與滑桿），用 Bambu Studio 為專案中的印表機切片並查看印表機即時狀態；目前僅支援 macOS，且大多未經測試。

## 閉源／商業（對照用）

- **[Bambu Handy](https://bambulab.com/en/download)** — 官方手機 App。
- **[MakerWorld](https://makerworld.com)** — 官方模型平台。
- **[Printer Tools](https://printertools.app/)** — 適用於 iOS、iPadOS、macOS、watchOS 與 Android 的閉源儀表板 App，可監看 Bambu Lab 及其他品牌 3D 印表機：即時列印狀態（層數、剩餘時間、溫度）、即時鏡頭、可將 G-code 或 3MF 送去列印的檔案管理員，並支援同時管理多台印表機。
- **[SliceDock](https://slicedock.com/3mf-to-stl/)** — 免費、在瀏覽器本機執行的 3D 列印前處理工具（閉源；免上傳檔案、免註冊）：可將 MakerWorld 與 Bambu Studio 的多零件 3MF 拆成 STL／ZIP、為 Bambu Studio 2.7+ 解碼 Draco GLB 並修正公釐比例與 Z 軸朝上、估算 AMS 線材與換色沖洗成本，以及依 180 mm 或 256 mm 列印床切分 Gridfinity 底板。
- **[DESIGN:OS 3D Blender](https://github.com/jangtrinh/design-os-3d-blender)** — 給 Blender 5.2 用的免費 MCP 伺服器與代理技能，讓程式代理以公釐為單位建模、算圖並檢查可列印零件：附 3D 列印檢查（流形幾何、壁厚、尺寸範圍）、匯出 STL 與 glTF，以及一支為 Bambu Lab H3C 成型空間準備並擺放零件的腳本。以 PolyForm Shield 1.0.0 公開原始碼（source-available），並非開源。
- **[SVGtoFab](https://svgtofab.com/)** — 閉源的瀏覽器工具，用來準備要在 Bambu Studio 多色列印的 SVG 圖稿：匯出前會展開筆畫、去除顏色之間的重疊、依噴嘴尺寸檢查過細的字樣並分配線材槽。單色 STL 與 DXF 匯出免費；多色 3MF 匯出需按檔付費。
- **[GridfinityTool](https://gridfinitytool.com)** — 閉源的瀏覽器工具，可產生 Gridfinity 收納盒與底板，將過大的底板以燕尾榫切割成適合 Bambu Lab A1 mini（180 mm）和 P1S／X1C（256 mm）列印平台的大小，並匯出 STL 與多板 3MF 檔案。
- **[PlotBed Studio](https://plot.deepfundai.com/)** — 閉源的瀏覽器工具，可將 SVG 與 Hershey 單線文字轉成筆繪 G-code（關閉加熱與出料），提供多款 Bambu Lab 機型的預設值，並檢查印表機上不應繪圖的區域。
- **[AI3DMesh](https://ai3dmesh.com/3mf-to-stl)** — 閉源且部分功能需付費的瀏覽器工具，可將 MakerWorld 與 Bambu Studio 的 3MF 檔轉成 STL；瀏覽器預覽免費，登入後有 2 次免費匯出額度，之後的匯出方案每包 19 美元起。

## 相關列表

- [neardws/awesome-bambu](https://github.com/neardws/awesome-bambu) — 較早的小型清單。
- [Awesome](https://github.com/sindresorhus/awesome)

## 貢獻

歡迎開 PR 或 issue。每條一行、需開源且切題、直接連到倉庫、不放星數。閉源／商業只放對照區。

完整規則見 [CONTRIBUTING.md](CONTRIBUTING.md)，也可以用 issue 表單[推薦專案](https://github.com/hypery11/awesome-bambu-lab/issues/new?template=suggest-project.yml)。

## 授權

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

在法律允許範圍內，貢獻者放棄本作品的所有著作權。
