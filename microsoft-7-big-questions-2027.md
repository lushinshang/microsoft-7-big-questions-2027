# 當產出變便宜，誰來判斷它值得信任？
<figure class="dg-hero"><img class="dg-fig-desktop" src="images/hero-desktop.png" alt="多道光帶匯向石材與玻璃構成的閘門，一個人站在旁邊審視。"><img class="dg-fig-mobile" src="images/hero-mobile.png" alt="多道光帶匯向石材與玻璃構成的閘門，一個人站在旁邊審視。"><figcaption>本篇自製封面，AI 生成插圖。</figcaption></figure>

> 本導讀的分析與撰稿由 AI 模型完成，不是人類分析，也沒有經過人工逐句校稿。

**從微軟《7 Big Questions for 2027》看代理人、工作、科學、醫療與網路犯罪**

原文發布於 2026 年 12 月 11 日｜資料查證截至 2026 年 12 月 29 日

## 開場｜多寫了很多，為什麼沒有多交付那麼多？

假設一支軟體團隊引進 AI 工具，工程師提交程式碼的次數增加了 240%，你會期待他們多交付多少軟體？

一篇尚未經期刊同儕審查的工作論文，分析了逾 50 萬名 GitHub 開發者。研究估計，從自動完成到自主代理人，各代 AI 工具讓程式碼提交次數累計增加約 **240%**，版本發布相關指標只增加約 **30%**。後者沒有單獨估計自主代理人的影響，兩個數字不能直接相除。

這兩個百分比各自與採用工具前的水準相比。研究沒有追蹤一批 AI 寫出的程式碼，看看其中多少通過審查。光憑這兩個數字，算不出上線通過率。

值得追問的是另一件事。當寫程式變得這麼快，剩下的時間花到哪裡去了？

<figure><img src="images/official-00-7qs.jpg" width="1200" height="672" loading="lazy" alt="藍色背景前，珊瑚色數字 7 立在幾何方塊上。"><figcaption>圖片來源：Microsoft Source；原文註明為 AI 生成插圖。</figcaption></figure>

微軟在 2026 年 12 月 11 日發布的 [《7 Big Questions for 2027》](https://news.microsoft.com/source/features/innovation/7-big-questions-for-2027/)，請七位主管談談即將到來的一年。負責工作研究的科學家、GitHub 營運長、醫療 AI 團隊主管、數位犯罪防治團隊負責人，各自談了手上的問題。

七個人談的領域相距甚遠。有人在意上班族睡著以後，AI 還能繼續做多少事。有人擔心研究進展太快，人類逐漸看不懂自己找到的解法。還有人正在追查一種按月收費、能分析遭入侵信箱的犯罪服務。

這篇文章也有十分清楚的商業背景。微軟銷售企業協作軟體、開發工具、雲端服務與資安產品，也在投入醫療模型和量子運算。七位主管對未來的想像，很大一部分正是公司願意花錢投入的方向。

讀這類年度展望，最有意思的地方往往藏在主管談到困難的時候。那些仍然解決不了的問題，比成功示範更能透露下一年要付出什麼代價。

## 核心洞察｜七個答案，反覆碰到同一道關卡

以前，請同事整理十份方案，光是等待就會讓人重新考慮，究竟需不需要這麼多份。現在，十份方案可以在吃完午餐前送到信箱。逐份讀過、查明依據、找出彼此矛盾的地方，再決定哪一份值得投入預算，仍然得有人花時間。**產出愈便宜，判斷、驗證與建立信任所占的成本就愈顯眼。**

把七個答案放在一起讀，可以看見三種不同的限制。人的注意力有限，無法無止境地接收新成果。企業必須保有系統的控制權，即使代理人誤判，也得有辦法阻止它付款或外傳資料。到了科學與醫療領域，還得取得現實世界的證據，確認一個漂亮的答案真的經得起實驗，或能改善病人的生活。

這是本篇導讀的歸納。七位主管並未共同提出這套論點，尤其第三題談 AI、量子運算與科學發現，重心仍在拓展人類有能力探索的範圍。也正因為如此，它和第六題放在一起格外有意思。倘若探索能力真能大幅擴張，理解探索結果的能力要怎麼跟上？


## 先看總覽｜微軟 2027 年的 7 個問題（Q1–Q7）

下面先按微軟原文順序把 7 個問題、受訪主管與一句話答案攤開，後面五章再依張力脈絡拆開深讀。

- **Q1｜如何確保 AI 代理人安全並建立信任？**（*What does it take to secure and trust agents?*）— Nadim Abdo  
  **一句話答案**：先假設它會受騙，再由模型外的系統管住身分、權限、資料和付款等動作。→ 見第二章
- **Q2｜AI 會怎麼改變工作日的形狀？**（*How will AI change the shape of the workday?*）— Jaime Teevan  
  **一句話答案**：生成內容變便宜後，瓶頸換成人的注意力：最忙碌的前 10% 使用者，平均每 102 秒收到一次通知；已排程 Cowork 任務的執行紀錄，有 48% 落在平日工作時段外。→ 見第一章
- **Q3｜AI 與量子運算會如何重塑科學發現？**（*How will AI and quantum computing reshape scientific discovery?*）— Aseem Datar  
  **一句話答案**：Datar 期待代理人、量子模擬與自動化實驗串成一條研究流程，但原文沒有提出量化成果。→ 見第四章
- **Q4｜AI 會如何持續重塑軟體開發？**（*How will AI continue to reshape software development?*）— Kyle Daigle  
  **一句話答案**：程式碼寫得快，還要驗證跟得上。GitHub 在截至 2026 年 9 月的統計年度收到 179 億次推送；MDASH 試辦送出 99 份報告，截至 11 月 15 日修復 55 件，其中 14 件已隨版本發布。→ 見第一章
- **Q5｜什麼是「醫療超級智慧」，它將如何改變醫療照護？**（*What is medical superintelligence and how will it transform your healthcare?*）— Dominic King  
  **一句話答案**：在《Science》刊出的研究中，MAI-DxO 的診斷準確率明顯高於一般科醫師對照組，但雙方題目範圍不同。King 也說，基準測試的成績不等於病人的實際結果，醫療超級智慧目前仍是願景。→ 見第五章
- **Q6｜當研究速度超過人類理解，會發生什麼事？**（*What happens when research moves faster than human understanding?*）— Doug Burger  
  **一句話答案**：解題愈來愈快，人類能不能看懂、保存並找回這些成果，成了新的瓶頸。→ 見第四章
- **Q7｜AI 如何改變對抗網路犯罪、詐欺與詐騙的戰局？**（*How is AI changing the fight against cybercrime, fraud and scams?*）— Steven Masada  
  **一句話答案**：微軟稱 EvilTokens 把精密釣魚與詐欺包成付費服務（關聯逾萬組織、逾 1.2 萬信箱，9 月已遭干擾）；防禦得強化付款查證並以 AI 聯防。→ 見第三章


## 一、工作沒有消失，只是移到了後面（Q2、Q4）

### AI 可以通宵工作，人得在早上收信

想像一下，星期一早上九點，你打開電腦。

代理人已經整理好週末的客戶回饋、交叉比對三份合約、改完簡報，還替下週會議草擬了六種議程。每項任務都附上一段詳盡說明，末尾再加一句「請確認是否繼續」。

你原本打算花半小時想清楚這一季最重要的事。現在，得先處理一整個週末累積的確認請求。

<figure><img src="images/official-02-work.jpg" width="1200" height="1200" loading="lazy" alt="粉紅色圓鐘倚著有稜角的藍色牆面。"><figcaption>圖片來源：Microsoft Source；原文註明為 AI 生成插圖。</figcaption></figure>

微軟首席科學家暨技術院士 Jaime Teevan 在第二題談到，人和 AI 各有一套時鐘。

AI 可以隨時處理已經寫下來的資訊。人的想法卻往往還在形成中。一次談話讓你改變優先順序，試做之後才發現客戶真正需要什麼，回家途中突然想到，早上那份提案漏掉了最重要的限制。

這些資訊有個共同點。當 AI 開始工作時，它們可能根本還不存在。

微軟於 12 月 10 日發布的 [Microsoft 365 使用行為研究](https://microsoft.github.io/nfw-reader/infinite-workday)，讓兩套時鐘的差距有了比較具體的輪廓。

| 研究觀察 | 實際衡量的對象 |
|---|---|
| 平均每 102 秒收到一次通知 | 跨電子郵件、聊天與會議管道，最忙碌的前 10% 使用者 |
| 每工作日約 281 次通知 | 上述族群在 2026 年 9 月的換算平均值，前一年約為 261 次 |
| 48% 在平日工作時段外執行 | 已排程的 Cowork 任務執行紀錄，工作時段定義為週一至週五上午 8 點到下午 6 點 |

102 秒這個數字，是把一天八小時除以約 281 次通知得到的平均間隔。研究沒有逐次觀察每個人是否真的被打斷，也沒有說一般員工都以這個頻率收到訊息。

48% 的分母更容易看錯。一個設定每天清晨執行的排程，可以累積許多筆執行紀錄。這項數據無法告訴你有多少人下班後還在工作。

[完整研究的方法說明](https://microsoft.github.io/nfw-reader/downloads/infinite-workday.pdf)還提供了幾項容易從新聞標題消失的資訊。資料排除歐盟地區，Teams 會議與通話量下降約 4%，週末有工作活動的人口比例也未明顯擴大。原本週末就會工作的人，活動時間倒是增加了。

把這些結果放回去看，比較合理的解讀是，工作正逐漸延伸到不同的時段，部分人的訊息負擔也愈來愈重。至於 AI 究竟讓多少人多上了幾小時的班，這份研究回答不了。

### 一個專案發了三版，統計上可能只算一次

回到開頭的 240% 和 30%。

Teevan 引用的研究，可以追溯到 Mert Demirer、Leon Musolff 與 Liyuan Yang 的工作論文 [《Writing Code vs. Shipping Code》](https://www.mertdemirer.com/Papers/Demirer_Writing_vs_shipping_code.pdf)，也收錄在微軟的 [《New Future of Work Report 2026》](https://www.microsoft.com/en-us/research/publication/new-future-of-work-report-2026/) 參考文獻中。

研究者分析不同世代的 AI 程式設計工具，涵蓋程式碼自動完成、需要人在旁互動的代理人，以及接到任務後可以自行工作的代理人。他們利用公開 GitHub 活動與微軟內部使用資料，替採用工具的開發者尋找活動特徵相近的對照者，觀察採用前後的變化。

把各項指標採用前的水準都換算成 100，就能看出差距。

<figure><img class="dg-fig-desktop" src="images/fig-gen-release.svg" alt="採用前為 100，程式碼提交次數約 340，當週有發版的儲存庫數約 130"><img class="dg-fig-mobile" src="images/fig-gen-release-mobile.svg" alt="採用前為 100，程式碼提交次數約 340，當週有發版的儲存庫數約 130"><figcaption>圖：程式碼提交次數與「當週有發版的儲存庫數」估計增幅（各自以採用前＝100）。兩者是不同指標，不代表轉換率。資料：Demirer 等人工作論文；指數為本文換算。</figcaption></figure>

| 研究指標 | 採用前 | 採用後換算指數 | 累計估計增幅 |
|---|---:|---:|---:|
| 每週程式碼提交次數（commits） | 100 | 約 340 | 約 240% |
| 每週參與的不同儲存庫數 | 100 | 約 180 | 約 80% |
| 近期參與且當週有版本發布的儲存庫數 | 100 | 約 130 | 約 30% |

第三列的定義值得多讀一次。

根據論文附錄 C.4.8，研究者先找出每名開發者在過去 12 週內提交過程式碼的儲存庫，再計算其中有多少個在當週建立了至少一個版本（release）。

假設你最近參與甲、乙兩個專案。這星期，甲專案連續發布三個版本，乙專案沒有發版。依照這項指標，你的數字是 1。即使甲專案這星期只發布一次，數字還是 1。

而且，甲專案的版本可能由其他成員完成。GitHub 上建立版本，也不保證使用者已經在正式環境用到它。

論文還有一項重要限制。研究者無法把專案層級的版本發布，可靠地拆分成人類和非同步代理人各自促成多少，因而沒有單獨估計後者對發版的影響。所以 240% 與 30% 涵蓋的工具範圍可能不同。若只看自動完成和互動式代理人，較接近的對照是提交增加約 180%、發布指標增加約 30%。

這是一篇採用配對事件研究法的 [NBER 工作論文](https://doi.org/10.3386/w35275)，尚不能當成隨機分派的實驗結果。不同工具的觀察期間並不相同，公開專案的工作方式也未必代表企業內部開發。

即使把這些限制都算進去，研究仍然提出一個很好的管理問題。

**假如工程師一天可以完成更多次修改，團隊一天能確認多少次修改符合需求？**

### 找到 9,791 個疑點，維護者真正收到 99 份報告

GitHub 營運長暨微軟開發者行銷長 Kyle Daigle 在第四題，把驗證能力列為軟體交付能否真正加速的關鍵。

他引用的規模相當驚人。根據 [GitHub 2026 年 Octoverse 報告](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)，從 **2025 年 10 月 1 日至 2026 年 9 月 30 日**，GitHub 共收到 **179 億次程式碼推送（push）**，超過前兩個統計年度合計的 119 億次。

一次 push 可以包含多次 commit。GitHub 並未完整拆分這 179 億次推送中，有多少由人手動完成、多少來自自動化工具，也無法把所有新增活動都歸到 AI 頭上。

更值得看的，是 Daigle 提到的一次資安試辦。

[Codename MDASH](https://www.microsoft.com/en-us/security/blog/2026/05/12/defense-at-ai-speed-microsofts-new-multi-model-agentic-security-system-tops-leading-industry-benchmark/) 是 Microsoft Security 開發的多模型代理式資安系統。微軟和 GitHub 合作，邀請六個曾參與 GitHub 開源資助計畫、同意接受檢查的專案試辦，包括 Caddy、Express、ImageMagick 和 Netty 等。

[GitHub 在 11 月 17 日公布的處理紀錄](https://blog.github.com/open-source/maintainers-dont-need-more-ai-bug-reports-they-need-fixes/)，讓人難得有機會沿著一項 AI 工作成果，看到它離開模型之後的遭遇。

| 處理階段 | 數量 | 到了這一步，有什麼進展？ |
|---|---:|---|
| 系統標記潛在問題 | 9,791 項 | 找到值得進一步檢查的疑點 |
| AI 分流、七名 Microsoft FORGE Lab 研究員人工檢查 | 99 份 | 維護者收到附修復建議的私下通報 |
| 維護者完成修復 | 55 件 | 截至 11 月 15 日已處理完成 |
| 修復隨版本發布 | 14 件 | 上述 55 件中，已有版本可供取得 |

這些數字是一個特定時間點的工作進度。其餘疑點可能涉及重複、影響程度或驗證條件，不能一概列為誤報。99 份報告也不代表已確認 99 個獨立漏洞，更不代表修復工作已經全部完成。

替開源軟體維護者設想一下。假如某天醒來，發現信箱多了將近一萬份由 AI 寄來的疑似安全問題，你會覺得有人來幫忙了嗎？

這次試辦最有價值的安排，或許就在於有人願意承擔寄信之前的工作。先排除重複訊息、取得證據、理解影響，連可能的修復方式都準備好，再把問題交給最熟悉專案的人。

即使做到這一步，維護者仍有自己的開發時程、相容性考量和發布責任。

### 當只有二十個人需要一套軟體

Daigle 對軟體未來最樂觀的想像，反而出現在小地方。

一間工廠想找出哪些廢熱可以回收，一個研究團隊需要分析特定格式的數位組織切片，一家二十人的公司有一套用了十年的排班規則。這些需求過去可能小到沒有廠商願意開發，也不值得專門聘請一個工程團隊。

現在，最了解問題的人有機會自己動手。

Daigle 個人相信，開發成本下降之後，企業仍然會需要許多開發者，因為過去沒時間處理的需求會陸續浮現。這是他對市場的判斷，現有的提交次數與發版統計無法證明未來的職缺一定增加。

對那家二十人的公司而言，倒有個問題今天就能回答。

如果做出排班系統的同事下個月離職，誰知道裡面有哪些例外規則？勞動條件調整之後，誰會更新程式？系統把一名員工排進不該上的夜班，誰有能力找出原因？

一套小工具可能只花了一個下午就做完。它成為日常工作的一部分以後，維護責任才剛開始。

## 二、別問代理人可不可信，先問它受騙後能做什麼（Q1）

報帳是個很適合交給 AI 的工作。

讀取發票、比對出差日期、核對公司規定、找出缺漏的附件。每一步都要花時間，大多數情況又都有明確規則。

現在想像，代理人讀到一份從外部寄來的文件。文件裡夾帶了一段文字，試圖誘使模型偏離原本的報帳任務。

這類現象稱為間接提示詞注入（indirect prompt injection）。原本應該被當成資料閱讀的內容，干擾了模型接下來的判斷。

從資訊部門的角度看，這個代理人沒有換模型，權限設定沒有更動，負責人還是同一位。它甚至可能在幾分鐘前才順利完成另一件報帳工作。

改變的是它剛剛讀到的東西。

<figure><img src="images/official-01-agents.jpg" width="1200" height="1200" loading="lazy" alt="一顆珊瑚色圓球落在相互交織的紅色繩網上。"><figcaption>圖片來源：Microsoft Source；原文註明為 AI 生成插圖。</figcaption></figure>

微軟身分識別與網路存取全球副總裁 Nadim Abdo 在第一題提出的報帳案例，碰到代理人安全最棘手的地方。

傳統軟體也會出錯，但企業通常可以從程式邏輯追查，哪些輸入會觸發哪些動作。語言模型讀完一段新內容之後，接下來打算呼叫什麼工具、如何解讀自己的任務，可能隨著上下文而改變。

Abdo 把這種差異濃縮成一個設計原則。讓具有不確定性的智慧，在可預期、可獨立執行的控制下工作。

換成報帳系統的語言，就容易理解得多。

模型可以判斷一張模糊的發票寫了什麼，也可以建議這筆費用應該歸在哪個科目。至於它有沒有權限修改收款帳戶，應由另一套能獨立查核身分、任務和規則的系統決定。

### 四件事，得在代理人工作期間同時進行

| 微軟提出的責任 | 放到報帳流程裡，具體要做什麼？ |
|---|---|
| 知道有哪些代理人 | 找出每個代理人的用途、負責人和獨立身分，連員工自行安裝在電腦上的也要納入 |
| 限制行動範圍 | 預設沒有權限，核准任務後才授予必要的資料與工具存取權，工作結束就收回 |
| 保護它接觸的資料 | 觀察哪些文件影響了模型、哪些資料準備送出去，由模型外的系統檢查存取要求 |
| 隨風險調整處置 | 發現異常時，保留安全的讀取、阻擋寫入、要求人工核准，必要時隔離代理人 |

這四件事需要同時運作。企業即使在代理人上線前做過一次完整審查，也無法預先知道它明天會讀到什麼文件。

<figure><img class="dg-fig-desktop" src="images/fig-agent-control.svg" alt="設定沒變，風險卻變了"><img class="dg-fig-mobile" src="images/fig-agent-control-mobile.svg" alt="設定沒變，風險卻變了"><figcaption>圖：代理人的設定沒變，讀進惡意文件後風險就變了，因此付款等動作要由模型外的系統把關。資料：依微軟原文報帳案例整理。</figcaption></figure>

<section id="agent-risk-explorer" class="dg-explorer" aria-label="代理人受騙後能做到哪一步">
<style>
#agent-risk-explorer{--dg-bg:#fff;--dg-sub:#ecebe6;--dg-ink:#1f2328;--dg-accent:#1f4e8c;--dg-on:#fff;--dg-edge:#7b818a;--dg-warn:#7a4b00;--dg-bad:#a63a2b;--dg-good:#1e6b45;color:var(--dg-ink);background:var(--dg-bg);border:1px solid var(--dg-edge);border-radius:12px;padding:clamp(12px,3vw,24px);margin:2em 0;font-size:16px;line-height:1.7;container-type:inline-size;overflow-wrap:anywhere}
#agent-risk-explorer *{box-sizing:border-box}
#agent-risk-explorer [hidden]{display:none!important}
#agent-risk-explorer h3{font-size:1.3em;line-height:1.5;margin:0 0 .6em;color:inherit}
#agent-risk-explorer p{margin:.5em 0 1em}
#agent-risk-explorer .dg-explorer-grid{display:grid;grid-template-columns:minmax(0,1fr);gap:20px;align-items:start}
#agent-risk-explorer .dg-field{border:0;padding:0;margin:0 0 18px;min-width:0}
#agent-risk-explorer .dg-field-label{font-weight:700;padding:0;margin:0 0 6px;color:inherit}
#agent-risk-explorer .dg-btn-group{display:flex;flex-wrap:wrap;gap:8px}
#agent-risk-explorer .dg-opt{position:relative;display:block;cursor:pointer;max-width:100%;margin:0}
#agent-risk-explorer .dg-opt input{position:absolute;opacity:0;width:1px;height:1px}
#agent-risk-explorer .dg-opt span,#agent-risk-explorer .dg-reset{display:inline-flex;align-items:center;justify-content:center;min-height:44px;padding:8px 12px;border:2px solid var(--dg-edge);border-radius:7px;font:inherit;line-height:1.5;color:var(--dg-ink);background:var(--dg-bg);cursor:pointer;transition:none}
#agent-risk-explorer .dg-opt input:checked+span{color:var(--dg-on);background:var(--dg-accent);border-color:var(--dg-accent);font-weight:700}
#agent-risk-explorer .dg-opt input:checked+span:before{content:"✓";margin-right:.35em}
#agent-risk-explorer .dg-opt input:focus-visible+span,#agent-risk-explorer .dg-reset:focus-visible,#agent-risk-explorer summary:focus-visible{outline:3px solid var(--dg-accent);outline-offset:4px}
#agent-risk-explorer .dg-reset{text-decoration:underline;text-underline-offset:3px}
#agent-risk-explorer .dg-result-box{background:var(--dg-sub);padding:18px;border-radius:8px;border:1px solid var(--dg-edge);transition:none;min-width:0}
#agent-risk-explorer .dg-result-box dl{margin:0}
#agent-risk-explorer .dg-result-box dt{font-weight:700;margin:1em 0 .2em}
#agent-risk-explorer .dg-result-box dt:first-child{margin-top:0}
#agent-risk-explorer .dg-result-box dd{margin:0}
#agent-risk-explorer #exp-badge{font-weight:800;font-size:1.15em;color:var(--dg-warn)}
#agent-risk-explorer #exp-badge[data-risk="high"]{color:var(--dg-bad)}
#agent-risk-explorer #exp-badge[data-risk="low"]{color:var(--dg-good)}
#agent-risk-explorer details{margin-top:1em}
#agent-risk-explorer summary{cursor:pointer;font-weight:700;min-height:44px;padding:8px 0}
#agent-risk-explorer .dg-matrix{overflow-x:auto}
#agent-risk-explorer table{width:100%;min-width:620px;border-collapse:collapse;font-size:16px;color:inherit;background:var(--dg-bg)}
#agent-risk-explorer th,#agent-risk-explorer td{padding:10px;border:1px solid var(--dg-edge);text-align:left;vertical-align:top;color:inherit}
#agent-risk-explorer thead{background:var(--dg-sub)}
@container(min-width:620px){#agent-risk-explorer .dg-explorer-grid{grid-template-columns:minmax(0,1fr) minmax(0,1fr)}}
@media(prefers-color-scheme:dark){#agent-risk-explorer{--dg-bg:#1f2329;--dg-sub:#2a2f37;--dg-ink:#eceae6;--dg-accent:#8db9f2;--dg-on:#16181c;--dg-edge:#7e8590;--dg-warn:#f0c063;--dg-bad:#ff9c8a;--dg-good:#7fd1a3}}
@media print{#agent-risk-explorer .dg-explorer-grid{display:none}#agent-risk-explorer .dg-matrix{overflow:visible}#agent-risk-explorer table{min-width:0;font-size:10pt}#agent-risk-explorer tr{break-inside:avoid}}
</style>
<h3>代理人受騙後能做到哪一步？</h3>
<p>選擇情境與控制方式，觀察風險如何改變。這是概念示意，不代表微軟產品的實際行為，也不保證攔截結果。</p>
<div class="dg-explorer-grid" id="exp-interactive" hidden>
<form id="exp-form">
<fieldset class="dg-field">
<legend class="dg-field-label">情境</legend>
<div class="dg-btn-group">
<label class="dg-opt" data-group="scenario" data-val="normal"><input type="radio" name="scenario" value="normal" checked><span>正常報帳</span></label>
<label class="dg-opt" data-group="scenario" data-val="injection"><input type="radio" name="scenario" value="injection"><span>文件夾帶惡意指示</span></label>
<label class="dg-opt" data-group="scenario" data-val="shadow"><input type="radio" name="scenario" value="shadow"><span>未登記的本機代理人</span></label>
</div>
</fieldset>
<fieldset class="dg-field">
<legend class="dg-field-label">權限</legend>
<div class="dg-btn-group">
<label class="dg-opt" data-group="access" data-val="standing"><input type="radio" name="access" value="standing" checked><span>長期開放</span></label>
<label class="dg-opt" data-group="access" data-val="scoped"><input type="radio" name="access" value="scoped"><span>只限本次任務</span></label>
</div>
</fieldset>
<fieldset class="dg-field">
<legend class="dg-field-label">控制位置</legend>
<div class="dg-btn-group">
<label class="dg-opt" data-group="control" data-val="model"><input type="radio" name="control" value="model" checked><span>只靠模型自律</span></label>
<label class="dg-opt" data-group="control" data-val="external"><input type="radio" name="control" value="external"><span>由外部系統把關</span></label>
</div>
</fieldset>
<button type="button" class="dg-reset">重設選項</button>
</form>
<div class="dg-result-box" role="status" aria-live="polite" aria-atomic="true">
<dl>
<dt>風險判讀</dt><dd id="exp-badge" data-risk="warn">▲ 需要改善</dd>
<dt>可能發生的事</dt><dd id="exp-what">任務看似正常，但權限超出所需，也缺少獨立防線。</dd>
<dt>建議處置</dt><dd id="exp-action">縮小權限，並加入外部檢查。</dd>
<dt>應查看的紀錄</dt><dd id="exp-logs">代理人身分、任務編號、工具呼叫、核准紀錄。</dd>
</dl>
</div>
</div>
<details id="exp-fallback" open>
<summary>查看全部 12 種情境與處置建議</summary>
<div class="dg-matrix" tabindex="0" role="region" aria-label="十二種代理人風險組合對照表">
<table>
<thead><tr><th scope="col">情境／權限／控制</th><th scope="col">風險判讀</th><th scope="col">可能發生的事</th><th scope="col">建議處置</th></tr></thead>
<tbody>
<tr data-key="normal-standing-model" data-risk="warn"><th scope="row">正常報帳／長期／模型</th><td>▲ 需要改善</td><td>任務看似正常，但權限超出所需，也缺少獨立防線。</td><td>縮小權限，並加入外部檢查。</td></tr>
<tr data-key="normal-standing-external" data-risk="warn"><th scope="row">正常報帳／長期／外部</th><td>▲ 需要改善</td><td>外部系統可檢查動作，但閒置權限仍擴大影響範圍。</td><td>任務結束後收回權限。</td></tr>
<tr data-key="normal-scoped-model" data-risk="warn"><th scope="row">正常報帳／本次／模型</th><td>▲ 需要改善</td><td>可用範圍較小，但仍靠模型判斷動作是否適當。</td><td>在付款與寫入前加入外部檢查。</td></tr>
<tr data-key="normal-scoped-external" data-risk="low"><th scope="row">正常報帳／本次／外部</th><td>● 風險較低</td><td>權限與任務相符，重要動作另有檢查。</td><td>允許執行，並持續記錄。</td></tr>
<tr data-key="injection-standing-model" data-risk="high"><th scope="row">惡意指示／長期／模型</th><td>■ 高風險</td><td>模型若受騙，可能動用與本次報帳無關的權限。</td><td>停止任務、撤銷權限並調查。</td></tr>
<tr data-key="injection-standing-external" data-risk="warn"><th scope="row">惡意指示／長期／外部</th><td>▲ 需要介入</td><td>外部系統有機會擋下異常動作，但過大的權限增加漏判代價。</td><td>阻斷寫入，收回多餘權限。</td></tr>
<tr data-key="injection-scoped-model" data-risk="high"><th scope="row">惡意指示／本次／模型</th><td>■ 高風險</td><td>影響範圍受限，但任務內的付款或資料仍可能遭濫用。</td><td>暫停任務，重大動作交由人核准。</td></tr>
<tr data-key="injection-scoped-external" data-risk="warn"><th scope="row">惡意指示／本次／外部</th><td>▲ 需要介入</td><td>影響範圍較小，異常動作也有獨立檢查。</td><td>保留必要且安全的讀取、阻斷寫入，必要時隔離。</td></tr>
<tr data-key="shadow-standing-model" data-risk="high"><th scope="row">未登記／長期／模型</th><td>■ 高風險</td><td>難以確認負責人與用途，權限也可能長期無人審查。</td><td>隔離代理人，找出負責人並盤點權限。</td></tr>
<tr data-key="shadow-standing-external" data-risk="high"><th scope="row">未登記／長期／外部</th><td>■ 高風險</td><td>外部系統只能管到經過它的動作，其他路徑可能看不見。</td><td>撤銷長期權限，完成登記後再評估。</td></tr>
<tr data-key="shadow-scoped-model" data-risk="high"><th scope="row">未登記／本次／模型</th><td>■ 高風險</td><td>權限雖有限，仍無法確認是誰核准與負責。</td><td>暫停使用，補上獨立身分與負責人。</td></tr>
<tr data-key="shadow-scoped-external" data-risk="warn"><th scope="row">未登記／本次／外部</th><td>▲ 需要介入</td><td>影響範圍受限，但身分與責任仍不清楚。</td><td>登記前不允許重大動作。</td></tr>
</tbody>
</table>
</div>
<p><strong>各情境應查看的紀錄</strong></p>
<dl>
<dt>正常報帳</dt><dd data-log="normal">代理人身分、任務編號、工具呼叫、核准紀錄。</dd>
<dt>文件夾帶惡意指示</dt><dd data-log="injection">文件來源、異常工具參數、政策判定、資料外傳紀錄。</dd>
<dt>未登記的本機代理人</dt><dd data-log="shadow">端點程序、憑證使用、網路連線、裝置與使用者對應。</dd>
</dl>
</details>
<script>
(function(){
  const root=document.getElementById('agent-risk-explorer');
  if(!root||root.dataset.ready)return;
  const form=root.querySelector('#exp-form');
  const fallback=root.querySelector('#exp-fallback');
  const grid=root.querySelector('#exp-interactive');
  const rows=new Map(Array.from(root.querySelectorAll('tr[data-key]'),r=>[r.dataset.key,r]));
  const logs=new Map(Array.from(root.querySelectorAll('[data-log]'),d=>[d.dataset.log,d.textContent]));
  const output=root.querySelector('.dg-result-box');
  function render(){
    const scenario=form.elements.namedItem('scenario').value;
    const access=form.elements.namedItem('access').value;
    const control=form.elements.namedItem('control').value;
    const row=rows.get([scenario,access,control].join('-'));
    if(!row)return;
    const next=output.querySelector('dl').cloneNode(true);
    const badge=next.querySelector('#exp-badge');
    badge.textContent=row.cells[1].textContent;
    badge.dataset.risk=row.dataset.risk;
    next.querySelector('#exp-what').textContent=row.cells[2].textContent;
    next.querySelector('#exp-action').textContent=row.cells[3].textContent;
    next.querySelector('#exp-logs').textContent=logs.get(scenario);
    output.replaceChildren(next);
  }
  if(rows.size!==12||logs.size!==3)return;
  form.addEventListener('change',render);
  form.addEventListener('submit',e=>e.preventDefault());
  form.querySelector('.dg-reset').addEventListener('click',function(){
    form.reset();
    render();
  });
  render();
  grid.hidden=false;
  fallback.open=false;
  root.dataset.ready='true';
  let wasOpen=false;
  window.addEventListener('beforeprint',function(){wasOpen=fallback.open;fallback.open=true;});
  window.addEventListener('afterprint',function(){fallback.open=wasOpen;});
})();
</script>
</section>

試著把情境切到「文件夾帶惡意指示」，再把權限從「長期開放」改成「只限本次任務」。

即使權限縮小了，模型仍可能在合法範圍內做錯事。假如它原本就有權核准這筆報帳，錯誤核准本身便可能造成損失。

再切換到「由外部系統把關」。這時候，才多出一個可以獨立檢查收款人、金額與核准條件的機會。

這兩種措施各自處理不同問題。一個限制出事時波及的範圍，另一個負責在行動發生前踩煞車。

### 從原則走到辦公室，還有三個難題

以下是沿著微軟案例往下推演的實務考量。

**只准讀取，資料仍可能流出去。** 假設代理人無法更動公司的薪資資料，卻可以讀取薪資表，又能將整理結果寄往外部信箱。這時候，資料庫寫入權限管得再嚴，也未必保得住資料。企業還得檢查內容可以送往哪裡，哪些工具能接收，以及哪些敏感資訊根本不該進入該次任務。

**每件事都請人核准，人的注意力很快就會用完。** 每天收到幾百次例行確認，久而久之，按下同意可能只剩肌肉記憶。把例外交易、首次出現的收款帳戶、超過金額門檻的付款集中交給人處理，並附上觸發原因和原始證據，才有機會讓人工核准發揮作用。這也呼應了 Teevan 對工作日的觀察。

**企業得知道員工電腦上跑了什麼。** 正式採購的代理人通常有負責人和部署紀錄。員工為了省事，自行在筆電安裝、連上公司帳戶的工具，就容易落在管理範圍之外。如果代理人沿用員工的身分，事後連「是本人操作，還是工具代為執行」都可能說不清楚。

美國國家標準暨技術研究院（NIST）在 10 月提出的[代理人身分管理設計原則](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems)，同樣主張代理人應有可辨識的身分，閒置時不保留常駐權限，執行任務才取得最小必要存取範圍。[OWASP 對代理人權限過大的風險說明](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)，則強調應在下游系統落實授權，重大動作交由人確認。

兩者都能幫助理解微軟的主張。至於一家企業買到的產品，是否真的能涵蓋所有工具與資料流，仍得回到自己的環境逐項確認。

## 三、罪犯也買到了自動化（Q7）

收到合作多年的供應商來信，通知下個月起改用新的銀行帳戶。信裡有正確的專案名稱、上次付款金額，還提到兩星期前才談過的交貨延誤。

你會怎麼確認這封信是真的？

過去，辨識詐騙常靠找破綻。語氣奇怪、稱呼不對、對方不知道雙方最近談了什麼。這些線索依然有用，只是當犯罪者已經取得真實的往來紀錄，辨識工作的難度就完全不同了。

<figure><img src="images/official-07-safety.jpg" width="1200" height="1200" loading="lazy" alt="一把珊瑚色掛鎖夾在兩個大型方塊之間。"><figcaption>圖片來源：Microsoft Source；原文註明為 AI 生成插圖。</figcaption></figure>

微軟數位犯罪防治中心（Digital Crimes Unit，DCU）總經理 Steven Masada，在第七題回顧了 EvilTokens 案件。

依照[微軟的調查公告](https://blogs.microsoft.com/on-the-issues/2026/09/22/disrupting-eviltokens-the-ai-chatbot-built-for-cybercrime/)，這項犯罪服務將釣魚活動、遭入侵信箱的內容分析和詐欺建議整合起來，以月費方式提供給其他犯罪者。

它會協助辨識信箱裡的信任關係、誰負責財務、哪些人擁有付款權限，也能根據這些資訊提出詐欺機會。

微軟表示，這項服務在 2026 年 2 月開始運作，數月內便與全球 **逾 10,000 個組織、逾 12,000 個遭入侵的電子郵件信箱**有關聯。

這是微軟掌握的關聯規模。信箱數無法直接換算成不同受害人數，也沒有公開資料顯示每一家相關組織都遭受了金錢損失。

### 從法院命令到公開宣布，中間差了一星期

| 日期 | 發生的事 |
|---|---|
| 2026 年 5 月 29 日 | 台灣電腦網路危機處理暨協調中心（TWCERT/CC）已發布[裝置碼釣魚警示](https://www.twcert.org.tw/newepaper/cp-65-10936-4e33f-3.html)，文中提及 EvilTokens |
| 2026 年 9 月 15 日 | 美國維吉尼亞州東區聯邦地方法院核發[暫時限制令](https://www.microsoft.com/en-us/corporate-responsibility/customer-security-trust/digital-crimes-unit/notice-of-pleadings/wp-content/uploads/2026/09/26cv3047-order-on-TRO-ECF-16.pdf)，合作方陸續採取技術處置 |
| 2026 年 9 月 22 日 | 微軟與合作機構對外[公布干擾行動](https://blogs.microsoft.com/on-the-issues/2026/09/22/disrupting-eviltokens-the-ai-chatbot-built-for-cybercrime/) |
| 2026 年 10 月 | 法院進一步核發[初步禁制令](https://www.microsoft.com/en-us/corporate-responsibility/customer-security-trust/digital-crimes-unit/notice-of-pleadings/wp-content/uploads/2026/10/EvilTokens-Preliminary-Injunction-Order.pdf)，延續相關網域的控制措施 |
| 2026 年 12 月 11 日 | Masada 在七大問題中回顧此案，說明 2027 年的防詐重點 |

微軟稱，行動接管了 50 個網站，另停用逾 150 個支援犯罪服務的網域。[Cloudflare](https://www.cloudflare.com/threat-intelligence/research/report/cloudflare-participates-in-global-operation-to-disrupt-eviltokens-phishing-as-a-service/) 與 [TRM Labs](https://www.trmlabs.com/resources/blog/trm-labs-supports-microsofts-disruption-of-eviltokens-an-ai-powered-cybercrime-service) 也分別公布了參與情形。

這裡的法律和技術用詞都有分寸。法院的臨時救濟措施不等於刑事定罪，讓一項犯罪服務暫時難以運作，也不能保證背後的人不會重建基礎設施。

### 詐騙愈像真的，付款就愈不能只靠一封信

EvilTokens 最值得企業注意的地方，是它降低了理解一家公司的成本。

過去，犯罪者即使取得大量郵件，也得花時間閱讀，才知道誰聽誰的指示、付款日在哪一天、客戶與供應商之間有什麼默契。現在，這一部分工作可以被整合進訂閱服務。

公司裡最能抵抗這種變化的措施，可能是一條看來很老派的財務規定。

**只要收款帳戶有異動，就得使用原先留存的聯絡方式，向已知的對口重新確認。**

放到實際流程，可以這樣設計。

1. 收到付款資訊變更要求，暫停修改供應商主檔。
2. 從既有合約或經核實的供應商資料取得聯絡方式，另行回撥確認。避免直接使用這次來信新增的電話或連結。
3. 由另一名具備權限的人覆核變更內容，留下查證時間、對象與結果。
4. 發現異常時，同步通知財務及資安窗口。若款項已匯出，立即聯繫往來金融機構處理止付等事宜。

這套流程是本導讀根據微軟的獨立查證原則整理的實務示例。企業可以依金額、交易類型和風險調整細節。

資安團隊還得處理另一端。[Microsoft Security 的技術調查](https://www.microsoft.com/en-us/security/blog/2026/09/22/unmasking-eviltokens-getting-to-the-root-of-device-code-phishing/)提醒，帳號遭入侵後，單純重設密碼可能留下仍然有效的工作階段或存取權杖。事件調查需要一併檢查登入紀錄、應用程式授權、信箱存取與異常轉寄規則。

Masada 對 2027 年的另一個期待，是讓調查人員也能用 AI 加快整理證據、辨識犯罪基礎設施之間的關聯。

這一步仍然仰賴跨機構合作。平台業者看得見登入與網域，金融機構掌握資金流向，執法機關具備不同的調查權限。把這些證據合法地串起來，才有機會讓一項犯罪服務付出比重新架站更大的代價。

## 四、答案來得太快，人類還看得懂嗎？（Q6、Q3）

微軟研究院副總裁 Doug Burger 提到一段很有意思的親身經驗。

他正在利用先進代理人，探索該如何重新組織軟體，讓系統有機會找到人類既有設計之外的最佳化方法。

在這項工作中，他愈來愈多時間花在理解代理人究竟做了什麼，還得和代理人一起建立一套自己看得懂的抽象概念。修正 AI 犯下的錯誤，反而只占其中一部分。

<figure><img src="images/official-06-research.jpg" width="1200" height="1200" loading="lazy" alt="珊瑚色階梯的上半段懸浮在空中，與下方階梯之間留有空隙。"><figcaption>圖片來源：Microsoft Source；原文註明為 AI 生成插圖。</figcaption></figure>

這段話很值得停下來想。

學程式設計時，老師會教人把複雜問題切成模組，讓每個模組有清楚的功能、輸入和輸出。這麼做當然是為了方便電腦執行，但也有一個同樣重要的目的。讓下一位接手的人不必重新理解整套系統。

假如 AI 找到一個更快的解法，卻打破了原本那些方便人類理解的分層，該怎麼辦？

你或許可以在測試資料上確認它跑得更快。可是，這個速度優勢依賴哪些條件？資料分布一變，它還有用嗎？機器故障時，哪一部分應該先恢復？原本分開處理的兩個問題，會不會因為新的最佳化方式而產生意料之外的牽連？

這些問題很難靠再跑一次速度測試回答。

### 同一個系統裡，模型只負責一部分工作

Burger 把 2026 年視為 AI 開始具備較完整探索能力的轉折點。這是他對技術進展的評價。

他描述的研究系統，除了模型本身，還包括多個代理人的分工、資料檢索、工具使用，以及負責安排和執行工作的軟體環境。這類環境有時稱為 harness，可以把模型提出的想法送去執行，收回實驗結果，再安排下一輪嘗試。

以研究軟體效能為例，整個過程可能長這樣。

| 工作 | 需要的能力 |
|---|---|
| 理解研究目標 | 知道要縮短執行時間、降低記憶體用量，還是維持特定精度 |
| 找出可嘗試的方法 | 閱讀既有研究、專案紀錄與過去失敗的實驗 |
| 執行與比較 | 在條件一致的環境裡測試不同方法，記錄成本和結果 |
| 決定下一輪方向 | 找出值得追查的差異，排除明顯無效的改動 |
| 向人交代成果 | 說明適用條件、失敗案例，以及如何讓別人重現結果 |

前面幾項如果大幅加速，最後一項會變得非常吃力。

過去，一名研究者花一星期做出三種方案，通常還記得自己為什麼放棄另外兩種。現在，代理人在同一段時間裡可能嘗試大量組合。假如只保存最高分的那一個，下次有人想知道它在什麼條件下會失效，可能又得從頭探索。

Burger 擔心的事情，還包括怎樣保存、索引、整理愈來愈密集的研究成果。這聽起來很像圖書館的工作，卻可能成為下一代研究系統相當關鍵的能力。

### 把科學家的問題接到實驗室

第三題由微軟 Discovery & Quantum 產品創新副總裁 Aseem Datar 回答。他把視野從數位實驗推向物理世界。

在他的構想裡，科學家可以和多個專長不同的 AI 代理人合作。有人負責閱讀跨領域文獻，有人提出假說，有人安排模擬，還有人根據前一輪實驗結果調整方向。自動化設備與機器人則有機會把數位世界的推論接到實體實驗。

量子運算扮演的是另一種角色。Datar 期待，未來可擴展的量子電腦能協助研究目前難以精確模擬的化學反應、材料與生物系統。

這個構想很有吸引力，尤其是對那些可能組合遠多於研究資源的領域。但微軟兩位主管提到的技術，成熟度相差很大。

| 證據層次 | 微軟文中談到的能力 | 目前能合理得出的結論 |
|---|---|---|
| 已展示的研究系統 | Burger 列舉 OptiMind、GridFM、CollabLLM，分別涉及最佳化、電網建模及多輪互動 | 特定研究系統已展示部分能力，適用範圍仍須逐案判斷 |
| 正在形成的能力 | 多代理人檢索、提出方法、執行數位實驗、比較結果與反覆調整 | 部分探索流程可由系統承擔，可靠程度取決於任務與驗證方式 |
| 仍有前提的展望 | 可擴展量子電腦參與複雜自然系統模擬，並與機器人實驗整合 | 屬未來科研構想，實現時間與實際效益尚未確定 |

尤其第三題，Datar 沒有提供這套完整流程的量化比較，沒有說明能縮短多少研發時間、提高多少實驗成功率，也沒有提出可擴展量子電腦何時能普遍支援這類研究的證據。

把這些層次分開，反而更容易看清楚他和 Burger 各自在意什麼。

Datar 想讓科學家有機會探索更多人類從未嘗試過的方向。Burger 擔心，當這一天到來，人類會不會失去理解其中任何一條路的時間。

假設一套研究系統找出了一種很有前景的新材料。最有用的交付成果，應該包括它為什麼值得測試、哪些條件已經試過、哪些實驗失敗、還有哪些未知風險，以及另一間實驗室如何重新檢驗。

缺了這些資料，再精準的排名，也很難變成可以累積的科學知識。

## 五、考得比醫師好，仍不等於病人過得更好（Q5）

微軟 AI Health 全球副總裁、醫師 Dominic King 在談到自家診斷研究時，說了一句值得保留下來的話。

> A benchmark is not a patient outcome.
>
> 基準測試的成績，不等於病人的實際結果。

這句話之所以重要，恰好是因為微軟這次的成績相當亮眼。

<figure><img src="images/official-05-healthcare.jpg" width="1200" height="1200" loading="lazy" alt="聽診器旁排列著一組彼此相連的珊瑚色圓點。"><figcaption>圖片來源：Microsoft Source；原文註明為 AI 生成插圖。</figcaption></figure>

### 醫師也是一步一步取得線索

真實的診斷工作，很少有人一開始就把所有病史、影像與檢驗結果整齊地放在桌上。

病人可能只說最近很容易累。醫師得決定先問什麼，從哪裡取得更多資訊，哪些檢查值得做，什麼情況下要重新考慮原先的判斷。

微軟研究團隊在 2026 年 10 月 22 日發表於《Science》的 [〈Sequential diagnosis with language models〉](https://www.science.org/doi/abs/10.1126/science.aeh7930)，試著把這種逐步取得資訊的過程帶進 AI 評估。

研究團隊設計了互動式診斷基準 SDBench，並開發 Microsoft AI Diagnostic Orchestrator，簡稱 **MAI-DxO**。

系統模擬具有不同分工的醫師共同討論個案。從有限的初始資訊出發，提出問題、選擇檢查、根據新證據調整可能的診斷，也會估計檢查的成本。

《Science》正式摘要列出的結果如下。

| 模擬診斷基準 | MAI-DxO 準確率 | 研究中的一般科醫師開卷組 |
|---|---:|---:|
| NEJM-CPC，《新英格蘭醫學期刊》臨床病理討論病例 | **83.2%** | 36.1% |
| MIMIC-IV-ED，由急診進入住院的病例 | **80.3%** | 46.8% |

MAI-DxO 在兩組基準上分別高出 47.1 和 33.5 個百分點。不過，AI 的成績來自完整病例集，醫師只做其中保留的測試病例，雙方考的並非同一份題目。

### 同一張成績單，兩邊各自考了什麼？

依據研究團隊[公開的作者稿](https://erichorvitz.com/sequential_diagnosis_LM.pdf)，兩個基準資料集分別包含 304 例與 325 例。前者多是適合教學討論的困難病例，後者來自急診住院資料。

醫師開卷組可以使用指定的非生成式醫學參考資源。參與 NEJM 開卷測試的有 19 名醫師，其中 16 人也參與了 MIMIC 測試。

還有幾個會影響讀法的條件。

- 研究主要的 AI 成績使用完整病例資料集，醫師則在保留測試集作答。作者稿列出的兩組保留測試集分別為 56 例及 71 例。
- 並非每位醫師都完成每一個病例。模擬系統也可能替原始病歷沒有記錄的問題，生成與病例相容的回應。
- 研究比較的是特定條件下的一般科醫師與 AI 系統，並未直接比較真實醫院裡可以會診、交班、追蹤病情的完整醫療團隊。

換句話說，合計 629 例是基準資料集的規模，不能寫成有 629 名病人接受了 AI 診療。

這些方法細節來自標示日期為 2025 年 11 月 8 日的公開作者稿。《Science》正式摘要確認了主要準確率，正式期刊補充資料的全部表格則未能完整取得，版本差異仍須保留。

### 更準的那一組，也比較便宜嗎？

醫療 AI 的成本問題，尤其容易出現把兩組好成績拼在一起的情況。

以 NEJM-CPC 困難病例為例，作者稿提供了不同系統設定下的估計結果。

| 診斷者或系統設定 | 準確率 | 每例平均估計成本 |
|---|---:|---:|
| 一般科醫師開卷組 | 36.1% | 4,725 美元 |
| 單獨使用 GPT-5 | 78.9% | 8,409 美元 |
| MAI-DxO 搭配 GPT-5，主要設定 | 83.2% | 約 5,430 美元 |
| MAI-DxO，限制成本的設定 | 80.9% | 約 2,241 美元 |
| MAI-DxO，更嚴格限制成本 | 79.6% | 約 1,302 美元 |

取得 83.2% 準確率的主要設定，每例估計成本低於單獨使用 GPT-5，卻高於醫師開卷組。

把成本壓到約 2,241 美元的設定，準確率仍達 80.9%，是另一組值得注意的結果。若把 83.2% 和 2,241 美元放在同一列，就會創造出研究沒有測得的效能組合。

這些費用來自模擬計價。作者稿將每次標準就診設定為 300 美元，並參照美國大型醫療體系 2023 年的價格資料估算檢查成本。它們無法直接換算成台灣健保給付、病人自付金額，或整段治療的總成本。

### 從考題到急診室，還差哪些證據？

微軟已經宣布兩項性質不同的醫療合作。

[Mayo Clinic 與微軟的合作](https://news.microsoft.com/source/2026/06/02/mayo-clinic-and-microsoft-collaborate-to-develop-a-frontier-ai-model-for-healthcare/)，目標是結合臨床專業、去識別化健康資料及工程能力，共同開發醫療模型。

另一項則由貝斯以色列女執事醫學中心（Beth Israel Deaconess Medical Center，BIDMC）急診醫學團隊參與。[院方於 10 月 23 日發布的說明](https://www.bidaiem.org/news/bringing-the-future-of-medical-ai-into-the-real-world-emergency-department)提到，合作將包括一項前瞻性臨床研究，讓病人直接與微軟診斷系統互動，再和醫師獨立完成的臨床評估比較。

截至 12 月 29 日，尚未取得可以確認這項合作已完成的臨床結果，也未能核定相對應的試驗登錄編號、收案規模與進度。

三種證據需要分開讀。

| 證據 | 能回答的問題 |
|---|---|
| 受控制的診斷基準 | 給定病例、資訊取得方式與評分標準，系統有多常答對？ |
| 真實場域的前瞻性評估 | 面對當下前來就醫的人，系統能否取得有效資訊、辨識限制，並融入醫療流程？ |
| 病人的實際結果 | 病人是否更早接受有效治療、減少不必要的檢查與傷害，或改善健康及生活品質？ |

這三層之間沒有自動成立的等號。

即使一個模型能準確指出病人需要某項檢查，當地沒有設備、病人付不起費用，或轉診排程得等三個月，正確答案仍然可能停在螢幕上。

這也牽涉到 King 開頭提到的全球醫療資源問題。[世界衛生組織（WHO）於 2026 年 12 月更新的資料](https://www.who.int/news-room/fact-sheets/detail/universal-health-coverage-%28uhc%29)指出，**2023 年全球約有 46 億人未能完全取得基本健康服務**，約占當時全球人口的 57%。

「未完全取得」是這個數字的關鍵。有些人能看一般門診，卻無法取得需要的其他照護。把它解讀成全球有 46 億人完全沒有任何醫療服務，會嚴重高估這項指標所表達的缺口。

AI 能否讓更多人取得醫療專業，最終仍要看它能不能和檢查設備、藥物、醫護人力、轉診制度及支付能力接得起來。

King 和同事在 [《BMJ Digital Health & AI》發表的概念論文](https://doi.org/10.1136/bmjdh-2026-000395)也保留了這個分寸。所謂「醫療超級智慧」（medical superintelligence），連如何完整定義和評估都仍有待研究。

用 King 自己選的英文詞來說，它仍然是 **aspiration，一項願景**。

## 六、各媒體、機構與評論

一篇企業年度展望，很容易在轉述幾輪之後，看起來像是整個產業已經達成共識。

要判斷有多少人真正回應了微軟這七個問題，得先把三種材料分開。有人讀完原文提出評論，有人早在幾個月前就報導過其中一件事，還有人研究的是相同問題，根本沒有提到這篇文章。

以下按這三種關係整理，檢索截止日為 2026 年 12 月 29 日。

### 第一層｜直接回應微軟七大問題

**WindowsForum，2026 年 12 月 11 日**

[〈Microsoft's 2027 AI Forecast: Agent Security Controls, Preview Limits and Admin Priorities〉](https://windowsforum.com/news/microsofts-2027-ai-forecast-agent-security-controls-preview-limits-and-admin-priorities.456476/) 是這次找到的直接評論中，對微軟說法保留較多的一篇。

這篇以網站名義署名的評論提醒，七大問題屬於企業主管的年度展望，企業資訊管理者應另外確認代理人治理功能是否已正式開放、哪些仍在預覽，以及實際授權條件。它也質疑原文對 240% 與 30% 的研究方法交代得太少。

這是科技社群媒體的評論。它指出的查核方向值得參考，文中個別產品的供應及授權狀態，仍須以當時的官方文件為準。

**The Asia Business Daily，Kim Seungwook，2026 年 12 月 15 日**

韓國《亞洲經濟》的[報導](https://view.asiae.co.kr/en/article/science/2026121508203747556)把焦點放在工作負擔。AI 可以持續做事，人類卻要承擔閱讀、判斷和驗證的時間成本。

這篇報導直接提到微軟七大問題，也引用 102 秒與 Cowork 排程數據。由於底層仍是同一份 Microsoft 365 研究，不能據此多算一份獨立驗證，更不能從標題直接推論使用愈多 AI 就一定愈忙。

**The Times of India／Education Times，Adhya Sarna，2026 年 12 月 16 日更新**

[這篇工程教育與職涯報導](https://www.educationtimes.com/learning/github-coo-kyle-daigles-message-to-engineers-on-coding-why-verification-and-judgment-will-matter-more-than-code-in-the-ai-agent-era-of-2027/articleshow/136780834.cms)選擇第四題，整理 Daigle 給年輕工程師的建議，包括實際做出產品、理解代理人的驗證流程，以及培養技術判斷力。

它呈現了微軟這篇展望如何被轉化成職涯建議，沒有新增可以判斷工程師需求增減的就業統計。

### 檢索附註｜官方中文版、待核線索與未找到的回應

微軟台灣官方繁中版[〈2027 年的七個關鍵議題〉](https://news.microsoft.com/source/asia/2026/12/29/7-big-questions-for-2027/?lang=zh-hant)於今天，也就是 **2026 年 12 月 29 日**上線。部分展開段落仍呈現英文。這是微軟自己的在地化版本，與英文原文同源。

台灣媒體方面，已在 [NOWnews 今日新聞的產業動態索引](https://www.nownews.com/cat/finance/industry/)確認一篇標題為[〈不只拚算力！微軟揭2027七大議題　聚焦AI信任、醫療與資安攻防〉](https://www.nownews.com/news/6904507)的報導。

目前僅取得原站索引，未能開啟正文。記者署名、精確發稿時間、報導內容與評論立場均未核定，故不據此轉述。

本次檢索另涵蓋 Reuters、AP、The Verge、WIRED、TechCrunch、Brookings、CSIS，以及台灣的 iThome、INSIDE、科技新報、數位時代等媒體或機構。截至查證日，未找到上述對象可核實的七大問題直接評論全文。部分來源有相關事件報導，另列於下。

這個範圍反映本次能取得並核讀的資料，不能據以斷定其他回應不存在。

### 第二層｜相關事件報導

這一層的材料，多半早於微軟 12 月 11 日的年度文章。它們有助於檢查主管回顧事件時，哪些細節被省略了。

| 事件與來源 | 主要觀察 | 和微軟原文的關係 |
|---|---|---|
| [Fortune，Jeff John Roberts，2026-09-22](https://fortune.com/2026/09/22/microsoft-coinbase-phishing/) | 從犯罪服務商業化與跨產業合作切入 EvilTokens | 補充 Q7，部分資訊來自行動參與者 |
| [CyberScoop，Matt Kapko，2026-09-22](https://cyberscoop.com/microsoft-eviltokens-cybercrime-service-takedown/) | 追查犯罪服務規模與處置情形 | 補充 Q7，部分網域數量及逮捕日期與微軟資料有出入 |
| [iThome，林妍溱，2026-05-18](https://www.ithome.com.tw/news/175885) | 報導裝置碼釣魚基礎設施與 Microsoft 365 帳號風險 | 提供 Q7 的繁中事件背景 |
| [TWCERT/CC，2026-05-29](https://www.twcert.org.tw/newepaper/cp-65-10936-4e33f-3.html) | 點名 EvilTokens，提醒組織留意帳戶授權風險 | 早於微軟九月行動的台灣機構警示 |
| [TechCrunch，Rebecca Bellan，2026-10-22](https://techcrunch.com/2026/10/22/microsofts-mustafa-suleyman-says-its-ai-outperforms-doctors-on-hard-cases-as-he-chases-medical-superintelligence/) | 提醒讀者分開看基礎模型進步與診斷協調器的額外貢獻 | 補充並檢視 Q5 的效能解讀 |
| [iThome，林妍溱，2026-10-27](https://www.ithome.com.tw/news/179958) | 整理 MAI-DxO 正式研究的醫師對照條件與成本設定 | 補充 Q5 的繁中研究報導 |
| [張宏嘉醫師，2026-10-23，10-27 更新](https://benjaminskin.com/articles/ai-sequential-dx/) | 從臨床角度檢視病例選擇、模擬問診、時間與計價方式 | 對 Q5 相關研究提出專業質疑 |
| [Cyber Press，Tamilselvan，2026-11-18](https://cyberpress.org/github-microsoft-ai-find-9791-security-issues/) | 區分 MDASH 的初始標記、私下通報、修復及發布進度 | 補充 Q4，主要依據 GitHub 公告 |

其中，張宏嘉醫師的[〈微軟 AI 診斷登上 Science：先問 25.5 題才開單〉](https://benjaminskin.com/articles/ai-sequential-dx/)尤其值得和正式摘要一起讀。

研究可以讓系統持續提問，真實診間卻有時間限制。病人未必記得每個細節，也可能無法清楚描述感受。當問診時間、檢查費用和病例難度換了條件，哪一種診斷策略比較划算，就可能出現不同答案。

這篇文章是醫師個人的專業評論，並未重新執行微軟的試驗。它的價值在於指出哪些臨床條件仍值得測試。

EvilTokens 的外部報導也呈現了一個查證上的難題。CyberScoop 與微軟對英國警方逮捕日期、額外停用的網域數量有不同說法。本篇以法院文件確認司法行動，平台規模則明確歸因微軟，未將有衝突的逮捕日寫成確定事實。

### 第三層｜平行背景研究與年度展望

有些很有分量的研究，並沒有回應微軟的七個問題。它們提供了另一種衡量方式，讓讀者有機會檢查微軟選擇的指標是否足夠。

#### METR 的開發者，為什麼用了 AI 反而慢了？

獨立研究機構 METR 的 Joel Becker 等人，在 [2025 年 7 月公布的隨機對照試驗](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)中，找來 16 名熟悉既有大型開源專案的資深開發者，處理 246 項真實工作。

在當時的工具與試驗條件下，允許使用 AI 的任務平均多花了 19% 的時間。

這看起來和開頭的 240% 大增互相矛盾。拆開計量單位，矛盾就小得多了。

一個工程師可以在兩小時內提交更多次程式碼，卻花三小時才找到真正符合專案要求的改法。一項研究記錄提交次數，另一項研究計時到工作完成，兩者自然可能同時成立。

METR 在 [2026 年 2 月的後續說明](https://metr.org/blog/2026-02-24-uplift-update/)也坦承，量測工作變得愈來愈困難。部分開發者已不願參加必須暫停使用 AI 的研究，同時操作多個代理人也讓工時難以歸屬。

後續樣本有加速的跡象，但兩組估計的信賴區間都涵蓋零，加上選樣偏差，還不能確認加速幅度。拿 2025 年的「慢 19%（信賴區間為 2% 至 39%）」概括 2026 年底的所有工具，同樣會誤導讀者。

#### DORA 發現，交付變多和穩定性下降可以一起發生

Google Cloud 旗下 DORA 研究團隊的 Jessica Baolin、Nathen Harvey，在 [2026 年 3 月的分析](https://dora.dev/insights/balancing-ai-tensions/)中指出，較高的 AI 採用程度，和軟體交付量增加、交付不穩定性上升都有關聯。

這讓軟體團隊多了一個值得觀察的方向。新版本發布得更頻繁時，變更失敗率和部署後的重工率是否也跟著上升？

DORA 的研究包含原始調查資料，但研究團隊隸屬 Google Cloud，Google 本身也銷售 AI 開發工具。這些調查觀察到的關聯，無法直接證明 AI 造成部署失敗。

把不同研究放在一起，可以看出「生產力」這三個字究竟包了多少種東西。

| 研究或統計 | 主要衡量單位 | 容易被忽略的問題 |
|---|---|---|
| Demirer 等人的工作論文 | 提交次數、參與專案、版本發布指標 | 使用者究竟多獲得多少價值？ |
| GitHub Octoverse | 平台上的推送、提交與合併活動 | 自動化貢獻占多少？品質如何？ |
| METR 隨機對照試驗 | 完成特定任務花費的時間 | 換一群人、另一代工具，結果是否相同？ |
| DORA | 軟體交付量與穩定性 | 交付增加之後，故障與重工是否也增加？ |

想了解自己公司的 AI 投資有沒有效，最值得借用的其實是這張表的讀法。先講清楚希望改善什麼，再決定該記錄哪一組數字。

#### 代理人安全方面，外部機構已經談到同樣的難題

NIST、OWASP 與英國國家網路安全中心（NCSC）都有相關技術建議，發表時間早於微軟七大問題。

- [NIST，Harold Booth 等人，2026 年 10 月 27 日](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems)，強調獨立身分、最小權限、閒置時不保留權限，以及代理人推理和政策執行之間的分工。
- [OWASP，2026 年版 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)，將功能過多、權限過大、自主程度過高列為風險來源。
- [英國 NCSC，Toby W，2026 年 8 月 20 日](https://www.ncsc.gov.uk/blogs/managing-the-cyber-risk-of-agentic-ai)，從威脅評估、隔離和與風險相稱的防護措施討論代理式 AI。
- [Brookings，Landry Signé 與 Karla Yee Amezaga，2026 年 10 月 12 日](https://www.brookings.edu/articles/shaping-global-governance-of-ai-agents/)，從治理角度討論持續監督及可追溯的責任。

這些資料能支持微軟第一題所關注的問題確實具有普遍性。NIST 的相關文件仍有概念文件及初步設計原則的性質，不能解讀成所有企業都已受到同一套強制標準約束。

#### 今天還可以對照讀的一篇文章，a16z Frontier《Big Ideas 2027》

微軟七大問題發布五天後，創投機構 a16z 的 Frontier 團隊也在 12 月 16 日發表了自己的年度展望，集合 25 個關於代理人、企業、市場、科學發現與創作的觀點。

延伸閱讀可以從這兩個入口開始。

- [a16z Frontier《Big Ideas 2027》繁中深度導讀](https://lushinshang.github.io/a16z-big-ideas-2027/)
- [a16z Frontier 官方原文〈A few of the things we’re excited about at the frontier (2027)〉](https://a16zfrontier.com/posts/article/big-ideas-2027/)

兩篇年度展望最適合放在一起讀的地方，是代理人走出公司那一刻。

在 a16z 官方原文的〈Unlocking multi-enterprise agents〉中，Christian Crowley 討論了跨企業代理人的授權問題。

假設一家公司的代理人代表採購部門，向另一家公司的系統訂購零件。供應商不只要知道對方代表哪家公司，還得能判斷，誰授予它採購權限？可以買哪些東西？金額上限是多少？這份授權現在還有效嗎？

| 問題 | 微軟的觀察角度 | a16z Frontier 的觀察角度 |
|---|---|---|
| 代理人是誰？ | 企業內部需要清冊、獨立身分與負責人 | 不同組織需要辨認代理人和委派關係 |
| 它能做什麼？ | 按任務授予最小權限，必要時收回 | 接收方要能驗證授權範圍與當下有效性 |
| 出事時怎麼辦？ | 持續監控、阻斷動作、隔離代理人 | 跨組織釐清誰授權、誰負責、哪些限制適用 |
| 商業立場 | 企業雲端、身分管理、代理人及資安平台 | 創投、加密產業與新興技術基礎設施 |

微軟談的是，企業要怎麼管好自己的代理人。Crowley 把同一個問題交給交易的另一方。當這個代理人出現在我的系統裡，我憑什麼相信它擁有它所聲稱的權限？

這個差異很重要。未來兩家公司的代理人即使能順利交換資料、理解彼此的要求，仍然得處理授權、責任與撤銷機制。能夠互相交談，距離能夠代表公司締結一筆有效交易，還有一段路。

a16z 對相關市場與基礎設施具有投資利益。它提出的區塊鏈等技術方向，反映作者的技術及投資判斷，並未證明某種架構將成為唯一主流。

本次能核讀 a16z 官方原文，繁中導讀頁則未能重新開啟，以上比較依官方內容撰寫。原文未見直接回應微軟七大問題的證據，兩篇文章的關係應視為同期的平行觀察。

## 收尾｜2027 年可以帶著走的三個問題

讀完這七個問題，最值得記住的一個畫面，或許是那位星期一早上打開電腦的上班族。

AI 已經替他做完許多事。他卻得花一整個早上，才能決定哪些成果值得採用。

同樣的情況發生在開源專案維護者的信箱、財務部門的付款畫面、研究人員的實驗紀錄，以及醫師面前的診斷建議裡。

下一次有人展示一套驚人的 AI 系統，可以帶著三個問題去看。

### 1. 省下的產出時間，有多少轉成了審查時間？

除了計算生成一份報告、寫出一段程式需要多久，也記下收到成果的人花了多久閱讀、查證、修正與重做。

如果一個部門省下兩百小時，另一個部門多花一百八十小時處理它的成果，企業真正得到的時間，和簡報上的數字會有很大差距。

### 2. 系統判斷錯誤時，哪個模型外的控制會先介入？

找一個具體動作來問。改收款帳戶、寄出機密文件、刪除一筆資料，或將程式部署到正式環境。

誰能拒絕這次要求？誰會收到通知？留下的證據足以讓另一個人事後還原經過嗎？

如果答案只剩「模型應該知道不能這樣做」，企業還沒有真正掌握這項能力。

### 3. 眼前的成果是示範、基準測試，還是現實結果？

一次示範告訴你某件事做得到。基準測試讓你在特定條件下比較不同方法。現實結果才開始回答，這套系統交給真正需要它的人之後，究竟改善了什麼。

一位病人更早得到治療，一筆詐騙匯款被及時攔下，一套開源軟體的修復真正送到使用者手中。這些成果比較難取得，也往往比展示模型能力花更長的時間。

微軟這七位主管對未來有各自的期待。把他們的答案讀到最後，可以留下一個很實際的判準。

**當 AI 替一個人省下時間，接手這份成果的人，是否也過得更好？**

## 製作說明

本篇由 OpenAI Codex 的 GPT-6 模型依微軟 2026 年 12 月 11 日英文原文撰寫，透過檔案讀取與網頁檢索，比對截至 12 月 29 日的論文、官方資料、法院文件及媒體評論。譯述採台灣用語，另補充跨領域分析與實務案例。微軟原文屬廠商觀點，官方插圖及本篇自製封面採 AI 生成。未取得的期刊附件、媒體正文與臨床成果均於相關段落註明。

[閱讀完整繁中譯本（非官方）](translation-zh.html)

## 來源清單

以下依來源性質分類，查閱基準日均為 **2026 年 12 月 29 日（台灣時間）**。日期為發布日或修訂日，另有資料期間者已在正文標明。部分來源僅能取得摘要、作者稿或索引，個別註記其限制。

### 微軟原文

1. **Microsoft Source，2026-12-11**。[7 Big Questions for 2027](https://news.microsoft.com/source/features/innovation/7-big-questions-for-2027/)。全文主體、七位主管觀點、報帳案例、科研展望及插圖來源。
2. **Microsoft Source Asia／微軟台灣，2026-12-29**。[2027 年的七個關鍵議題](https://news.microsoft.com/source/asia/2026/12/29/7-big-questions-for-2027/?lang=zh-hant)。官方繁中在地化版本、主管職稱與用語，支撐第六章。

### 論文與官方報告

#### 工作與軟體開發

3. **Mert Demirer、Leon Musolff、Liyuan Yang，2026-09-06 修訂**。[Writing Code vs. Shipping Code: Productivity Effects Across Generations of AI Coding Tools](https://www.mertdemirer.com/Papers/Demirer_Writing_vs_shipping_code.pdf)。開場及第一章的研究設計、表 6、附錄 C.4.8 與工具採用期間。
4. **National Bureau of Economic Research，2026-05，2026-09 修訂**。[NBER Working Paper No. 35275](https://doi.org/10.3386/w35275)。上述研究的工作論文身分、書目與利益揭露。
5. **Microsoft Research，2026-12**。[New Future of Work Report 2026](https://www.microsoft.com/en-us/research/publication/new-future-of-work-report-2026/)及[完整報告 PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2026/12/New-Future-Of-Work2026.pdf)。第一章的研究脈絡與引用關係。
6. **Alexia Cambon、Fereshteh Amini、Loren Pokorny，Microsoft，2026-12-10**。[How the workday changed in a year of AI](https://microsoft.github.io/nfw-reader/infinite-workday)及[研究 PDF](https://microsoft.github.io/nfw-reader/downloads/infinite-workday.pdf)。第一章的 102 秒、281 次通知、Cowork 48% 與樣本限制。
7. **GitHub Staff，2026-10-28**。[Octoverse: Commits, pushes, reach new highs in 2026 as developers build with agents](https://blog.github.com/news-insights/octoverse/octoverse-commits-pushes-reach-new-highs-in-2026-as-developers-build-with-agents/)。第一章的 179 億次推送、年度區間與統計方法。
8. **Microsoft Security，2026-05-12**。[Defense at AI speed: Microsoft’s new multi-model agentic security system tops leading industry benchmark](https://www.microsoft.com/en-us/security/blog/2026/05/12/defense-at-ai-speed-microsofts-new-multi-model-agentic-security-system-tops-leading-industry-benchmark/)。第一章的 Codename MDASH 系統歸屬。
9. **Ashley Wolf、Gregg Cochran，GitHub，2026-11-17**。[Maintainers don’t need more AI bug reports. They need fixes.](https://blog.github.com/open-source/maintainers-dont-need-more-ai-bug-reports-they-need-fixes/)。第一章六個開源專案、9,791 項疑點、99 份通報、55 件修復與 14 件發布。

#### 醫療研究與健康服務

10. **Harsha Nori 等人，《Science》，2026-10-22**。[Sequential diagnosis with language models](https://www.science.org/doi/abs/10.1126/science.aeh7930)，[DOI](https://doi.org/10.1126/science.aeh7930)、[PubMed 書目](https://pubmed.ncbi.nlm.nih.gov/42912144/)。第五章正式摘要的兩組診斷準確率與一般科醫師對照。
11. **Harsha Nori 等人，2025-11-08 作者公開稿**。[Sequential Diagnosis with Language Models，PDF](https://erichorvitz.com/sequential_diagnosis_LM.pdf)。第五章的病例數量、保留測試集、醫師開卷條件及成本設定。正式期刊補充資料未完整取得。
12. **Microsoft AI，2026-10-22**。[Building Medical Superintelligence](https://microsoft.ai/news/building-medical-superintelligence/)。第五章的研究團隊說明、效能設定與合作方向。
13. **Microsoft，持續更新**。[SDBench 研究專案](https://github.com/microsoft/sdbench)。第五章逐步診斷基準與評估設定，單一首發日未核定。
14. **Xiaoxuan Liu、Mayank Daswani、Christopher Kelly 等人，《BMJ Digital Health & AI》，2026-10-22**。[Medical superintelligence: foundations and aspirations](https://doi.org/10.1136/bmjdh-2026-000395)，[公開全文](https://pmc.ncbi.nlm.nih.gov/articles/PMC13691883/)及[利益揭露](https://pubmed.ncbi.nlm.nih.gov/42920986/)。第五章醫療超級智慧的願景及定義限制。
15. **Microsoft Source、Mayo Clinic，2026-06-02**。[Mayo Clinic and Microsoft collaborate to develop a frontier AI model for healthcare](https://news.microsoft.com/source/2026/06/02/mayo-clinic-and-microsoft-collaborate-to-develop-a-frontier-ai-model-for-healthcare/)、[Mayo Clinic 院方公告](https://www.communityengagement.mayoclinic.org/our-stories/mayo-clinic-and-microsoft-collaborate-to-develop-a-frontier-ai-model-for-healthcare)。第五章共同開發醫療模型的合作進度。
16. **Meaghan Cussen，BIDMC Division of Artificial Intelligence，2026-10-23**。[Bringing the future of medical AI into the real-world emergency department](https://www.bidaiem.org/news/bringing-the-future-of-medical-ai-into-the-real-world-emergency-department)。第五章前瞻性臨床研究計畫。
17. **WHO、World Bank，2025-12**。[UHC Global Monitoring Report 2025](https://www.who.int/teams/health-financing-and-economics/global-monitoring-report/2025)、[Tracking Universal Health Coverage 2025 完整報告](https://documents1.worldbank.org/curated/en/099819212012531233/pdf/IDU-9485b9d9-c08e-4a82-906e-6529db818e15.pdf)。第五章基本健康服務涵蓋指標與估算方式。
18. **WHO，2026-12-08 更新**。[Universal health coverage (UHC)](https://www.who.int/news-room/fact-sheets/detail/universal-health-coverage-%28uhc%29)。第五章 2023 年約 46 億人未完全取得基本健康服務的估計。

#### 代理人安全與生產力研究

19. **NIST NCCoE，2026-02-05**。[Accelerating the Adoption of Software and Artificial Intelligence Agent Identity and Authorization](https://csrc.nist.gov/pubs/other/2026/02/05/accelerating-the-adoption-of-software-and-ai-agent/ipd)。第二、六章的代理人身分與授權概念。
20. **Harold Booth、Bill Fisher、Ryan Galluzzo、Tom Clancy，NIST，2026-10-27**。[Design Tenets for Agent Identity Management Systems](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems)。第二、六章的獨立身分、零常駐權限及政策分離。
21. **OWASP GenAI Security Project，2026 年版**。[LLM03:2026 Excessive Agency](https://genai.owasp.org/llm2026/llm032026-excessive-agency/)、[2026 年版發布公告](https://genai.owasp.org/2026/09/01/owasp-genai-security-project-unveils-2026-top-10-for-llm-applications-new-agent-control-standard-and-sponsors-as-community-tops-30000-members/)。第二、六章的權限限制與重大操作覆核。
22. **Toby W，英國 NCSC，2026-08-20**。[Managing the cyber risk of agentic AI](https://www.ncsc.gov.uk/blogs/managing-the-cyber-risk-of-agentic-ai)。第六章代理人威脅評估及隔離措施。
23. **Joel Becker、Nate Rush、Beth Barnes、David Rein，METR，2025-07-10**。[Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)。第六章資深開發者隨機對照試驗。
24. **Joel Becker 等人，METR，2026-02-24**。[We are Changing our Developer Productivity Experiment Design](https://metr.org/blog/2026-02-24-uplift-update/)。第六章後續研究、選樣偏差與工時測量限制。
25. **Ryan J. Salva，Google Cloud DORA，2025-09-23**。[How are developers using AI? Inside our 2025 DORA report](https://blog.google/innovation-and-ai/technology/developers-tools/dora-report-2025/)。第六章軟體交付研究背景。
26. **Jessica Baolin、Nathen Harvey，DORA，2026-03-10**。[Balancing AI tensions: Moving from AI adoption to effective SDLC use](https://dora.dev/insights/balancing-ai-tensions/)。第六章交付量與不穩定性的關聯。

### 法律或執法文件

27. **美國維吉尼亞州東區聯邦地方法院，2026-09-15**。[Microsoft Corporation and Health-ISAC, Inc. v. Felix Utomi et al.，Temporary Restraining Order，ECF 16](https://www.microsoft.com/en-us/corporate-responsibility/customer-security-trust/digital-crimes-unit/notice-of-pleadings/wp-content/uploads/2026/09/26cv3047-order-on-TRO-ECF-16.pdf)。第三章 EvilTokens 暫時限制令與法律行動。
28. **同一法院，2026-10**。[Order Granting Preliminary Injunction](https://www.microsoft.com/en-us/corporate-responsibility/customer-security-trust/digital-crimes-unit/notice-of-pleadings/wp-content/uploads/2026/10/EvilTokens-Preliminary-Injunction-Order.pdf)。第三章後續禁制措施與九月法院命令日期。
29. **Microsoft DCU，2026-09-22 起陸續更新**。[EvilTokens 案件及法院文件索引](https://www.microsoft.com/en-us/corporate-responsibility/customer-security-trust/digital-crimes-unit/notice-of-pleadings/eviltokens/)。第三章案件書目、訴訟文件及程序背景。
30. **Steven Masada，Microsoft DCU，2026-09-22**。[Disrupting EvilTokens: The AI Chatbot Built for Cybercrime](https://blogs.microsoft.com/on-the-issues/2026/09/22/disrupting-eviltokens-the-ai-chatbot-built-for-cybercrime/)。第三章公告日期、關聯信箱與組織規模、服務模式及處置數量。
31. **Microsoft Security，2026-09-22**。[Unmasking EvilTokens: Getting to the root of device code phishing](https://www.microsoft.com/en-us/security/blog/2026/09/22/unmasking-eviltokens-getting-to-the-root-of-device-code-phishing/)。第三章帳號安全、工作階段與權杖處置。
32. **Cloudflare，2026-09-22**。[Cloudflare participates in global operation to disrupt EvilTokens phishing-as-a-service](https://www.cloudflare.com/threat-intelligence/research/report/cloudflare-participates-in-global-operation-to-disrupt-eviltokens-phishing-as-a-service/)。第三章聯合技術處置，發布者為行動合作方。
33. **TRM Labs，2026-09-22**。[TRM Labs supports Microsoft’s disruption of EvilTokens, an AI-powered cybercrime service](https://www.trmlabs.com/resources/blog/trm-labs-supports-microsofts-disruption-of-eviltokens-an-ai-powered-cybercrime-service)。第三章合作調查背景，發布者為行動參與者。

### 外部媒體與智庫

34. **WindowsForum，2026-12-11**。[Microsoft's 2027 AI Forecast: Agent Security Controls, Preview Limits and Admin Priorities](https://windowsforum.com/news/microsofts-2027-ai-forecast-agent-security-controls-preview-limits-and-admin-priorities.456476/)。第六章直接評論與產品成熟度質疑。
35. **Kim Seungwook，The Asia Business Daily，2026-12-15**。[The More You Use AI, the More “This” Increases... Workers' Days Get Even Busier](https://view.asiae.co.kr/en/article/science/2026121508203747556)。第六章工作負擔角度的直接回應。
36. **Adhya Sarna，The Times of India／Education Times，2026-12-16 更新**。[GitHub COO Kyle Daigle’s message to engineers on coding](https://www.educationtimes.com/learning/github-coo-kyle-daigles-message-to-engineers-on-coding-why-verification-and-judgment-will-matter-more-than-code-in-the-ai-agent-era-of-2027/articleshow/136780834.cms)。第六章工程教育與職涯角度的直接回應。
37. **Jeff John Roberts，Fortune，2026-09-22**。[EvilTokens、微軟與產業合作行動報導](https://fortune.com/2026/09/22/microsoft-coinbase-phishing/)。第三、六章犯罪服務商業化背景。
38. **Matt Kapko，CyberScoop，2026-09-22**。[Microsoft、EvilTokens 與犯罪服務干擾行動報導](https://cyberscoop.com/microsoft-eviltokens-cybercrime-service-takedown/)。第三、六章事件規模及不同報導口徑。
39. **Rebecca Bellan，TechCrunch，2026-10-22**。[Microsoft’s Mustafa Suleyman says its AI outperforms doctors on hard cases as he chases medical superintelligence](https://techcrunch.com/2026/10/22/microsofts-mustafa-suleyman-says-its-ai-outperforms-doctors-on-hard-cases-as-he-chases-medical-superintelligence/)。第五、六章基礎模型進步與協調器效益。
40. **Tamilselvan，Cyber Press，2026-11-18**。[GitHub and Microsoft Use AI to Find 9,791 Security Issues Across Six Open-Source Projects](https://cyberpress.org/github-microsoft-ai-find-9791-security-issues/)。第一、六章 MDASH 試辦的事件報導，主要依據 GitHub 公告。
41. **Signé、Yee Amezaga，Brookings Institution，2026-10-12**。[Shaping global governance of AI agents](https://www.brookings.edu/articles/shaping-global-governance-of-ai-agents/)。第六章代理人治理及責任追溯的平行評論。
42. **a16z Frontier editorial，2026-12-16**。[A few of the things we’re excited about at the frontier (2027)](https://a16zfrontier.com/posts/article/big-ideas-2027/)。第六章同期年度展望及 Christian Crowley 的跨企業代理人授權觀點。

### 繁中來源

43. **林妍溱，iThome，2026-05-18**。[新駭客基礎架構出現，加速裝置碼釣魚、竊取 Microsoft 365 權杖](https://www.ithome.com.tw/news/175885)。第三、六章裝置碼釣魚事件背景。
44. **TWCERT/CC，2026-05-29**。[「裝置碼」釣魚攻擊成新興威脅，企業與組織成主要目標](https://www.twcert.org.tw/newepaper/cp-65-10936-4e33f-3.html)。第三、六章台灣資安機構警示。
45. **林妍溱，iThome，2026-10-27**。[微軟公布醫療 AI 協調器 MAI-DxO，複雜病例診斷準確率達人類醫師 2.3 倍](https://www.ithome.com.tw/news/179958)。第五、六章醫師對照與診斷研究。
46. **張宏嘉醫師，2026-10-23 發布，10-27 更新**。[微軟 AI 診斷登上 Science：先問 25.5 題才開單](https://benjaminskin.com/articles/ai-sequential-dx/)。第五、六章臨床方法、計價及外推限制的專業評論。
47. **NOWnews 今日新聞，2026-12-29 索引可見**。[不只拚算力！微軟揭2027七大議題　聚焦AI信任、醫療與資安攻防](https://www.nownews.com/news/6904507)、[原站產業動態索引](https://www.nownews.com/cat/finance/industry/)。第六章繁中媒體檢索紀錄，僅確認標題及索引，未取得正文。
48. **a16z Frontier《Big Ideas 2027》繁中深度導讀，發布日未核定**。[閱讀導讀](https://lushinshang.github.io/a16z-big-ideas-2027/)。第六章延伸閱讀入口，未能重新開啟頁面，跨文比較採用 a16z 官方原文。

### 圖片來源

49. **Microsoft Source，2026-12-11**。[七大問題主視覺](https://news.microsoft.com/source/wp-content/uploads/2026/12/01_7Qs.jpg)、[代理人](https://news.microsoft.com/source/wp-content/uploads/2026/12/01-agents.jpg)、[工作日](https://news.microsoft.com/source/wp-content/uploads/2026/12/02-work.jpg)、[醫療](https://news.microsoft.com/source/wp-content/uploads/2026/12/05-healthcare.jpg)、[研究](https://news.microsoft.com/source/wp-content/uploads/2026/12/06-research.jpg)、[網路安全](https://news.microsoft.com/source/wp-content/uploads/2026/12/07_safety.jpg)。原文註明所有插圖皆為 AI 生成。
50. **本篇自製封面**。[桌面版](images/hero-desktop.png)、[手機版](images/hero-mobile.png)。以光帶、閘門與審視者呈現本文主題，採 AI 生成插圖。
51. **本篇自製資料圖**。[生成量與發布量增幅](images/fig-gen-release.svg)、[手機版](images/fig-gen-release-mobile.svg)。依 Demirer 等人工作論文的累計估計增幅換算，採用前指數設為 100。
52. **本篇自製流程圖與互動探索器**。[代理人外部控制](images/fig-agent-control.svg)、[手機版](images/fig-agent-control-mobile.svg)。依微軟報帳案例整理，參照 NIST 與 OWASP 的代理人安全原則。互動情境、風險分級與處置建議為本導讀的概念示意。
