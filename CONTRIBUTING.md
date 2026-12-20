# Contributing to Loop VJ / コントリビュートについて

Thank you for your interest. Issues and pull requests are welcome in English or Japanese.
関心を持っていただきありがとうございます。IssueとPull Requestは、英語でも日本語でも歓迎します。

## Reporting a bug / 不具合の報告

Please include:

- What you did, what you expected, and what happened instead
- Browser and version, and operating system
- The file format involved (for example MP4/H.264, HEIC), if playback is the problem

次の情報を添えてください。

- 行った操作、期待した結果、実際に起きたこと
- ブラウザとそのバージョン、OS
- 再生の問題であれば、対象ファイルの形式（MP4/H.264、HEICなど）

Please do not attach private photos or videos. A description is enough.
個人の写真や動画は添付しないでください。説明だけで十分です。

## Pull requests / Pull Request

- Open an issue first for anything larger than a small fix, so the direction can be agreed before you spend time on it.
- Keep the app dependency-free and build-free: `index.html` must run as it is from a static server.
- Add every new interface string to both `en` and `ja` in the `TEXT` table.
- Loop VJ must keep making no network requests after it loads, and must never upload media.

- 小さな修正を超える変更は、作業の前にIssueで方向性を相談してください。
- 依存ライブラリなし、ビルドなしを保ってください。`index.html` は静的サーバーに置くだけで動く必要があります。
- 画面の文言を追加するときは、`TEXT` の `en` と `ja` の両方に入れてください。
- 読み込み後に外部と通信しないこと、メディアをアップロードしないことは変えないでください。

## License / ライセンス

By contributing, you agree that your contribution is licensed under the [MIT License](LICENSE).
コントリビュートした内容は、[MITライセンス](LICENSE)で提供されることに同意したものとみなします。
