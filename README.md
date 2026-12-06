> [!IMPORTANT]
> **このリポジトリはアーカイブ（読み取り専用）されています。**
>
> `pgextwin` における `set_user` の Windows x64 向け最新バイナリ配布およびビルド管理は、中央リポジトリへ移行しました。今後の最新版取得・お問い合わせは以下の移行先をご利用ください。
>
> - **カタログサイト（日本語）**: https://pgextwin.github.io/catalog/ja/
> - **カタログサイト（English）**: https://pgextwin.github.io/catalog/en/
> - **中央リポジトリ**: https://github.com/pgextwin/build
> - **最新バイナリ（中央 Releases）**: https://github.com/pgextwin/build/releases （タグ形式: `set_user/v<ver>-windows.<n>`）
> - **Windows CLI 配布元**: https://github.com/pgextwin/catalog/releases
> - **不具合報告・お問い合わせ窓口**: https://github.com/pgextwin/build/issues
>
> ※本リポジトリの過去の Release 資産・タグ・ソース履歴は、履歴参照およびライセンス・署名監査証跡の保全のため読み取り専用で残存しています。新規インストール・更新には上記の中央 Releases またはカタログサイトをご利用ください。

# set_user — Windows x64

[日本語](README_ja.md) | English

pgextwin distributes **unofficial Windows x64 binaries** of [set_user](https://github.com/pgaudit/set_user). set_user enables controlled role switching with audit safeguards.

## Downloads and compatibility

Get the [latest published Release](https://github.com/pgextwin/set_user/releases/latest), or [browse all Releases](https://github.com/pgextwin/set_user/releases). Published PostgreSQL **14–18** packages appear in the [pgextwin catalog](https://pgextwin.github.io/website/en/). Select the ZIP matching your PostgreSQL major. PostgreSQL 14 community support ends November 12, 2026.

## Installation

1. Back up the relevant installation and review the [upstream setup instructions](https://github.com/pgaudit/set_user).
2. Stop PostgreSQL before replacing files. Extract the matching ZIP and place the files from lib/ and share/extension/ into the corresponding PostgreSQL directories.
3. Configure set_user in shared_preload_libraries and restart PostgreSQL. Check the upstream privilege and audit requirements before granting use of the extension.
4. Start PostgreSQL after configuring the package and run CREATE EXTENSION set_user; in each database that needs it.

Use the Release's SHA256SUMS.txt to verify downloads. SPDX SBOMs, vulnerability reports and signed attestations may be supplied with the Release. Test in a non-production environment first.

## License

For SQL/API usage and limitations, consult [upstream set_user](https://github.com/pgaudit/set_user). pgextwin is independent from the upstream authors. The included license notices apply.
