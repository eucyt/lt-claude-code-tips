---
marp: true
theme: gaia
_paginate: true
header: 'marp-templete'
footer: '©︎2024 **Yuta Euchi**'
---
<style>
@import url('https://fonts.googleapis.com/css2?family=M+PLUS+1+Code&display=swap');
section {
    font-family: 'M PLUS 1 Code', monospace;
}
section.title {
    justify-content: center;
}
</style>


<!--
_class: lead
_paginate: false
_header: ""
-->
# Claude Codeをちょっと良くするTips
---

# 前提

> Claude Codeは優秀なインターン生

ドメイン知識やチーム内のコーディング規則には疎い
きちんと書き方、実装方針を指定すれば精度高く実装する

→どこまで知らないか、どこから自走できるかを意識する必要がある

---

# Tips① Plan Mode

Shift+Tabを2回押すことでPlan Modeになる
実装前に実行計画が提示される
その後GOサインを出してauto-accept modeで全自動実装
実装後に方針が全然違った！を防げる

![](img/plan_mode.png)

---

# Tips② すぐコードを書かせない

最初からコードを書かせるのではなく、
まずDesign Docや仕様書、関連した実装部分などを読み込ませる
その際まだコードは書かないように指示する

公式でも紹介されている方法で、コンテキストの可用性を維持できるらしい

---

# Tips③ CCManager

[CCManager](https://github.com/kbwo/ccmanager)

Git worktreeを使うことで同時並行でClaudeを動かせる

![w:500](img/ccmanager.png)

---

# Tips④ 拡張思考モード

特定のキーワードを使用するとより多くの時間を費やしてから応答するようになる
CLAUDE.mdを生成する/initの時に指定すると良さそう

> "think" < "think hard" < "think harder" < "ultrathink."

https://www.anthropic.com/engineering/claude-code-best-practices

---

# Tips⑤ カスタムコマンド(試してない)

スラッシュコマンドをMarkdownで定義できる

```markdown
Please analyze and fix the GitHub issue: $ARGUMENTS.

Follow these steps:

1. Use `gh issue view` to get the issue details
2. Understand the problem described in the issue
3. Search the codebase for relevant files
4. Implement the necessary changes to fix the issue 
...
```

---

# 個人的な開発の流れ

1. ultrathinkでDesign Docを書かせる
2. 新sessionでまずそれを読み込ませてから実装を書かせる 
   1. 規模が大きいなら小タスクを定義して伝える
   2. Plan Modeでまず方針を考えさす
   3. 方針が良さそうならauto-accept modeで放置
3. 実装が終わったら、application codeのみをまずコミットしておく 
4. 実装に対するテストを書かせる 
5. 他のコンポーネント（FEなど）と繋げて手で動作確認する