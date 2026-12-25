# 電子書出版 Ebook Publishing

電子書出版全流程：書名封面封底、EPUB 3 製作驗證、ISBN 版權頁、平台上架版稅、定價套裝、更新版政策；適用於課程書、教材同工具書出版出售。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 電子書出版全流程：書名封面封底、EPUB 3 製作驗證、ISBN 版權頁、平台上架版稅、定價套裝、更新版政策；適用於課程書、教材同工具書出版出售。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/ebook_publishing/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我規劃呢本課程書分冊、封面方向同 EPUB 製作檢查清單。」
- “Check this EPUB for validation, metadata and platform requirements before listing.”

## 限制同安全邊界
- 公開上架、開平台帳戶、定價、收款、簽約逐次經用戶批准。
- 版本、價格、平台規則標查證日期同官方來源；稅務內容只係一般資訊，唔係法律或稅務意見。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

End-to-end ebook publishing: title, cover and back cover, EPUB 3 production and validation, ISBN and copyright page, platform royalties, pricing bundles and update policy.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Check this EPUB for validation, metadata and platform requirements before listing.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
