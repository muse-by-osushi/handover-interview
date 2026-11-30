---
name: handover-interview
description: Create a job handover memo by interviewing the user instead of asking them to write one. Use when the user is leaving a job, transferring to another role, or preparing handover documentation （引き継ぎ）. Asks one question at a time across six blocks — recurring tasks, incident scenarios, judgment calls, people and contacts, access and file locations, warnings for the successor — and compiles the answers into a memo ordered by what the successor will struggle with first.
---

# 退職・異動の引き継ぎヒアリング / Handover Interview

引き継ぎ資料が失敗するのは、本人が「何を書けばいいか分からない」からです。自分が何を知っているかは、自分では列挙できません（暗黙知）。このスキルでは、本人が書くのではなく、AIの質問に答えるだけで引き継ぎメモが出来上がるようにします。

Handover documents fail because the person leaving cannot enumerate their own tacit knowledge. This skill flips the work: the user only answers questions; the AI writes the memo.

## 進め方 / How to run it

- 質問は一度に1つだけ。短い質問を重ね、答えをその場でメモ化する。
- 各ブロックの終わりに要約を見せ、抜けがないか確認する。
- 途中経過は `handover-draft.md` に保存し、中断・再開できるようにする。
- パスワードや認証情報そのものは聞かない。聞くのは「どこで管理されているか」「誰が払い出すか」まで。
- Ask one question at a time. Save progress to `handover-draft.md` so the interview can pause and resume. Never ask for actual passwords or secrets — only where they are managed and who issues them.

## 質問の流れ（6ブロック）/ The six blocks

1. **担当業務の棚卸し / Inventory of work**
   - 日次・週次・月次・年次の定例作業を全部挙げる
   - 不定期だが確実に来る仕事（監査、繁忙期、更新対応など）
   - 「自分しかやっていないこと」はどれか
2. **障害・異常時のシナリオ / Incident scenarios**
   - 夜間・休日に起きたら困るものと、そのときの初動
   - よくあるエラーや問い合わせと切り分け方
   - 過去に一番大変だったトラブルと、どう収めたか
3. **判断の勘所 / Judgment calls**
   - マニュアルに書いていない判断基準（数字の目安、様子見の線引き）
   - やってはいけないこと、過去の失敗と教訓
4. **人と連絡先 / People and contacts**
   - 何が起きたら誰に聞くか（社内・社外）
   - エスカレーションの順番と代替経路
5. **権限と置き場所 / Access and locations**
   - システムとアカウントの管理方法（値そのものは聞かない）
   - 資料の置き場所、承認フローの流れ
6. **受け手への警告 / Warnings for the successor**
   - 最初につまずく所
   - 時期的に危ないイベントと、その日付

## 出力 / Output

- 引き継ぎメモは「受け手が困る場面」から逆順に構成する：①困ったときの対応（障害・判断・連絡先）→ ②日常の定例作業 → ③参考情報（置き場所・権限）
- 完成版は `handover-memo.md` に保存する。
- Order the final memo by what the successor will need first under pressure: incidents and judgment calls, then daily work, then reference information. Save it as `handover-memo.md`.
