# subagent-delegation

**GPT-6.3-astra専用** の Codex Skill です。編集を任せられるサブエージェントがいるとき、親（main）は優先順位と設計を決め、担当を割り当て、検査結果を照合して回答します。編集や長いツール出力による親の会話履歴の圧縮を抑えるため、最後の手直しまで担当者に任せます。

| 依頼 | 分担と待ち方 |
| --- | --- |
| 一つの不具合の修正 | 一人が調査、編集、テスト、修正、再検査まで担当する |
| 複数人での機能追加 | 実装者の一人が共通部分の編集と全体検査も担当する |
| 短い読み取りや単純な集計 | 親が確認して答える |
| 独立評価だけ | 親は先行結論を伏せて一人に任せ、返答を待つ |
| 独立評価と別件の集計 | 親は集計を進め、評価が必要なところで待つ |

## 導入

[配布用の subagent-delegation.zip](artifacts/subagent-delegation.zip) だけで導入できます。末尾で案内している暗号化された履歴は不要です。

1. ZIP をダウンロードして展開します。
2. 展開先の `subagent-delegation/` フォルダを `references` ごと `~/.agents/skills/` にコピーします。プロジェクト内だけで使う場合は、そのプロジェクトの `.agents/skills/` にコピーします。

ソース一式を使う場合、コピー元は [skills/subagent-delegation](skills/subagent-delegation) です。

手動でコピーする代わりに、ZIP の展開先か、この README があるフォルダで次の PowerShell コマンドを実行できます。同名の Skill があればコピー前に停止します。

```powershell
$source = './subagent-delegation'
if (-not (Test-Path -LiteralPath "$source/SKILL.md")) { $source = './skills/subagent-delegation' }
if (-not (Test-Path -LiteralPath "$source/SKILL.md")) { throw '展開先を確認してください。' }
$skills = Join-Path $HOME '.agents/skills'
$target = Join-Path $skills 'subagent-delegation'
if (Test-Path -LiteralPath $target) { throw "導入済みです。$target を確認してください。" }
New-Item -ItemType Directory -Path $skills -Force -ErrorAction Stop | Out-Null
Copy-Item -LiteralPath $source -Destination $target -Recurse -ErrorAction Stop
```

## 使い方

Codex で GPT-6.3-astra を選び、新しい会話で `$subagent-delegation` を指定します。

```text
$subagent-delegation
末尾に改行がない CSV で最後の行が欠けます。
サブエージェントに読み込み処理の修正と回帰テストを任せてください。
親は編集せず、変更箇所と検査結果、未確認点を報告してください。
```

Skill はモデルやツール権限を変更しません。委任の可否、人数、担当範囲、待ち方の指定を守ります。編集できる子を使えない場合だけ、親が許可の範囲で必要最小限の編集を行います。親の編集が禁止されている場合は、未実施の変更と理由を伝えます。

## 内容と検証範囲

- [SKILL.md](skills/subagent-delegation/SKILL.md) に、編集の分担、独立評価、待機、結果の照合方法をまとめています。
- [Codex での実行例](skills/subagent-delegation/references/codex.md) では、統合担当の動き、起動失敗からの復旧、Code Mode での集約を扱います。

**新版**は GPT-6.3-astra で次の5条件を各1回試しました。編集を伴う4試行で、親による編集とテスト実行はどちらも0回でした。

- 小修正、複数機能の追加、1,024行の合成データを使う修正の3試行は、人数を指定せず、各1人の子が担当しました。
- 同じ複数機能の追加で2人を指定した試行は、うち1人が共通部分と全体検査を担当し、テスト7件すべてに合格しました。
- 短い読み取りは親だけで正答しました。

履歴圧縮の頻度や費用の削減率は測定していません。

**旧版**は Windows、Codex CLI 0.177.4、`gpt-6.3-astra`、推論設定 medium で、合成データを使った10課題・12試行の主要な回答項目と必要な受信記録を確認しました。

## 暗号化された分割履歴

[既存の履歴アーカイブ codex-session-history.zip.enc](https://github.com/yuyu1815/codex-subagent-delegation/blob/main/artifacts/codex-session-history.zip.enc) には、次の4件の記録が含まれます。

- `main.jsonl`（`$subagent-delegation` を呼び出した時点以降）
- `subagents/wifi.jsonl`
- `subagents/mixer.jsonl`
- `subagents/previews.jsonl`
