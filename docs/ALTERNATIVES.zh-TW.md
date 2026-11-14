# 原軟體與替代候選對照

按原軟體查找可取代的工作。這些關係未經實際遷移測試；是否正在付費、能否取消訂閱，仍需使用者自己的資料。

[Catalog](CATALOG.zh-TW.md) · [JSON](../data/alternatives.json)

| 原軟體／需求 | 候選 | 替代範圍與缺口 |
|---|---|---|
| Screen Studio | [OpenScreen](CATALOG.zh-TW.md#screen-recording), [Recordly](CATALOG.zh-TW.md#screen-recording), [Flowtake](CATALOG.zh-TW.md#screen-recording), [Capptivo](CATALOG.zh-TW.md#screen-recording), [Cap](CATALOG.zh-TW.md#screen-recording), [Screenify](CATALOG.zh-TW.md#screen-recording), [OBS Studio](CATALOG.zh-TW.md#screen-recording) | 先看 OpenScreen 點擊縮放與本機字幕；智慧剪輯可能另有 LLM 費用，固定繁中字幕與匯入 MP4 自動縮放仍有缺口。 |
| Camtasia | [OpenScreen](CATALOG.zh-TW.md#screen-recording), [OBS Studio](CATALOG.zh-TW.md#screen-recording), [Screenify](CATALOG.zh-TW.md#screen-recording), [Capptivo](CATALOG.zh-TW.md#screen-recording), [Kdenlive](CATALOG.zh-TW.md#video-editing), [Auto-Editor](CATALOG.zh-TW.md#video-editing) | 錄影、點擊縮放、本機字幕與靜音粗剪分開評估，不能承諾完整取代 Camtasia。 |
| Snagit / CleanShot X | [macshot](CATALOG.zh-TW.md#screenshots-ocr), [ShareX](CATALOG.zh-TW.md#screenshots-ocr), [Flameshot](CATALOG.zh-TW.md#screenshots-ocr), [ksnip](CATALOG.zh-TW.md#screenshots-ocr), [Lightshot](CATALOG.zh-TW.md#screenshots-ocr), [Capso](CATALOG.zh-TW.md#screenshots-ocr) | Mac 首選 macshot；Windows 首選 ShareX。OCR、長截圖、16:9／固定尺寸與雲端分享仍要另外查證。 |
| Loom | [Cap](CATALOG.zh-TW.md#screen-recording), [Screenity](CATALOG.zh-TW.md#screen-recording), [Screenify](CATALOG.zh-TW.md#screen-recording) | 本機錄影不能當成已有團隊分享與觀看分析。 |
| Microsoft Word | [ONLYOFFICE Desktop Editors](CATALOG.zh-TW.md#office), [Collabora Office](CATALOG.zh-TW.md#office), [LibreOffice](CATALOG.zh-TW.md#office) | ONLYOFFICE 列為首選；繁中介面已有但編輯器翻譯未完成。Collabora 基於 LibreOffice，正式文件仍需實測；社群評價會影響後續排序。套裝訂閱未取消不計節省。 |
| Microsoft Excel | [ONLYOFFICE Desktop Editors](CATALOG.zh-TW.md#office), [Collabora Office](CATALOG.zh-TW.md#office), [LibreOffice](CATALOG.zh-TW.md#office) | ONLYOFFICE 列為首選；巨集、外部資料、樞紐分析與複雜公式仍需逐檔確認。Collabora 基於 LibreOffice，不因更新頻繁就視為 Excel 等效。 |
| Microsoft PowerPoint | [ONLYOFFICE Desktop Editors](CATALOG.zh-TW.md#office), [Collabora Office](CATALOG.zh-TW.md#office), [LibreOffice](CATALOG.zh-TW.md#office) | ONLYOFFICE 列為首選；Collabora 也可試用。確認繁中字型、動畫、影片嵌入與交付版面。 |
| Adobe Acrobat | [PDF24 Creator](CATALOG.zh-TW.md#pdf), [ONLYOFFICE Desktop Editors](CATALOG.zh-TW.md#office), [LibreOffice](CATALOG.zh-TW.md#office), [PDFsam Basic](CATALOG.zh-TW.md#pdf), [PdfCraft](CATALOG.zh-TW.md#pdf) | 依拆合頁面、改正文、簽章分開評估。 PdfCraft 為早期開發候選，先以新專案或測試檔試用。 |
| Adobe Photoshop | [GIMP](CATALOG.zh-TW.md#graphics), [Krita](CATALOG.zh-TW.md#graphics), [PhotoCraft](CATALOG.zh-TW.md#graphics) | 修圖與繪畫分開；不保證 PSD 與外掛互通。 PhotoCraft 為早期開發候選，先以新專案或測試檔試用。 |
| Adobe Premiere Pro | [DaVinci Resolve](CATALOG.zh-TW.md#video-editing), [Kdenlive](CATALOG.zh-TW.md#video-editing), [Shotcut](CATALOG.zh-TW.md#video-editing), [FilmCraft](CATALOG.zh-TW.md#video-editing) | 先確認交付格式與團隊專案依賴。 FilmCraft 為早期開發候選，先以新專案或測試檔試用。 |
| Adobe Audition | [Audacity](CATALOG.zh-TW.md#audio-editing) | 只對基礎錄音剪輯推薦候選。 |
| Adobe After Effects | [Natron](CATALOG.zh-TW.md#video-editing), [Blender](CATALOG.zh-TW.md#video-editing), [EffectCraft](CATALOG.zh-TW.md#video-editing) | 僅為特定合成或動畫用途候選，不是完整替代。 EffectCraft 為早期開發候選，僅供研究，不建議取代客戶工作。 |
| Paid voice typing | [Apple Dictation](CATALOG.zh-TW.md#dictation), [Handy](CATALOG.zh-TW.md#dictation), [OpenWhispr](CATALOG.zh-TW.md#dictation), [VoiceInk](CATALOG.zh-TW.md#dictation), [TypeWhisper](CATALOG.zh-TW.md#dictation) | 確認繁中、專有名詞、本機模型與官方成品價格。 |
| Paid transcription | [Vibe](CATALOG.zh-TW.md#transcription), [Buzz](CATALOG.zh-TW.md#transcription), [aTrain](CATALOG.zh-TW.md#transcription), [noScribe](CATALOG.zh-TW.md#transcription), [Meetily Community](CATALOG.zh-TW.md#transcription) | 逐字稿、會議紀錄與文字剪輯是不同功能。 |
| WinRAR / WinZip | [7-Zip](CATALOG.zh-TW.md#archives), [PeaZip](CATALOG.zh-TW.md#archives) | 先確認必需格式；7-Zip 不建立 RAR。 |
| 1Password / LastPass | [Proton Pass](CATALOG.zh-TW.md#passwords), [KeePassXC](CATALOG.zh-TW.md#passwords) | 密碼管理先看 Proton Pass；再測匯入、同步、分享與復原流程。 |
| Evernote | [Joplin](CATALOG.zh-TW.md#notes-reading) | 先測筆記匯入與附件；雲端同步費用另計。 |
| Magnet | [Rectangle](CATALOG.zh-TW.md#productivity) | 只比對視窗排列；Rectangle Pro 不在免費範圍。 |
| Paste | [Maccy](CATALOG.zh-TW.md#productivity), [Raycast](CATALOG.zh-TW.md#productivity) | Maccy 是免費開源的本機剪貼簿歷史；Raycast 免費版另含剪貼簿歷史但只保留 3 個月。依 macOS 版本與跨裝置同步需求選擇。 |
| Microsoft Outlook | [Thunderbird](CATALOG.zh-TW.md#email) | 郵件客戶端不能取代信箱主機或所有企業 Exchange 功能。 |
| Adobe Illustrator | [Inkscape](CATALOG.zh-TW.md#vector-design), [VectorCraft](CATALOG.zh-TW.md#vector-design) | 向量圖形候選；需測 AI、字型與印刷交付，Creative Cloud 套裝仍保留時不計整套節省。 VectorCraft 為早期開發候選，先以新專案或測試檔試用。 |
| Adobe InDesign / QuarkXPress | [Scribus](CATALOG.zh-TW.md#desktop-publishing), [DesignCraft](CATALOG.zh-TW.md#desktop-publishing) | 先測印刷 PDF、頁碼、段落樣式與繁中斷行，專案格式不保證往返。 DesignCraft 為早期開發候選，先以新專案或測試檔試用。 |
| Glyphs / FontLab | [FontForge](CATALOG.zh-TW.md#desktop-publishing) | 以實際字型測試字距、OpenType 功能與產出，不把原字型授權視為工具授權的一部分。 |
| Figma / Sketch | [Penpot](CATALOG.zh-TW.md#vector-design) | 先測元件、原型與協作；計入自架維運、企業功能及遷移成本。 |
| Adobe Lightroom / Capture One | [darktable](CATALOG.zh-TW.md#photo-workflow), [RawTherapee](CATALOG.zh-TW.md#photo-workflow), [digiKam](CATALOG.zh-TW.md#photo-workflow), [LightCraft](CATALOG.zh-TW.md#photo-workflow) | RAW 顯影、照片管理與雲端同步分開比；既有編輯歷史、色彩和相機格式需測。 LightCraft 為早期開發候選，先以新專案或測試檔試用。 |
| ACDSee Photo Studio | [digiKam](CATALOG.zh-TW.md#photo-workflow) | 僅按相片庫、標籤與批次管理需求配對，專有資料庫遷移需另測。 |
| PTGui | [Hugin](CATALOG.zh-TW.md#photo-workflow) | 先用同一組全景照片檢查接縫、鬼影、投影與輸出規格。 |
| Autodesk Fusion / SolidWorks | [FreeCAD](CATALOG.zh-TW.md#cad-modeling), [SolveSpace](CATALOG.zh-TW.md#cad-modeling), [OpenSCAD](CATALOG.zh-TW.md#cad-modeling) | 候選各適合不同建模方式；組立、CAM、工程圖和專有零件檔需逐項驗證。 |
| AutoCAD / AutoCAD LT | [LibreCAD](CATALOG.zh-TW.md#cad-modeling), [FreeCAD](CATALOG.zh-TW.md#cad-modeling) | 2D 製圖優先看 LibreCAD；DWG、標註、外部參照與 3D 工作流不可混為完整替代。 |
| Altium Designer | [KiCad](CATALOG.zh-TW.md#electronics-design) | 需驗證元件庫、封裝、網表、設計規則與製造輸出；不保證一鍵遷移。 |
| EPLAN Electric P8 | [QElectroTech](CATALOG.zh-TW.md#electronics-design) | 只針對電氣圖面需求；零件資料庫、工程報表與自動化範圍另評估。 |
| Toon Boom / TVPaint / Moho / Animate | [OpenToonz](CATALOG.zh-TW.md#animation-2d), [Synfig Studio](CATALOG.zh-TW.md#animation-2d), [Pencil2D](CATALOG.zh-TW.md#animation-2d), [Glaxnimate](CATALOG.zh-TW.md#animation-2d) | 依逐格、補間或網頁向量動畫分工；先做一個真實鏡頭，不宣稱所有專案格式相容。 |
| Unity / GameMaker / Construct | [Godot Engine](CATALOG.zh-TW.md#game-development), [GDevelop](CATALOG.zh-TW.md#game-development) | 編輯器、素材、主機移植與商店發行費用分開算；原引擎專案需移植。 |
| Pro Tools / Cubase / FL Studio | [Ardour](CATALOG.zh-TW.md#music-production), [LMMS](CATALOG.zh-TW.md#music-production), [Qtractor](CATALOG.zh-TW.md#music-production) | 錄音、編曲與外掛依賴分開測；Ardour 官方成品付費，Qtractor 僅列 Linux。 |
| Sibelius / Dorico / Finale | [MuseScore Studio](CATALOG.zh-TW.md#music-production) | 用 MusicXML 樣本測試排版、演奏法、分譜與音源；MuseScore.com 訂閱另計。 |
| Serato / Traktor / VirtualDJ | [Mixxx](CATALOG.zh-TW.md#music-production) | 先核對控制器、DVS、cue 點與曲庫遷移；不能假設串流音樂服務相同。 |
| MATLAB / Simulink | [GNU Octave](CATALOG.zh-TW.md#scientific-computing), [Scilab](CATALOG.zh-TW.md#scientific-computing) | MATLAB 函式、Toolbox 與 Simulink 模型分開查核，Xcos 僅為模型重建候選。 |
| IBM SPSS Statistics / Stata | [JASP](CATALOG.zh-TW.md#scientific-computing), [jamovi](CATALOG.zh-TW.md#scientific-computing) | 按需要的統計方法與模組選工具；重跑實際資料驗證結果與語法遷移。 |
| ArcGIS Pro / MapInfo Pro | [QGIS](CATALOG.zh-TW.md#gis-mapping) | 檢查座標、圖層、地理資料庫與分析方法；企業服務與授權資料來源另算。 |
| Starry Night | [Stellarium](CATALOG.zh-TW.md#science-education) | 以桌面觀星、天文教學與硬體控制需求配對，手機方案另評估。 |
| Image-Pro | [ImageJ](CATALOG.zh-TW.md#science-education) | 只按科學影像處理與量測需求配對；校正、驗證與特定儀器連線需另處理。 |
| Jira | [Plane Community](CATALOG.zh-TW.md#project-management), [Taiga](CATALOG.zh-TW.md#project-management), [OpenProject Community](CATALOG.zh-TW.md#project-management) | 議題、敏捷與排程是不同需求；自訂流程、外掛及歷史資料要先驗證搬遷。 |
| Asana | [OpenProject Community](CATALOG.zh-TW.md#project-management), [Plane Community](CATALOG.zh-TW.md#project-management), [WeKan](CATALOG.zh-TW.md#project-management) | 比較任務、里程碑及跨專案報表；免費核心及自架成本要分開。 |
| monday.com | [OpenProject Community](CATALOG.zh-TW.md#project-management), [Plane Community](CATALOG.zh-TW.md#project-management), [WeKan](CATALOG.zh-TW.md#project-management) | 先確認使用的是專案看板還是 CRM／資料表；此處只提供專案管理候選。 |
| Trello | [WeKan](CATALOG.zh-TW.md#project-management), [Kanboard](CATALOG.zh-TW.md#project-management), [Taiga](CATALOG.zh-TW.md#project-management) | 看板容易對應，但 Power-Ups、自動化及分享權限不保證搬移；Kanboard 為維護模式。 |
| Linear | [Plane Community](CATALOG.zh-TW.md#project-management), [Taiga](CATALOG.zh-TW.md#project-management) | 適合從議題與開發週期比較；整合、快速鍵與跨團隊流程需另測。 |
| Microsoft Project | [OpenProject Community](CATALOG.zh-TW.md#project-management) | 先用真實排程驗證相依性、資源與預算；沒有驗證 .mpp 無損互通。 |
| Salesforce Sales Cloud | [SuiteCRM](CATALOG.zh-TW.md#crm), [EspoCRM](CATALOG.zh-TW.md#crm), [Frappe CRM](CATALOG.zh-TW.md#crm) | 只涵蓋 CRM 與銷售流程候選，不代表可替換所有 Salesforce 雲端產品與 AppExchange。 |
| HubSpot CRM | [Frappe CRM](CATALOG.zh-TW.md#crm), [EspoCRM](CATALOG.zh-TW.md#crm), [SuiteCRM](CATALOG.zh-TW.md#crm) | 先拆 CRM、銷售與 Marketing Hub；此處不假設三者功能可由同一套免費完成。 |
| Pipedrive | [Frappe CRM](CATALOG.zh-TW.md#crm), [EspoCRM](CATALOG.zh-TW.md#crm), [SuiteCRM](CATALOG.zh-TW.md#crm) | 從商機階段與聯絡人搬遷試辦；Email、報表和自動化可能有整合或擴充成本。 |
| Zoho CRM | [EspoCRM](CATALOG.zh-TW.md#crm), [SuiteCRM](CATALOG.zh-TW.md#crm), [Frappe CRM](CATALOG.zh-TW.md#crm) | 只對照 CRM；不能把 Zoho One 的全部產品訂閱當作可省金額。 |
| Oracle NetSuite | [ERPNext](CATALOG.zh-TW.md#erp), [Odoo Community](CATALOG.zh-TW.md#erp), [Dolibarr](CATALOG.zh-TW.md#erp) | ERP 遷移需驗證會計、庫存、權限與在地稅務；只提供選型候選，未驗證企業作業等效。 |
| SAP Business One | [ERPNext](CATALOG.zh-TW.md#erp), [Odoo Community](CATALOG.zh-TW.md#erp), [Dolibarr](CATALOG.zh-TW.md#erp) | 以模組與在地需求逐項對照；導入、維護及顧問成本不能省略。 |
| Fathom Analytics | [Umami](CATALOG.zh-TW.md#web-analytics), [Plausible Community Edition](CATALOG.zh-TW.md#web-analytics), [Matomo On-Premise Community](CATALOG.zh-TW.md#web-analytics) | 歷史資料、目標定義和流量計算可能不同；需佈署追蹤碼並平行比對。 |
| Plausible Cloud | [Plausible Community Edition](CATALOG.zh-TW.md#web-analytics), [Umami](CATALOG.zh-TW.md#web-analytics), [Matomo On-Premise Community](CATALOG.zh-TW.md#web-analytics) | Plausible CE 不含雲端全部功能；主機、ClickHouse、備份與維護要計入總成本。 |
| Microsoft Power BI | [Metabase Open Source](CATALOG.zh-TW.md#business-intelligence), [Apache Superset](CATALOG.zh-TW.md#business-intelligence) | 比較資料連接與分享工作流；未驗證 DAX、Power Query 或 .pbix 直接轉換，不能假設原報表可沿用。 |
| Tableau | [Apache Superset](CATALOG.zh-TW.md#business-intelligence), [Metabase Open Source](CATALOG.zh-TW.md#business-intelligence) | 需重建資料模型與儀表板，不能把視覺相近當成工作簿相容。 |
| SurveyMonkey | [LimeSurvey Community](CATALOG.zh-TW.md#forms-surveys), [OpnForm Community](CATALOG.zh-TW.md#forms-surveys) | 以跳題、匿名、匯出與多語需求選型；自架維護及寄信費另計。 |
| Qualtrics Surveys | [LimeSurvey Community](CATALOG.zh-TW.md#forms-surveys) | 只提供問卷候選；企業研究服務、樣本採購及整套體驗管理不在等效範圍。 |
| Typeform | [OpnForm Community](CATALOG.zh-TW.md#forms-surveys), [LimeSurvey Community](CATALOG.zh-TW.md#forms-surveys) | 檢查分支、嵌入、上傳及支付需求；OpnForm Enterprise 功能不屬免費核心。 |
| Jotform | [OpnForm Community](CATALOG.zh-TW.md#forms-surveys), [LimeSurvey Community](CATALOG.zh-TW.md#forms-surveys) | 先盤點表單、PDF、簽名及工作流需求；此處只提供表單／問卷功能候選。 |
| Shopify | [WooCommerce](CATALOG.zh-TW.md#ecommerce), [PrestaShop](CATALOG.zh-TW.md#ecommerce), [Medusa Core](CATALOG.zh-TW.md#ecommerce), [Saleor](CATALOG.zh-TW.md#ecommerce) | WooCommerce／PrestaShop 偏完整店鋪，Medusa／Saleor 需更多工程；金流、物流、主機與擴充另計。 |
| SHOPLINE | [WooCommerce](CATALOG.zh-TW.md#ecommerce), [PrestaShop](CATALOG.zh-TW.md#ecommerce) | 台灣金流、物流、發票、POS 與會員搬遷需逐項確認，沒有驗證直接替換。 |
| BigCommerce | [PrestaShop](CATALOG.zh-TW.md#ecommerce), [Saleor](CATALOG.zh-TW.md#ecommerce), [Medusa Core](CATALOG.zh-TW.md#ecommerce) | 需驗證多店、多通路、B2B 與整合範圍；自架電商成本包含開發與營運。 |
| Zendesk | [Zammad](CATALOG.zh-TW.md#helpdesk), [osTicket](CATALOG.zh-TW.md#helpdesk), [FreeScout](CATALOG.zh-TW.md#helpdesk), [Chatwoot Community](CATALOG.zh-TW.md#helpdesk) | 工單與即時聊天需分開比較；歷史工單、SLA、SSO 和 AI 要核對版本與額外費用。 |
| Freshdesk | [Zammad](CATALOG.zh-TW.md#helpdesk), [osTicket](CATALOG.zh-TW.md#helpdesk), [FreeScout](CATALOG.zh-TW.md#helpdesk) | 先匯入小批工單測試分派、Email 與客服報表；自架成本和擴充模組另計。 |
| Help Scout | [FreeScout](CATALOG.zh-TW.md#helpdesk), [Zammad](CATALOG.zh-TW.md#helpdesk) | 共用信箱是主候選場景；知識庫、即時聊天及進階流程可能需其他模組。 |
| Intercom | [Chatwoot Community](CATALOG.zh-TW.md#helpdesk), [Zammad](CATALOG.zh-TW.md#helpdesk) | 先拆即時聊天、工單與 AI 客服；Chatwoot enterprise 功能及模型／管道用量不能算免費。 |
| Calendly | [Easy!Appointments](CATALOG.zh-TW.md#booking-scheduling) | 驗證跨時區、Google 同步及人員排班；團隊輪詢、付款與進階自動化不保證等效。 |
| Acuity Scheduling | [Easy!Appointments](CATALOG.zh-TW.md#booking-scheduling) | 適合先比較服務人員的時段預約；付款、套票與通知能力需實測或額外整合。 |
| Slack | [Zulip](CATALOG.zh-TW.md#team-chat) | 需適應以主題串為核心的溝通方式；先測訊息匯入、通知及必要整合。 |
| Confluence | [BookStack](CATALOG.zh-TW.md#wiki-knowledge), [Wiki.js](CATALOG.zh-TW.md#wiki-knowledge), [DokuWiki](CATALOG.zh-TW.md#wiki-knowledge) | 頁面、附件、權限與巨集要分開遷移驗證；不能假設原頁面原樣保留。 |
| Notion — notes and personal knowledge use | [Obsidian](CATALOG.zh-TW.md#notes-reading), [Joplin](CATALOG.zh-TW.md#notes-reading) | 個人筆記／知識管理先看 Obsidian，列為免費首選但不是開源；需要開源授權再看 Joplin。Notion 資料庫、協作、自動化與匯入品質要逐項實測。 |
| Notion — team wiki use | [BookStack](CATALOG.zh-TW.md#wiki-knowledge), [Wiki.js](CATALOG.zh-TW.md#wiki-knowledge), [DokuWiki](CATALOG.zh-TW.md#wiki-knowledge) | 僅對應文件／知識庫用途；Notion 資料庫、公式及自動化沒有等效驗證。 |
| Zapier | [Activepieces Community](CATALOG.zh-TW.md#workflow-automation), [Node-RED](CATALOG.zh-TW.md#workflow-automation) | 需重建自動化並檢查連接器、觸發方式及重試；第三方 API 和維護仍有成本。 |
| Make | [Activepieces Community](CATALOG.zh-TW.md#workflow-automation), [Node-RED](CATALOG.zh-TW.md#workflow-automation) | 視覺流程不代表現成情境可直接匯入；分支、錯誤處理及 API 限額需實測。 |
| Mailchimp | [listmonk](CATALOG.zh-TW.md#email-marketing), [Mautic](CATALOG.zh-TW.md#email-marketing) | 電子報與自動化是不同需求；SMTP、退信、寄件信譽與名單同意紀錄都需處理。 |
| ActiveCampaign | [Mautic](CATALOG.zh-TW.md#email-marketing) | 需重建分群、流程及追蹤，第三方寄信服務和維護另計，未驗證全部 CRM 功能等效。 |
| HubSpot Marketing Hub | [Mautic](CATALOG.zh-TW.md#email-marketing) | 只針對行銷自動化候選；CRM、CMS、客服與廣告整合需分開估算與測試。 |
| Commercial backup clients | [Kopia](CATALOG.zh-TW.md#backup-recovery), [Duplicati（開源備份用戶端）](CATALOG.zh-TW.md#backup-recovery), [restic](CATALOG.zh-TW.md#backup-recovery), [BorgBackup（1.4 穩定系列）](CATALOG.zh-TW.md#backup-recovery) | 這組是檔案備份候選；整機映像、裸機還原、應用程式一致性與代管空間需另驗證。 |
| TeamViewer / AnyDesk / Splashtop | [RustDesk](CATALOG.zh-TW.md#remote-access), [MeshCentral](CATALOG.zh-TW.md#remote-access) | 比較無人值守、穿透、權限、多人管理及客戶端平台；自架伺服器成本與維護不能省略。 |
| Commercial remote connection managers | [Apache Guacamole](CATALOG.zh-TW.md#remote-access), [MeshCentral](CATALOG.zh-TW.md#remote-access) | 僅為集中遠端連線或管理候選；Guacamole 需部署閘道，既有連線設定與密碼庫匯入尚未測試。 |
| Total Commander / Directory Opus | [Double Commander](CATALOG.zh-TW.md#file-management) | 先試雙窗格操作、批次工作與必要外掛；不保證付費檔案管理器全部功能互通。 |
| Duplicate file cleaners | [Krokiet（Czkawka 專案）](CATALOG.zh-TW.md#file-management) | 相似檔案不代表可刪除；測試 RAW／HEIF 等格式與匹配品質，先保留可還原備份。 |
| Paid cloud file-transfer clients | [rclone](CATALOG.zh-TW.md#file-transfer) | rclone 是命令列候選；磁碟掛載、檔案鎖定、同步衝突與 Finder／檔案總管體驗需另測。 |
| AxCrypt / Boxcryptor | [Cryptomator（桌面版）](CATALOG.zh-TW.md#privacy-security) | 新加密工作流候選；不能保證直接開啟既有加密格式，需先完成原軟體解密匯出及權限測試。 |
| Commercial system cleaners | [BleachBit](CATALOG.zh-TW.md#productivity) | BleachBit 的成品平台為 Windows／Linux，Mac 盤點不應出現它；清理不等於修復或保證加速。 |
| Application firewalls | [Portmaster](CATALOG.zh-TW.md#privacy-security) | Portmaster 是 Windows／Linux 候選；Little Snitch 所在的 Mac 不具原生替代，需保留平台過濾。 |
| Commercial code editors and IDEs | [VSCodium](CATALOG.zh-TW.md#developer-tools), [Zed](CATALOG.zh-TW.md#developer-tools), [Geany](CATALOG.zh-TW.md#developer-tools), [Neovim](CATALOG.zh-TW.md#developer-tools) | 只比較可由一般程式編輯完成的工作；進階重構、框架、資料庫、除錯器與商業外掛不能視為等效。 |
| Postman / Insomnia | [Bruno（開源版）](CATALOG.zh-TW.md#developer-tools), [Hoppscotch Community](CATALOG.zh-TW.md#developer-tools) | 先試集合匯入、驗證方式、測試腳本與團隊協作；自架或 Git 協作不等於原有雲端治理功能。 |
| Commercial database clients | [DBeaver Community](CATALOG.zh-TW.md#database-clients), [Beekeeper Studio Community](CATALOG.zh-TW.md#database-clients), [DB Browser for SQLite](CATALOG.zh-TW.md#database-clients) | 依實際資料庫與驅動挑選；DB Browser 僅適用 SQLite，Community 不能借用商業版資料庫支援。 |
| Hosted AI chat subscriptions | [Jan](CATALOG.zh-TW.md#local-ai), [GPT4All](CATALOG.zh-TW.md#local-ai), [Ollama](CATALOG.zh-TW.md#local-ai) | 僅為能接受本機模型品質的部分文字或文件工作流候選；不等同原模型、搜尋、連接器或代理能力，需計算硬體與時間成本。 |
| YNAB / Quicken / Moneydance | [Actual Budget](CATALOG.zh-TW.md#personal-finance), [Money Manager Ex](CATALOG.zh-TW.md#personal-finance), [GnuCash](CATALOG.zh-TW.md#personal-finance) | 先測交易匯入、轉帳、分類與期初餘額；台灣銀行自動串接未驗證，三者記帳模型也不相同。 |
| Feedly / Inoreader | [FreshRSS](CATALOG.zh-TW.md#rss-reference), [RSS Guard](CATALOG.zh-TW.md#rss-reference) | RSS 閱讀為主要候選範圍；AI 摘要、全文取得、付費來源、規則與跨裝置同步需分項測試。 |
| EndNote / Papers | [Zotero](CATALOG.zh-TW.md#rss-reference), [JabRef](CATALOG.zh-TW.md#rss-reference) | 匯入書目後核對附件路徑、引用格式、Word 外掛與群組權限；不含付費論文全文授權。 |
| Vysor / AirDroid Cast | [scrcpy](CATALOG.zh-TW.md#device-integration) | 僅針對 Android→電腦鏡像與控制；不支援 iPhone，也不保證原有無線連線與音訊條件相同。 |
| Pushbullet / AirDroid | [KDE Connect](CATALOG.zh-TW.md#device-integration) | 以已配對裝置共享為候選；跨網際網路、SMS、通知與 iOS 背景限制需逐項確認。 |
| Android app management and backup | [App Manager](CATALOG.zh-TW.md#device-integration) | 完整應用資料備份需 root，APK 備份與資料還原不同；原有備份格式及系統版本相容性需實測。 |
| Paid DNS filtering services | [AdGuard Home](CATALOG.zh-TW.md#network-monitoring), [Pi-hole](CATALOG.zh-TW.md#network-monitoring) | 自架 DNS 不含代管節點、SLA 或原服務全球網路；同網域廣告也不能只靠 DNS 完整攔截。 |
| Paid uptime monitoring | [Uptime Kuma](CATALOG.zh-TW.md#network-monitoring) | 自架不等於全球多地探測或服務保證；需獨立主機、外部告警通道與停機演練。 |
| Adobe Creative Cloud / ArtCraft Crafting Apps | [PhotoCraft](CATALOG.zh-TW.md#graphics), [VectorCraft](CATALOG.zh-TW.md#vector-design), [FilmCraft](CATALOG.zh-TW.md#video-editing), [LightCraft](CATALOG.zh-TW.md#photo-workflow), [PdfCraft](CATALOG.zh-TW.md#pdf), [EffectCraft](CATALOG.zh-TW.md#video-editing), [DesignCraft](CATALOG.zh-TW.md#desktop-publishing) | 七款第三方工具涵蓋 Photoshop、Illustrator、Premiere Pro、Lightroom、Acrobat、After Effects 與 InDesign 的部分工作。皆為早期開發，需逐項試用；Adobe 仍保留時不計整套節省。這裡只收錄 Crafting Apps，與 ArtCraft AI 影像／影片服務分開。 |
| Internet Download Manager / IDM | [Varia](CATALOG.zh-TW.md#download-managers), [Gopeed](CATALOG.zh-TW.md#download-managers) | 多連線檔案下載可試 Varia／Gopeed；Varia 含影片解析，Gopeed 最新 YouTube 外掛需 2.0 beta。站方支援與實際加速需測試。 |
| YouTube 影片下載 / YouTube video downloads | [Video Downloader Legal](CATALOG.zh-TW.md#download-managers), [Video DownloadHelper](CATALOG.zh-TW.md#download-managers), [Youwee](CATALOG.zh-TW.md#download-managers), [yt-dlp](CATALOG.zh-TW.md#download-managers) | Firefox 先看免費開源的 Video Downloader Legal，Video DownloadHelper 另有進階串流免費額度。Chrome 可搭配 Youwee 桌面程式與手動安裝的外掛。 |
| Facebook 影片下載 / Facebook video downloads | [Video Downloader for Facebook - Reels & HD MP4 (phamhoa)](CATALOG.zh-TW.md#download-managers), [Facebook Video Downloader - HD Reels & MP4](CATALOG.zh-TW.md#download-managers), [Youwee](CATALOG.zh-TW.md#download-managers), [yt-dlp](CATALOG.zh-TW.md#download-managers) | 桌面 Chrome 先看 phamhoa 的免費貼文影片與 Reels 外掛。需要繁中或 Watch 可試 SortFeed 版，每天 5 次免費下載，相簿批次另看付費方案。也可用 yt-dlp 處理支援的影片網址。 |
| Instagram 影音下載 / Instagram media downloads | [Media Resources Enhancer / Instagram Downloader](CATALOG.zh-TW.md#download-managers), [Youwee](CATALOG.zh-TW.md#download-managers), [yt-dlp](CATALOG.zh-TW.md#download-managers) | Chrome 和 Firefox 商店提供同一款外掛，適合貼文照片、影片與輪播。Reels 或限動先測單一連結，yt-dlp 也可處理支援的影片網址。 |
