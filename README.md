# Git履歴整理スキル

commit済みの変更を、ファイル内容を変えずに意味のある単位へ整理するためのエージェント向けスキルです。後から入った修正を元のcommitへ統合したり、複数の目的が混在するcommitを成立する単位へ分割したりします。

## 概要

- 後続commitの修正を元の実装へ戻す
- 独立した目的を別commitとして保持する
- 複数目的を含むcommitを分割する
- 最終treeが整理前と一致することを検証する
- ローカル・公開branch、未merge PRへの影響を対象と権限に応じて扱う

commit数を減らすこと自体が目的ではありません。

## 対象となる依頼

次のような依頼で使用します。

- 「直前の修正を元のcommitへまとめて」
- 「このbranchの履歴を意味のある単位に整理して」
- 「複数目的を含むcommitを分割して」
- 「push済みの作業branchの履歴を整理して」

通常の実装、単独のcommit・push、PRの閲覧やレビューだけが目的の場合は対象外です。

## 基本的な使い方

このスキルが利用可能なエージェント環境では、対象branchまたはcommit範囲と、履歴を公開するかどうかを依頼に含めます。

```text
mainからの作業branchの履歴を整理して。ローカルだけで完了し、pushはしないで。
```

公開branchや既存PRも整理対象にできますが、remote更新やforce-with-leaseによる再pushは、依頼に明示的に含まれる場合だけ実行します。共有履歴の書き換えによってcommit OIDが変わるため、共同利用者、保護ルール、PRの状態にも影響があります。

## 安全性と検証

スキルは書き換え前に現在の状態、対象範囲、commit間の依存関係を確認します。

- 未commitの変更、未追跡ファイル、ignoredファイルを保全する
- 書き換え前のHEADとtreeを記録する
- 重複しないローカル復旧用tagを作成する
- rebase中に対象外のbranchを移動しない
- 整理後のHEAD treeが元と一致することを確認する
- 各commitの目的、差分、中間状態を検証する
- remote更新には実際の旧先端を確認したforce-with-leaseを使う

途中のcheckoutでignoredファイルと衝突する場合は、衝突するパスだけを退避し、検証と復元が完了するまで削除しません。

## ファイル構成

- [`SKILL.md`](SKILL.md) - 適用範囲、判断基準、実行手順、完了条件
- [`references/rebase-operations.md`](references/rebase-operations.md) - 対話エディターを使わないrebase、commit統合・分割、競合時の操作
- [`references/ignored-content.md`](references/ignored-content.md) - ignoredファイルとの衝突検査と可逆的な保全
