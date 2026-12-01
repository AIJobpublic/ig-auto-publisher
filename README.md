# ig-auto-publisher：Instagram 官方 API 自動發文技能包

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-8A2BE2)](https://claude.com/claude-code)
[![GitHub stars](https://img.shields.io/github/stars/AIJobpublic/ig-auto-publisher?style=social)](https://github.com/AIJobpublic/ig-auto-publisher/stargazers)

> [English README](README.en.md)

免費開源的 Claude Code 技能包，教你的 AI 助理架一套走 **Meta 官方 Instagram Graph API** 的自動發文服務——排程貼文、留言審核一定要人核准才會公開送出。不用像 `instagrapi` 這類反向工程的非官方套件，不會有帳號被封的風險。

> 由 [AIJOB](https://aijob.com.tw) 開發——[免費技術診斷](https://lin.ee/ZTgJbYG)

## 為什麼是「官方 API」而不是反向工程套件

網路上很多 IG 自動發文教學用的是 `instagrapi` 這類非官方套件，模擬手機 App 的私有介面運作——違反 Instagram 服務條款，帳號隨時可能被封。這個技能包只用 Meta 官方開放、真的穩定能長期運行的 Instagram Graph API：排程發文、讀留言、送出回覆草稿，公開回覆一定要人核准才會真的送出。

## ⚠️ 帳號門檻是真的門檻，不是選配

跟 Threads 版不同，Instagram Graph API 要求：
- Instagram 帳號必須是**專業帳號**（企業或創作者帳號，個人帳號完全無法用這個API）
- 必須**綁定一個 Facebook 粉專**
- 需要一個 Meta App 並申請對應權限

裝這個技能包之前先確認這三項都具備，不然裝了也無法運作。

## 這套 Skill 幫你做什麼

- 🏗️ **從文件規格現場架設**：這個技能包不附帶預先寫好的程式碼範本——它照 Instagram Graph API 的真實文件規格，每次現場帶你的 AI 架一套獨立服務，不是複製一份沒實測過的罐頭程式碼
- ⏰ **排程發文**：兩段式發布流程（先建立媒體容器，再發布），符合Instagram官方API的真實運作方式
- 🔐 **留言審核一定要人核准**：AI 只能準備回覆草稿，公開送出前一定要人核准
- 🖱️ **AI 主動帶你操作設定畫面**：Meta App申請、帳號轉換這類網頁設定，AI 會用瀏覽器工具實際帶你點選操作，不是丟一段文字說明

## 上線後不會安靜地出事（實際營運社群發文服務學到的）

- **真的上線才算「已發出」**：IG 發文分好幾步（建容器、再發布），每一步都記下來；只建了容器沒發布就不算發出，多則貼文只出去一部分就記「部分發出」，並告訴你哪幾則還沒出去
- **金鑰過期自動暫停**：權杖過期或快過期時，排隊貼文自動暫停、每個帳號一天只通知一次；重新授權後自動恢復，錯過時間的貼文**每 3 小時補發一則**，也不會超過 IG 每 24 小時的發文上限
- **卡住的工作照實際進度判斷**：發到一半中斷的，先查容器狀態跟帳號最近的貼文，已經上線就補記錄，不會再建一次容器重發一篇

## 怎麼安裝

```bash
git clone https://github.com/AIJobpublic/ig-auto-publisher.git
ln -s "$PWD/ig-auto-publisher" ~/.claude/skills/ig-auto-publisher
```

裝好之後，跟 Claude 說「幫我架一個 Instagram 自動發文服務」就會自動觸發，先確認帳號條件，再一步步帶你申請 Meta App、部署服務、串接 Instagram 帳號。

## 常見問題

**跟`ig-auto-post`這類用instagrapi的工具比，差在哪？**
差在有沒有ToS風險。instagrapi是反向工程IG的私有介面，不是Meta官方開放的API，長期高頻率使用有帳號被封的風險。這個技能包只用Meta官方開放的Graph API，不做這類冒險。

**我的Instagram是個人帳號，可以用嗎？**
不行。Instagram Graph API硬性要求必須是企業或創作者帳號，並綁定Facebook粉專，個人帳號完全無法申請這個API的權限，這不是這個技能包的限制，是Instagram平台本身的規定。

**一定要有Cloudflare帳號嗎？**
不一定，可以改成部署在你自己的電腦上本機執行，只是需要電腦保持開機運行。

## 授權

MIT License，自由使用、修改、散布。

## 覺得有幫助？

給個 ⭐ 是最簡單的支持方式。如果你想要更完整的社群自動化系統，不只是這一個發文服務，這正是 [AIJOB](https://aijob.com.tw) 在做的事——[免費技術診斷](https://lin.ee/ZTgJbYG)。
