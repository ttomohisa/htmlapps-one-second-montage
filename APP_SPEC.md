# APP_SPEC — One Second Montage v1.4.3

## Goal

JPEG / PNG / WebP画像と動画をまとめて読み込み、**1素材1秒**でつないだMP4動画をブラウザー内だけで作成・保存する。

動画編集ソフト化はしない。並び順、動画の使う1秒、画面いっぱい時の素材ごとの切り抜き位置、仕上がりの形と表示方法、BGM1曲と最後のフェードアウト、撮影年の区切りだけを必要に応じて変更できる。

## v1.4 scope

- 最新 htmlapps-template v1.2.0 構成に準拠
- JPEG / PNG / WebP画像
- MP4 / WebM動画
- ブラウザーが再生可能なMOV / M4Vも受け付ける
- 画像・動画の混在読み込み
- ファイル選択 / Drag & Drop
- サムネイルグリッド
- 素材の個別削除と短時間のUndo
- 1素材 = 1秒
- 動画は軽量なローカル解析で「見どころ1秒」を自動選択し、判定が弱い場合は中央1秒へフォールバック。必要な動画だけ開始位置を変更可能
- 「動画だけ確認」
- 追加順 / 撮影日時順 / ファイル名順 / 手動並べ替え
- 横16:9 / 縦9:16 / 正方形1:1
- 素材全体を表示 / 画面いっぱい
- Fit時の 黒の余白 / ぼかし背景
- Fill時の素材ごとの表示位置調整（写真・動画、ドラッグ / キーボード、中央に戻す / キャンセル / 適用）
- 標準 / 高画質
- BGMなし / 内蔵オリジナルループ2曲 / 自分の音楽1曲
- BGMは完成時間までループ、音量調整可能。フェードアウト既定ON、OFF可。終了前の最大2秒で音量を線形に下げる
- 素材動画の元音声は使用しない
- 撮影年の1秒区切りを任意で自動挿入
- 音声付き / 音声なしMP4生成
- 生成進捗
- 完成動画プレビュー
- 出力ファイル名変更
- MP4保存
- 完全ローカル処理
- 日本語 / 英語
- PC / スマートフォン
- 実行時外部通信なし

### Large-batch behavior

- The grid keeps reduced thumbnails rather than full-resolution image decodes.
- Import work yields between small batches so the UI remains responsive.
- Capture-date parsing uses an embedded Blob Worker when available and falls back safely when unavailable.
- Export keeps only the current item plus at most one prefetched next item, releasing each source as soon as it is no longer needed.
- Import and export can be cancelled without clearing already imported items.
- Unsupported and unreadable files remain outside the successful item list and are shown separately.


### Final layout polish (v1.4.0)

- 読み込み済みの素材と完成時間が表示される上部サマリーから、意味の伝わりにくい「このまま動画にできます」見出しを削除する。日英ともに素材数・完成時間や作成操作は残す。

- PCの仕上がり設定は「素材の表示」と「余白」を横並びにして、動画の形・画質の下に生じる不要な空白を減らす。スマホ（600px以下）は従来の縦並びを維持する。
- 初期画面の3つの案内カードはワークスペースの横幅に揃え、中央の狭い領域に固めない。
- 対応形式 JPEG / PNG / WebP / MP4 / WebM の文字列をドロップゾーン中央に配置する。
- ファイルを1つでも追加した後は画面幅に関係なくヒーローと3ステップの案内を非表示にし、全削除したら元に戻す。
- スマホのヘッダーはページ先頭にだけ配置する。スクロール方向による自動表示・非表示は行わず、下に進めばそのまま画面外へ移動し、ページ先頭へ戻ったときだけ表示される。PCは従来のstickyヘッダーを維持する。
- 320px / 360px / 600px / 601px / 1360pxなどで横スクロール、ダイアログ、下部固定操作との重複を再検査する。

### Output settings UI (v1.4.0)

- 動画の形は横 / 縦 / 正方形の比率を示す図付きラジオカードにする。既定の16:9を維持する。
- 素材の表示・余白・画質はネイティブの選択欄を使い、同じ形の大型ボタンを繰り返さない。「全体を表示」のときのみ余白の設定を表示する。
- 画質は選んだ動画形状に対応する実際の出力解像度を選択欄に表示し、高画質の注意書きは高画質選択時のみ示す。
- BGMは曲名の選択欄と選択曲の説明に分ける。音量・試聴・フェードアウトはBGMを選んだときのみ表示し、自分の音楽を選んだときはファイル選択操作を残す。
- 年の区切りは従来の独立したトグルを維持する。既存の出力設定値、動画作成、状態変更の検知、日本語 / 英語、キーボード操作を変更しない。
- 設定が増えても320pxで横スクロールせず、選択欄・タップ操作・ダイアログ・固定下部UIに干渉しないことを確認する。

### Mobile layout (v1.4.0)

- 600px以下は素材が読み込まれたとき、素材一覧を仕上がり設定より上に配置する。PCでは設定→素材の従来順を維持する。
- 「画面いっぱい」時の「位置」操作をサムネイル左下に移し、44pxのタップ領域を確保する。並べ替えハンドルは右下、削除ボタンはカード下部のままにする。
- 位置調整後のフォーカスをPCでは従来の下部ボタン、スマートフォンではサムネイル上のボタンへ戻す。
- カード内の動画1秒の編集、ドラッグ並べ替え、削除確認、スマホ固定下部操作と干渉しないことを検証する。

### UX states

- 空状態では「選ぶ → 1秒ずつ → 保存」と対応形式を短く表示し、スマートフォンでは不要な固定下部バーを出さない。
- 読み込み / 動画作成中は進捗とキャンセルを明確にする。キャンセルしても追加済み素材は残すが、画面上で冗長な説明は表示しない。
- スマートフォン下部UIは状態に応じて、`追加 / 動画を作る` → `進捗 / キャンセル` → `作り直す / MP4を保存` に切り替える。
- 全件失敗時は失敗詳細を自動で開き、次に確認すべき内容が見える状態にする。
- 完成後はプレビュー / 保存に加え、「素材を確認」で編集へ戻れ、「動画を作り直す」で置き換え確認を行う。
- 完成後に素材・順番・動画位置・仕上がりを変更しても既存MP4は保持し、変更前の動画であることを明示する。


### Empty-state guidance

- 初期画面では、Photo Re-Enactorと同系統の3カード構成で `写真・動画を選ぶ → 1秒ずつ確認する → 動画を作って保存` の流れを先に示す。
- 主要機能の羅列を3カードの下に重ねて表示しない。
- 素材追加後はこの概要を非表示にし、編集・生成UIへ集中させる。スマートフォンではヒーローも非表示にする。

### Language / help / accessibility

- 日本語 / 英語の主要画面・状態・エラー・ヘルプを同じ機能範囲で提供する。
- ヘルプは「使い方 / 対応ファイル / 仕上がり / プライバシー / キーボード操作 / 注意事項」に分け、開発バージョン名や内部技術を通常説明へ出さない。
- プライバシー説明では、選択ファイルを外部サーバーへ送信しないこと、生成動画を自動送信しないこと、保存操作時のみ端末へ書き出すことを明示する。
- `Tab` / `Shift+Tab` で操作箇所を移動できる。動画カードでは「使う1秒を選ぶ」、画面いっぱい時の「位置」、削除をそれぞれ独立したボタンにし、操作名とファイル名を読み上げられるようにする。
- 「使う1秒を選ぶ」は `Enter` / `Space` で開き、矢印キーで開始位置を調整できる。閉じたらすぐに元のボタンにフォーカスを戻す。サムネイルの更新でその後のフォーカス移動を妨げない。「位置」や削除、並べ替えハンドルの操作では1秒選択を開かない。
- 「位置」のプレビューが表示されたら、動きを減らす設定でもプレビューにフォーカスを移し、すぐに矢印キーで調整できるようにする。
- 処理領域へ `aria-busy`、進捗へ読み上げ用ラベルと値、完成状態へライブ通知を付与する。
- 動画位置スライダーは現在の使用範囲を `aria-valuetext` で読み上げ可能にする。
- ダイアログを閉じた後は、呼び出し元または対応する素材カードへフォーカスを戻す。
- `prefers-reduced-motion` を尊重し、スマートフォンの主要タップ領域は44px程度を確保する。
- 長いヘルプはダイアログ内でスクロールできる。本文末尾の「アプリ情報」の後に「閉じる」ボタンを置く。ヘッダーの閉じるボタン、`Escape`、背景クリックでも閉じられ、いずれの場合もヘルプボタンにフォーカスを戻す。

## Main flow

1. 写真・動画をまとめて追加する。
2. 必要なら並び順を変更する。
3. 自動選択された「おすすめ1秒」を確認し、必要な動画だけ「使う1秒」を変更する。
4. 必要なら仕上がりの**動画の形 / 素材の表示 / Fit時の背景 / 画質**を変更する。
5. 必要ならBGM1曲と音量、撮影年の1秒区切りを設定する。
6. 「動画を作る」を押す。
7. 完成動画をプレビューする。
8. 必要ならファイル名を変更してMP4を保存する。
9. 完成後に編集した場合、既存動画を残したまま調整し、「動画を作り直す」で置き換え確認後に再生成する。

## Output settings

### Aspect ratio

- `16:9`: 初期値。標準 1280×720 / 高画質 1920×1080
- `9:16`: 標準 720×1280 / 高画質 1080×1920
- `1:1`: 標準 720×720 / 高画質 1080×1080

### Item display

- `fit`（初期値）: 素材全体が見えるように中央配置する。余白は `solid`（黒の余白）または `blur`（ぼかし背景）を選べる。
- `fill`: 出力画面を埋めるまで拡大し、はみ出す部分を既定で中央基準でトリミングする。素材ごとに `focusX` / `focusY` を0〜1で保持し、表示領域からあふれた方向にだけ平行移動する。

- 初期値は各軸とも0.5。写真 / 動画で「位置」ボタンを表示し、同じCanvas描画関数でプレビューとMP4出力を行う。ドラッグ / 矢印キー操作に対応し、変更を確定したときのみ素材に反映する。`fit` の表示にはこの位置設定を使用しない。

### Quality

- `standard`: 標準解像度。MediaRecorderへ約5 Mbpsを要求する。
- `high`: 高解像度。MediaRecorderへ約9 Mbpsを要求する。

ビットレートは一般UIには表示しない。高画質は端末負荷と出力サイズが増えることだけ案内する。

設定を変更しても既に生成済みのMP4は保持する。完成動画の表示情報も生成時点の設定を維持し、変更内容は「動画を作り直す」でのみ反映する。再生成時は、現在の完成動画が置き換わることを確認ダイアログで明示する。


### Music

- 初期値は `none`。
- 内蔵曲 `Daylight` / `Warm Pulse` は外部音源ファイルを使わず、アプリ内の軽量シンセコードから生成するオリジナルループ。
- `custom` ではユーザーが端末から音楽ファイルを1つ選ぶ。50 MBを上限とし、ブラウザーがデコード可能な形式に依存する。
- 選択曲は完成動画の末尾まで自動ループする。
- 音量は10〜100%で調整し、初期値35%。
- フェードアウトは既定ON。BGMが選ばれたときのみUIに表示し、AudioParamで最後の `min(2, 動画全体の秒数)` 秒にわたり音量を線形に0まで下げる。OFFでは終端まで一定音量。生成中に一時停止するときはAudioContextも停止する。
- 複数トラック、開始位置編集、フェードの長さの自由編集は行わない。

### Year dividers

- 初期値はOFF。
- ON時は現在の素材順に沿い、最初の撮影年と年が変化する位置へブランドカラー背景の `YYYY` カードを1秒挿入する。
- 撮影日時は既存の日時取得ルールを利用し、取得できない場合は `File.lastModified` を使う。
- 区切りをONにしても素材自体は自動で並べ替えない。
- 完成時間は `素材数 + 年区切り数` 秒になる。

## Ordering

- 初期値は追加順。
- 並べ替え画面の「全素材を逆順にする」で、動画だけ確認中も写真を含む全素材の現在順序を反転し、手動順に切り替える。素材が2件未満、読み込み中、動画作成中は操作不可。
- 反転は素材・ファイル・サムネイル・撮影日時・動画の使用位置を変更せず、完成MP4と編集済み出力名を保持する。生成時と異なる順序は変更前の動画と表示し、2回反転で元の順序へ戻れば表示も解除する。
- 削除のUndoは読み込み・動画作成中は無効。5秒の受付期限は延長せず、期限内に処理が完了またはキャンセルされたら再び利用できる。期限切れ後は復元せず、削除素材のサムネイルを従来どおり解放する。
- 撮影日時順はJPEG EXIF、MP4 / MOV / M4V creation metadata、`File.lastModified`の順で利用する。
- ファイル名順は数字を考慮した自然順。
- PCでは一覧上のハンドルで手動並べ替え。
- スマートフォンではカード右下のタッチ用ハンドルで直接並べ替えでき、専用の並べ替え画面の上下移動も利用できる。
- 動画だけフィルター中は全体順序を誤って変えないよう、一覧上のドラッグを無効化する。

## Video rule

- `duration < 1`: 動画全体を使い、最後のフレームを保持して1秒にする。
- `1 <= duration < 2.2`: 中央1秒を初期値とする。
- `duration >= 2.2`: 複数の1秒候補を少数サンプリングし、明るさ・フレーム間変化・コントラスト / エッジ量をもとに見どころ候補を選ぶ。
- 候補が中央1秒より十分に良いと判定できない場合は中央1秒へフォールバックする。
- 自動選択は内容理解AIではなく、完全ローカルの軽量ヒューリスティックとする。
- 使用区間は常に `clipStart` から1秒。
- 開始位置だけ変更でき、終了位置は独立編集しない。
- 素材動画の音声は使用しない。

## Rendering

- Canvas + `captureStream(30)` で出力フレームを生成する。
- 1素材につき1秒。
- Fit / Fillは画像・動画の両方に同じ規則を適用する。Fitでは黒の余白またはぼかし背景を選べる。Fillは素材ごとの表示位置を使う。
- 出力設定はサムネイル自体には適用せず、完成動画生成時に適用する。
- BGMなしでは映像トラックのみ。BGMありではWeb Audio APIのMediaStreamDestinationを使って1本の音声トラックを追加する。

## States

- `empty`: 素材なし
- `importing`: 素材準備中
- `ready`: 素材あり、設定変更可能
- `clip-editing`: 動画の1秒位置を編集
- `position-editing`: Fill時に写真 / 動画の切り抜き位置を編集
- `reordering`: 素材順を編集
- `processing`: MP4生成中。出力設定も変更不可
- `result`: プレビュー / 保存可能
- `result-stale`: 完成後に素材または設定が変わった状態。既存動画を保持し、再生成を案内
- `error`: 素材を保持したまま再試行可能

## Browser requirement

MP4生成には `MediaRecorder` + `canvas.captureStream()` とブラウザーのMP4エンコーダを使用する。動画入力はHTMLVideoElementで再生可能な形式・codecに依存する。主対象は現行Chrome / Edge。

## Privacy

- 選択した写真・動画・自分で選んだ音楽は外部サーバーへ送信しない。
- analytics / telemetryなし。
- CDNなし。
- CSP `connect-src 'none'` を維持する。
- 生成動画はユーザーが保存操作を行った場合のみ端末へ書き出す。

## Release preparation

- `assets/favicon.svg` とヘッダー左上のブランドアイコンを同一モチーフで維持する。
- `assets/screenshot.png` / `assets/screenshot-en.png` は実際の最新UIから取得する。
- READMEは日本語 / 英語とも最新機能とプライバシー説明に合わせる。
- CIでstandalone / self-extract / CSP / favicon / release screenshotsを確認する。
- `dist/index.html` と `dist/index.self-extract.html` をリリース候補として生成・検証する。

## Release status

v1.4.3 is the current release. It includes per-item crop positioning, optional music fade-out, offline app information, and the keyboard, notification, and heading improvements described below.

## Header normalization (1.3.1)

- The language button shows EN in Japanese and JA in English. Its title and accessible name describe the destination in the current UI language.
- Keep the localized Help title and accessible name. Show the release version in About this app and in the desktop footer.

## Responsive dialog and keyboard audit (1.3.2)

- Open modal dialogs lock the background page. Recreate keeps its header and actions visible while its body scrolls; existing Help, Clip and Reorder shell geometry is preserved.
- At narrow widths the app title and version wrap without clipping the language and Help controls. The decorative local-processing shield is unchanged.
- Keyboard activation of Reorder controls never counts as a backdrop click. A moved row retains its corresponding enabled direction control (the other direction at a boundary). Remove and Undo restore a logical visible item action or an existing Add control, without activating it, changing the active filter, extending Undo, or taking focus from a newer modal/editor.
- Clip and Recreate continue to use their explicit Close/Cancel/Escape actions rather than backdrop dismissal.

## Shared mobile footer and Help build information

- Hide only the informational page footer at 820px and below; preserve functional bottom navigation/actions and Help controls.
- The existing build-information disclosure is the final item inside the scrollable Help body, retaining its metadata IDs, population, and desktop/mobile availability.

## 保存版のアプリ情報

- ヘッダーにはアプリ名、言語切替、ヘルプを置く。バージョン、本体ライセンス、GitHubリンクはPCのフッターに置き、幅820px以下ではこのフッターを隠す。編集や保存に使う操作は引き続き表示する。
- ヘルプの末尾には、最初は閉じた「アプリ情報」を置く。版、生成日時（UTC）、本体ライセンスの原文、ソースコードの入手先をオフラインで参照できるようにする。
- バージョン情報のコピーには公開情報だけを含める。入力内容とファイル名を除き、クリップボードが使えない場合は手動でコピーできるようにする。
- 配布する依存物を変更するときは著作権表示、原文、変更表示、ソース提供条件を確認する。`src/app-info.json` の同梱文書とハッシュを確認し、`scripts/expand-app-info.ps1` でビルド時に組み込む。
- 保存したHTMLをネットワークのない状態で開き、日英の切り替え、狭い幅での操作、ライセンスの末尾、キーボード操作、ヘルプを閉じた後のフォーカスを確認する。

## v1.4.1 — 操作要件

ファイル選択では、画面に見える操作だけがTabの移動先になります。通知を操作欄から離し、通知本文がタップやクリックを遮らないようにしました。

## v1.4.2 — 操作要件

PCで素材を追加するとヘッダーに件数が表示されます。画面の高さや向きが変わっても、フッターのGitHubリンク全体が見えます。削除の「元に戻す」は引き続き利用できます。

幅821px以上では短い完了通知をヘッダー内に置く。通知中に820px以下との境目をまたいでも、通知を重複させず表示位置を切り替える。通知とフッターのGitHubリンクの交差面積は0とする。

## v1.4.3 — 操作要件

操作中も、アプリ名をページの主見出しとして見出し一覧から探せます。見出しの階層を画面の構成に合わせ、見出し間を順に移動できるようにしました。
