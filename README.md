# TriCord (unofficial build) / TriCord 非公式ビルド

**English** | [日本語](#日本語)

An **unofficial** build of [TriCord](https://github.com/2b-zipper/TriCord), the Discord client for the Nintendo 3DS by 2b-zipper. It is the official **v0.6.1** source plus the patch in this repository, with extra features added on top.

- Based on: official TriCord **v0.6.1**
- License: **GPL-3.0**, the same as the original
- Version numbers here (0.7.x, 0.8.x) belong to this build only. They do **not** match the official releases.
- This build is **not affiliated with, or supported by, the official TriCord project**. Please do not report problems with it to the official repository. Open an issue here instead.
- The code for the additions was written by goya together with an AI assistant (Claude). It is not part of the official project and has not been reviewed by its author.

## What this build adds

### Sending and receiving files
- **Send any file**, not only images and videos: press **R** in a channel to pick a file from the SD card. The picker shows a preview for images, and the size of the selected file.
- A file over **10 MB** asks "Send anyway" first, because Discord refuses files over the account's limit only after the whole file has been uploaded.
- Files are streamed from the SD card, so a large file does not have to fit in memory. An upload only gives up when it stalls.
- **Uploads keep going when you leave the channel.** The "Uploading..." message comes back when you return, and a notice tells you when an upload finished or failed.
- **Save attachments** to `sdmc:/TriCord/saved/` (X menu → Save to SD card).
- **Full-screen image viewer** (**L**), with sharper images (up to 512 px on Old 3DS, 1024 px on New 3DS).

### Messages
- **Forward** a message (X menu → Forward).
- **Play voice messages**, decoded in small pieces on a background thread so memory stays low, with the Old 3DS in mind.
- **Emoji and sticker picker.**
- **Show a link as a QR code**, with zoom and move on the full screen, to open it on a phone.
- **Jump to a message**: "Go to replied message" for a reply, "View pinned messages" for the pins of a channel, and "Jump to latest" to come back.

### Notifications
- **Mentions inbox** (launcher → Mentions): mentions and replies, with the unread count. It is saved on the SD card per account, so it survives a restart. A opens the chat at that message.
- **Toast and notification lamp** for a mention, and for a direct message. The lamp blinks in Discord blue; it can be switched off, and its length set to 8, 16 or 32 seconds, in the settings. The lamp is **experimental**: it needs the `ptm:sysm` service, and when the system refuses it, nothing happens.
- A **muted direct message** (or one set to notify about nothing) stays quiet.

### Friends and direct messages
- **Friends' online status** as a colored dot.
- **Friends screen** (launcher → Friends): friends with those online first. A opens the conversation, or starts one.
- **Direct Messages** in the launcher, to go straight to your DMs.

### Credits
- The launcher's About screen credits "goya with claude - Special Programming". The author shown on the HOME menu is "2b-zipper / goya".

## Known limitations
- Not everything has been tried on every console. Tested on: New 3DS <!-- add the models and system versions you tried -->
- The friends' online status may show everyone as offline on some accounts.
- No progress display for uploads and saves yet.
- Videos have no preview image. WebP images have no preview in the file picker.
- Forwarding to forum and voice channels is not possible.
- On the Old 3DS, uploads, downloads and image loading are slower than on the New 3DS.

## Install
Download `TriCord.cia` (or `TriCord.3dsx`) from the **Releases** page. Install the `.cia` with a tool such as FBI. A custom firmware is needed, as for the official TriCord.

## Building
There is nothing to compile locally. A GitHub Actions workflow (`.github/workflows/build.yml`) takes the official source (v0.6.1), applies the newest `tricord-*.patch` of this repository (`patch -p2`), builds `TriCord.cia` and `TriCord.3dsx`, and publishes them under Releases.

Keep **only the newest** `tricord-*.patch` in the repository. Each patch contains everything, from the official v0.6.1 to that version.

## Changelog
See [CHANGELOG.md](CHANGELOG.md).

---

## 日本語

3DS 用 Discord クライアント [TriCord](https://github.com/2b-zipper/TriCord)（作者: 2b-zipper）の**非公式ビルド**です。公式 **v0.6.1** のソースに、このリポジトリのパッチを当てて機能を足しています。

- 元にしたもの: 公式 TriCord **v0.6.1**
- ライセンス: 元と同じ **GPL-3.0**
- ここでの版数（0.7.x、0.8.x）はこのビルド独自のものです。公式のリリースとは**一致しません**。
- 公式の TriCord プロジェクトとは**無関係**で、サポートも受けていません。このビルドの不具合を公式リポジトリに報告しないでください。こちらの Issues に書いてください。
- 追加部分のコードは goya が AI アシスタント（Claude）と一緒に書きました。公式プロジェクトの一部ではなく、本家の作者による確認も受けていません。

### 追加した機能

**ファイルの送受信**
- **どんなファイルでも送れます**（画像・動画だけではありません）。チャンネルで **R** を押して SD カードから選びます。画像はプレビューが出て、選択中のファイルのサイズも表示されます。
- **10MB を超えるファイル**は、送る前に「それでも送る」の確認が出ます。Discord は上限を超えたファイルを、全部送り終わってから断るためです。
- SD カードから読みながら送るので、大きいファイルでもメモリに載せません。送信は、止まってしまったときだけあきらめます。
- **チャンネルを離れても送信は続きます。** 戻ると「送信中…」の表示が復活し、終わったときや失敗したときは知らせます。
- **添付ファイルの保存**: `sdmc:/TriCord/saved/` に保存します（X メニュー → SD カードに保存）。
- **画像の全画面表示**（**L**）。画像も鮮明になりました（Old 3DS は最大 512px、New 3DS は 1024px）。

**メッセージ**
- メッセージの**転送**（X メニュー → 転送）。
- **ボイスメッセージの再生**。小さく区切って別スレッドで処理するので、メモリを節約できます（Old 3DS を意識しています）。
- **絵文字・スタンプのピッカー**。
- **リンクを QR コードで表示**。全画面で拡大・移動もでき、スマホで開けます。
- **メッセージへのジャンプ**: 返信メッセージの「返信元へ」、チャンネルの「ピン留めを見る」、戻るための「最新へ」。

**通知**
- **メンション受信箱**（ランチャー → メンション）: メンションと返信を、未読数つきで一覧にします。アカウントごとに SD カードへ保存するので、再起動しても残ります。A でそのメッセージへ移動します。
- メンションと DM のときの**トーストと通知ランプ**。ランプは Discord の青で点滅し、設定でオン・オフと点滅時間（8・16・32 秒）を選べます。ランプは**実験的**な機能で、`ptm:sysm` というサービスが必要です。本体が拒否したときは何も起きません。
- **ミュート中の DM**（または「通知なし」の DM）は通知しません。

**フレンドと DM**
- **フレンドのオンライン状態**を色つきの点で表示します。
- **フレンド一覧**（ランチャー → フレンド）: オンラインの人を先に並べます。A でその人との会話を開きます（無ければ作ります）。
- ランチャーの **ダイレクトメッセージ** から、DM 一覧へ直接移動できます。

**クレジット**
- About 画面に「goya with claude - Special Programming」を追加しました。HOME メニューの制作者名は「2b-zipper / goya」です。

### 既知の制限
- すべての本体で試したわけではありません。確認した本体: New 3DS <!-- 試した機種とシステムバージョンを書く -->
- アカウントによっては、フレンドが全員オフラインに見えることがあります。
- アップロードや保存の進捗（％）の表示は、まだありません。
- 動画にはプレビュー画像がありません。WebP 画像は、ファイルピッカーでプレビューが出ません。
- フォーラムチャンネルとボイスチャンネルへの転送はできません。
- Old 3DS は New 3DS より、送信・ダウンロード・画像の読み込みが遅くなります。

### 導入
**Releases** から `TriCord.cia`（または `TriCord.3dsx`）をダウンロードします。`.cia` は FBI などで入れてください。公式の TriCord と同じく、カスタムファームウェアが必要です。

### ビルド
手元でコンパイルする必要はありません。GitHub Actions のワークフロー（`.github/workflows/build.yml`）が、公式ソース（v0.6.1）を取得し、このリポジトリで一番新しい `tricord-*.patch` を当て（`patch -p2`）、`TriCord.cia` と `TriCord.3dsx` をビルドして Releases に公開します。

リポジトリには**最新の `tricord-*.patch` だけ**を置いてください。パッチは1つで、公式 v0.6.1 からその版までの全部を含んでいます。

### 変更履歴
[CHANGELOG.md](CHANGELOG.md) を見てください。
