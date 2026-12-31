# v1.1.2 本機維護與驗收

2026-12-31。基準為 v1.1.1 的 f866a5d。**GO，通過本機維護及發布前驗收。** 以現有 Windows x64 環境、可信的程式資料夾及一般本機 PDF 轉換為範圍。

發布前從指定 ZIP 重新解壓，使用正式 EXE 的圖形介面轉換兩頁合成 PDF。兩張 JPG 均可完整解碼，尺寸 800 × 600、RGB、200 DPI，白底與圖形取樣符合預期，逐頁 SHA-256 均與完成紀錄一致。批次紀錄顯示完成 1 份、儲存 2 頁、失敗 0 份。正式 EXE 的 FileVersion 與 ProductVersion 均為 1.1.2。測試後還原使用者偏好設定。

## 封裝

- `work/v1.1.2-local/PDF-to-JPG-Qt-1.1.2-Windows-x64-Portable.zip`，15,812,911 位元組（15.08 MiB）。SHA-256 為 `e98eb5f03cc22125d25395e2d1e699a11718b74306fd6cb0150c101be46346d3`，同目錄有 `SHA256SUMS.txt`。
- 正式 EXE SHA-256 為 `f9785937b860f9160725a15f81d9d53f94e9dda7aefbf7774dc0038c687abcf9`。ZIP CRC、解壓後 74 個檔案的名稱與 SHA-256 均通過，合計 35,740,905 位元組。原 v1.1.1 ZIP 雜湊仍為 `3052b3b3e967c9bfcfa661736d244e0880aa577e7677f78e504472baca7fe33c`，原 dist EXE 亦符合歷史紀錄。
- 乾淨 PATH 啟動正式部署及解壓版，確認 5 個 Qt DLL 和 qwindows 由程式資料夾載入，MSVCP140 來自 System32。9 個 Qt 二進位檔均為 x64，逐檔對照 SDK SHA-256 且 Authenticode 有效。正式 EXE 未簽章。正式版 CMake 為 Release、PDF2JPG_TESTING=OFF。檢查診斷參數、測試 INI、故障注入字串與 ASan 標記均未出現。
- Qt Core、Gui、Widgets、Network、Pdf 保留。外掛保留 qwindows、qmodernwindowsstyle、qjpeg、qpdf。Qt SVG、Qt Image Formats 額外格式、TLS、網路資訊、TUIO 和 SVG 圖示引擎排除。資源為內嵌 PNG、ICO。未附 Debug、PDB、開發文件、MSVC 或 Windows SDK DLL。Qt 原廠 DLL 含其建置帳號 qt 的原始碼或 PDB 路徑，找不到本機使用者名稱、專案或 SDK 絕對路徑。保留原廠簽章。
- 依 `D:/licenses/README.md` 核對 LGPLv3、GPLv3、QtEntryPoint BSD、Qt 6.12.1 attribution、Qt PDF SPDX。更新第三方聲明與內嵌資源，補列 AGG、GN、NASM 條文。Qt 採動態連結，原始碼位置及替換方式見 [第三方聲明](THIRD_PARTY_NOTICES.md)。授權核對為本機文件及套件驗證。

## 版本與來源

| 元件 | v1.1.1 | v1.1.2 |
| --- | --- | --- |
| Qt Base、Core、GUI、Widgets、Network | 6.12.0 | 6.12.1 |
| Qt SVG、Qt Image Formats | 6.12.0 隨附 | SDK 6.12.1，封裝移除 |
| Qt PDF、qpdf | 6.140.0 | 6.140.1 |
| Qt WebEngine 公告的 Chromium 安全修補基準 | 157.0.8103.50 | 158.0.8127.89 |
| Qt Base PCRE2、sljit | 10.48 | 10.49 |
| Qt Base zlib、libpng、libjpeg-turbo | 1.3.2、1.6.58、3.2.0 | 1.4、1.6.59、3.2.1 |
| Qt Base FreeType、HarfBuzz | 2.14.3、14.5.0 | 2.15.0、15.1.0 |
| TinyCBOR、MD4C | 7.0、0.5.3 | 7.1、0.6.0 |
| PDF 內嵌 ICU | 74-2 | 78-2 |
| PDF 內嵌 libjpeg-turbo、libpng、zlib | 3.1.0、1.6.59、1.3.1 | 同左 |
| PDF 內嵌 FreeType、OpenJPEG、Little CMS、fast_float | VER-2-13-3-307-g27c1cb10a、2.5.3、2.15、7.0.0 | 同左 |
| PDFium | 6.140.0 的 Chromium PDF 套件 | 6.140.1 的 Chromium PDF 套件，SPDX 未提供獨立版號 |

[Qt 6.12.1](https://www.qt.io/blog/qt-6.12.1-released) · [Qt PDF 6.140.0](https://code.qt.io/cgit/qt/qtreleasenotes.git/plain/qtwebengine/6.140.0/release-note.md) · [Qt PDF 6.140.1](https://code.qt.io/cgit/qt/qtreleasenotes.git/plain/qtwebengine/6.140.1/release-note.md)

Qt 6.12.0 到 6.12.1 的私有 API 有 ABI 差異。6.140.1 的官方預編譯版指定 6.12.1，Qt6PdfDependencies.cmake 指定 Core、Gui、Network 6.12.1。建置固定配對、驗證 PDF 版本與簽章及 CMake 套件位置。實際載入及轉換通過。SDK 在 `work/sdk112-released`，由官方 Windows MSVC x64 四個完整模組封裝組成。下載檔對照官方 SHA-1，另存 SHA-256 於 `work/sdk112-release.log`。官方 SPDX 的部分檔案 SHA-1 與最終簽章 DLL 不同，原因未核實。部署使用官方下載封裝與有效簽章及 SDK 逐檔雜湊作為依據，SPDX 用於版本、原始碼及授權核對。 [Qt Base 套件](https://download.qt.io/online/qtsdkrepository/windows_x86/desktop/qt6_6121/qt6_6121_msvc2022_64/) · [Qt PDF 套件](https://download.qt.io/online/qtsdkrepository/windows_x86/extensions/qtpdf/6121/61401/msvc2022_64/)

C++23、MSVC 14.52.37025、Windows SDK 10.0.28000.0、CMake 4.5.2、Ninja 1.13.2。Ninja 從原腳本的 1.12.1 改用 PATH 的 1.13.2。測試用既有 PyMuPDF 2.3 與 Pillow 13.0.0。系統 MSVCP140、VCRUNTIME140、VCRUNTIME140_1 為 14.52.37029，Microsoft 官方 x64 連結取得的簽章有效安裝程式為 14.52.37025，未執行安裝。沒有提高最低工具版本。 [MSVC](https://devblogs.microsoft.com/cppblog/msvc-build-tools-version-14-52-now-generally-available/) · [Runtime](https://learn.microsoft.com/zh-tw/cpp/windows/latest-supported-vc-redist) · [CMake](https://github.com/Kitware/CMake/releases/tag/v4.5.2) · [Ninja](https://github.com/ninja-build/ninja/releases/tag/v1.13.2)

## 安全公告與實際影響

- **High，已更新**。CVE-2026-126901 為 Chromium PDF 釋放後使用，Qt 6.140.1 發布說明列入修補。PDF 解析為主要輸入面。Qt PDF 獨立 DLL 中的個別修補提交及舊版可觸發性未獨立驗證。 [Qt 發布說明](https://code.qt.io/cgit/qt/qtreleasenotes.git/plain/qtwebengine/6.140.1/release-note.md) · [Chromium 公告](https://chromereleases.googleblog.com/2026/11/stable-channel-update-for-chromeos_01891834105.html)
- **已更新至 Qt 6.12.1**。CVE-2026-124670（Windows GDI 字型越界讀）、CVE-2026-141946（QImage alpha mask 越界寫入）、CVE-2026-131915（XML 讀取器狀態）、CVE-2026-105924（CBOR 轉 JSON）、CVE-2026-116337、CVE-2026-134929、CVE-2026-134930（HTTP 回應處理）。本程式無主動 HTTP 下載、CBOR 轉換或直接呼叫 createAlphaMask。CVE-2026-95611 的 SVG 濾鏡亦於 6.12.1 修補，封裝省略 SVG。Qt Interface Framework、Qt Quick、Qt Multimedia、Qt WebEngine 瀏覽器、Qt NFC 與伺服器等專用公告未列為本程式缺失。 [Qt 公告總表](https://www.qt.io/security-advisories)
- **Medium／Low，待 Qt 更新**。CVE-2026-124650（彩色字型載入堆疊溢位）與 CVE-2026-124632（點陣字型資訊洩漏）仍涵蓋 6.12.1，官方指向 6.12.2 或修補檔。程式未提供匯入外部字型功能，PDF 由 PDFium 渲染。未確認 PDF 字型可觸發相關 Qt GUI 路徑。 [124650](https://www.qt.io/blog/security-advisory-cve-2026-124650-qt) · [124632](https://www.qt.io/blog/security-advisory-cve-2026-124632-qt)
- **已更新**。libpng CVE-2026-46675 於 1.6.59 修補，Qt Base 與 Qt PDF 均達該版。zlib 1.4 修補 CVE-2026-85091 與 CVE-2026-4738。PDF 內仍列 1.3.1，公告涉及非阻塞 gzwrite 和 contrib/infback9，未確認相應程式碼有連結或被呼叫。 [libpng](https://github.com/pnggroup/libpng/security/advisories/GHSA-qvg3-h654-xq3j) · [zlib](https://github.com/madler/zlib/releases/tag/v1.4)
- **待上游，低直接暴露**。PCRE2 10.50 修補 10.49 的多項記憶體安全問題。本程式檔名檢查使用固定的簡單樣式，未接受外部正規表示式。HarfBuzz 15.2.0 修正異常字型導致的崩潰、停滯及資源耗用。Little CMS 2.20 修正異常色彩描述檔可能造成的崩潰。Qt 內嵌版本是否回補各項修正尚未確認。 [PCRE2](https://github.com/PCRE2Project/pcre2/releases/tag/pcre2-10.50) · [HarfBuzz](https://github.com/harfbuzz/harfbuzz/releases/tag/15.2.0) · [Little CMS](https://github.com/mm2/Little-CMS/releases/tag/lcms2.20)
- 另核對上游 libjpeg-turbo 3.2.2、ICU 79.1、OpenJPEG 2.5.4。保留官方 Qt 組合，不單獨置換內嵌元件。版本差距本身不足以判定漏洞或實際可達性。 [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo/releases) · [ICU](https://github.com/unicode-org/icu/releases) · [OpenJPEG](https://github.com/uclouvain/openjpeg/releases)

## 原始碼維護及驗收

以本機 PDF、使用者選定的輸出目錄及既有批次為範圍，檢視 main.cpp、converter.cpp、converter.h、resume.h、資源與 manifest、CMake、PowerShell、Python 及 C++ 測試。正式 Cloudflare Full Audit Mode 請求 profile 為 quick，預檢後因隔離條件不足停止。實際採一般防禦性審查一輪及最終覆蓋度核對一次，無正式 Cloudflare 結果。未確認本專案自有程式碼的 Critical 或 High 缺失。

- **Medium，已修正**。頁面幾何檢查原先允許單邊 100,000 像素，超出 JPEG 編碼能力。提前限制 65,500，保留有限值、像素及記憶體預算檢查。引擎測試涵蓋 65,500 與 65,501 兩側。
- **Low，已修正**。取消後仍在事件佇列的密碼請求改為略過，避免延遲顯示對話框。批次報告改用同目錄暫存檔及不覆寫的重新命名，與 JPG、續傳紀錄一致。既有檔案競爭、拒寫與取消測試通過。未刻意製造 UUID 碰撞。
- **Medium，剩餘限制**。影像預算只管理預留額，PDFium、字型、快取及解碼器另計。原生解析崩潰可使整個程序終止，取消須等目前呼叫返回。大型資料夾遞迴加入仍在 GUI 執行緒。批次鎖與來源鎖可防止一般並行操作，需信任輸出根目錄及其上層路徑。已驗證直接選取 Junction 或符號連結批次遭拒，未涵蓋第三方在執行期間置換祖先目錄或惡意環境變數。
- **續傳**。舊版 Qt 及 PDF DLL 身分不符時拒絕續傳，保留舊頁面。新舊版本須分開處理。JPEG 發布後若中斷於憑證寫入前，需新建批次。延續第 2 版身分紀錄及原有完整性標準。

| 驗證 | 實測 |
| --- | --- |
| 正式及測試 Release | 獨立建置成功，無編譯警告。CMake 可選 Vulkan headers 未找到 |
| CTest | 1/1，含幾何、佇列及 100 次回呼失敗 |
| verify.py | 49 項通過，新增截斷、空白及 270° 旋轉。160 頁 A4 300 DPI 全部解碼，35.472 秒，峰值工作集 164.5 MiB，預留 338,449,344 位元組。GUI 取消心跳 42 次 |
| tests/verify_resume.py | 53 項通過，含舊版身分、取消重啟、損毀、鎖定、Junction、符號連結、A3 600 DPI、繁中與空格、超過 290 字元路徑 |
| tests/verify_build.ps1 | 4 項通過，編譯與部署故障、兩種封裝回復 |
| verify_deployment.py | 正式及解壓版通過，授權、版本、診斷字串、DLL 來源及乾淨 PATH 啟動 |
| 額外拒寫測試 | 暫時禁止測試目錄建立檔案和資料夾，0 張輸出，報告寫入錯誤可見，還原 ACL |
| MSVC /analyze、AddressSanitizer | C28301 三筆為 Windows SDK 與 Qt 標頭註釋，C6326 一筆為測試常數比較。ASan CTest 1/1，正常、加密、損毀、截斷、超大頁面及取消後再啟動通過，無 ASan 診斷。取消時尚未發布頁面，再啟動完成 100 頁 |

未覆蓋原廠 DLL 內部的記憶體檢查、長時間模糊測試、真實磁碟寫滿、其他機器與 Windows 版本。完整自動化轉換測試採同 SDK 的 Release 測試版。正式 EXE 的轉換結果位於 `work/publish112/正式轉換`。其他證據位於 `work` 下的 `release112.log`、`test-build112.log`、`verify112.log`、`resume112.log`、`verify-build112.log`、`analysis112.log`、`asan112.log`、`acl112.json`、`release-deployment.json` 與 `bench112.log`。

## 效能比較

相同電腦、相同 24 頁 A4 紋理 PDF、300 DPI、品質 92、512 MiB，使用 v1.1.1 歷史 Release 測試封裝與新版 Release 測試封裝，交替執行各三次。計時取程式 elapsedMs，記憶體取 Windows 峰值工作集。各次 24 張 JPEG 的逐頁 SHA-256 序列一致。

| 編碼執行緒 | 舊版中位耗時 | 新版中位耗時 | 耗時差 | 峰值工作集中位數 |
| --- | ---: | ---: | ---: | --- |
| 1 | 11,712 ms | 11,484 ms | −1.9% | 129.8 → 129.5 MiB |
| 4 | 5,646 ms | 5,946 ms | +5.3% | 196.6 → 196.4 MiB |

單執行緒預留峰值 225,632,896 位元組，四執行緒 451,265,792 位元組，兩版相同。四執行緒新版各輪為 5,946、5,288、8,653 ms，舊版為 4,499、6,501、5,646 ms。樣本波動高於中位差，未見穩定的明顯退步。

---

以下為歷史版本驗收紀錄。


# PDF to JPG_QT v1.1 驗收

日期：2026-10-23（台北）。專案：D:/projects/PDF to JPG_QT。

## 結果與範圍

唯一新增使用者功能為可選中斷續傳，每次啟動預設關閉，不保存勾選。保留 Qt PDF 渲染、JPEG 編碼、GUI/worker 分離、取消、影像記憶體預算、原子發布及不覆寫保護。

新增 resume.h 與 tests/verify_resume.py；修改 converter.cpp/.h、main.cpp、CMakeLists.txt、app.rc 及說明文件。正式 Release 不含診斷命令、故障注入或測試密碼入口。

## v1.0 基線與備份

先唯讀檢查原始碼、建置腳本、測試紀錄、dist 與 build EXE。兩份 EXE 的 SHA-256 相同：CCD340AD5190A786C98FAD5AA54B023C9A707BD4D53D749132FF4B5F32228DC2。

備份根目錄全部原始碼、建置／說明檔、assets、tests 及完整 dist（EXE、Qt plugins、CRT 與授權文件）；附逐檔 SHA-256 清單。不包含可重建的 build 暫存物。

- 本聊天：outputs/v1.0-backup、outputs/v1.0-backup-sha256.json。
- 專案內：work/backup-v1.0-before-v1.1-20261023。

原始碼先複製到隔離工作目錄，以既有 MSVC/Qt 重建驗收版，原有 46 項整合檢查通過。原始 v1.0 完整部署以乾淨 PATH 啟動並核對 DLL 來源。

## 續傳規則

一份 PDF 的輸出子資料夾是一個可選取批次。只接受一個 PDF 續傳；多份 PDF 請逐一操作。關閉時仍建立新資料夾，自動避開重名。續傳時 JPG 寫回所選批次，輸出資料夾欄位用於本次結果報告。

來源 PDF 在雜湊、開啟、渲染期間透過 Windows 分享模式禁止寫入及刪除。批次 .pdf2jpg.lock 持有 Windows 獨占 handle；不依 PID／時間猜測鎖過期，程序死亡由系統釋放持有權。同時新建批次仍由原有 mkdir 排他避開名稱衝突。

不可變 .pdf2jpg-batch.json 保存 PDF 全內容 SHA-256、檔名 stem、頁數、DPI、JPEG 品質、Qt 版本及輸出合約（Qt PDF 預設 render、向上取整尺寸、白底 RGB32、optimizedWrite=false、DPI metadata）。執行緒／預算不影響輸出身分，可在足夠驗證預算下調整。

每頁 JPG 原子發布後才原子發布 .done.json，含批次身分雜湊、頁檔名、JPG SHA-256 與尺寸。續傳先驗證全部既有頁面，憑證、JPG 雜湊、完整 JPEG 解碼與預期尺寸均正確才略過。解碼在編碼佇列開始前逐頁執行，遵守單頁影像預算檢查。

缺失／損壞 JPG 或紀錄、身分不符、未知檔案、暫存殘留均拒絕續傳，不產生新頁面，不刪除或覆寫舊檔。JPG 及憑證都不存在才視為未完成。

## 實測

1. v1.1 續傳針對性驗收 46 項通過：正常新批次、全部略過、關閉續傳重跑、調整執行緒／預算、拒絕多 PDF；DPI／品質、相同大小與時間的 PDF 內容變更；損壞／截斷／錯尺寸 JPG、缺失 JPG／憑證、損壞紀錄、Qt／輸出合約／schema 不符、未知檔案與暫存、同名資料夾、缺頁重建；取消重啟並核對舊 JPG 雜湊；中日文及超過 290 字元來源／批次路徑；並行同批次拒絕、來源改寫遭拒、正常解鎖、強制終止持鎖程序後重啟；GUI 預設與續傳控制項。
2. 真實程序終止：驗收版在 JPG 發布後、憑證發布前終止，退出碼 91；下次拒絕孤立 JPG 且保留原檔。另從外部終止持鎖程序，確認系統釋放鎖。
3. 例外注入：worker 建立、submit、JPEG 寫入、callback、憑證發布、結果序列化均在 timeout 內收尾；無發布頁面的可恢復失敗可續傳；憑證失敗留下 JPG，重啟保守拒絕且不覆寫。
4. 既有 46 項整合回歸通過：各 DPI 尺寸／metadata／白底 RGB、密碼、損毀／遺失 PDF、超大頁與預算、重跑不覆寫、路徑失敗、GUI 深淺色／取消／密碼／關閉、worker/callback/submit/write/final 故障、搶先建立同名 JPG／資料夾、雙程序不同資料夾、160 頁合成壓力測試。
5. 引擎檢查通過：6 種無效尺寸、正常算術、部分 worker 建構失敗、100 次 callback bad_alloc；reservation 歸零、drain 可取得錯誤且無卡住。
6. GUI 截圖目視檢查：續傳勾選及既有批次欄位／按鈕可見。診斷 GUI 透過實際控制項取設定；未手動逐次點選 Windows 資料夾對話框。

JSON 摘要、設定、stderr 與 GUI 截圖保存於專案 work/v1.1-verification；本聊天 outputs/test-evidence 另保存精簡證據。使用合成 PDF，未安裝套件或改全域 PATH。

## 已知限制與未實測

- v1.0 沒有身分／完成憑證，不能安全匯入續傳。請關閉續傳建立新批次。
- 孤立 JPG、壞憑證或未知殘留會保守拒絕，沒有自動修復／清理功能。舊檔保留，可關閉續傳重新轉換。
- JPG 和憑證是兩次原子發布，非跨檔交易；中間中斷不當成功。flush/rename 不保證斷電時硬體持久性。真正斷電、磁碟耗盡、ACL 拒寫、網路磁碟、其他檔案系統及 Windows 登出／關機未實測。
- 鎖協調本程式，不防具有檔案權限的外部程式惡意改寫整份批次及憑證。
- 單次 Qt 渲染、JPEG、磁碟呼叫及 JPEG 驗證不可安全強制中止，取消仍等目前呼叫返回；PDF 指紋逐 MB 檢查取消。
- 影像預算不是程序總記憶體硬上限；PDFium／Qt／字型／快取另計。全面 OOM 或原生崩潰可能無完整結果。
- 未建立一萬頁資料；160 頁合成樣本不是普遍效能保證。完整指紋與 JPG 驗證會增加續傳啟動耗時。

契約參考：[Windows CreateFileW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew)、[Qt QTemporaryFile rename](https://doc.qt.io/qt-6/qtemporaryfile.html#rename)、[Qt QImageReader](https://doc.qt.io/qt-6/qimagereader.html#read)。

## 正式部署確認

已在原 Qt 專案使用既有 Visual Studio 2026 / MSVC x64 + Qt 6.12.0 成功編譯與部署。正式 EXE：D:/projects/PDF to JPG_QT/dist/PDF-to-JPG_QT.exe，檔案版本 1.1.0。

SHA-256：DCA6D2934E3560B98587C97BF753ED92C3641C35A1F2B756FF181A6431430E71。

正式版以乾淨 PATH 啟動，Qt/PDF/Windows plugin/MSVC CRT 均由 dist 載入；另核對正式原始碼與通過測試的隔離副本相同，正式二進位不含診斷／故障入口標記。功能驗收使用同原始碼的獨立驗收版；正式版做啟動與 DLL 來源檢查，未以正式 GUI 另手動重跑全部轉換情境。

D:/projects/PDF to JPG 原 Python 專案的 223 個檔案於前後逐一核對 SHA-256 及檔案數，無變更。

## 2026-10-30 變更

部署內容調整（commit 21b2049、1adddb5 及本次）：

- Windows SDK 的 DLL（d3dcompiler_47.dll、dxcompiler.dll、dxil.dll）與 MSVC 執行階段 DLL（vcruntime140*、msvcp140*、concrt140、vccorlib140）不再隨程式散布。windeployqt 改用 `--no-compiler-runtime`，並加上 `--no-system-d3d-compiler`、`--no-system-dxc-compiler`；build.ps1 不再複製 Microsoft.VC145.CRT，且每次部署前清空 dist。
- 執行階段改由使用者安裝 Microsoft 官方最新版 Visual C++ 可轉散發套件（x64），見 README「系統需求」。Windows 10/11 已內建 d3dcompiler_47.dll。
- 本檔第 15 行「完整 dist（…CRT…）」與第 63 行「MSVC CRT 均由 dist 載入」的描述已不適用：dist 不再含 CRT，正式版改由系統載入 msvcp140.dll 等執行階段。
- 本檔為開發紀錄，不再複製進 dist。

驗證方式與結果：

- `build.ps1` 建置與部署成功；`verify_deployment.py` 通過。該腳本以只含 System32 的 PATH 啟動正式版，確認 Qt/PDF/Windows plugin 由 dist 載入、msvcp140.dll 由系統載入；並檢查 dist 不含 Windows SDK DLL、MSVC 執行階段 DLL 與 VERIFICATION.md，授權檔無占位字且與 licenses/ 一致。
- 移除 Windows SDK DLL 後，以 Windows UI Automation 操作正式版 GUI（PATH 同樣只含 System32）：啟動、經檔案對話框加入 24 頁 PDF 並轉換（完成 1、失敗 0，輸出 24 張 JPG）、開啟「關於」與「第三方授權」視窗後關閉，程式結束碼 0。測試前後備份並還原 HKCU\Software\PDF2JPG 偏好設定。
- 當時 dist 仍附帶 MSVC 執行階段；改由系統載入後僅以 verify_deployment.py 驗證啟動。本機已安裝 VC++ 可轉散發套件，未模擬未安裝的情況。
# v1.1.1 本機驗收（2026-11-21）

以乾淨的 `master`、`f9cec133ff3996c3b85325c6f8b0b066c636bc60` 為基準，在 `work/v1.1.1-20261121-171831/` 的隔離副本建置及測試。測試環境為 Windows 11 25H2 x64（26200.9974）、Visual Studio 2026 18.12.1、MSVC 19.52.37029、Windows SDK 10.0.28000.0、CMake／CTest 4.5.0、Ninja 1.12.1。兩個組態的 Ninja 規則均使用正式 `-std:c++23`。CTest 另編譯並驗證 `_MSVC_LANG >= 202302L` 與 `std::to_underlying`。

## Qt 元件來源

Qt Maintenance Tool 的 `D:/qt/components.xml` 與 `D:/qt/InstallationLog.txt` 確認安裝元件 `extensions.qtpdf.6120.61400.win64_msvc2022_64`，於 2026-11-15 更新至建置 `202611110526`。SDK 根目錄為 `D:/qt/6.12.0/msvc2022_64`，SBOM 的 Qt PDF 來源提交為 `e081473af432e2b09d17caa3ca3bffd45992a0bd`。Qt 於 2026-11-13 發布此獨立版本。發布說明記載 Chromium 安全修補基準，本次依 DLL 與 SDK 來源驗收，個別 PDFium CVE 的適用性未確認。 [Qt 正式公告](https://lists.qt-project.org/pipermail/announce/2026-November/000691.html) · [Qt 6.140.0 發布說明](https://code.qt.io/cgit/qt/qtreleasenotes.git/about/qtwebengine/6.140.0/release-note.md)

| 正式封裝檔案 | 檔案版本 | SHA-256 | Authenticode |
|---|---|---|---|
| `Qt6Pdf.dll` | 6.140.0.0 | `bd0de9654ce7eb950e1c57f36e706da09e7d49da4cdd11a41934d53ab14398ea` | The Qt Company Oy，有效，2026-11-11 08:59:00 台灣時間 |
| `imageformats/qpdf.dll` | 6.140.0.0 | `ac2c04d4f59fd012568dac5fe1d3700b7975d68545111c47f7a781ec2aaba197` | The Qt Company Oy，有效，2026-11-11 09:01:54 台灣時間 |
| `Qt6Gui.dll` | 6.12.0.0 | `37c79b48b9cc2d9a03d21410c26fea683d236f9280f5c9aaab85d980759f2835` | 套件與 SDK 逐位元組相同 |
| `imageformats/qjpeg.dll` | 6.12.0.0 | `9e67dc18c9f67141f5da20646b63a5ee4a57f8cfdad6b1b3c4c5f70e49ace065` | 套件與 SDK 逐位元組相同 |

舊公開版 `Qt6Pdf.dll` 的 SHA-256 為 `aa0e0c688d5991b0b075d241d39901b15a641d3b9c4e4b1f82f4b391b5ed6447`。新版 CMake 快取與 Qt 工具路徑均在選定 SDK 下，部署的 23 個 Qt DLL 逐一與 SDK 核對。正式 EXE 啟動時將 PATH 設為 System32，Qt 由隨附封裝載入，MSVC 執行階段由 Windows 系統載入。授權檔與通知核對通過。

## 測試結果

| 測試 | 結果 | 隔離副本中的證據 |
|---|---|---|
| CMake Configure／Build，Release 及 `-Testing` | 兩組均通過 | `work/production-build.log`、`work/testing-build.log` |
| CTest | 1／1 通過 | `work/ctest.log` |
| PDF、JPG 與 GUI 整合 | 47 項通過，包含正常與異常 PDF、多頁、文字註解、可見矩形遮罩、底層文字對照、取消、輸出衝突與 160 頁既有測試 | `work/verify-20261121-173058/summary.json` |
| 續傳、記憶體與 Windows 路徑 | 52 項通過，包含 A3／600 DPI 轉檔與另啟程序續傳、低預算拒絕、舊格式、元件與輸出契約不符、JPEG 損毀與尺寸不符、Junction 及 Symbolic Link | `work/resume-20261121-173059/summary.json` |
| 實際不同 Qt PDF 建置 | 9 月 DLL 產生批次，11 月 DLL 安全拒絕續傳，原檔逐一雜湊相同。僅使用合成 PDF | `work/qt-pdf-build-comparison/summary.json` |
| 現有封裝保護 | 4 項通過，包含編譯失敗、`-Testing` 部署失敗，以及正式版與測試版兩種候選封裝移動失敗的回復 | `work/build-verification-20261121-172857/summary.json` |
| 正式封裝 | 乾淨 PATH 啟動、DLL 來源與雜湊、授權、版本及診斷入口檢查通過 | `work/release-deployment.json` |

A3 合成檔在 600 DPI 產生 7016 × 9922 的 RGB JPG。1,024 MiB 預算通過轉換與續傳，768 MiB 續傳安全拒絕。Qt 的解碼上限設定為 306 MiB，另有 8,000 萬像素及單頁預算檢查。新版使用第 2 版批次紀錄及含可見註解的輸出契約。第 1 版批次應另建輸出，已測試保留既有 JPG。

共用路徑方面，續傳會拒絕直接選取 Junction 或 Symbolic Link。以一般 NTFS 目錄和無共享模式持有合成鎖檔時，Windows 拒絕改名該批次及其父目錄。工作磁碟有繼承的 `Authenticated Users` 修改權限範例，可寫的共用路徑仍須仰賴目錄 ACL。未證實越界寫入，因此保留現有 I/O 架構。未測跨帳號並行改路徑、SMB、其他檔案系統、舊 Windows 或真正磁碟耗盡。註解轉換沒有安全遮蔽或資料移除保證。

## 本機封裝（來源聲明修正前）

- `release/PDF-to-JPG-Qt-1.1.1-Windows-x64-Portable.zip` 的 SHA-256 為 `de9ee5109bca21a541b871cc3f8446ca6c05c760f00d4c65f18682cd58e3c677`。解讀 ZIP 後，87 個檔案均與候選 `dist` 逐一比對相同。
- 正式 EXE 的 SHA-256 為 `0c386e42b70155a772d4f18cad797cebbaf484383a9bcaac064eee87800475b8`。`release/SHA256SUMS.txt` 與 `release/dist-file-sha256.json` 保存封裝及各檔案雜湊。
- 本機候選已通過約定的驗收。正式 v1.1.0 本機產物保留，GitHub Tag 與 Release 維持原狀。

## v1.1.1 正式候選的來源聲明驗收

發布前核對發現初次候選的 Qt PDF 原始碼聲明仍指向 `d505fc23640d2bd6345e6483eb73daf4e19f5829`。正式 SDK 的 `qtpdf-6.140.0.spdx` 記載 `e081473af432e2b09d17caa3ca3bffd45992a0bd`。更新聲明後，在 `work/v1.1.1-release-final/` 重新建置 Release 及 `-Testing`，重新驗證 Qt PDF DLL 與外掛的 6.140.0.0 版本、Qt 簽章與 SHA-256。原列 qtbase 提交與 SDK SBOM 一致。

- 從正式 EXE 核對 Qt 資源表與 `:/THIRD_PARTY_NOTICES.md` 內容。內嵌聲明、候選 `dist` 與原始碼副本三者逐位元組一致。
- CTest **1／1 通過**。正式 EXE 在 PATH 僅含 System32 時啟動成功，DLL 來源、23 個 Qt DLL 的 SHA-256、授權全文、版本與診斷入口檢查均通過。
- 將新 ZIP 解壓至獨立資料夾，逐一比對全部 **87 個檔案**。相對於修正前候選，只有 EXE 與第三方聲明的檔案雜湊變更。授權全文及 Qt DLL 完全相同。
- 程式邏輯未變更。47 項整合及 52 項續傳測試沿用前述驗收結果。各別 PDFium CVE 的適用性仍未確認。

| 產物 | SHA-256 |
|---|---|
| Portable ZIP | `3052b3b3e967c9bfcfa661736d244e0880aa577e7677f78e504472baca7fe33c` |
| SHA256SUMS.txt | `00f9ecbe9abdf826dfda2843ba6c73e359b4fd61022ab08b786648da4634c001` |
| 正式 EXE | `705e5edad3761900ecc98148c7806dc103cf3f403b9d94367c0d45197e1432ec` |
| EXE 內嵌聲明與隨附聲明 | `5d1742989cdb2fa526eb35cc8c98ee84438e6e74d6b3c6241da729584ed8da0c` |
