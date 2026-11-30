# 目標陪跑（Goal Companion）

陪你把一個自己定的目標設好骨架，之後每次回來，有人跟著你、幫你記下來。

跑步、記帳、睡眠、學語言都可以。方向和強度由你決定；陪跑者負責問、記、整理、跟隨。

## 這是什麼

一份 Claude Skill。它用十題半結構問卷，陪你把目標的骨架定下來，包括：

- 你為什麼做這件事
- 下一站是哪一天
- 到了某個時候就做什麼
- 狀況不好的時候怎麼退
- 你會怎麼鼓勵自己

定好之後會做成一張儀表板。環境許可就是網頁，不然就是文字檔。之後你每次回來記一筆，它就跟隨回應。

設計要點：

- **回來就算**：中斷後回來，那一次本身就算一格，不追進度。
- **跟隨為主**：約八成的回應只說出你做了什麼、說了什麼，不評論、不給建議。另外約兩成，用你自己寫的方式鼓勵你。
- **不打分、不查勤**：不顯示分數、連續天數，也不顯示距離上次幾天。
- **只在兩種時候陪你決定**：一是到了你訂的下一站，二是中斷超過你訂的天數。這時陪你決定照原本、收一點、擱置或放下，四種都不算失敗。
- **說話方式**：取自微型諮商的口語技術與動機式晤談，依「陪跑者不是治療師、不是教練」的姿態改寫。

## 使用邊界（請先讀）

- 這**不是心理治療、不是臨床評估、不做診斷**，也不是教練：它不替你設獎勵，平常也不給生活建議。
- 你碰到自己訂的「要停下來、找人的時候」，或提到身心、安全的危機，陪跑者會先停下來，建議你去找專業的人。
- 重要的身心健康議題，請尋求專業人員協助。

## 安裝與使用

1. 安裝前建議先讀過 `SKILL.md` 與 `references/`。審視後再裝，是 skill 生態的通行習慣。
2. 上傳 `goal-companion.skill` 到 Claude 的 Skills 設定，或把整個資料夾放進你的 skills 目錄。
3. 對 Claude 說「幫我設一個目標」「陪我跑這個目標」，或輸入 `/goal-companion`，就可以開始。之後回來說「回來記一下」「我又斷掉了」就好。

檔案結構：

- `SKILL.md`：核心流程、撤退規則、固定規則。
- `references/`：
  - `口語技巧.md`：說話方式
  - `問卷.md`：十題的問法
  - `節點與晤談.md`：到站與中斷回來時怎麼談
  - `儀表板模板.html`、`儀表板模板.md`：網頁版和文字版儀表板
  - `頁內對話指令.md`：網頁對話框的規則

## 隱私

紀錄是你的。陪跑者只在你回來時回應，不會自己去找你。用截圖記的話，先把地圖、金額這類隱私資訊裁掉；截圖只拿來摘成文字，圖本身不存。

## 客製化

想讓它更貼你：使用中覺得問法、節奏不順，直接講。聊完之後可以要求 Claude：

> 「依據我們剛剛討論的調整，改寫這份 skill、打包給我。」

改出來的版本就是你的分支，裝不裝由你決定。

## License

Apache License 2.0，見 `LICENSE`。Copyright 2026 GalaRong.

---

## English summary

**Goal Companion** is a Claude Skill that helps you set up the skeleton of a goal you choose yourself (running, budgeting, sleep, language learning…) through a ten-question semi-structured interview, then follows and records each time you come back.

- Coming back always counts.
- About 80% of responses simply reflect what you did and said.
- There are no scores and no streaks.
- Decisions happen only at milestones you set, or after a gap longer than you chose. You pick from keep going, ease off, pause or let go, and none of them counts as failure.

The conversational style draws on microcounseling skills and motivational interviewing. This is not therapy, coaching, or clinical assessment; if safety or health concerns come up, it pauses and suggests seeing a professional.

License: Apache-2.0.
