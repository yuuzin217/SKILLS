# 外部スキル参照リスト

2026-12-05 の置き場ルール（SKILLS＝自作の正本、poyostack＝外部を作り替えたものの正本、そのまま使う外部物はどちらの正本にもせず参照扱い）に沿い、外部由来のスキルをこの repo から外した。実体はローカルの vendor 置き場に残し、agy／Cursor の symlink はそちらへ張り替えてある（この repo の `setup-global-skills.sh` はこの repo 内のフォルダだけをリンクするので、vendor 分は手動リンク）。

## 参照扱い（vendor に実体、symlink 張り替え済み）

| スキル | 出典 | ライセンス | ローカル実体 |
|---|---|---|---|
| animate, animate-expo, animation-performance, animation-vocabulary, apple-design, ask-sonner, break-ui, emil-design-eng, find-animation-opportunities, improve-animations, mobile-native, pick-ui-library, prototype, remove-animations, review-animations, write-swift（16件） | https://github.com/emilkowalski/skills | MIT | `~/workspace/repos/vendor/emilkowalski-skills/<名前>/` |
| awesome-design-md | https://github.com/VoltAgent/awesome-design-md | MIT | `~/workspace/repos/vendor/awesome-design-md/` |

上流が更新されても自動では追随しない。更新したいときは上流と vendor 実体を diff してから取り込む。

## poyostack へ移管（外部仕様のラッパーのため）

| スキル | 出典 | 移管先 |
|---|---|---|
| astryx | https://github.com/meta/astryx（MIT） | `yuuzin217/poyostack` の `skills/astryx/` |
| design-md | https://github.com/google/design.md（Apache-2.0） | `yuuzin217/poyostack` の `skills/design-md/` |
