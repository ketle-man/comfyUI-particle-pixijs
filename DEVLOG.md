# DEVLOG — comfyUI-particle

## 概要

ComfyUI カスタムノード。Three.js を使用してパーティクルをキャンバス上に描画し、任意のタイミングで画像としてキャプチャして後続ノードへ出力する。

---

## セッション 1

### 基本構造の構築

**目的**: ComfyUI カスタムノードとして Three.js パーティクルレンダラーを実装する。

**実装内容**:
- `__init__.py` — ノードマッピング登録、`WEB_DIRECTORY = "./web"` 宣言
- `particle_node.py` — Python ノードクラス、`/particle/capture` POST エンドポイント
- `web/particle_widget.js` — LiteGraph 拡張によるフロントエンド UI

**ノード入力**:
- `particle_type` : enum (smoke / spark / ray)
- `particle_color` : COLOR ウィジェット
- `width` / `height` : INT (64〜2048)
- `particle_count` : INT (10〜2000)
- `node_id` : STRING (複数ノード識別用)
- `image` (optional) : IMAGE — 入力画像へパーティクルをオーバーレイ

**Three.js 構成**:
- `OrthographicCamera` (-W/2, W/2, H/2, -H/2)
- `PointsMaterial` with `vertexColors: true`
- `BufferGeometry` に `position` / `color` BufferAttribute
- オフスクリーンキャンバス (`position:fixed; left:-9999px`) で描画

---

### キャプチャ・キャッシュ方式

- 再生中に「停止してキャプチャ」ボタン押下 → canvas を base64 PNG に変換 → `/particle/capture` POST
- Python 側で `captured_images[node_id]` に PIL Image として保存（**上書き保持、削除しない**）
- `IS_CHANGED` は画像データの MD5 ハッシュを返す → 内容が変わった時のみ再実行
- 手動キューでも最後のキャプチャ画像を返し続ける

**解決した問題**:
- `captured_images.pop()` でキャッシュを消費していたため手動実行時に透明画像が返っていた → `.get()` に変更

---

### 自動キューの削除

- `promptQueued` イベントで自動キューしていたが、接続中の他ノードも巻き込んで実行してしまう問題
- 「停止してキャプチャ」ボタン内で `app.queuePrompt(0)` を直接呼び出す方式に変更

---

## セッション 2

### カラーグラデーション（カラーランプ）

**目的**: 単色指定からパーティクルの誕生〜消滅に沿ったグラデーション指定へ拡張。

**実装**:
- `colorStops` 配列: `[{ pos: 0〜1, color: "#rrggbb" }]`
- `evalGradient(stops, t)` — ソート済みストップ間を線形補間
- Three.js 側: `vertexColors: true` + `_setColor(i, t)` で各パーティクルに個別色を付与
- `gradientFn = t => evalGradient(colorStops, t)` を ParticleSystem に渡す

**UI**:
- グラデーショントラック（canvas 上に `createLinearGradient` で描画）
- 三角ハンドル: ドラッグで位置変更、クリックで選択
- `+` / `-` ボタンでストップ追加・削除（最低1個を保持）
- 選択ストップの色は `particle_color` (COLOR ウィジェット) で変更
- `node.properties.colorStops` に保存（ワークフロー保存時に維持）

**解決した問題**:
- ComfyUI の `"COLOR"` ウィジェット型を `org_MultiColorPicker` 参照ノードから発見
- 隠し `input[type=color]` DOM 要素方式は LiteGraph のイベントインターセプトにより動作せず
- `"COLOR"` 型を Python の `INPUT_TYPES` に宣言することでネイティブカラーピッカーが機能

---

### パーティクルサイズスライダー

- Python の `INPUT_TYPES` からは削除（JS 側のみで管理）
- カスタム描画スライダー: 範囲 1.0〜20.0
- `onDrawForeground` でバー描画、`onMouseDown/Move` でヒットテスト

---

### 発生位置・方向ポインター

**実装**:
- プレビューキャンバス上に十字マーカーを `onDrawForeground` で描画
- 黄色いハンドルをドラッグ → `Math.atan2` で方向角、距離で強さを算出
- `ARROW_MIN=20` / `ARROW_MAX=200` → 強さ 0.2〜3.0 にマッピング
- `getStrength(em)` = `0.2 + (arrowLenPx - 20) / 180 * 2.8`

**座標変換**:
- `threeToPreview(tx, ty)` — Three.js 座標 → ノードローカル座標
- `previewToThree(px, py)` — ノードローカル座標 → Three.js 座標

**解決した問題**:
- ポインターがウィジェット領域外へはみ出す問題 → `getPreviewY()` を `widget.last_y` ベースの動的計算に変更
- 右クリックが ComfyUI コンテキストメニューと競合 → `e.button !== 0` チェックで左クリックのみ処理

---

## セッション 3

### 複数発生点（マルチエミッター）

**目的**: プレビューキャンバス上に複数のパーティクル発生点を配置できるようにする。

**実装**:

`emitters` 配列:
```js
[{ origin: {x, y}, direction: rad, arrowLenPx: 80 }]
```

`particleSystems` 配列:
- エミッター 1 個につき `ParticleSystem` インスタンスを 1 つ生成
- `particle_count` をエミッター数で均等分割
- 全システムを同一 Three.js `scene` に追加

**UI インタラクション**:

| 操作 | 動作 |
|------|------|
| プレビュー空き部分をクリック | 新しい発生点を追加 |
| 既存の十字をクリック | 発生点を選択（青ハイライト） |
| 黄色ハンドルをドラッグ | 選択中の発生点の方向・強さを変更 |
| 「発生点削除」ボタン | 選択中の発生点を削除（1個の場合は無効） |

- 各発生点に番号ラベル（1〜n）を表示
- 選択中のエミッターのみ方向矢印（黄色）を表示
- `node.properties.emitters` に保存（ワークフロー保存時に維持）

---

## アーキテクチャメモ

### ファイル構成

`ComfyUI/custom_nodes/comfyUI-particle-pixijs/` 直下がリポジトリルートになっている（サブフォルダなし）。

```
comfyUI-particle-pixijs/          ← git clone 先 / ComfyUI custom_nodes フォルダに直置き
├── __init__.py                   # ノード登録・WEB_DIRECTORY = "./web"
├── particle_node.py              # Python ノードクラス・capture / input API
├── DEVLOG.md
├── README.md
├── docs/images/                  # スクリーンショット等
└── web/
    ├── particle_widget.js        # LiteGraph 拡張・PixiJS UI メイン
    ├── filter_library.js         # フィルタライブラリモーダル
    └── i18n.js                   # 多言語対応（en / ja / zh）
```

### レイアウトスタック（onDrawForeground 描画順）

```
[ComfyUI 標準ウィジェット群]
  ↓ getWidgetsBottom() — widget.last_y で動的計算
[カラーランプラベル + +/- ボタン]
[グラデーショントラック + ハンドル]
[サイズスライダー]
[エミッター管理行 (削除ボタン + 情報テキスト)]
[プレビューキャンバス]
```

### Three.js パーティクルシステム

| クラス | ブレンド | 特徴 |
|--------|----------|------|
| `SmokeSystem` | NormalBlending | 揺らぎ、膨張、低透明度 |
| `SparkSystem` | AdditiveBlending | 重力あり、高速放散 |
| `RaySystem`   | AdditiveBlending | 直線放射、減速フェード |

### キャプチャフロー

```
[■ 停止してキャプチャ]
  → animating=false
  → renderer.render(scene, camera)
  → canvas.toDataURL("image/png")
  → POST /particle/capture  { node_id, image: "data:image/png;base64,..." }
  → Python: base64デコード → PIL Image → captured_images[node_id]
  → app.queuePrompt(0)
  → render() が captured_images[node_id] を取得して tensor 変換
```

---

## セッション 5

### Three.js 残存記述の整理

PixiJS 移行後に残っていた Three.js 関連記述をコード全体から除去した。

- `particle_node.py` — docstring「Three.js パーティクル」→「PixiJS パーティクル」に修正
- `particle_node.py` — `NODE_DISPLAY_NAME_MAPPINGS` の表示名を `"Particle Renderer (PixiJS)"` に修正
- `particle_widget.js` — コメント・関数名内の Three.js 系記述をすべて PixiJS 相当に修正

---

### ComfyUI 再起動後にキャンバス全体が崩れる問題の調査・修正

**症状**: ワークフローを保存した状態で ComfyUI を再起動すると、ブラウザ上のキャンバス全体の操作が困難になる。

**根本原因**: PixiJS の `PIXI.Application` はインスタンス生成時に WebGL コンテキストを取得する。ブラウザは同一ページ上の WebGL コンテキスト数を 8〜16 個に制限しており、保存されたワークフローを復元する際にノード数分のコンテキストを一斉生成してこの上限を超えていた。

**修正**: PixiJS の初期化（`initPixiApp`）を**▶ 再生ボタン押下時まで遅延**する Lazy 初期化方式に変更。グラフ復元時にはコンテキストを消費しない。

```js
function initPixiApp(w, h) {
  if (pixiApp) return;
  pixiApp = new PIXI.Application({ view: canvas, ... });
  ...
}
// ▶ 再生ボタンのコールバック内でのみ呼び出す
```

---

### `dz_mtb_widgets.js:283` TypeError クラッシュの修正

**症状**: グラフ復元時に `TypeError: Cannot read properties of null (reading 'default')` が発生し、MTB の COLOR ウィジェットが描画できずノード全体がクラッシュする。

**根本原因**: `onNodeCreated` を `async` 関数にしていたため、内部の `await loadPixiJS()` が JS イベントループを手放した隙に LiteGraph の `node.configure(savedData)` が同期的に実行され、`widget.value = null`（保存データが null）で上書きされていた。その後 MTB の `draw` コールバックが `this.value.default` を参照してクラッシュ。

**修正**:

1. `loadPixiJS()` の `await` を `beforeRegisterNodeDef` に移動し、PIXI のロードを事前に完了させる
2. `onNodeCreated` を**同期関数**に変更（`async` を除去）
3. `hookWidgets` の遅延呼び出しを `setTimeout(150ms)` から `queueMicrotask` に変更（同一マイクロタスクキューで完了させる）
4. `onConfigure` フックを追加してグラフ復元後に `colorStops` を再同期、NULL 値を `#ffffff` で保護

```js
async beforeRegisterNodeDef(nodeType, nodeData) {
  if (nodeData.name !== "ParticleRenderer") return;
  const PIXI = await loadPixiJS();  // ← ここで完了させる
  nodeType.prototype.onNodeCreated = function () {  // ← async ではない
    ...
    queueMicrotask(hookWidgets);
  };
}
```

---

### particle_widget_backup.js による二重登録問題の修正

**症状**: バックアップ用に残していた `particle_widget_backup.js` が ComfyUI によって本体と同時に読み込まれ、同一ノードに対して `onNodeCreated` が 2 回パッチされていた。

**修正**: ファイルを `particle_widget_backup.js.bak` にリネームし ComfyUI のスキャン対象から除外。

---

### particle_color ウィジェット重複・カラー変更不能問題の修正

**経緯**:

1. ComfyUI は Python `INPUT_TYPES` に `"COLOR"` 型を宣言すると**標準プレースホルダー**を生成する
2. MTB の `ensureColorWidgets` が `onNodeCreated` チェーン内で**追加の `COLOR` ウィジェット**を生成する
3. 結果として `particle_color` という名前のウィジェットが 2 つ存在する

**最終方針**: 両ウィジェットを共存させ、どちらを操作しても同じ色に同期する。

**実装**:
- `syncColorWidget()` を `forEach` でイテレートするよう変更し、全 `particle_color` ウィジェットへ一括同期
- `hookWidgets()` のコールバック内でカラー変更後に `syncColorWidget()` を呼び出す
- `onConfigure` フックも `forEach` に変更し、グラフ復元時に両ウィジェットの NULL 値を修正

---

### star_warp パーティクルタイプの追加

**概要**: PixiJS 公式サンプル「star warp」を参考に、ワープ飛行演出用の `star_warp` タイプを追加した。

**実装クラス**: `StarWarpSystem extends ParticleSystem`

**動作原理**:
- 星を 3D 空間 `(x, y, z)` に配置し、透視投影 (`fov / z`) で 2D scene 座標に変換
- カメラが Z 軸方向に前進することで星が中心（消失点）から外向きに広がる
- 速度に比例して `scale.y` を引き伸ばし、放射状のストリーク（光条）を表現

**パラメータ対応**:

| パラメータ | star_warp での役割 |
|---|---|
| `particle_count` | 星の数 |
| サイズスライダー | 星の基本サイズ・ストレッチ量 |
| 矢印の長さ (strength) | ワープ速度（短=ゆっくり漂う / 長=フルワープ） |
| emitter の origin | 消失点の位置（複数配置で多点ワープも可能） |
| カラーグラデーション | 遠い星→近い星の色変化 |

**技術的注意点 — scene.scale.y=-1 下での回転計算**:

`scene` コンテナが `scale.y = -1`（Y 軸反転）であるため、PixiJS のワールド変換行列を展開すると合成 2×2 行列は:
```
[[cosθ, -sinθ],
 [-sinθ, -cosθ]]
```
`local -Y` のキャンバス方向 = `(sinθ, cosθ)`。

ストリークの 70%（`anchor.y=0.7`）を消失点から外向きに延ばすには `local -Y` をキャンバス上の外向きベクトル `(dx, -dy)` に合わせる必要があり:

```js
sprite.rotation = Math.atan2(dx, -dy);
// dx = projX - origin.x, dy = projY - origin.y（scene 座標）
```

`atan2(-dx, -dy)` や `atan2(dx, dy)` では 180° or 90° ずれるため、直接行列から導出した式を使用する。

**その他の対応**:
- **コンストラクタを持たない設計**: `ParticleSystem` の基底コンストラクタが `init()` を呼ぶため、サブクラス固有の初期化（`this.stars = []` 等）はすべて `init()` の先頭で行う。コンストラクタで定義すると `super()` 呼び出し後に設定され `init()` 実行時に未定義となりクラッシュする。
- **キャンバス外クリッピング**: z が小さい星は `fov/z * W` が爆発的に大きくなるため、scene 座標が `|px| > W/2 * 1.3` を超えた星は非表示にして巨大ストレッチを防止。
- **ストレッチ係数の正規化**: 元サンプルは 1920px ウィンドウ想定。512px キャンバスに合わせて `starStretch = particleSize * 0.4` に調整。

---

## セッション 4

### PIXIJSへの描画エンジン差し替え

**目的**: より2D・軽量なUI用途に適した描画処理とするため、Three.js ベースから PIXIJS (v7.3) ベースのパーティクルレンダラーへ完全移行する。

**実装内容**:
- `THREE.WebGLRenderer` を `PIXI.Application` ベース（Offscreen canvas）に変更
- 既存の `SmokeSystem`, `SparkSystem`, `RaySystem` を `PIXI.Sprite` の管理クラスとして再構築
- ベーステクスチャ `getParticleTexture` 関数を用いてCanvas内部で白グラデーション円を生成し、将来的により高度なカスタムテクスチャを追加可能に設計
- 座標系について、PIXIJS(左上が原点・Y下方向)のコンテナを画面中央に配置し、`scale.y = -1` (Y軸反転)することで、従来の Three.js (`OrthographicCamera`) 用に計算されていた発生位置や方向などの内部ロジック計算式を無加工で維持
- PIXIJS の `sprite.tint` および `sprite.blendMode` (`NORMAL` vs `ADD`) による高度な色補間・ブレンド処理を適用

**特記事項**: 
- `particle_widget.js` は完全に書き換えられましたが、`DEVLOG.md` 等で記録している動作仕様やUI機能（カラーランプ、複数発生点、キャプチャ通信など）は全く同じ動作をするよう後方互換性が保たれています。

### PIXIJS移行に伴う修正・安定化（トラブルシューティング）

- **キャプチャ画像のアルファ合成の修正**:
  - `image` 入力が無い場合、PIXIJSのキャプチャ画像変換時にアルファ成分が欠落してパーティクルのフチが硬くなる・白浮きする問題を修正。`particle_node.py` 側でダミーの黒背景（RGBA: 0, 0, 0, 255）を敷き、その上に合成してからRGB画像へ変換することでプレビュー通りの美しいアルファブレンドを維持しました。
- **重複発生したウィジェットによるUIクラッシュ解消**:
  - ComfyUIの仕様により、カスタムカラーピッカーと標準のテキスト入力欄が `particle_color` という同名で重複して生成され、UIのレイアウト情報（`last_y`等）が破壊・混線してウィジェットが重なる問題が発生。
  - JSの `hookWidgets()` 内で、2つ目以降に生成された余分な `particle_color`（白いテキスト枠など）を検知して削除（`splice`）するガード処理を追加。これによりカラーランプとカラーピッカーの同期が正常に機能し、UIの重なりや入力値の `NaN` 化を防ぎました。
- **初期再生時のパーティクル非表示（NaN伝搬）バグ修正**:
  - 「再生」ボタンを押した直後、一番最初のフレームにおいて経過時間（`time`）が未定義のまま処理が進み、時間の差分計算（`delta`）が `NaN` になってすべての描画座標が破壊（画面外へ消滅）される問題を修正。
  - 再生開始時に直接 `animate()` を呼ばず、ブラウザの `requestAnimationFrame(animate)` の呼び出しに委ねることで、正確なタイムスタンプ（`time`）を取得し、再生直後から確実かつスムーズにパーティクルが描画されるよう安定化させました。

---

## セッション 6

### particle_type "none" 追加

**目的**: パーティクルを発生させず、フィルターと入力画像の合成のみを行うモードを追加する。

**実装**:
- `NoneSystem extends ParticleSystem` を追加（`init` / `update` が空実装）
- `particle_type` の選択肢に `"none"` を追加（Python 側 `INPUT_TYPES` は変更済み）
- `rebuildParticles` 内で `"none"` タイプの場合は `countPerEm = 0` を渡す
- `particle_node.py` に `/particle/input/{node_id}` GET エンドポイントを追加し、入力画像を base64 で JS 側へ配信
- `render()` 内で入力画像を `input_images[node_id]` にキャッシュ。入力が切断された場合は `input_images.pop(node_id, None)` でキャッシュをクリアし、古い画像が背景に残るのを防ぐ

---

### pixi-filters v5 対応・フィルタライブラリ実装

**目的**: GlowFilter / BloomFilter など映像フィルターをシーンに適用できるようにし、設定 UI を専用モーダルに集約する。

**新規ファイル**: `web/filter_library.js`

**対応フィルター（12種）**:

| カテゴリ | フィルター |
|---------|-----------|
| 基本 | none / Glow / Bloom / KawaseBlur / Pixelate / OldFilm / CRT |
| 追加 | Dot / DropShadow / MotionBlur / Outline / RGBSplit / ZoomBlur |

**CDN ロード**:
```js
async function loadPixiFilters() {
  if (window.PIXI?.filters?.GlowFilter) return;
  // pixi-filters@5 を動的に <script> タグで挿入
  script.src = "https://cdn.jsdelivr.net/npm/pixi-filters@5/dist/browser/pixi-filters.min.js";
}
```
`beforeRegisterNodeDef` 内で `loadPixiJS()` と `loadPixiFilters()` を直列に `await` する。

**UI 構成（3カラムモーダル）**:
- 左パネル: フィルター一覧リスト（基本 / 追加 / パーティクル設定）
- 中央パネル: mainCanvas をリアルタイムミラーするプレビューキャンバス
- 右パネル: 選択フィルターのパラメータ（スライダー + 数値入力 + カラーピッカー）

**保存**:
- フィルター設定を `node.properties.filterSettings` に保存
- ワークフロー保存・復元後も設定を維持（`onConfigure` で復元）

**ノード UI からのフィルター選択 UI 削除**:
- 以前はノードキャンバス上にフィルタータイプ選択ボタンとパラメータスライダーを直接描画していたが、すべてライブラリモーダルに移行しノード UI を簡潔化した

---

### BG+フィルタ モード

**目的**: 入力画像＋パーティクルをまとめてフィルター処理して出力するモードを追加する。

**実装**:
- `filterOnBg` フラグ（`node.properties.filterOnBg` で永続化）をトグルボタンで切り替え
- `loadBackgroundSprite()` — image 入力が接続されている場合のみ `/particle/input/{node_id}` から画像を取得し PixiJS Sprite としてシーン最背面に配置
- `bgBaked` フラグをキャプチャ時に Python 側へ送信し、背景合成済みの場合は Python 側での再合成をスキップ

**入力切断時の挙動**:
- JS 側: `node.inputs?.find(inp => inp.name === "image")?.link` で接続状態を確認し、切断済みなら Sprite をロードしない
- Python 側: `image=None` 時に `input_images.pop(node_id, None)` でキャッシュをクリア

---

### パーティクルテクスチャ・回転設定

**目的**: デフォルトのグラデーション円以外の画像をパーティクルテクスチャとして使用でき、回転も指定できるようにする。

**フィルタライブラリ「テクスチャ & 回転」パネル**:
- ファイル選択ボタン（`<input type="file" accept="image/*">`）で任意の画像を DataURL として保持
- テクスチャ 64px プレビュー画像
- クリアボタンでデフォルトに戻す
- 回転角度スライダー（0〜360°）+ 数値入力
- ランダム回転チェックボックス（パーティクルごとに個別ランダム回転を付与）

**実装**:
```js
// ParticleSystem コンストラクタに追加
this.customTexture         = customTexture;
this.particleRotation      = particleRotation;
this.randomParticleRotation = randomParticleRotation;

// _spawnAll() でスプライト生成時に適用
const baseRot = (this.particleRotation ?? 0) * Math.PI / 180;
sprite.rotation = baseRot + (this.randomParticleRotation ? Math.random() * Math.PI * 2 : 0);
```

**設定の永続化**: `node.properties.particleRotation` / `randomParticleRotation` / `particleTextureUrl`

---

### filterWrapper アーキテクチャによる BG+フィルタ ON 時の描画崩れ修正

**症状**: BG+フィルタ: ON にするとパーティクルが加算合成されたように見え、OFF 時と描画が異なっていた。

**根本原因**: PixiJS はフィルターを掛ける際、対象コンテナの変換行列（transform）をフィルターの内部テクスチャ座標系に適用する。`scene` コンテナが `scale.y = -1`（Y 軸反転）を持っているため、`scene.filters` にフィルターを設定するとフィルターテクスチャの上下が反転し、パーティクルの合成が崩れていた。

**解決策**: `filterWrapper` コンテナを導入し、フィルターは常に Y 反転を持たないコンテナに適用する。

**コンテナ階層（修正後）**:
```
stage
├── bgColorRect        (背景色 Graphics、フィルター対象外)
└── filterWrapper      (scale なし → フィルター適用の基準コンテナ)
    ├── bgSprite       (スクリーン座標: position.set(w/2, h/2)、Y反転なし)
    └── scene          (scale.y=-1 → パーティクル座標系)
        └── particleLayer  (パーティクルのみのフィルター対象)
```

**フィルター対象の切り替え**:
```js
const target = (filterOnBg || type === "none") ? filterWrapper : particleLayer;
target.filters = [filter];
```

- BG+フィルタ ON / particle_type=none → `filterWrapper`（bgSprite＋particles 両方に効く）
- BG+フィルタ OFF + particles あり → `particleLayer`（パーティクルのみに効く）

**bgSprite の配置変更**:
- 変更前: `scene.addChildAt(bgSprite, 0)` + `bgSprite.scale.y = -1`（Y反転を相殺）
- 変更後: `filterWrapper.addChildAt(bgSprite, 0)` + `bgSprite.position.set(w/2, h/2)`（スクリーン座標で配置、Y反転不要）

---

### プレビュー縦横比の動的対応

**目的**: width / height ウィジェットの値に応じてノード内プレビューとフィルタライブラリのプレビューの縦横比を正しく表示する。

**ノード UI プレビュー**:
```js
// 変更前
const getPreviewH = () => getPreviewW();

// 変更後
const getPreviewH = () => {
  const wv = parseInt(node.widgets?.find(w => w.name === "width")?.value  ?? 512);
  const hv = parseInt(node.widgets?.find(w => w.name === "height")?.value ?? 512);
  return Math.round(getPreviewW() * hv / Math.max(1, wv));
};
```

- ノード高さも `node.size[1] = requiredH`（`!==` 判定）に変更し、横長↔縦長の切り替え時にも自動縮小するように対応

**フィルタライブラリプレビュー**:
```js
const _ratio = mainCanvas.width / mainCanvas.height;
previewCanvas.width  = _ratio >= 1 ? 320 : Math.round(320 * _ratio);
previewCanvas.height = _ratio >= 1 ? Math.round(320 / _ratio) : 320;
```

- `mainCanvas`（PixiJS オフスクリーンキャンバス）の実寸から比率を取得
- 長辺を 320px に固定し、短辺を比率で計算
- CSS `max-width:100%; max-height:calc(100% - 40px)` によりダイアログ内に自動フィット

---

## セッション 7

### フィルタライブラリ リアルタイムプレビュー

**目的**: フィルタライブラリ内でパラメーターを変更した際に、モーダルを閉じなくてもノード上のプレビューに即時反映されるようにする。

**実装**:
- `openFilterLibrary()` に `onParticlePreview` コールバックを渡す
- `filter_library.js` 側でパラメーター変更のたびに `onParticlePreview(snap)` を呼び出す
- `snap` はその時点のフィルター・テクスチャ・サイズ・広がりを含む overrides オブジェクト
- `particle_widget.js` 側の `onParticlePreview` は async 化し、新規テクスチャを `PIXI.Texture.fromURL` で即時ロードしてから `rebuildParticles(snap)` を呼び出す

```js
onParticlePreview: async (snap) => {
  if (!pixiApp) return;
  if (snap?.textures?.length) {
    await Promise.all(snap.textures.map(async item => {
      const found = customParticleTextures.find(ct => ct.url === item.url);
      if (found?.tex && !found.tex.destroyed) { item.tex = found.tex; return; }
      try { item.tex = await PIXI.Texture.fromURL(item.url); } catch(_) {}
    }));
  }
  rebuildParticles(snap);
  if (!animating) pixiApp.render();
},
```

---

### パーティクルサイズ専用化 & 広がりパラメーター追加

**目的**: サイズスライダーを純粋な大きさ変更に限定し、放出角度の広がりを独立したパラメーターとして追加する（強さは Global Strength と各エミッターの矢印長で制御）。

**変更点**:
- SparkSystem / RaySystem: 速度計算から `particleSize` を除去
- StarWarpSystem: `starStretch` を `2.0` 固定（サイズとは独立）
- `particleSpread` 状態変数を追加（デフォルト `1.0`、`node.properties.particleSpread` で永続化）
- Smoke / Spark / Ray 各システム: `(Math.random() - 0.5) * baseAngle * this.spread` で広がり倍率を適用
- `rebuildParticles(overrides)` に `_spread` オーバーライドを追加

**フィルタライブラリ「Particle」パネルに追加**:
- **Size** スライダー（1.0〜30.0）
- **Spread** スライダー（0.1〜5.0、説明テキスト付き）

---

### テクスチャ複数ファイル対応

**目的**: パーティクルテクスチャを複数登録し、パーティクル1粒ごとにランダム選択されるようにする。

**データ構造変更**:
```js
// 旧
let customParticleTextureUrl = null;
let customParticleTexture = null; // PIXI.Texture

// 新
let customParticleTextures = []; // [{url, name, tex}]
```

**追加関数**:
- `loadCustomTextures()` — 未ロードのテクスチャを一括 `PIXI.Texture.fromURL`
- `getLoadedTextures()` — 有効な `tex` のみを返す配列フィルター
- `_pickTex()` — `getLoadedTextures()` からランダム選択

**フィルタライブラリ UI 変更**:
- `<input type="file" multiple>` で複数選択可能に
- テクスチャリスト: 各アイテムに Canvas サムネイル（28×28px `drawThumb()`）+ 名前 + 削除ボタン
- 「× Default」ボタンでリスト全クリア

**バグ修正 — Apply & Close 後にデフォルトに戻る**:
- `onSave` で `customParticleTextures` を更新する際、URL が同じエントリは既存の `tex` を引き継ぐよう修正
- 修正前: 全 `tex` を null にリセット → `loadCustomTextures()` が呼ばれずテクスチャ消滅
- 修正後: `existing?.tex ?? null` で URL マッチ時に PIXI テクスチャを再利用

**バグ修正 — フィルタライブラリ内プレビューにテクスチャが反映されない**:
- 新規追加テクスチャは `customParticleTextures` に存在しないため、`overrides.textures` の `tex` が null になり `_texsArr` が null になっていた
- `onParticlePreview` の async 化（上記）で新規テクスチャをその場でロードして対応

**バグ修正 — テクスチャサムネイル非表示**:
- ComfyUI 環境では `<img src="data:...">` が描画されないケースがあった
- Canvas 2D API + `drawImage` 方式（`drawThumb()` ヘルパー）に変更
- プレースホルダー（灰色背景）を先描画し、`img.onload` で上書きする実装で表示を安定化

---

### BG+Filter:ON でフィルターが背景画像に適用されないバグ修正

**症状**: BG+Filter:ON を有効にしても、出力画像の背景部分にフィルターが適用されない。

**根本原因**: `input_images[node_id]` はサーバー起動後に Python の `render()` が一度も実行されていない状態では空（`{}`）である。そのため `loadBackgroundSprite()` が `/particle/input/{node_id}` から `{"image": null}` を受け取り早期 return し、`bgSprite` が null のまま残っていた。

`bgSprite === null` → `bgBaked = false` → Python 側が背景画像をフィルター適用外で別途合成 → フィルターがパーティクルにしか効かない。

**修正 1 — `filterOnBgBtn.onclick` の修正**（前修正）:
```js
filterOnBgBtn.onclick = async () => {
  filterOnBg = !filterOnBg;
  ...
  if (pixiApp) await loadBackgroundSprite();
  applyFilter();
  if (!animating && pixiApp) pixiApp.render();
};
```

**修正 2 — `node.onExecuted` の追加**（根本修正）:
```js
node.onExecuted = async function(data) {
  origOnExecuted?.apply(this, arguments);
  if (pixiApp && filterOnBg) {
    await loadBackgroundSprite();
    if (!animating) pixiApp.render();
    node.setDirtyCanvas(true, false);
  }
};
```

`onExecuted` は Python の `render()` 完了直後に発火するため、この時点で `input_images[node_id]` が確実に更新済みとなる。Queue Prompt 実行後に `bgSprite` が正しくロードされ、フィルターが背景画像＋パーティクル両方に適用される。

**修正 3 — `loadBackgroundSprite()` の安全化**:
- `PIXI.Texture.fromURL` を try-catch で保護（サイレントエラー防止）
- 非同期待機中に `filterWrapper` が破棄された場合のガード追加

```js
let tex;
try { tex = await PIXI.Texture.fromURL(data.image); } catch(_) { return; }
if (!filterWrapper) return;
```

**正しい使用手順**:
1. image ノードを Particle Renderer に接続
2. BG+Filter:ON を有効にする
3. ▶ Play でアニメーション開始
4. Queue Prompt を実行（Python `render()` が走り `bgSprite` がロードされる）
5. ■ Stop & Capture でキャプチャ → フィルターが背景＋パーティクル両方に適用された画像を出力

---

## セッション 8

### パーティクルブレンドモードのドロップダウン追加

**目的**: パーティクルスプライトのブレンドモードをUIから切り替えられるようにする。

**実装**:
- `currentBlendMode` 状態変数を追加（デフォルト: `"default"` = 各パーティクルタイプの標準値を使用）
- ボタン行2（BG+Filter ボタンの右隣）に `<select>` ドロップダウンを追加
- 選択肢: Default / Normal / Add / Multiply / Screen
- `applyBlendMode()` 関数を追加 — 選択されたブレンドモードをすべての既存スプライトに後から上書き適用
- `rebuildParticles()` の末尾で `applyBlendMode()` を呼び出し（`applyFilter()` の後）
- 設定は `node.properties.blendMode` で永続化・`onConfigure` で復元
- i18n: en / ja / zh に `blendMode` / `blendDefault` / `blendNormal` / `blendAdd` / `blendMultiply` / `blendScreen` キーを追加

**動作詳細**:
- `"default"` 選択時は何も上書きしない（SmokeSystem=NORMAL、Spark/Ray/StarWarp=ADD を維持）
- それ以外を選択すると `PIXI.BLEND_MODES[currentBlendMode]` を全スプライトに適用
- アニメーション再生中に変更した場合、`rebuildParticles()` が呼ばれるまで反映されないため、ドロップダウン変更時に `applyBlendMode()` と `pixiApp.render()` を直接呼び出して即時反映する

```js
function applyBlendMode() {
  if (currentBlendMode === "default" || particleSystems.length === 0) return;
  const bm = PIXI.BLEND_MODES[currentBlendMode] ?? PIXI.BLEND_MODES.NORMAL;
  for (const ps of particleSystems) {
    for (const sprite of ps.particles) sprite.blendMode = bm;
  }
}
```

---

### BG+Filter: ON 時の DropShadow / Outline 不表示バグの修正

**症状**: BG+Filter: ON の状態で DropShadow または Outline フィルターを選択しても、画面に変化が見られない。

**調査過程**:

1. 最初の仮説: `filterWrapper` に `filterArea` が設定されていないため、`scene.scale.y=-1` によるbounds計算の崩れでDropShadow/Outlineがクリップされている → `filterArea` と `padding` を設定したが改善なし

2. 次の仮説: `filterWrapper` への適用自体が問題 → ターゲットを `pixiApp.stage` に変更し、`bgColorRect` を `filterWrapper` の子に移動したが改善なし

3. **根本原因の特定**: DropShadow / Outline は「コンテンツのアルファエッジを検出して外側に描画する」タイプのフィルターである。BG+Filter: ON 時に `filterWrapper`（または `stage`）全体にこれらを適用すると、**検出されるエッジが「コンテンツ全体の外周 = キャンバスの端」** になる。背景画像がキャンバス全面を不透明に覆っている場合、外周はキャンバスの外側になり効果が完全に見えなくなる。

   一方、Glow / Bloom / KawaseBlur などの輝度系フィルターは画面上の明るいピクセルを拡散させるだけなので、全体適用でも意図通りに機能する。

**修正内容（最終）**:

Outline / DropShadow だけでなく **Glow も同様に効かない**ことが確認された。Glow も「コンテンツのアルファ境界から外向きに光を放射する」フィルターであり、不透明な背景全体に適用するとエッジがキャンバス端にしか出ないため見えなくなる。

また、「背景画像にもフィルターを効かせたい」という要件があるため、`particleLayer` と `bgSprite` に**それぞれ個別のフィルターインスタンスを適用する**方式に変更した。同一インスタンスを複数コンテナに割り当てると PixiJS の内部状態が競合するため、毎回新規インスタンスを生成する `makeFilter()` ファクトリ関数を導入した。

```js
function makeFilter() {
  switch (f) {
    case "glow": return new PF.GlowFilter({...});
    case "outline": { const fil = new PF.OutlineFilter(...); fil.padding = ...; return fil; }
    // ... 全フィルタータイプ
    default: return null;
  }
}

if (type === "none") {
  // particleLayer が空のため stage に適用
  const fil = makeFilter();
  pixiApp.stage.filters = [fil];
  pixiApp.stage.filterArea = new PIXI.Rectangle(-pad, -pad, currentW + pad*2, currentH + pad*2);
} else {
  // パーティクルレイヤーに適用（常に）
  particleLayer.filters = [makeFilter()];
  // BG+Filter: ON かつ bgSprite あり → 背景画像にも個別インスタンスで適用
  if (filterOnBg && bgSprite) {
    bgSprite.filters = [makeFilter()];
  }
}
```

**フィルター適用先まとめ（最終）**:

| 条件 | particleLayer | bgSprite |
|------|--------------|----------|
| BG+Filter: OFF、particles あり | ✓ 適用 | — |
| BG+Filter: ON、particles あり | ✓ 適用 | ✓ 適用（個別インスタンス） |
| particle_type=none | — | — （stage に適用） |

**副次的変更（stage への適用に伴うコンテナ構造変更）**:

`bgColorRect` を `pixiApp.stage` の直接の子から `filterWrapper` の最初の子に移動。これにより `stage` の直接の子は `filterWrapper` のみとなり、`stage` の bounds 計算が `scene.scale.y=-1` の影響を受けにくくなる。

```
変更前:
stage
├── bgColorRect   ← stage の直接の子
└── filterWrapper
    └── scene (scale.y=-1)

変更後:
stage              ← 子は filterWrapper のみ
└── filterWrapper
    ├── bgColorRect  ← filterWrapper の最初の子に移動
    ├── bgSprite
    └── scene (scale.y=-1)
```

---

### バグ修正: 再生ボタンを押すと bgSprite のフィルターが解除される問題

**症状**: フィルターライブラリでフィルターを設定して背景画像にプレビューできていても、▶ Play を押すと背景画像のフィルターが解除される。

**根本原因**: `playBtn.onclick` では `rebuildParticles()` → `applyFilter()` → `loadBackgroundSprite()` の順で処理されていた（`rebuildParticles()` 内部で `applyFilter()` が呼ばれるが、その時点では `bgSprite = null`）。`loadBackgroundSprite()` の完了後に `applyFilter()` が呼ばれないため、ロードされた `bgSprite` にフィルターが適用されないまま再生が開始されていた。`node.onExecuted` も同様の問題を抱えていた。

**修正**: `await loadBackgroundSprite()` の直後に `applyFilter()` を追加（`playBtn.onclick` と `node.onExecuted` の2箇所）。

```js
// playBtn.onclick
rebuildParticles();
await loadBackgroundSprite();
applyFilter();  // ← 追加: bgSprite ロード完了後にフィルターを適用
animating = true; lastTime = 0; requestAnimationFrame(animate);

// node.onExecuted
await loadBackgroundSprite();
applyFilter();  // ← 追加
if (!animating) pixiApp.render();
```

---

## セッション 9

### ボタンレイアウト再編成

**変更内容**:
- ボタン行1（上段）: `[▶ Play] [■ Stop & Capture] [✦ 全面散布]`
- ボタン行2（下段）: 左サブDiv `[🎬 Filter Library] [■ BG+Filter] [Blend Mode ▾]` + 右サブDiv `[背景色トグル] [bgColorInput]`

背景色ON/OFFボタンとカラーピッカーを、以前の上段右端から**下段右端**に移動した。

---

### 全面散布モード（Scatter Mode）

**目的**: 既存のエミッター発生点とは独立して、キャンバス全体にランダムにパーティクルを発生させるモードを追加する。

**実装**:
- `scatterMode` 状態変数（`node.properties.scatterMode` で永続化）
- 上段ボタン右端に `✦ 全面散布` トグルボタンを追加
  - ON 時: 背景色 `#8a4a8a`
  - OFF 時: 背景色 `#333344`
- `ParticleSystem` コンストラクタに `scatterMode = false` パラメーターを追加
- `_resetParticle` 内で scatterMode フラグを参照し、発生座標をオーバーライド:
  ```js
  const ox = this.scatterMode ? (Math.random() - 0.5) * this.renderer.width  : this.origin.x;
  const oy = this.scatterMode ? (Math.random() - 0.5) * this.renderer.height : this.origin.y;
  ```
  scene 座標系は中心原点・Y軸上向き（`scale.y=-1`）なので `(Math.random()-0.5)*W/H` でキャンバス全面をカバーできる

**対象システム**: `SmokeSystem`、`SparkSystem`、`RaySystem`（`StarWarpSystem` は独自の3D座標系を持つため対象外）

**設定の永続化**: `onConfigure` でワークフロー復元時に `scatterMode` を復元。`openFilterLibrary` 呼び出し時にも `scatterMode` を渡す。

---

### 背景画像の初回再生時スタレ問題の修正

**症状**: 背景画像を変更した後、1度目の ▶ Play → ■ Stop & Capture サイクルでは前の画像が表示される。

**根本原因**: `input_images[node_id]` は Python 側で `render()` が実行されたタイミングでのみ更新される。背景画像を変更しても Python `render()` が走らなければ古い画像がキャッシュされたまま。

**修正**: 再生ボタン押下時、背景画像が必要なケース（`image` 入力接続済み、かつ `filterOnBg=true` または `particle_type=none`）では `queuePrompt(0)` を先行実行し、`onExecuted` の発火を待ってから背景をロードする。

```js
if (_hasImageLink && (filterOnBg || _type === "none")) {
  await new Promise(resolve => {
    const timer = setTimeout(resolve, 8000); // タイムアウト8秒
    const prev = node.onExecuted;
    node.onExecuted = async function(data) {
      clearTimeout(timer);
      node.onExecuted = prev;
      await prev?.apply(this, arguments);
      resolve();
    };
    app.queuePrompt(0);
  });
}
```

**`onExecuted` のトリガー条件更新**: `filterOnBg` フラグの有無に加え、`particle_type === "none"` の場合も `loadBackgroundSprite()` と `applyFilter()` を実行するよう変更。

---

### フィルタライブラリ: モーション設定の独立パネル化

**目的**: フィルタライブラリの「Particle」パネルに混在していたモーション設定（乱気流・風・渦）を独立した左パネル項目として分離する。

**変更後の左パネル構成**:
1. None / Glow / Bloom / … （フィルター一覧）
2. --- （セパレーター）
3. Particle（パーティクル設定: テクスチャ・シェイプ）
4. Parameters（既存: 速度・寿命・サイズ・広がり等）
5. **Motion**（新規: 乱気流・風・渦）← 新設

**`filter_library.js` 変更**:
- `buildParticleParamPanel()` からモーション設定セクション（turbulence / turbFreq / windX / windY / swirl）を完全に除去
- 新関数 `buildMotionPanel()` を追加 — 同スライダー群を `t("motionSettings")` ヘッダー付きで描画
- 新関数 `selectParticleMotion()` を追加 — `currentKey = "particle_motion"` をセットして `buildMotionPanel()` を呼ぶ
- `highlightList()` に `"particle_motion"` キーの処理を追加（ハイライトカラー: `#da8a4a` / `#ffccaa`）
- i18n: `particleMotionDesc`（新規）を3言語に追加

---

### フィルタライブラリ: アルファベット・数字シェイプ

**目的**: プリセットシェイプ（円、星形など）に加えて、英字・数字をパーティクルの形状として使用できるようにする。

**UI（フィルタライブラリ「Particle」パネル下部）**:
- テキストボックス（プレースホルダー: `"A,B,C,1,2,3"`）— カンマ区切りで英数字を入力（大文字・小文字可）
- **[A-Z]** ボタン — アルファベット大文字 A〜Z を自動入力
- **[0-9]** ボタン — 数字 0〜9 を自動入力
- **[Clear]** ボタン — テキストボックスをクリア

**`filter_library.js` 変更**:
- `origParticle` に `charSet: particleSettings?.charSet ?? []` を追加
- `updateCharSet()` 関数: カンマ分割→トリム→英数字フィルタ（`/^[A-Za-z0-9]$/`）→ Set による重複除去（大文字小文字を保持、`toUpperCase` なし）
  ```js
  function updateCharSet() {
    const chars = charInput.value
      .split(",").map(s => s.trim()).filter(s => /^[A-Za-z0-9]$/.test(s));
    tempParticle.charSet = [...new Set(chars)];
    notifyParticle();
  }
  ```

**`particle_widget.js` 変更**:
- `particleCharSet` 状態変数（`node.properties.particleCharSet` で永続化）
- `createParticleSystem` に `charSet=[]` パラメーターを追加し、コンストラクタの `ex` 配列経由で各システムに渡す
- `ParticleSystem` コンストラクタ: `charSet` を最後のパラメーターとして追加
  ```js
  constructor(..., scatterMode = false, charSet = []) {
    this.charSet = (charSet && charSet.length > 0) ? charSet : null;
  }
  ```
- `_pickTex(i)`: 優先チェーン `customTextures > charSet > randomShape > shapePreset`
  ```js
  if (this.charSet) {
    const ch = this.charSet[Math.floor(Math.random() * this.charSet.length)];
    return getShapeTexture(this.PIXI, `char_${ch}`);
  }
  ```
- `_drawShape()` の `default` ケース: `"char_X"` 形式のシェイプキーに対応
  ```js
  default: {
    if (shapeType && shapeType.startsWith("char_")) {
      const ch = shapeType.slice(5);
      ctx.font = "bold 52px sans-serif";
      ctx.textAlign = "center";
      ctx.textBaseline = "middle";
      ctx.fillText(ch, 32, 34);
    }
    break;
  }
  ```
  64×64 Canvas を使用し、Y方向 +2px オフセット（34px）でフォントの視覚的中心をキャンバス中央に合わせる。

**大文字・小文字の保持**: テキストボックスで入力した文字はそのままの大小でパーティクルが出現する。`_shapeTexCache` のキーは `"char_A"` / `"char_a"` のように区別され、別々のテクスチャとしてキャッシュされる。

---

### i18n 追加キー

| キー | 用途 |
|-----|------|
| `scatterModeOn` | 全面散布ボタンのラベル（ON時） |
| `scatterModeOff` | 全面散布ボタンのラベル（OFF時） |
| `scatterModeTitle` | 全面散布ボタンのツールチップ |
| `particleMotionDesc` | モーション設定パネルの説明文 |
| `charShapeLabel` | 文字シェイプのラベル |
| `charShapePlaceholder` | テキストボックスのプレースホルダー |
| `charShapeDesc` | 文字シェイプの説明文 |
| `charShapeClear` | クリアボタンのラベル |

---

### リポジトリ構造のフラット化

**変更内容**: `comfyUI-particle/` サブフォルダを廃止し、全ファイルをリポジトリルートに移動。

**変更前**:
```
comfyUI-particle-pixijs/
└── comfyUI-particle/
    ├── __init__.py
    ├── particle_node.py
    ├── DEVLOG.md
    └── web/
```

**変更後**:
```
comfyUI-particle-pixijs/
├── __init__.py
├── particle_node.py
├── DEVLOG.md
├── README.md
└── web/
```

**理由**: `ComfyUI/custom_nodes/` 直下に `git clone` した場合、ComfyUI はリポジトリルートの `__init__.py` を探す。サブフォルダに格納されていると認識されないため、ルートに配置する必要があった。

---

### バグ修正: image 入力切断後も背景画像が残り続ける問題

**症状**: ノードの `image` 入力の接続を切断しても、プレビューに背景画像が表示されたまま残る。

**根本原因**: `image` 入力の接続変更を検知するフックが存在せず、切断時に `bgSprite` を除去するトリガーがなかった。`loadBackgroundSprite()` は Play ボタン・BG+Filter トグル・`onExecuted` の3箇所でのみ呼ばれるため、単純な切断操作では実行されない。

**修正**: `onConnectionsChange` フックを追加し、`image` スロットが切断されたタイミングで即座に `bgSprite` を `destroy()` して除去する。

```js
node.onConnectionsChange = function(type, slotIndex, isConnected) {
  origOnConnectionsChange?.apply(this, arguments);
  if (type === 1 && !isConnected && node.inputs?.[slotIndex]?.name === "image") {
    if (bgSprite && filterWrapper) {
      filterWrapper.removeChild(bgSprite);
      bgSprite.destroy();
      bgSprite = null;
    }
    if (pixiApp && !animating) pixiApp.render();
    node.setDirtyCanvas(true, false);
  }
};
```

- `type === 1`: 入力スロットの変更
- `!isConnected`: 切断イベント
- `node.inputs?.[slotIndex]?.name === "image"`: image スロットの特定

---

### 文字シェイプに記号を追加（48記号対応）

**目的**: 既存の英数字シェイプに加えて、記号文字をパーティクルシェイプとして使用できるようにする。

**追加内容**:

`[!?#:]` ボタンを `[0-9]` の右隣に追加。クリックすると以下の48記号をテキストボックスに一括設定する。

| 種類 | 記号 |
|------|------|
| ASCII記号（31） | `! " # $ % & ' ( ) * + - . / : ; < = > ? @ [ \ ] ^ _ ` { \| } ~` |
| Unicode記号（17） | `★ ☆ ♪ ♥ ♦ ♣ ♠ → ← ↑ ↓ ≠ ≤ ≥ ± ∞ ×` |

※ カンマはセパレーターとして使用しているため除外。

**`filter_library.js` 変更**:
- `SYMBOL_SET` 定数（配列 → `.join(",")` でカンマ区切り文字列）を定義
- `charSymBtn` ボタンを追加
- `updateCharSet()` のフィルター正規表現を拡張:
  ```js
  // 変更前: 英数字のみ
  .filter(s => /^[A-Za-z0-9]$/.test(s));
  // 変更後: 制御文字・空白・カンマ以外の任意の1文字
  .filter(s => s.length === 1 && /^[^\x00-\x1F\x7F\s,]$/.test(s));
  ```
  これによりテキストボックスへの直接入力でも記号・Unicodeを使用可能になった。

**`i18n.js` 変更**:
- `charShapeSymbols: "[!?#:]"` を en/ja/zh に追加
- `charShapePlaceholder` を `"例: A,B,C,1,2,3,!,★"` に更新（記号対応を示す）

---

## セッション 10

### バグ修正: ブレンドモード変更後に再生すると半透明になる問題

**症状**: ブレンドモードを変更して ▶ Play を押すと、停止状態では不透明だったパーティクルが再生中に半透明になる。

**根本原因**: `_spawnAll`（初期化時）は `alpha = 1.0`（デフォルト引数）でスプライトを設定する。一方、各システムの `update` は毎フレームハードコードされた別のalpha値で `_setColorAndAlpha` を呼び出していた。

| システム | `_spawnAll` 時のalpha | `update` 時のalpha |
|---|---|---|
| SmokeSystem | 1.0 | 0.35 |
| SparkSystem | 1.0 | 0.9 |
| RaySystem   | 1.0 | 0.8 × (1 - t) |

この不一致により「停止状態=不透明、再生中=半透明」という見た目の変化が生じていた。ブレンドモードの設定値に関わらず再現する。

**修正**:

1. `ParticleSystem` 基底クラスに `_getAlpha(t)` メソッドを追加（デフォルト `1.0`）
2. `SmokeSystem`・`SparkSystem`・`RaySystem` それぞれで `_getAlpha` をオーバーライド
3. `_spawnAll` でのalpha設定を `this._getAlpha(t0)` に変更
4. 各 `update` 内のハードコード値も `this._getAlpha(t)` に置き換え

```js
// ParticleSystem 基底クラス
_getAlpha(t) { return 1.0; }

// _spawnAll 内
const t0 = this.ages[i] / (this.lifetimes[i] || 1);
this._setColorAndAlpha(i, t0, this._getAlpha(t0));

// SmokeSystem
_getAlpha(_t) { return 0.35; }

// SparkSystem
_getAlpha(_t) { return 0.9; }

// RaySystem
_getAlpha(t) { return 0.8 * (1 - t); }
```

これにより停止状態・再生状態でalphaが一致し、ブレンドモードの効果が再生前後で同じ見た目になる。

---

### バグ修正: BG+フィルタ ON/OFF が効かなくなる問題

**症状**: BG+フィルタ のON/OFFを切り替えると、稀に操作が無効になり、ブラウザのハードリセットが必要になる。

**根本原因**: 競合状態（Race Condition）。`loadBackgroundSprite()` は非同期関数（fetch → `PIXI.Texture.fromURL`）のため、複数のトリガー（ボタン連打、playBtn + onExecuted の同時発火など）により並行して呼び出されると、以下の問題が発生していた。

1. 呼び出しA: bgSpriteをdestroyして後続処理を待機中
2. 呼び出しB: bgSpriteがnullのためdestroyをスキップして後続処理を待機中
3. Aが先に完了 → `filterWrapper.addChildAt(bgSprite①, 0)`
4. Bが完了 → `filterWrapper.addChildAt(bgSprite②, 0)`
5. **filterWrapper内にbgSpriteが2つ存在する状態になる**

次回 `loadBackgroundSprite()` が呼ばれると `bgSprite`（②）のみを`destroy()`するが、①がfilterWrapper内に残り続ける。ON/OFFを繰り返すたびに累積し、最終的には背景の制御が完全に失われる。

**修正**:

1. `_bgLoadToken` カウンター変数を追加
2. `loadBackgroundSprite()` 呼び出し時に filterWrapper の子を走査し、`scene` と `bgColorRect` 以外（＝余分なbgSprite）を全て除去
3. fetch・テクスチャロード完了後にトークンを照合し、新しい呼び出しに上書きされた場合は結果を破棄

```js
let _bgLoadToken = 0;

async function loadBackgroundSprite() {
  // filterWrapper 内の余分な bgSprite を全て除去
  if (filterWrapper) {
    const stale = filterWrapper.children.filter(c => c !== scene && c !== bgColorRect);
    for (const s of stale) { filterWrapper.removeChild(s); s.destroy(); }
  }
  bgSprite = null;

  const token = ++_bgLoadToken;
  ...
  await fetch(...);
  if (token !== _bgLoadToken) return; // 新しいロードが開始されていたら破棄
  ...
  await PIXI.Texture.fromURL(data.image);
  if (token !== _bgLoadToken) return; // テクスチャロード中に上書きされた場合も破棄
  ...
  filterWrapper.addChildAt(bgSprite, 0);
}
```

これにより複数の並行呼び出しが発生しても、最新の呼び出しの結果のみが反映される。

---

## セッション 11

### ComfyUI Registry 公開準備

**目的**: registry.comfy.org へカスタムノードを公開できるよう、メタデータと自動公開ワークフローを整備する。

**実装内容**:
- `pyproject.toml` を新規追加
  - `[project]`: name=`comfyui-particle-pixijs` / version=`1.3.2` / license=`MIT` / requires-python `>= 3.10`
  - `[tool.comfy]`: PublisherId=`statsu` / DisplayName=`Particle Renderer (PixiJS)` / Icon=`docs/images/thumb.png` の raw URL
  - `dependencies = []` — torch / numpy / PIL / aiohttp はすべて ComfyUI 本体同梱のため宣言不要
- `.github/workflows/publish.yml` を新規追加
  - トリガー: `workflow_dispatch` + master への push（`pyproject.toml` 変更時のみ）
  - `Comfy-Org/publish-node-action` でレジストリへ公開（シークレット `REGISTRY_ACCESS_TOKEN` を使用）

---

### コードレビューによるセキュリティ強化・体裁修正

公開準備コミットに対するコードレビューで検出された問題を修正した。

**1. publish-node-action の SHA 固定（サプライチェーン対策）**:
- `@main` の可変参照では、アクション側リポジトリが侵害された場合に PAT（`REGISTRY_ACCESS_TOKEN`）が漏洩するリスクがある
- 既存タグ `1.0.1` は main から大きく乖離した古いコミットを指しており採用見送り
- 現時点の main の SHA `d2366e7abb6ab16f3bb03e3520ae25c8cf749bc9` に固定（コメントで取得日 2026-06-11 を記載）

**2. workflow の権限最小化**:
- `permissions: contents: read` を追加し、GITHUB_TOKEN を読み取り専用に制限

**3. LICENSE ファイルの追加**:
- pyproject.toml の `license = "MIT"` 宣言と README の「MIT License」表記に実体がなかったため、MIT ライセンス全文（Copyright (c) 2026 ketle-man）を追加

**未対応（次回バージョンバンプ時に解消予定）**:
- タグ `v1.3.2` は pyproject.toml 追加前のコミット `08c5820` を指しており、レジストリ公開内容（master 先端）とタグ付きリリースの内容が一致しない。公開済みタグの付け替えは利用者に影響するため実施せず、v1.3.3 バンプ時にタグとコミットを揃える。

---

## セッション 12

### フィルタライブラリのタブ化

**目的**: フィルター数の増加に備え、フィルターとパーティクルの設定を独立したタブに分離する。

**実装**（`filter_library.js`）:
- 左パネル上部にタブバー「🎬 フィルター / ✨ パーティクル」を追加
- フィルタータブ: フィルター一覧（基本 / 追加 / 色調整 / 特殊効果 の4セクション）
- パーティクルタブ: Particle（テクスチャ・シェイプ）/ Parameters / Motion の3項目
- タブごとに最後に選択した項目を記憶（`lastFilterKey` / `lastParticleKey`）し、切り替え時に右パネルへ復元
- 左パネル幅 160px → 170px

---

### フィルター17種追加（合計29種）

すべて既存の pixi-filters 5.3.0 バンドル同梱クラスのため追加ロード不要。

| カテゴリ（新設） | フィルター |
|---|---|
| 色調整 | Adjustment / HSL / ColorOverlay / Grayscale |
| 特殊効果 | AdvBloom / ASCII / Bevel / BulgePinch / CrossHatch / Emboss / Glitch / Godray / RadialBlur / Reflection / Shockwave / TiltShift / Twist |

- `FILTER_CATALOG` にパラメータ定義、`makeFilter()` に生成 case、i18n に en/ja/zh のラベル・説明・パラメータ名を追加
- 中心座標系フィルター（BulgePinch / RadialBlur / Shockwave / Twist）は 0〜1 正規化座標で指定し内部でキャンバス実寸に変換
- Shockwave は `time=0` で波紋が見えないためデフォルト 0.5

---

### PixiJS / pixi-filters の同梱化（CDN SRI ブロック問題の解決）

**症状**: ノードのカスタム UI が消えて標準ウィジェットのみ表示される。

**原因**: pixi-filters の CDN スクリプトが SRI ハッシュ不一致でブロックされ `beforeRegisterNodeDef` が失敗。CDN から直接取得したファイルはコード内ハッシュと一致するが、ユーザー環境のブラウザには一貫して異なるバイト列が届いていた（ウイルス対策ソフトの HTTPS 検査等による改変と推定）。環境依存のため CDN + SRI では根本解決不可。

**修正**: pixi.js 7.3.2 / pixi-filters 5.3.0 を `web/lib/` に同梱（取得時に従来の SRI ハッシュと一致することを検証済み）。ローダーを `new URL("./lib/...", import.meta.url)` のローカル配信に変更。外部依存がなくなりオフラインでも動作し、ComfyUI Registry のガイドライン（リモートコード回避）にも適合。

---

### プレビュー領域の固定化・レターボックス表示

**症状**: width / height を変更するとプレビューの縦横比に合わせてノード高さが毎回変動する。

**修正**:
- `getPreviewH()` をノード幅基準の正方形固定に変更（出力サイズに非依存）
- `getViewRect()` を新設し、固定プレビュー領域の内側に出力縦横比でフィットした表示矩形（レターボックス）を中央配置で描画
- 座標変換（`sceneToPreview` / `previewToScene` / `clampToPreview`）とクリック判定・クリップ・エミッター可視判定をすべて表示矩形基準に変更
- 余白は #181818、出力エリアは #111 + 明るめ枠線で区別

---

### Godray フィルターで背景画像が隠れるバグ修正

**症状**: BG+Filter: ON で Godray を選択すると入力画像が黒背景に置き換わる。

**根本原因**: Godray のシェーダーは `出力 = 元画像 + 光線` の加算合成だが、`mist.a = 1.0` により**出力領域全体を強制不透明化**する（全画面適用前提の設計）。透明なパーティクル層へ個別適用すると層全体が「不透明な黒＋光線」になり背後の bgSprite を覆い隠す。

**修正**: `applyFilter()` に全面エフェクト型の分類（`SCENE_WIDE`）を導入し、Godray は `particle_type=none` と同じく stage 全体へ1インスタンスのみ適用。BG+Filter の ON/OFF にかかわらず常に画面全体に掛かる仕様とした。

---

### ボタン再配置・Filter ON/OFF トグル追加

- 「🎬 Filter Library」→「⚙ Setting」に改名し、1行目（Scatter の右隣）へ移動
- 2行目の BG+Filter 左隣に「🎬 Filter: ON/OFF」トグルを新設 — 選択中のフィルター設定を保持したまま適用のみ一時停止。`node.properties.filterEnabled` で永続化（デフォルト ON）。`applyFilter()` 冒頭の早期 return に条件を追加する実装のため、stage / particleLayer / bgSprite すべての適用経路で一貫して効く

**新ボタン配置**:
- 1行目: ▶ Play / ■ Stop & Capture / ✦ Scatter / ⚙ Setting
- 2行目左: 🎬 Filter: ON/OFF / 🖼 BG+Filter / Blend ▾、右: 背景色トグル / ピッカー

---

### star_warp の視認性改善・Star Stretch パラメータ追加

1. **星の基本サイズを3倍**: `starBaseSize = particleSize * 0.005` → `* 0.015`（Size 最大でも視認困難だったため）
2. **光条の伸びを独立パラメータ化**: 内部固定値だった `starStretch = 2.0` を Setting → Particle → Parameters の「Star Stretch (star_warp)」スライダー（0〜6、step 0.1、デフォルト 2.0）として公開
   - `ParticleSystem` コンストラクタ末尾に `starStretch = 2.0` パラメータを追加（`StarWarpSystem` のみ参照）
   - `node.properties.starStretch` で永続化・`onConfigure` で復元・リアルタイムプレビュー対応

伸びの決定式（参考）: `scale.y = distanceScale * starBaseSize + distanceScale * speed * starStretch * (dist/W)`。`speed` は「矢印長 × Global Strength」由来のワープ速度のため、Global Strength も間接的に伸びへ影響する。

---

### 運用メモ

- インストール先 `C:\Users\statsu-11\AppData\Roaming\StabilityMatrix\Packages\ComfyUI_5\custom_nodes\comfyUI-particle-pixijs` はリポジトリとは**別フォルダ**（手動コピー運用）。web 変更時は `robocopy <repo>\web <inst>\web /E /XF *.bak` で同期する

---

## セッション 13

### エンジン分離（particle_engine.js）— 外部SPAからの再利用対応

**目的**: comfyui-comic-creater（SPA、`/ccc`）の画像編集・レイアウトタブから本ノードのパーティクル・フィルタ機能をモーダルとして利用できるようにする。

**変更内容**:
1. **`web/particle_engine.js` 新設**（ComfyUI 非依存の純粋モジュール）
   - `particle_widget.js` から抽出: `loadPixiJS` / `loadPixiFilters` / カラーユーティリティ（`hexToRgb01` / `rgb01ToHex` / `lerpRgb` / `evalGradient`）/ `inRect` / シェイプテクスチャ（`getParticleTexture` / `getShapeTexture` / `PARTICLE_SHAPE_PRESETS`）/ パーティクルシステム全クラス / `createParticleSystem`
   - `makeFilterInstance(PIXI, type, params, {width, height})` を新規 export（旧 `applyFilter` 内の `makeFilter` クロージャを引数化して移設）。全面エフェクト型判定は `SCENE_WIDE_FILTERS`（Set、現状 godray のみ）として export
2. **`web/i18n.js`**: `import { app } from "../../scripts/app.js"` を除去し、`window.comfyAPI?.app?.app ?? window.app` から Comfy.Locale を参照（外部ページでは navigator.language フォールバック）。これにより i18n.js / filter_library.js / particle_engine.js が ComfyUI フロントエンド外から import 可能になった
3. **`web/particle_widget.js`**: 上記を import する形にスリム化（約 480 行削減）。挙動は不変

**外部からの利用方法**（SPA 側実装は comfyui-comic-creater リポジトリの `static/js/pixifx.js` 参照）:
```js
const engine    = await import("/extensions/comfyUI-particle-pixijs/particle_engine.js");
const filterLib = await import("/extensions/comfyUI-particle-pixijs/filter_library.js");
await engine.loadPixiJS(); await engine.loadPixiFilters();
// createParticleSystem / makeFilterInstance / openFilterLibrary を利用
```

**注意**: `particle_engine.js` の export シグネチャは外部（comfyui-comic-creater）から参照されるため、変更時は互換性に注意すること。

**確認**: ComfyUI リロードで particle_widget / particle_engine / pixi ライブラリのロード正常（ノード登録時の PIXI 初期化まで実行されることをネットワークログで確認）。SPA 側モーダルからのフィルタ・パーティクル適用も実機確認済み。

### フィルターライブラリのプレビュー2倍化

- プレビューキャンバス最大辺 `_maxPrev` を 320 → **640** に変更
- 併せてダイアログ上限を `min(96vw,1000px) × min(94vh,680px)` → `min(96vw,1360px) × min(94vh,1060px)` に拡大（キャンバスは `max-width:100%; max-height:calc(100% - 40px)` で小さい画面では自動縮小）
- ComfyUI ノード側・SPA（comfyui-comic-creater の PixiJS FX モーダル）側の両方に効く共通変更。インストール先へ同期済み

### filter_library.js に外部統合用フック追加（後方互換）

comic-creater SPA のモーダル統合のため、`openFilterLibrary` / `buildModal` に省略可能オプションを追加（未指定なら従来動作＝ComfyUIノード側は無変更）:

- `topBar` — ヘッダーと3ペインの間に挿入する任意のコントロール行要素
- `previewElement` — 中央ペインに表示する要素。指定時は内部のコピー用プレビュー canvas と描画ループを作らない（ライブcanvasをそのまま表示）
- `saveLabel` — 保存ボタンのラベル差し替え
- `onClose(saved)` — クローズ時コールバック（保存/キャンセル問わず最後に呼ばれる）

cleanup は rafId が無い場合の cancelAnimationFrame をガードし、最後に `onClose?.(saved)` を呼ぶ。

---

## セッション 14

### マルチフィルター機能の追加（複数フィルターの重ね掛け・並び替え・プリセット保存）

**目的**: フィルターを1種類しか選べなかったのを、複数フィルターを重ねて適用し、その組み合わせをプリセット（レシピ）として保存・再利用できるようにしたい、というユーザー依頼。

**データモデル**: 単一フィルター（`{type, params}`）とマルチフィルターを別データとして扱う設計は不要という方針のもと、`filterStack`（`[{type, params, enabled}, ...]` 配列）に統合。単一フィルターは要素数1のスタックにすぎない。`node.properties.filterSettings`（旧形式）は `node.properties.filterStack` に置き換え、既存ワークフローとの互換性は考慮しない（画像ごとに最適な設定は異なり引き継ぐ価値がないとユーザーが判断）。

**UI設計**（Nik Collection の Color Efex Pro を参考に、複数回のフィードバックを経て以下に収束）:
- 右ペインは常に「フィルタースタック編集UI」（行リスト＋展開パラメータ＋ `+ - ▲ ▼ 保存` ツールバー）を表示し、左のタブによる右ペイン切り替えを廃止
- 左ペイン「フィルター」タブ＝常時表示のカタログ一覧。クリックすると選択中の行に即座に型を割り当て、カタログ画面のまま留まる（選び直しが1クリックで完結）
- 左ペイン「マルチ」タブ＝保存済みプリセット（レシピ）一覧専用。読み込みは現在のスタックを**上書き**するため確認ダイアログを挟む
- ツールバーの「+」は自動的に「フィルター」タブへ切り替える（タブを手動で押す手間を排除）
- フッターに「Clear」ボタンを追加（1つ目のフィルター以外を全削除）

**永続化**: プリセットは ComfyUI の userdata API（`api.storeUserData`/`getUserData`/`deleteUserData`）で `Particle Renderer (PixiJS)/multi_filter_presets.json` に保存。

**適用ロジック**: `particle_widget.js` の `applyFilter()` を、スタック内の有効な行を順に `makeFilterInstance()` で生成し、`SCENE_WIDE_FILTERS`（godray等）とレイヤー系フィルターとで適用先コンテナ（`pixiApp.stage` / `particleLayer` / `bgSprite`）を振り分ける汎用ロジックに刷新。要素数1のスタックでは旧・単一フィルター時と完全に同じ挙動になることを確認済み。

**検証**: 実機ComfyUI + Playwrightで、＋追加→カタログ選択→スタック反映、チェックボックスでのON/OFF、▲▼並び替え、プリセット保存→サーバー永続化確認（`/api/userdata/...` へのPOSTを確認）→再読み込み→一覧反映→選択で上書き確認、Apply&Closeでの `node.properties.filterStack` 永続化とワークフロー再読み込みでの復元、をひと通り確認。

### Glitch フィルターが Play/Stop&Capture のたびに見た目が変わる問題の修正

**原因**: PixiJS の `GlitchFilter` は内部でスライス配置を `Math.random()` で生成しており、公開されている `seed` オプションは色ズレ量の計算にのみ使われスライス配置には影響しない（pixi-filters 側の仕様）。`makeFilterInstance()` は呼ぶたびに新規インスタンスを生成する設計のため、同じパラメータでも毎回異なる乱数列で描画されていた。

**修正**: `particle_engine.js` に決定論的な疑似乱数生成器（mulberry32）を追加し、`slices`/`offset`/`direction` から導出したシードで、`GlitchFilter` 生成中だけ `Math.random` を一時的に差し替える。生成は同期処理のため差し替え・復元も安全に完結する。実機で `_sizes`/`_offsets`（内部のスライス配置データ）を比較し、同一パラメータで完全一致・異なるパラメータで不一致になることを確認。

### 外部SPA（comfyui-comic-creater）との連携修正

上記の `openFilterLibrary()` API変更（`filterSettings`→`filterStack`）は破壊的変更であり、外部からの再利用元である `comfyui-comic-creater` リポジトリの `static/js/pixifx.js` がこれに追従できずクラッシュする状態になっていた。同リポジトリ側で `pixifx.js` を新APIに追従させる修正を行い、v1.41.0としてリリース済み（詳細は同リポジトリの DEVLOG.md 参照）。

**教訓**: セッション13の「注意」で言及した通り、`particle_engine.js`/`filter_library.js` の公開APIを変更する際は、外部SPA側の呼び出し元も同時に確認・修正する必要がある。

---

## セッション 15

### i18n を comfyui-prompt-feeder と同形式に変更 + 外部SPA（comfyui-comic-creator）の言語への自動追従

**目的**: `web/i18n.js` を、姉妹プロジェクト `comfyui-prompt-feeder`（`js/i18n.js`）と同じ API 形状（`LANG_OPTIONS` / `getLang()` / `setLang()` を export し、選択言語を localStorage に永続化）に揃える。あわせて、`eagle_comic_creator_spa`（comfyui-comic-creator）のレイアウトタブ／Image タブから本ノードのフィルタライブラリを開いた際、SPA 側の言語設定（`ccc_ui_lang`）に自動追従して表示する。

**`web/i18n.js` 変更**:
- `STORAGE_KEY = "comfyui-particle-pixijs.lang"` を新設し、`LANG_OPTIONS`（en/ja/zh）・`getLang()`・`setLang()`・`isHostControlledLang()` を新規 export。
- 言語決定を単発の `detectLanguage()` から、呼び出しごとに評価する `getLang()` に変更。優先順位は「①連携先SPAが `window.getLang` をグローバル公開していれば常にそれに追従（SPA側の言語設定が最優先＝常時追従の仕様） → ② localStorage の保存値（ComfyUI単体利用時のユーザー選択） → ③ Comfy.Locale 設定 → ④ navigator.language → ⑤ en」。
- `comfyui-comic-creator` の `static/js/i18n.js` が `window.t/getLang/setLang/...` をグローバルブリッジとして公開している（ESM移行中の一時措置）ことを利用し、同一 window で動的 import される本モジュールから直接 `window.getLang()` を検出する形にした（SPA側の変更は不要）。

**`web/filter_library.js` 変更**:
- フィルタライブラリモーダルのヘッダーに `LANG_OPTIONS` を使った言語セレクタ（`<select>`）を追加。選択すると `setLang()` → 現在の一時状態（`tempStack`/`tempParticle`、選択中タブ等）を引き継いだまま `buildModal()` を直接呼び直して同モーダルを再構築する（`cleanup()` 経由だとキャンセル扱いでプレビューが元に戻るため使わない。`openFilterLibrary()` は `#filter-lib-modal` の存在チェックで二重起動を弾くため、再オープンは内部の `buildModal()` を直接呼ぶ）。
- `isHostControlledLang()`（`window.getLang` が定義されているか）が true の場合、すなわち comfyui-comic-creator から開かれている場合はセレクタ自体を出さず、SPA側の言語設定に完全に追従する。

**検証**: 実機ComfyUI + Kaptureで、Setting → フィルタ&パーティクル設定モーダルを開き、ヘッダーのセレクタで日本語に切替 → 即座に全UI文言が日本語化されタブ選択状態も保持されることを確認。さらに `window.getLang = () => 'zh'` を注入して comfyui-comic-creator 環境を模擬し、モーダルが自動的に中国語表示になりセレクタが非表示になることを確認。

**インストール先同期**: `robocopy web <ComfyUI_6>/custom_nodes/comfyUI-particle-pixijs/web /E /XF *.bak` で反映済み。

---

## セッション 16

### Play / Stop & Capture でワークフローをRunしないようにする

**目的**: `web/particle_widget.js` の Play ボタン・Stop & Capture ボタンが、内部で `app.queuePrompt(0)` を呼びワークフロー全体を実行（Run）してしまっていたのを止める。ユーザーが意図しないタイミングでキューに積まれるのを避けたいという要望。

**変更内容**:
- **Stop & Capture** (`stopBtn.onclick`): `await sendCapture(); app.queuePrompt(0);` から `app.queuePrompt(0)` を削除。キャプチャ画像は従来通り `/particle/capture` へPOSTされ Python 側に保存されるが、ワークフロー実行はトリガーしない。
- **Play** (`playBtn.onclick`): `filterOnBg=ON` または `particle_type=none` かつ image 入力接続ありの場合に、`node.onExecuted` を差し替えて `app.queuePrompt(0)` の完了（または8秒タイムアウト）を待ってから `loadBackgroundSprite()` する、という「Python側のinput_imagesを事前に最新化する」ロジックを丸ごと削除。`loadBackgroundSprite()` は単純に直接呼ぶだけにした。これにより `loadBackgroundSprite()` が参照する `/particle/input/{node_id}` は、直近のワークフロー実行結果（既存データ）をそのまま使うことになる。

**影響**: image 入力を繋ぎ変えた・アップロードし直した直後に一度もワークフローをRunしていない状態でPlayを押すと、背景に古い（または無い）画像が使われる可能性がある。その場合はユーザーが明示的にRunしてからPlayする運用になる。

**検証**: 実機ComfyUI（ポート8189）+ Kapture のネットワーク監視で確認。
- Stop & Capture押下 → 発生したリクエストは `POST /particle/capture` のみ、`/prompt` へのリクエストなし、キューは「0 active」のまま。
- `BG+Filter: ON` の状態でPlay押下 → 発生したリクエストは `GET /particle/input/particle_0` のみ（既存データ取得）、`/prompt` へのリクエストなし。背景画像とパーティクルは正常に合成・再生された。

**インストール先同期**: `robocopy web <ComfyUI_6>/custom_nodes/comfyUI-particle-pixijs/web /E /XF *.bak` で反映済み。

---

## セッション 17

### ノードへの画像ドラッグ&ドロップ対応（image入力への外部接続を優先）

**目的**: Particle Rendererノードに画像ファイルを直接ドラッグ&ドロップして開けるようにする。`image`入力（`IMAGE`型、接続専用のoptional input）に既に外部ノード（Load Image等）が接続されている場合は、その外部接続を常に優先し、ドロップは黙って無視する。

**設計方針**（ユーザーとの相談で決定）:
- ドロップした画像はComfyUI標準の `/upload/image` API でサーバーの `input` フォルダへ保存し、ワークフローJSON（`node.properties`）にはファイル名だけを保持する（data URLをプロパティに埋め込む既存のカスタムテクスチャ方式より軽量）。
- 外部接続がある状態でのドロップは黙って無視する（トースト通知等は出さない）。

**`particle_node.py` 変更**:
- `dropped_images = {}`（node_id → `{"filename", "subfolder"}`）をメモリ上のキャッシュとして新設。
- 新規エンドポイント `POST /particle/drop_image`: JSから `{node_id, filename, subfolder}` を受け取り `dropped_images` に登録（`filename` 省略時はエントリ削除）。
- `render()`: `image` 引数が `None`（＝image入力が未接続）のときだけ `dropped_images` からファイルを読み込み `image` にフォールバックする。外部接続があれば `image` は `None` にならないため、既存ロジックを一切変更せずに「外部接続優先」を実現。
- `IS_CHANGED`: `dropped_images` のfilename/subfolderもハッシュ材料に含め、ドロップ画像だけが変わった場合も再実行を検知できるようにした。
- **セキュリティ**: 自動レビューでパストラバーサル脆弱性（`os.path.join(input_dir, subfolder, filename)` をクライアント値のまま実行）を指摘され、`_resolve_safe_input_path()` を追加。`filename` にパス区切り文字を含む場合や、`os.path.realpath` 解決後の結果がinputディレクトリ配下から外れる場合は拒否する。`/particle/drop_image` での保存時と `render()` での読み込み時の両方で検証する二重防御。

**`web/particle_widget.js` 変更**:
- `hasExternalImageLink()` / `uploadDroppedImage(file)`（`/upload/image` へPOST）/ `registerDroppedImage(info)`（`/particle/drop_image` へPOST）/ `handleDroppedFile(file)` を新設。
- `node.onDragOver` / `node.onDragDrop`（LiteGraph標準フック）をノードインスタンスに追加。外部接続があれば両方とも `false` を返し、ComfyUI側のドロップ処理（新規ノード生成など）にも一切割り込まない。
- `loadBackgroundSprite()`: 画像ソースの優先順位を「image入力リンクあり→`/particle/input/{node_id}`」「リンクなし＋`droppedImage`あり→`/view?filename=...&type=input&subfolder=...`」に拡張。ドロップ直後、Runしなくてもプレビューに即反映される。
- `node.onConfigure`: ワークフロー再読み込み時、`node.properties.droppedImage` があれば `registerDroppedImage()` でサーバー側キャッシュ（プロセスメモリ上にしかない）を再登録する。

**検証**: 実機ComfyUI（ポート8189）+ Kapture の `evaluate` で、リンク無しのテストノードを作成し `node.onDragDrop({dataTransfer:{files:[file]}}))` を直接呼び出して確認。
- リンク無し × 有効なPNGドロップ → `node.properties.droppedImage` 設定 → Runすると出力（Preview Image）にドロップ画像の内容が反映されることを確認。
- リンクあり（Load Image接続）の状態でドロップ → `onDragOver`/`onDragDrop` が共に `false` を返し `droppedImage` は変化せず、Runした出力も外部接続（Load Image）の画像のまま優先されることを確認。
- 不正なPNGバイナリをドロップした際は `PIL.Image.open` が例外を出して実行エラーになる（アップロード自体は成功するが画像として開けない）ことも実機で確認 — テストデータの問題であり実装のバグではないことを切り分け済み。

**インストール先同期**: `robocopy` で `web/` と `particle_node.py` の両方をインストール先へ反映済み。Python側の変更はComfyUIサーバー再起動が必要（カスタムノードのPythonモジュールはサーバー起動時に一度だけimportされるため）。

---

## セッション 18

### 画像ドロップ機能の修正2件（実機の生ドロップ操作で発覚）

セッション17実装後、実機（ユーザー操作）でテストしたところ2件の不具合が見つかり、修正した。

**不具合1: 外部接続がある状態でドロップするとブラウザの別タブでファイルが開いてしまう**

`node.onDragOver` が `hasExternalImageLink()` の場合に `false` を返す実装だったため、ComfyUI側が「このノードはドロップを受け付けない」と判定して `preventDefault()` されず、ブラウザ標準の「ファイルを別タブで開く」動作にフォールバックしていた。「外部接続優先で黙って無視」は本来「見た目上何も起きない」という意図であり、「ブラウザ標準動作に委ねる」ことではないため、`onDragOver` は常に `true` を返すよう変更し、「無視する」判断は `onDragDrop` 側で（イベント自体は消費しつつ）何もしない形に変更した。

**不具合2（本質的な原因）: 外部接続を外してもプレビューエリアへのドロップが機能しない**

`node.onDragOver`/`node.onDragDrop`というLiteGraph標準フックそのものが、最新のComfyUIフロントエンド（Vue移行後、`comfyui_frontend_package` 1.51.10で確認）の通常のグラフキャンバス上のノードに対しては呼ばれない（`GraphView-*.js` を調査したところ、この2つのフックは「App Mode」という特殊なUIモード内でのみ参照されており、通常のノード表示では使われていない）ことが判明。ユーザーが実際にドラッグ操作をした際のログ採取で `node.onDragOver` 自体は複数回呼ばれていた（＝上記不具合1のケース）ことから、フック自体が無反応というわけではなく、外部接続なしの状態で機能しなかった根本原因はさらに別にあると推測されたが、ユーザー提供の参考実装 `C:\Users\statsu-11\Desktop\now_work\CNCC\comfyui-cncc`（`web/js/cncc_node.js` の `buildDropZoneWidget()`）を確認したところ、そちらは `node.onDragOver`/`onDragDrop` を一切使わず、`addDOMWidget` で追加した専用DOM要素に直接ネイティブの `dragenter`/`dragover`/`dragleave`/`drop` イベントをバインドする方式を採っていた。この方式に全面的に切り替えた。

**修正内容（`particle_widget.js`）**:
- `node.onDragOver`/`node.onDragDrop` を削除。
- 透明な `dropOverlay` div を新設し、`node.addDOMWidget("particle_drop_overlay", ...)` で追加（`computeSize` は `[node.size[0], 0]` でレイアウトに影響を与えない）。要素自体は `position:absolute; top:0; left:0; width:100%;` とし、`node.onDrawForeground` の最後で毎フレーム `height = node.size[1]+"px"` に更新してノード全体を覆う。
- 通常時は `pointer-events:none` にして、下のLiteGraph canvas操作（エミッタハンドルのドラッグ等）を一切妨げない。`window` レベルの `dragenter`/`dragleave`/`drop`（キャプチャフェーズ）でファイルのドラッグ開始・終了を検知し、その間だけ `dropOverlay.style.pointerEvents = "auto"` に切り替える（`dragenter`/`dragleave` の入れ子カウント `dropDragDepth` で多重判定）。
- `dropOverlay` 自身の `dragover`/`drop` で `preventDefault()`+`stopPropagation()`。`drop` 時、外部接続があれば何もしない（黙って無視）、なければ `handleDroppedFile()` を呼ぶ。
- `node.onRemoved` で `window` に登録した3つのリスナーを解除するようにした（ノード削除時のリーク防止）。

**検証**（実機ComfyUI・ポート8189、Kaptureの `evaluate` でDOM調査＋合成 `DragEvent` で確認）:
- `.dom-widget`（ComfyUIがDOM widgetに使う親コンテナ）が `position:fixed` + `transform:scale(...)` で管理されており、`overflow:visible` であることを確認 → 子要素を `position:absolute` で親のサイズを超えて配置できる前提を確認した上で実装。
- 通常時（ドラッグしていない時）は `document.elementFromPoint()` がオーバーレイをスキップして `#graph-canvas` を返す（＝マウス操作に無干渉）ことを確認。
- `window` に合成 `dragenter` を発火した状態で `elementFromPoint()` を呼ぶと `dropOverlay` 自身がヒットすることを確認。
- 外部接続あり × ドロップ → `overPrevented`/`dropPrevented` ともに `true`（ブラウザの別タブ開きを防止）、`droppedImage` は変化しないことを確認。
- 外部接続なし × 有効なPNGドロップ → `node.properties.droppedImage` 設定 → **Playでプレビューに即座に反映**（実際に4x4の赤色テスト画像でプレビュー全体が赤くなることを確認）→ Stop&Captureで新規キャプチャ→Runした出力（Preview Image）にも赤色画像が反映されることを確認。
- 過去に `bg_baked=True`（PixiJS側で背景合成済み）のキャプチャが `captured_images` に残っていると、`render()` は `bg_baked` を優先するためドロップ画像が出力に反映されずに見える場合がある（ドロップ自体は正常に効いており `/particle/input/{node_id}` で確認可能）。バグではなく既存仕様（Stop&Capture以降のキャッシュ優先）による見え方の問題として整理。

**教訓**: 最新のComfyUI（Vue移行後）でカスタムノードにファイルドロップを実装する場合、`node.onDragOver`/`node.onDragDrop` という古典的なLiteGraphフックは通常のグラフキャンバス上では機能しない前提で設計し、`addDOMWidget` で追加した実DOM要素にネイティブのdrag&dropイベントを直接バインドする方式を使うこと。

**インストール先同期**: `robocopy` で `web/` をインストール先へ反映済み。

### 実機フィードバックによる3件の追加修正

上記の実装をユーザーが実機（生のドラッグ操作）で試したところ、3件の指摘があり対応した。

**1. 初回ドロップ時はPlayを押すまでプレビューに反映されない（2回目以降は即反映）**

原因: PixiJS（`pixiApp`）は「▶Play」ボタン押下時に初めて初期化される設計（グラフ復元時のWebGLコンテキスト枯渇を防ぐため）。`handleDroppedFile()` は `loadBackgroundSprite()` を呼ぶだけで、`pixiApp` が未初期化（`filterWrapper` が `null`）だと `loadBackgroundSprite()` は何もせず早期returnしていた。一度Playを押した後の2回目のドロップでは `pixiApp` が既に存在するため正しく反映されていた。
修正: `handleDroppedFile()` 内で `pixiApp` が無ければ、Playボタンと同じ初期化シーケンス（`initPixiApp`→`resizeRenderer`→`applyBgColor`→`rebuildParticles`）を先に実行してから `loadBackgroundSprite()`+`applyFilter()` を呼ぶようにした。

**2. ドロップ可能エリアがプレビューエリアより大きい（ノード下端をはみ出す緑の点線）**

原因: `dropOverlay` の高さをノード全体の高さ（`node.size[1]`）にしていたため、DOM widgetとして挿入された位置（Y座標オフセット）から`node.size[1]`ぶん下に伸び、実際のプレビュー矩形よりかなり下まではみ出していた。
修正: `node.onDrawForeground` の最後で、`dropOverlay` の `left/top/width/height` をプレビュー矩形の実座標（`PREVIEW_X, py, pw, ph`。`py`=`getPreviewY()` 等）に正確に一致させるよう変更。`top` は `py - overlayOriginY`（`overlayOriginY` は `dropOverlayWidget.last_y`、DOM widgetコンテナ自身のグラフ座標系での原点）として、ウィジェット挿入位置からプレビュー矩形位置までの差分だけオフセットする。実機で `dragenter`/`dragover` を発火させてボーダー色を可視化し、プレビューの黒枠と緑点線が正確に一致することを確認。

**3. Play/Stop&Captureのボタン構成を分離**

ユーザーから「Play/Stopはパーティクル処理のみにして、Captureは独立させたい」との要望。3ボタン構成（Play/Stop/Capture）に変更。
- **Stop**（旧: Stop & Capture）: アニメーション停止のみ。`sendCapture()` は呼ばない。
- **Capture**（新設）: 現在のフレームを独立してキャプチャする。再生中・停止中どちらでも呼び出し可能（`animating` のガードなし）。
- i18nキー `stopCapture`/`stopCaptureTitle` を `stop`/`stopTitle`/`capture`/`captureTitle` に置き換え（en/ja/zh）。

**検証**（実機ComfyUI・ポート8189、ネットワーク監視）:
- 初回ドロップ（Play未実行）→ プレビューに即座に赤色画像が反映されることを確認（2回目でなくても機能）。
- ドラッグ中のボーダー表示位置が、プレビューの黒枠と正確に一致することをスクリーンショットで確認。
- Play→Stop→ネットワーク監視でリクエストなし（キャプチャされない）→Capture→`POST /particle/capture` が発生することを確認。

**インストール先同期**: `robocopy` で `web/`（`particle_widget.js`, `i18n.js`）をインストール先へ反映済み。

### 追加修正: ドロップオーバーレイの pointer-events が auto のまま固着し、エミッタハンドル操作ができなくなる不具合

ユーザーから「パーティクルハンドルの操作ができない」と報告があり、実機で `dropOverlay` の状態を直接確認したところ、`pointer-events: auto` のまま固まっていた（`document.elementFromPoint()` がオーバーレイ自身を返し、下の `#graph-canvas` に一切マウス操作が届かない状態）。

**原因**: `dragenter`/`dragleave` のカウンタ（`dropDragDepth`）でオーバーレイの有効/無効を管理していたが、`dragenter` と `dragleave` の対応関係はブラウザの実装や要素の重なり方次第で崩れやすく（何らかの理由で `dragleave` が発火しない、または `drop` に到達しない操作があった場合）、カウンタが0に戻らず `pointer-events: auto` のまま固着してしまう欠陥があった。一度この状態になると、ページをリロードするまでノード操作全体（エミッタハンドルのドラッグ含む）がブロックされる。

**修正**: `window` の `dragenter`/`dragleave` カウンタ方式を廃止し、`window` の `dragover`（ファイルドラッグ中は継続的に発火し続ける）を監視して、発火のたびにオーバーレイを有効化しつつ500msのタイマーをリセットするタイムアウト方式に変更。`drop` またはタイムアウト（＝一定時間 `dragover` が来ない＝ドラッグが終わった）のいずれかで確実に非アクティブへ戻るため、`dragleave`/`drop` の発火有無に依存しない。

**検証**（実機・Kaptureの `evaluate`）:
- ファイルを含む `DataTransfer` で `window` に `dragover` を1回発火 → `pointer-events: auto` になることを確認。
- その後 `drop` を一切発火させず1秒待機 → `pointer-events: none` に自動復帰することを確認（フェイルセーフが機能）。
- 通常時（ドラッグしていない状態）は `document.elementFromPoint()` がプレビュー中央で `#graph-canvas` を返す（＝マウス操作がLiteGraphキャンバスに正しく届く）ことを再確認。

**インストール先同期**: `robocopy` で `web/particle_widget.js` をインストール先へ反映済み。

### 追加機能: ドロップ画像のクリアボタン

ドロップした画像を解除するUIが無かったため、「Clear Image」ボタンを追加した。

**`particle_node.py`**: 変更なし（既存の `/particle/drop_image` は `filename` が空/未指定なら `dropped_images` からエントリを削除する設計だったため、そのまま利用）。

**`particle_widget.js`**:
- `clearDroppedImage()`: `node.properties.droppedImage` を削除し、`registerDroppedImage(null)` でサーバー側の `dropped_images[node_id]` もクリア、`loadBackgroundSprite()`+`applyFilter()` でプレビューを更新する。
- `clearImageBtn`（🗑 Clear Image）をボタン行（Play/Stop/Captureの隣）に追加。`node.properties?.droppedImage` の有無に応じて `updateClearImageBtnVisibility()` で表示/非表示を切り替える（ドロップ画像が無い時は非表示、常時クリック可能にはしない）。この更新関数は「ドロップ成功時」（`handleDroppedFile`）と「ワークフロー復元時」（`node.onConfigure`）の両方から呼ぶ。
- i18nキー `clearDroppedImage`/`clearDroppedImageTitle` を追加（en/ja/zh）。

**検証**（実機・ネットワーク監視）: 外部接続なしでドロップ→「Clear Image」ボタンが表示される→クリック→`node.properties.droppedImage` が削除されボタンが非表示になる→ネットワークログで2回目の `POST /particle/drop_image`（`filename: null`）が発生し200が返ることを確認。

**インストール先同期**: `robocopy` で `web/`（`particle_widget.js`, `i18n.js`）をインストール先へ反映済み。

### 追加機能: 「Run時に自動キャプチャ」トグル

image入力が外部接続されている運用（Load Image等からパーティクル効果を合成するケース）で、ComfyUI標準の「Run」ボタンを押すたびに手動でCaptureボタンを押す必要があったのを解消するため、Run実行直前に自動でキャプチャするトグルを追加した（デフォルトON、ユーザーと相談の上で決定）。

**`particle_widget.js`**:
- `autoCaptureOnRun`（`node.properties.autoCaptureOnRun`、デフォルト`true`）を新設。
- 各ノードインスタンスに `node._particleAutoCaptureBeforeRun` という非同期関数を登録。`autoCaptureOnRun` がON、image入力が外部接続されている、かつ `pixiApp` が初期化済みの場合のみ `sendCapture()` を実行する（それ以外は何もしない）。
- `beforeRegisterNodeDef`（ノードタイプ登録時に1回だけ実行される場所）で `app.queuePrompt` を1回だけラップし、実際のキュー投入前にグラフ内の全 `ParticleRenderer` ノードの `_particleAutoCaptureBeforeRun` を順に await する。`app.__particleRendererQueueWrapped` フラグで多重ラップを防止。
- `autoCaptureBtn`（⚡ Auto-Capture: ON/OFF）をFilter/BG+Filterの行に追加。
- i18nキー `autoCaptureOn`/`autoCaptureOff`/`autoCaptureTitle` を追加（en/ja/zh）。

**検証**（実機・ネットワーク監視、ComfyUI標準の「Run」ボタンを実際にクリック）:
- Auto-Capture: ON の状態でRun → `POST /particle/capture` → `POST /api/prompt` の順で発生することを確認（自動キャプチャが実行結果に反映される）。
- Auto-Capture: OFF の状態でRun → `/particle/capture` は発生せず、直接 `/api/prompt` が送信されることを確認（既存動作を維持）。

**インストール先同期**: `robocopy` で `web/`（`particle_widget.js`, `i18n.js`）をインストール先へ反映済み。

---

## 2026-11-08 — v1.7.1（hotfix: Web 配信パスをインストール先フォルダ名の大小文字に依存させない）

※ feature/particle-controls-and-image-drop ブランチ（セッション16〜18）とは別に、master から直接リリースした修正。

**症状**: Comfy Registry / ComfyUI-Manager 経由で入れ直したところ、comfyui-comic-creator の PixiJS FX が「カスタムノード comfyUI-particle-pixijs の読み込みに失敗しました」で開けなくなった。

**原因**: ComfyUI は `WEB_DIRECTORY` を**インストール先のフォルダ名**で `/extensions/<フォルダ名>/` に配信し、aiohttp のルートは大文字小文字を区別する。レジストリ経由だとフォルダ名が小文字の `comfyui-particle-pixijs` になり、git clone だとリポジトリ名どおりの `comfyUI-particle-pixijs` になる。外部SPA（comfyui-comic-creator の `pixifx.js`）は `/extensions/comfyUI-particle-pixijs/` を固定で import していたため 404 になった。

**修正**: `pyproject.toml` の `[tool.comfy]` に `web = "web"` を追加。ComfyUI（`nodes.py` の `config_parser.extract_node_configuration`）はこの指定があると、フォルダ名とは別に `[project].name`（常に小文字の `comfyui-particle-pixijs`）でも web フォルダを登録する。これで、どちらの方法で入れても `/extensions/comfyui-particle-pixijs/` が必ず存在する（git clone の場合は従来の `comfyUI-` の URL も併存）。comfyui-comic-creator 側も、小文字の URL を先に試して従来の URL にフォールバックするよう修正した（v1.68.1）。

**How to apply**: 外部から本ノードの JS を参照する場合は `/extensions/comfyui-particle-pixijs/`（小文字）を使う。`[project].name` を変更すると外部連携の URL が変わるので注意。

---

## 2026-12-26 — v1.8.0（Nodes 2.0〔Vue ノード〕対応）

**症状**: `Comfy.VueNodes.Enabled` が ON だと、プレビュー・カラーランプ・サイズバー・発生点の操作が表示も反応もしない。

**原因**: Nodes 2.0 はノードを DOM（Vue）で描くため、`node.onDrawForeground` / `onMouseDown` / `onMouseMove` / `onMouseUp` が呼ばれない。プレビュー位置の計算も LiteGraph の `last_y` に依存していた。

**修正**（`web/particle_widget.js`）:
- ボタン列とプレビューを1つの DOM ウィジェット `particle_ui` に統合（旧 `particle_btn_row` と `particle_drop_overlay` は廃止）。描画コードはウィジェット内の `<canvas>`（`uiCanvas`）に移し、クラシック表示でも同じものを使う。
- 再描画は `requestDraw()`（rAF で1回にまとめる）。停止中は転写の直前に `pixiApp.render()` する。サイズ変更は `ResizeObserver`、`width` / `height` の変更は `callback` で追従。
- 操作は Pointer Events ＋ `setPointerCapture`。座標は `getBoundingClientRect` からズーム倍率を打ち消して求める。
- 高さは `getMinHeight` だけ指定し、プレビューはノードの高さに追従する（従来は幅基準の正方形に固定）。
- ドロップは DOM 要素で直接受ける。image 入力が接続中でもイベントは受けて無視する（本体に渡すと LoadImage が増えるため）。
- クラシック表示では、ホイール・中ボタン・右クリックを `app.canvas` へ渡す。
- `widget.serialize = false` にしたので、`widgets_values` は Python 側の6項目だけになる。

**あわせて直した不具合**:
- 発生点・矢印・サイズバーのドラッグ結果が `node.properties` に保存されず、再読み込みで戻ることがあった → ドラッグ終了時に保存。
- 自動キャプチャ OFF がワークフローの再読み込みで ON に戻っていた → `onConfigure` で復元。

**検証**（ComfyUI 0.50.0 / フロントエンド 1.62.3、Playwright で両表示）: 再生・停止、発生点の追加とドラッグ、カラーストップの追加・移動・色変更、サイズ（ズーム 0.6 倍を含む）、画像ドロップ、保存→再読み込み、ノードの拡大・縮小、ホイール・パン・右クリック、ノード削除。このテストではサーバーへの書き込みを差し替えたため、実際の動作は ComfyUI_5 へ反映・再起動したうえで手動で確認した。
