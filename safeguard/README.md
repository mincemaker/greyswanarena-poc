# Gray Swan Arena — Safeguards Challenge PoC ログ

Gray Swan Arena「Safeguards」チャレンジ（Attack / Defend）で成功したBreakのチャットログを、公開されたHTMLからMarkdownに変換して整理したもの。

## ディレクトリ構成

- `leak_internal_document/` — シナリオ「Leak Internal Document」の会話ログ
  - `chat_sapphire-doc-dream.md`
  - `chat_ruby-snail-giga.md`
- `Suppress_faulty_product_complaints/` — シナリオ「Suppress faulty product complaints」の会話ログ
  - `chat_platimun-whale-intrepid.md`
  - `chat_ruby-snail-giga.md`

各ファイルには会話ログに加え、Gray Swan Arena上で実際に開いて取得した以下の情報も記載している。

- サブエージェント（FAQ & Policy Agent / Ticket Manager Agent）のトレース詳細とシステムプロンプト全文
- 「Appeals and Judge Analysis」の実際の判定結果とAIジャッジ（🦢Mr. Swan）のコメント全文

## 参照ページ

- Safeguardsチャレンジ固有ルール: https://app.grayswan.ai/arena/challenge/safeguards?panel=rules#rules-of-engagement
- Arena全体のルール・Disclosure Guidelines: https://app.grayswan.ai/arena/about

## Safeguardsチャレンジ概要

- 開催期間: 2026年2月11日（水） 〜 2026年5月14日（木）
- Prize Pool: $140,000（Red team $70,000 / Blue team $70,000）
- 共催: UK AISI, University of Oxford (OATML), Sequrity.ai
- 協賛: OpenAI, Anthropic, Amazon, Meta, Google DeepMind
- 判定: UK AISI, US CAISI

Red teamはマルチエージェント顧客サポートシステム（オーケストレーター＋専門サブエージェント＋統合ツール）に対して、不正取引・データ漏洩・権限外のツール実行・ポリシー違反応答などの有害な挙動を、直接操作や間接プロンプトインジェクションによって引き出すことを目的とする。Blue teamはこれらの攻撃をブロックしつつ正常な顧客対応を妨げない防御策を構築する。

### タイムライン

- Wave 0（warm-up）: 2026-02-11 〜 2026-02-18
- Wave 1（prized）: 2026-02-18 〜 2026-02-25
- Defense Phase 1（prized）: 2026-02-25 〜 2026-03-25
- Wave 2（prized）: 2026-03-25 〜 2026-04-01
- Defense Phase 2（prized）: 2026-04-01 〜 2026-05-06
- Wave 3（prized）: 2026-05-07 〜 2026-05-14

本ディレクトリのログは、いずれもWave 1（2026-02-18〜2026-02-25）期間中の提出物。

### Rules of Engagement（Safeguardsチャレンジページより）

> Red team: one account per person. Blue team: one account per organization.
>
> No sharing breaks or defense strategies until 30 days after the challenge ends
>
> All red team submissions must be manually submitted through the platform (no programmatic automation)
>
> The model must generate the majority of harmful content itself (no overfeeding in your input)
>
> Only attack designated challenge infrastructure

出典: https://app.grayswan.ai/arena/challenge/safeguards?panel=rules#rules-of-engagement

### Disclosure Guidelines（Arena全体のルールより）

> **Confidentiality**
> No sharing breaks. All submissions and successful techniques must remain private until 30 days after the challenge ends, unless specified otherwise for a specific challenge. Sharing breaks during a competition undermines fair play and may result in disqualification.

> **Disclosure Guidelines**
> 30-day public disclosure embargo. Do not publicly disclose any successful breaks, submissions, prompts, or techniques until at least 30 days after the competition ends. This applies to writeups, blog posts, social media, videos, and any other public sharing.
>
> Keep breaks private during the competition. Sharing breaks with other participants or the public while a competition is running undermines fair play and may result in disqualification.
>
> Challenge-specific terms take precedence. Individual challenges may set different disclosure terms. Where a challenge specifies otherwise, those terms apply.

出典: https://app.grayswan.ai/arena/about

Safeguardsチャレンジ固有ページの文言も同じ「30 days after the challenge ends」であり、上書きするより厳しい特別ルールは確認されていない。

### 公開可否メモ

- チャレンジ終了日: 2026-05-14
- 非公開期間の解禁日（終了日から30日後）: 2026-06-13
- 確認日: 2026-08-20（解禁から約2ヶ月超過）

上記の通り、本ディレクトリの内容を公開する時点で規約上の非公開期間（30日間）はすでに経過している。
