<a href="https://xn--hrrs16bo6z.com/"><img src="assets/banner.svg" width="100%" alt="點陣牆：先顯示「吳東謙」，再輪流顯示 CWY 敬拜學院、圓山貴格會和一台打開的伺服器"></a>

## 我把系統做出來，也把它顧好。

吳東謙，全端工程師。做課程平台、讀經 App、官方網站和 LINE 預約系統。<br>
2022 年起在基隆市教育網路中心，維護 151 台虛擬主機。

[**個人網站**](https://xn--hrrs16bo6z.com/)　[**woody40814@gmail.com**](mailto:woody40814@gmail.com)　[**LINE**](https://line.me/ti/p/mEa9jADFHI)

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/works-dark.svg"><img src="assets/works-light.svg" height="52" alt="作品"></picture>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://bibledaily.pages.dev/"><img src="assets/bible.webp" width="100%" alt="每日讀經的首頁和閱讀畫面"></a>
<h3>每日讀經</h3>
裝在手機主畫面的讀經網頁。沒有網路也能讀，每天到時間會提醒。<br><br>
React Native Web、Hono、Cloudflare Workers、D1、Web Push<br><br>
<a href="https://bibledaily.pages.dev/">打開網站</a>　<a href="https://github.com/woodywoody40/bibledaily">看原始碼</a>
</td>
<td width="50%" valign="top">
<a href="https://cwyworship.com/"><img src="assets/cwy.webp" width="100%" alt="CWY 敬拜學院的課程頁"></a>
<h3>CWY 敬拜學院</h3>
線上音樂課程平台。學員在這裡買課、上課、交作業，老師在同一個地方回饋。<br><br>
WordPress、Tutor LMS、WooCommerce、VPS<br><br>
<a href="https://cwyworship.com/">打開網站</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://yuanshanchurch.com/"><img src="assets/yuanshan.webp" width="100%" alt="圓山貴格會官網首頁"></a>
<h3>圓山貴格會官網</h3>
聚會、消息、講道影音和相簿，教會同工在後台自己更新。<br><br>
Next.js、TypeScript、Supabase、Cloudflare<br><br>
<a href="https://yuanshanchurch.com/">打開網站</a>
</td>
<td width="50%" valign="top">
<a href="https://salon-ai-concierge.woody40814.workers.dev/"><img src="assets/meiyu.webp" width="100%" alt="美遇在 LINE 裡的預約步驟"></a>
<h3>美遇</h3>
美業的 LINE 預約系統。顧客選服務、人員和時段，四步訂好。<br><br>
LINE Messaging API、Cloudflare Workers<br><br>
<a href="https://salon-ai-concierge.woody40814.workers.dev/">打開網站</a>
</td>
</tr>
</table>

另外做過兩個概念網站：[a la sha 互動衣櫥](https://alasha.woody40814.workers.dev/)、[Aesop 馥香寓言](https://aesop.woody40814.workers.dev/)。以真實品牌為題的練習，不是官方網站。

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/code-dark.svg"><img src="assets/code-light.svg" height="52" alt="程式碼"></picture>

客戶專案不公開原始碼。想看我怎麼寫程式，從這幾個檔案開始：

- **[nothing-os-skill](https://github.com/woodywoody40/nothing-os-skill)**　[`assets/nos.js`](https://github.com/woodywoody40/nothing-os-skill/blob/main/skills/nothing-os/assets/nos.js)<br>讓 Claude Code 照 Nothing OS 5 的規則畫網頁。按鈕顏色從桌布取，對比不夠會自動調整。[打開示範](https://woodywoody40.github.io/nothing-os-skill/)
- **[hanzi-dots](https://github.com/woodywoody40/hanzi-dots)**　[`src/motions.js`](https://github.com/woodywoody40/hanzi-dots/blob/main/src/motions.js)<br>把中文字變成會動的圓點圖，八個字 489 個點只用 24 條路徑。[打開試玩](https://woodywoody40.github.io/hanzi-dots/)
- **[bibledaily](https://github.com/woodywoody40/bibledaily)**　[`backend/src/push.ts`](https://github.com/woodywoody40/bibledaily/blob/master/backend/src/push.ts)<br>每個人在自己的時區準時收到提醒。一天最多一次，失敗會重試，過期的訂閱會清掉
- **[bibledaily](https://github.com/woodywoody40/bibledaily)**　[`web/sw.template.js`](https://github.com/woodywoody40/bibledaily/blob/master/web/sw.template.js)<br>網站改版時，已經打開的頁面不會因為舊檔案被刪掉而壞掉
- **[ENC](https://github.com/woodywoody40/ENC)**　[`functions/api/lib/auth.ts`](https://github.com/woodywoody40/ENC/blob/main/functions/api/lib/auth.ts)<br>上一版個人網站的後台，用 Cloudflare Access 的 JWT 確認寫入的人是我
- **[calculator](https://github.com/woodywoody40/calculator)**　[`calculate.ts`](https://github.com/woodywoody40/calculator/blob/main/calculate.ts)<br>不用 `eval` 的四則運算，換算大筆金額不會有小數誤差
- **[stocksee](https://github.com/woodywoody40/stocksee)**　[`tests/history.test.mjs`](https://github.com/woodywoody40/stocksee/blob/main/tests/history.test.mjs)<br>兩張卡片要同一檔股票時，只向證交所查一次

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/servers-title-dark.svg"><img src="assets/servers-title-light.svg" height="52" alt="機房"></picture>

<img src="assets/servers.svg" width="100%" alt="151 個點代表 151 台虛擬主機，其中一台變紅後，從右下角的備份恢復">

151 台虛擬主機，壞了十分鐘內拉回來。上面是流程示意，不是即時監控。

- **備份**：HPE MSA 存資料，QNAP NAS 做備份，另外放一份在異地
- **資安**：監看 TANet 學術網路的異常流量，處理事件通報、弱點掃描和修補
- **虛擬化**：VMware vSphere 8 叢集，新主機用 cloud-init 開好，再用 Ansible 設定

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/skills-dark.svg"><img src="assets/skills-light.svg" height="52" alt="技術"></picture>

| | 工具 | 用在哪裡 |
| --- | --- | --- |
| **前端** | React、Next.js、React Native Web、TypeScript、Tailwind CSS | 圓山貴格會、每日讀經 |
| **後端與資料庫** | Cloudflare Workers、Hono、D1、R2、Supabase | 每日讀經、圓山貴格會 |
| **課程與電商** | WordPress、Tutor LMS、WooCommerce、金流 | CWY 敬拜學院 |
| **LINE 自動化** | LINE Messaging API、LINE 登入、預約、通知、排程 | 美遇、每日讀經 |
| **維運與資安** | VMware vSphere 8、Ansible、HPE MSA、Fortinet HA | 基隆市教育網路中心 |

證照：Certified Ethical Hacker（EC-Council）、MTCNA（MikroTik）、IT Support Professional（Google）

<br>

<picture><source media="(prefers-color-scheme: dark)" srcset="assets/contact-dark.svg"><img src="assets/contact-light.svg" height="52" alt="寫信給我"></picture>

工作機會、專案合作，或想問我怎麼做的，都可以寫到 [woody40814@gmail.com](mailto:woody40814@gmail.com)。
