# SaveMyEyes

<p align="center">
  <strong><a href="https://kraftpixel.com">KraftPixel</a> が作成したオープンソースの画面減光ツールを改良したものです 日本人向けに再設計しました</strong>
</p>

ソフトウェアオーバーレイで画面の輝度を下げ、目の負担をやわらげる軽量なWindows用デスクトップユーティリティです。オーバーレイはスクリーンショットや画面録画には自動的に映りません。

<p align="center">
  <a href="https://github.com/kimchi5005/SaveMyEyes/releases/latest">
    <img alt="Windows版をダウンロード" src="https://img.shields.io/badge/Download-Windows-2ea44f?style=for-the-badge&logo=windows&logoColor=white" />
  </a>
</p>

## 機能

- **明るさ調整** — 画面の明るさを0%から90%まで下げられます
- **マルチモニター対応** — ディスプレイごとに個別に明るさを設定でき、ディスプレイ名ごとに設定を記憶します
- **キャプチャに映らない** — スクリーンショットや画面録画には自動的に映りません
- **グローバルホットキー** — どこからでも明るさを操作できます（カーソルのあるモニターが対象です）
- **軽量** — Windowsネイティブアプリで、CPU使用率はほぼゼロ、メモリ使用量も最小限です
- **モダンなUI** — カード型レイアウトの、すっきりしたダークテーマのインターフェースです
- **Windowsネイティブ** — Windows（Win32）ネイティブビルドです

## ホットキー

### Windows

| 操作 | ショートカット |
|--------|----------|
| オン／オフの切り替え | `Ctrl + Alt + End` |
| 暗さを上げる | `Ctrl + Alt + Up` |
| 暗さを下げる | `Ctrl + Alt + Down` |

## インストール

### Windows

[Releases](https://github.com/kimchi5005/SaveMyEyes/releases) ページから最新の `.exe` をダウンロードしてください。`.exe` はポータブル形式で、インストールは不要です。

## スクリーンショット

- Dimmerタブ:

  ![Dimmerタブ](windows/src/assets/screenshot-dimmer.png)

- Settingsタブ:

  ![Settingsタブ](windows/src/assets/screenshot-settings.png)

- Shortcutsタブ:

  ![Shortcutsタブ](windows/src/assets/screenshot-shortcuts.png)

## 技術スタック

- **言語:** Rust
- **Windows UI:** [windows-rs](https://github.com/microsoft/windows-rs) を使った、Win32ネイティブのオーナードローコントロール（GDI）

## 設定

設定はJSON形式で保存されます:

| プラットフォーム | パス |
|----------|------|
| Windows | `%AppData%\SaveMyEyes\config.json` |

保存される設定には、暗さのレベル、有効／無効の状態、自動起動の設定、ディスプレイ名ごとのマルチモニターの明るさが含まれます。

## ライセンス

GNU General Public License v3.0 — 詳細は [LICENSE](LICENSE) を参照してください。

## 謝辞

SaveMyEyesは、以下の素晴らしいオープンソースプロジェクトを使って作られています:

- [Rust](https://www.rust-lang.org) — システムプログラミング言語
- [windows-rs](https://github.com/microsoft/windows-rs) — Windows API向けのRustバインディング

## クレジット

原作者: [KraftPixel](https://kraftpixel.com)

改良・メンテナンス: [kimchi](https://kimchi64.dev)
