# rukotalk-release-info（RukoTalk アップデート配信情報）固有ルール

- `version.json` は稼働中クライアントが参照する公開アップデート通知データのため、**ユーザーの明示指示および更新内容（`version`, `summary` 等）の事前承認なく編集・`git commit`・`git push` を絶対に行わない**（BOM なし UTF-8 + CRLF 維持）。
