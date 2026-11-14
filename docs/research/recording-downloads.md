# 錄影後製與下載工具研究指南

查核日期：2026-10-10。此頁是官方文件、版本與原始碼審閱紀錄，尚未在使用者的 Windows、Mac 或 Linux 實機執行驗收。
版本與功能是當日快照。推薦前重新核對下載頁、授權、平台與外掛相容版本。

## 目錄

- [選擇原則](#選擇原則)
- [錄影後製需求對照](#錄影後製需求對照)
- [錄影工具的關鍵界線](#錄影工具的關鍵界線)
- [下載工具](#下載工具)
- [社群影音下載外掛](#社群影音下載外掛)
- [社群下載驗證紀錄](#社群下載驗證紀錄)
- [Varia 繁中查核與改善](#varia-繁中查核與改善)
- [五分鐘驗收](#五分鐘驗收)
- [官方來源與排除項目](#官方來源與排除項目)

## 選擇原則

- 需要錄完自動縮放、字幕與後續自行擴充：先試 OpenScreen 現維護線。
- 需要完全本機刪靜音：Auto-Editor 是流程元件，可搭配錄影工具，不當成完整螢幕錄影編輯器。
- 需要穩定繁體字幕：確認辨識、簡繁轉換與字幕輸出三個環節，繁中介面不等於繁體辨識結果。
- 下載工具優先 Varia 的現成功能。Mac 重視原生可用版本時可比較 Gopeed，另核對影片外掛版本。
- 現有產品少一個小功能時先修上游或加處理步驟，避免重新建立同類產品。

## 錄影後製需求對照

| 工具 | 授權／近期版本 | 剪掉多餘內容 | 自動縮放 | 中文字幕／主要缺口 |
| --- | --- | --- | --- | --- |
| [OpenScreen 現維護線](https://github.com/getopenscreen/openscreen) | MIT，v2.0.0，2026-10-03 | Smart cuts 需 LLM，刪逐字稿是互動剪輯 | 依自行錄影取得的游標點擊資料 | 本機 Whisper 中文，未找到固定繁體設定，無 SRT／VTT |
| [Recordly](https://github.com/webadderallorg/Recordly) | AGPL-3.0，另有品牌條款，v1.4.0，2026-09-08 | 已確認手動 timeline 剪輯，未證實語意自動剪輯 | 游標活動建議縮放 | 本機字幕，可輸出 SRT／VTT，固定繁體轉換未確認 |
| [Auto-Editor](https://github.com/WyattBlue/auto-editor) | Unlicense，31.7.2，2026-10-03 | CLI 依音訊門檻刪靜音 | 不是游標追蹤縮放 | 不當成現成繁中字幕工具 |
| [Flowtake](https://github.com/JNX03/Flowtake) | MIT，v1.7.2，2026-09-12 | 已確認 trim／split | 游標驅動 zoom／pan | 已查語言下拉選單無中文，不宣稱現成繁中字幕 |
| [OpenCC](https://github.com/BYVoid/OpenCC) | Apache-2.0，中文轉換引擎 | 無影片剪輯 | 無 | 離線簡轉繁與台灣詞彙轉換，不能修正語音辨識誤字 |

## 錄影工具的關鍵界線

OpenScreen 使用 `getopenscreen/openscreen`，原作者的 `siddharthvaddem/openscreen` 已封存，勿把舊庫當現維護線。
它的自動縮放讀取錄影旁的 `.cursor.json`。可匯入 MP4 剪輯與產字幕，但沒有同樣的游標資料就沒有相同的自動縮放能力。
游標只是停著指向某處而沒有點擊，也不會自然產生該次自動縮放。

本機 Whisper 轉錄、字幕燒錄與逐字稿刪除可免費使用。刪除選取文字或靜音會剪影片，仍是使用者操作。
Smart cuts 會讓外部 LLM 決定裁切，需自選供應者，API 可能收費。不要將它寫成完全離線免費的自動剪輯。
本機 MCP 可供既有 AI agent 操作，CLI 可錄影、字幕與匯出。兩者已在 v2 公開，不需要 GUI 自動化；CLI 仍需桌面／display session，Linux 錄影選擇器也可能要求操作，不能當成完全無人值守。
Silero VAD 在辨識流程跳過靜音，不等於輸出影片已自動刪除所有靜音。

固定繁體輸出的建議補法是轉錄後接 OpenCC，保留字幕時間碼，再燒錄或匯出。
OpenCC 可轉換字形與地區詞彙，專有名詞、台灣口音誤辨與字幕斷句仍需另外校對。
需交課程平台的 SRT／VTT 時，OpenScreen 尚須補輸出功能，Recordly 已有字幕 sidecar 路徑。
Recordly 的舊 fork 可能仍標 MIT，查現在 upstream 的 AGPL 與品牌條款，勿混用授權描述。

## 下載工具

| 工具 | 免費與授權 | 已確認用途／平台 | 更新與選擇條件 |
| --- | --- | --- | --- |
| [Varia](https://github.com/giantpinkrobots/varia) | 免費，MPL-2.0 | aria2＋yt-dlp，檔案、種子與影音下載，Windows／Linux；Mac Intel／ARM 為實驗版 | v2026.8.5-1，2026-08-23；`next` 於 2026-10-03 有程式更新 |
| [Gopeed](https://github.com/GopeedLab/gopeed) | 免費，GPL-3.0 | Mac／Windows／Linux 多連線下載，可裝影片外掛 | 穩定版 v1.9.3，2026-03-18；新 YouTube 外掛要求 2.0 |

Gopeed 2.0.0-beta.3 發布於 2026-09-18 UTC，台灣日期為 09-19。把測試版與穩定版分開列。
[monkeyWie 的 YouTube 外掛](https://github.com/monkeyWie/gopeed-extension-youtube) 現版本要求 Gopeed 2.0，勿用舊商店摘要推論 1.9.3 相容。
外掛 `package.json` 標示 ISC，與 Gopeed 本體 GPL-3.0 分開記錄。外掛相容性仍須實際下載影片驗收。

## 社群影音下載外掛

2026-11-14 查核商店、官方文件及安裝包。各工具已確認的安裝與下載範圍見[驗證紀錄](#社群下載驗證紀錄)。

| 需求 | 先試 | 安裝與免費範圍 |
| --- | --- | --- |
| YouTube 影片、Shorts、音訊 | **Video Downloader Legal** | [Firefox 外掛商店](https://addons.mozilla.org/en-US/firefox/addon/video-downloader-legal/)。免費開源，無須安裝桌面程式。需要所有網站的存取權。部分影片會改用即時錄製，介面有簡中。 |
| YouTube 的另一個 Firefox 選項 | **Video DownloadHelper** | [Firefox 外掛商店](https://addons.mozilla.org/en-US/firefox/addon/video-downloadhelper/)。單一媒體檔不限次數，需重組的串流安裝後可免費下載 3 次，之後每 2 小時 1 次。V10 可直接使用，Chrome 版不支援 YouTube。[免費額度](https://help.downloadhelper.net/article/29-non-premium-restrictions) · [瀏覽器差異](https://help.downloadhelper.net/article/9-q-a) |
| Facebook 動態消息影片、Reels | **Video Downloader for Facebook（phamhoa）** | [Chrome 安裝](https://chromewebstore.google.com/detail/video-downloader-for-face/hhakiinbnbpffdhegefcdaoiiacincog)。滑鼠移到影片上，再按下載儲存含聲音的 MP4。商店標示免費，檢查安裝包 0.2.1 未見計次或付費程式。介面無繁中。 |
| Facebook 需要繁中介面，或要下載 Watch | **Facebook Video Downloader（SortFeed）** | [Chrome 安裝](https://chromewebstore.google.com/detail/facebook-video-downloader/pecoipmnplfbbdaoohemjkobbhgdbhnm)。每天免費 5 次，以台灣時間早上 8 點為換日點。相簿批次與 HD／SD 選擇見[官方付費方案](https://sortfeed.app/pricing/facebook-video-downloader/)。 |
| Instagram 照片、影片、輪播、Reels、限動 | **Media Resources Enhancer / Instagram Downloader** | [Chrome 安裝](https://chromewebstore.google.com/detail/media-resources-enhancer/oejjpeobjicdpgaijialfpfcbdnanajk) · [Firefox 安裝](https://addons.mozilla.org/en-US/firefox/addon/ins-downloader/)。同一款免費 MIT 外掛，切到貼文或影片找下載按鈕。Reels 與限動先各測一則。Chrome 版介面列英文。 |
| 用同一款外掛下載三站影片 | **Youwee** | [桌面程式與外掛下載](https://github.com/vanloctech/youwee/releases/latest)。先安裝並開啟桌面程式，Chrome／Edge 從 GitHub 下載 ZIP 並解壓，開啟瀏覽器擴充功能的開發人員模式後載入資料夾。Firefox 開啟簽章 XPI 安裝。[官方安裝步驟](https://github.com/vanloctech/youwee/blob/v0.21.0/docs/browser-extension.md) |
| 命令列下載影片 | **yt-dlp** | [官方下載](https://github.com/yt-dlp/yt-dlp/releases/latest)。可試三個平台的個別影片連結。完整 YouTube 支援需 JavaScript 執行環境及 yt-dlp-ejs，合併分開傳送的影音需 FFmpeg。[依賴與安裝](https://github.com/yt-dlp/yt-dlp#dependencies) |

備份自己發布的內容，可直接用 [YouTube 工作室／Google 匯出](https://support.google.com/youtube/answer/56100?hl=zh-Hant) 或 [Meta 帳號管理中心](https://about.fb.com/news/2023/10/manage-your-information-across-apps/)。試用外掛時，挑一則自己有權下載的影片，存檔後確認有畫面及聲音。

## 社群下載驗證紀錄

測試於 2026-11-14 在 Linux x86_64 與全新瀏覽器設定檔執行。控制環境使用自製 2 秒 H.264／AAC MP4，下載後核對 SHA-256 並以 FFmpeg 完整解碼影音。三站的正式頁面檔案下載尚未驗證。

| 工具與版本 | 已驗證 | 仍需驗證 |
| --- | --- | --- |
| Video Downloader Legal 1.6.8 | 官方簽章套件在 Firefox 160.0 安裝並啟用。從本機測試頁偵測媒體並下載，MP4 與原始檔相同。從 Blender 官方 YouTube 影片讀到 31 個可選格式。 | YouTube 的實際下載、Shorts 與錄製備援。 |
| Video DownloadHelper 10.7.1.2 | 官方簽章套件在 Firefox 160.0 安裝並啟用。 | YouTube 實際下載。 |
| Instagram Downloader 2.5.0 | 官方簽章套件在 Firefox 160.0 安裝並啟用。在本機模擬貼文按下外掛注入的下載鈕，MP4 與原始檔相同。亦查核 Chrome 2.5.0 安裝包。 | Instagram 正式貼文、Reels、限動及 Chrome 實際下載。 |
| Facebook 外掛（phamhoa 0.2.1、SortFeed 1.10.31.0） | 查核 Chrome 正式安裝包。執行 SortFeed 的額度程式，確認第 1 至 5 次可用、第 6 次遭擋。phamhoa 安裝包未見此類計次或付費程式，並以模擬資料確認 HD 優先、SD 備援和拒絕非 Facebook CDN。 | 測試環境的 Chromium 無法啟動，Chrome 安裝及實際下載待測。 |
| Youwee 0.21.0 | Firefox 簽章外掛安裝並啟用。Chrome ZIP 與 Linux AppImage 已取得。 | Linux AppImage 解包成功，但容器無法啟動 GTK。外掛呼叫桌面程式後的下載流程待驗。 |
| yt-dlp 2026.10.26 | 本機 MP4、HLS、W3C 公開 [Sintel 測試影片](https://www.w3.org/2010/05/video/mediaevents.html)均下載成功，輸出均可完整解碼。YouTube、Facebook 影片與 Reels、Instagram Reels 皆讀到可用格式。 | 三站只擷取格式資訊，未下載正式頁面的媒體檔。 |

重查 yt-dlp 時，先用 `--list-formats` 讀取格式，再用自己有權下載的影片網址驗收輸出。用 `ffmpeg -v error -xerror -i 下載檔.mp4 -f null -` 檢查整段影音能否解碼。

## Varia 繁中查核與改善

Varia 已有繁體中文，不要建立重複的繁中產品。`po/zh_TW.po` 在 `next` 與穩定版的檔案 SHA 相同。
本次統計目錄共 194 個訊息：125 個非 fuzzy 已翻譯、26 個 fuzzy、43 個空白。
125／194＝64.4% 是這份目錄可編譯的已譯比例，不是整個目前介面的完整度。
POT 落後程式，新增或變動字串可能未被目錄涵蓋，不能把既有 PO 統計當成全產品 coverage。
`zh_TW` 已列入 `po/LINGUAS`，建置的 `msgfmt` 不使用 fuzzy 翻譯。

Windows／Mac 可先將系統偏好語言設為繁體中文並重新啟動 Varia，檢查實際顯示。未驗證特定的應用程式語言切換選項或各安裝包語系行為，不自行杜撰設定路徑。
Linux 可嘗試 `LANGUAGE=zh_TW varia`，不同套件與桌面環境的結果尚未實測。
翻譯入口：[Varia 繁中 Weblate](https://hosted.weblate.org/projects/varia/varia/zh_Hant/)。
上游 [CONTRIBUTING.md](https://github.com/giantpinkrobots/varia/blob/next/CONTRIBUTING.md) 不接受 AI 生成翻譯、PR 描述與留言。
此次只記錄缺口，沒有翻譯或送 PR。後續由人工更新 POT、處理 fuzzy 與空白，再驗證實際介面。

## 五分鐘驗收

1. 用候選工具錄製一分鐘示範：三次點擊、兩秒停頓、中文解說與一個專有名詞。
2. 錄完檢查自動縮放是否跟到點擊，並匯入一個普通 MP4 比較是否缺游標資料。
3. 檢查停頓被刪除的操作是手動、音量規則還是 LLM，確認輸出保留有用的無聲操作。
4. 生成中文字幕，檢查繁體、專有名詞、斷句與裁切後的同步，輸出十秒確認燒錄或 SRT／VTT。
5. 下載工具用可下載的測試檔檢查暫停續傳，再測影片與繁中畫面，記錄 OS、CPU 架構、包版本與外掛版本。

這是初步篩選，長錄影、不同音量、批次匯出與平台特殊問題另做驗收。只完成源碼審閱時寫「已查核」，不寫「已實測」。

## 官方來源與排除項目

- OpenScreen：[v2.0.0](https://github.com/getopenscreen/openscreen/releases/tag/v2.0.0)、[下載](https://github.com/getopenscreen/openscreen/releases)、[自動縮放](https://getopenscreen.com/features/auto-zoom/)、[字幕](https://getopenscreen.com/docs/captions/)、[AI／MCP](https://getopenscreen.com/docs/ai-editing/)、[CLI](https://getopenscreen.com/docs/cli/)。
- OpenScreen 中文字幕：[v2 語言代碼](https://github.com/getopenscreen/openscreen/blob/v2.0.0/src/lib/ai-edition/transcription/languageLabels.ts)、[Whisper 呼叫](https://github.com/getopenscreen/openscreen/blob/v2.0.0/electron/stt/whisperServer.ts)。
- Recordly：[下載](https://github.com/webadderallorg/Recordly/releases)、[授權與品牌條款](https://github.com/webadderallorg/Recordly/blob/main/LICENSE.md)、[字幕輸出原始碼](https://github.com/webadderallorg/Recordly/blob/v1.4.0/electron/ipc/register/exportCaptionSidecars.ts)。
- Auto-Editor：[31.7.2](https://github.com/WyattBlue/auto-editor/releases/tag/31.7.2)、[使用文件](https://auto-editor.com/docs/)、[授權](https://github.com/WyattBlue/auto-editor/blob/master/LICENSE)。
- Flowtake：[v1.7.2／下載](https://github.com/JNX03/Flowtake/releases/tag/v1.7.2)。OpenCC：[官方文件](https://github.com/BYVoid/OpenCC)、[授權](https://github.com/BYVoid/OpenCC/blob/master/LICENSE)。
- Varia：[官方下載](https://giantpinkrobots.github.io/varia/)、[版本](https://github.com/giantpinkrobots/varia/releases/tag/v2026.8.5-1)、[繁中目錄](https://github.com/giantpinkrobots/varia/blob/next/po/zh_TW.po)、[語言清單](https://github.com/giantpinkrobots/varia/blob/next/po/LINGUAS)、[建置](https://github.com/giantpinkrobots/varia/blob/next/po/meson.build)。
- Gopeed：[下載](https://gopeed.com/download)、[v1.9.3](https://github.com/GopeedLab/gopeed/releases/tag/v1.9.3)、[2.0.0-beta.3](https://github.com/GopeedLab/gopeed/releases/tag/v2.0.0-beta.3)、[外掛需求](https://github.com/monkeyWie/gopeed-extension-youtube/blob/main/README.md)、[外掛授權欄位](https://github.com/monkeyWie/gopeed-extension-youtube/blob/main/package.json)。

不列首選：XDM 8 版仍是 2023 release，9 尚未發布；Persepolis 有 2025 版本但本次未確認 2026 維護證據。
Coherence 近期核心進度不足，游標 inactive 不是音訊 silence，不能拿來聲稱自動刪解說停頓。
