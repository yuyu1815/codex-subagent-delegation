# 委任と回収の実行例

現在のツール説明を確認する。以下は `fork_turns` と `followup_task` を提供する Codex の例。

## 編集を任せる

一つの修正なら、担当者に調査から再検査まで通して頼む。

> CSV の最終行が欠ける原因を調べ、読み込み処理と回帰テストを直してください。末尾の改行の有無を両方試し、失敗があれば修正して再検査してください。変更箇所、各検査の結果、残る懸念を短く返してください。

複数人なら、たとえば一覧担当と検索担当のうち一覧担当に統合も任せる。親は受け渡す型と完了条件を決める。検索担当が実装と局所テストの完了を伝えたら、一覧担当が共通の登録箇所と呼び出し元を一緒に更新し、全体を検査する。

共通エラーは場所、担当、再開条件を共有し、変更が入るまで同じ全体検査を繰り返さない。統合担当はビルド、テスト、静的検査それぞれの終了状態を確かめる。親に届いた報告に静的検査の結果が欠けていたら、統合担当にその結果だけを求める。

## 依頼を自立させる

例えば次の依頼では、親が先に握っている候補名を伏せる。

> 出荷停止の対象を決めたい。9 月の出荷済みだけを拠点別に集計して。遅延率が 10% を超える拠点が対象。資料は shipping.csv のみで編集不可。各拠点の分子と分母、除外条件、判定、確認できなかった点を返して。途中報告は判定を妨げる問題があった場合だけでよい。

独立評価では、共有資料やプロジェクト指示に先行結論を入れない。親の判断を引き継ぐ調査では、判断を変えた観測と、仮説が崩れる条件を伝える。例として「表示の直前ですでに一件少ない。検索側で欠落していなければ変換処理を疑う。検索の入出力を照合し、最初に差が出る箇所を示して」と依頼する。

## 履歴と再試行

- 一時スレッドで保存履歴の複製が使えないときは、必要な前提を依頼に含めて `none`。多数の合意が不可欠で保存履歴を引き継げる場合は `all`。履歴の形式や既定は世代で異なる。
- `no rollout found` で子が起動しなかったと確認できたら、前提を渡し切れる場合に限り `none` でやり直す。起動が不明なら、既存の担当と通知を照合する。時間切れだけで二重に発注しない。
- 条件変更は作業中の担当に `send_message`。停止中の担当に作業を再開させるなら `followup_task`。旧条件で出た結論は影響箇所だけ見直す。独立評価が必須で実行できなかったら未実施と伝える。

## 待機対象ごとに回収する

| 見えている状態 | 操作 |
| --- | --- |
| セルが cell ID を返した | 同じ `cell_id` を `wait` で回収。すでに受け取った出力は再送されない |
| シェルが session ID を返した | `exec` 内で `tools.write_stdin({session_id, chars: ""})` を使い終了を確認 |
| 必要な担当の結果が未着 | 独立作業を終えたら `wait_agent`。新着の本文、送信者、完了の有無を確認 |

待機だけなら十分な時間を取る。途中の出力で判断が変わるときだけ早めに戻す。新着が届いていれば追加で待たない。委任ツールが直接呼び出し専用ならセルの外で使う。

`list_agents` は完了済みの返答も全文再掲する場合がある。通常は通知と `wait_agent` で回収し、担当の状態が不明なときだけ対象を絞って一覧を確認する。

## 明細は後から引く

すでに解析済みの行を同じセッションのセルで使う例。最初のセルで、入力元の版を付けて保存し、件数だけを親に返す。

```js
// rows は取得と検証を終えた行の配列、revision は取得時点の版
store("review", {revision, rows})
text({revision, count: rows.length})
```

次のセルでは判定が分かれる ID だけを照合する。入力の版が変わった場合は必要分を再取得する。子に渡す情報は依頼に含める。

```js
const data = load("review")
const ids = new Set(["REC-204", "REC-305"])
if (data) text({revision: data.revision, rows: data.rows.filter(r => ids.has(r.id))})
else text({state: "missing"})
```

独立した読み取りは少数ずつ `Promise.allSettled` でまとめられる。拒否、処理中、終了値、途中エラー、件数の整合を個別に点検する。同じ対象への書き込みは順番を守る。

制限付き PowerShell の重複除去で型の生成に失敗する場合に備え、集計用 ID 列だけを `Sort-Object -CaseSensitive -Unique` に通す。大文字小文字を同一視する仕様なら `-CaseSensitive` を外す。最後の ID は元の抽出順で選ぶ。終了値が 0 でも途中のエラーを見落とさない。

## 重複をまとめるとき

作業範囲 `scope` と適用期間 `period` ごとに、同じ本文を一度だけ判定する例。条文の版・例外・前後の記録が判定に影響するならキーに含める。それができなければまとめない。

```js
// rows は取得済み。revision は資料の版
const grouped = new Map()
for (const row of rows) {
  const {scope, period, body, id, source} = row
  if ([scope, period, body, id, source].some(v => typeof v !== "string" || !v)) {
    throw Error("判定条件か出典が不足")
  }
  const key = JSON.stringify([scope, period, body])
  if (!grouped.has(key)) grouped.set(key, {scope, period, body, refs: []})
  grouped.get(key).refs.push({id, source})
}
const groups = [...grouped.values()]
store("review-groups", {revision, groups})
text({revision, rows: rows.length, groups: groups.length,
  sample: groups.slice(0, 3).map(({scope, period, body, refs}, index) =>
    ({index, scope, period, body, count: refs.length}))})
```

見本だけでは全件を検査できない。件数を見てから全グループを漏れなく確認し、対象の `refs` から元の ID と出典を復元する。PowerShell の `Group-Object` を使う場合も、グループ全体を出力せず必要な列だけを選ぶ。
