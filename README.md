# Shiba Biped PS2（四足柴犬ペット・MA アクセサリ 8 枠付き）— v1.1.2

![Shiba Biped PS2 プレビュー（二足柴犬＋四足ペット）](docs/images/shiba_angle.png)

PS2 時代のローポリゲーム風・小型二足歩行柴犬（全高 約 0.70m）の **VRChat PC 専用アバター** です。  
**15 Viseme リップシンク**・**自動瞬き（Blink / VRChat EyeLook）**・黒ずみ影を除去した柔らかい lilToon 陰影に対応しています。  
デフォルトで連れ歩きの四足柴犬ペット（Modular Avatar 対応）が **ワールド固定・距離追従** でついてきます（その場で後ろを向いても回り込まず、離れるとトコトコ歩いて追いかけてきます）。二足柴犬単体の Prefab（`ShibaBipedPS2_BodyOnly`）および非破壊 Modular Avatar アクセサリ 8 枠も同梱しています。  
**v1.1.0** では、二足柴犬本体と四足ペットが連動する **赤柴／黒柴の毛色切替（`Coat Color`）** に加え、第二弾アクセサリ 3 枠（頭乗せ 3 種・右手「猛犬注意／なで待ち」プラカード・おつかい唐草風呂敷包み）を追加・統合しました。  
**v1.1.1** では、茶柴・黒柴の口周り黒ずみ・黒柴の目の白リング・耳先／巻き尾の白抜け・胸肩の細線・四足ペット（黒柴）鼻上の茶色残りを解消しました。

## かんたん導入ガイド（まずはここから）

### ダウンロード

**右上の緑ボタン `<> Code` → `Download ZIP` は押さないでください**（画像と説明書しか入っていません）。

[Releases（最新版）](https://github.com/somtum1120/shiba-biped-ps2/releases/latest) の **Assets** を開き、次のどちらかをダウンロードしてください。

- **`ShibaBipedPS2_v1.1.2.zip`（おすすめ）** を展開すると、日本語説明書と Unity 用の `.unitypackage` が入っています。
- `ShibaBipedPS2_v1.1.2.unitypackage` を直接ダウンロードした場合は、展開不要です。

### ⚠️ 昔の柴犬が入っているプロジェクトをお使いの方へ（重要）

`v1.1.0` 以前の柴犬に上書きすると、Unity の内部識別子（GUID）の違いで **小物類（MA アクセサリ）の参照が壊れる** ことがあります。

- **最もおすすめの方法は、VRChat Creator Companion（VCC）で新規 Avatars プロジェクトを作ることです。** 元のプロジェクトも残せます。
- 既存のプロジェクトを使う場合は、改変データを含めてバックアップし、**インポート前に Unity の Project ウィンドウで `Assets/ShibaBipedPS2` フォルダを丸ごと削除**してください。`v1.1.0` 以前の本体テクスチャも混ぜないでください。
- `v1.1.1` 以降は GUID を固定しています。`v1.1.1` から `v1.1.2` への更新では、この削除は不要です。

### 3 ステップ導入手順

1. **VCC にリポジトリ（パッケージの配布元）を 2 つ登録します。** 各公式ページの「VCC に追加（Add to VCC）」ボタンを押し、VCC で追加を確定します。VCC が開かない場合は、VCC の `Settings` → `Packages` → `Add Repository` に右側の URL を 1 つずつ貼り付けます。
   - [lilToon 公式ページ（VCC に追加ボタンあり）](https://lilxyzw.github.io/lilToon/) — 手動追加用 URL: `https://lilxyzw.github.io/vpm-repos/vpm.json`
   - [Modular Avatar 公式ページ（VCC に追加ボタンあり）](https://modular-avatar.nadena.dev/ja) — 手動追加用 URL: `https://vpm.nadena.dev/vpm.json`
2. **プロジェクトに 3 つのパッケージを入れます。** VCC で新規 Avatars プロジェクト（`Unity 2022.3.22f1`）を作ります。新規・既存ともに、`Manage Project` で **VRChat SDK - Avatars**・**lilToon**・**Modular Avatar（1.18.0 以上必須）** を確認します。未導入のものは `＋` で追加し、既存プロジェクトでは導入済みのものも `Update` で最新版にします。
3. **Unity で取り込んでアップロードします。** VCC から Unity を開き、`ShibaBipedPS2_v1.1.2.unitypackage` を Project ウィンドウにドラッグ＆ドロップします。すべてにチェックを入れて `Import` を押し、`Assets/ShibaBipedPS2/ShibaBipedPS2_Upload.unity` をダブルクリックします。上部の `VRChat SDK` → `Show Control Panel` からログインし、`Builder` で名前とサムネイルを設定して **Build & Publish** を押します。

### うまく入らない・小物が出ないときのチェックリスト（FAQ）

- **小物が見えない／入っていない気がする** — 全 8 枠とも装着済みで **既定 OFF** です。Unity のシーンでも最初は非表示が正常です。VRChat 内の Expression Menu で、まず `Sunglasses` を ON にしてみてください。頭乗せ・プラカード・風呂敷は `Wave 2 Props` にあります。
- **小物だけ Missing／エラーが出る／メニューに出ない** — VCC で Modular Avatar が導入済みか、1.18.0 以上かを確認し、必要なら追加・更新します。v1.1.0 以前に上書きした場合は、新規プロジェクトでやり直すか、バックアップ後に `Assets/ShibaBipedPS2` を丸ごと削除して再インポートしてください。
- **アバターがピンク色になる** — VCC で対象プロジェクトに lilToon を追加し、Unity を再起動してください。
- **`.zip` を Unity に入れても取り込めない** — `.zip` を展開し、中の `.unitypackage` をドラッグ＆ドロップしてください。
- **Quest / Android でアップロードできない** — このアバターは PC 専用です。

## 外観プレビュー

| サングラス ON（斜め） | 背面（巻き尾＋四足ペット） |
| :---: | :---: |
| ![サングラス ON・斜め](docs/images/shiba_sunglasses_angle.png) | ![背面・巻き尾＋四足ペット](docs/images/shiba_back.png) |

| 顔アップ（通常） | 顔アップ（サングラス ON） |
| :---: | :---: |
| ![顔アップ・通常](docs/images/shiba_face.png) | ![顔アップ・サングラス ON](docs/images/shiba_sunglasses_face.png) |

> ※ 上記外観プレビュー画像は `v1.0.5` 時点のものです（`v1.1.1` の色味補正、`v1.1.0` および `v1.0.6` の追加機能・アクセサリのプレビューは下の各ギャラリーを参照してください）。

## v1.1.1 / v1.1.0 ギャラリー（色味補正・毛色切替・第二弾 3 枠）

`v1.1.1` で色味・UV 境界を補正した **赤柴／黒柴の毛色切替** と、`v1.1.0` で追加した **Wave 2 Props（第二弾 3 枠）** のプレビューです。`Wave 2 Props` はすべて既定 OFF で、毛色切替やバンダナと併用できます。

### 1. 毛色切替（`Coat Color`：赤柴／黒柴・本体＋四足ペット連動・v1.1.1 色味補正済み）
`Red Shiba`（既定）と `Black Shiba` を切り替えられます。`WithPet` では二足柴犬本体と四足ペットの毛色が連動します。`v1.1.1` で口周りの黒ずみ・黒柴の目の白リング・耳先／巻き尾の白抜け・胸肩の細線・ペット（黒柴）鼻上の茶色残りを補正済みです。

| 二足柴犬本体（赤柴／黒柴・正面） | 四足ペット（赤柴／黒柴・正面） |
| :---: | :---: |
| ![v1.1.1 二足柴犬本体 赤柴・黒柴比較（正面）](docs/images/v111_coat_color_biped.png) | ![v1.1.1 四足ペット 赤柴・黒柴比較（正面）](docs/images/v111_coat_color_pet.png) |

| 二足柴犬本体（赤柴／黒柴・背面／巻き尾補正後） |
| :---: |
| ![v1.1.1 二足柴犬本体 赤柴・黒柴比較（背面）](docs/images/v111_coat_color_biped_back.png) |

### 2. 第二弾 3 枠コンボ（頭乗せみかん・猛犬注意プラカード・おつかい唐草風呂敷包み）
1 枚の共有テクスチャアトラスで 3 枠をまとめた構成です。プラカード表面は「猛犬注意」、裏面は「なで待ち」です。

![v1.1.0 第二弾 3 枠コンボ 4 方向プレビュー](docs/images/v110_wave2_combo.png)

### 3. 頭乗せバリエーション（温泉タオル・カラーコーン）
`Head Top` は `OFF` / `Mikan`（みかん）/ `Onsen Towel`（温泉タオル）/ `Traffic Cone`（カラーコーン）の排他切替です。

| 温泉タオル（`Onsen Towel`・`216 tris`） | カラーコーン（`Traffic Cone`・`60 tris`） |
| :---: | :---: |
| ![v1.1.0 頭乗せ温泉タオル 4 方向](docs/images/v110_wave2_onsen_towel.png) | ![v1.1.0 頭乗せカラーコーン 4 方向](docs/images/v110_wave2_traffic_cone.png) |

### 4. Unity 実機プレビュー（黒柴＋第二弾 3 枠＋唐草バンダナ）
Windows Unity 上での `v1.1.0` ビルド実機スクリーンショットです（正面・背面）。

| 正面（みかん＋猛犬注意プラカード＋バンダナ） | 背面（なで待ち＋唐草風呂敷包み） |
| :---: | :---: |
| ![v1.1.0 Unity 実機 正面](docs/images/v110_unity_mikan_sign.png) | ![v1.1.0 Unity 実機 背面](docs/images/v110_unity_furoshiki_pack.png) |

> ※ Unity 実機スクリーンショットは `v1.1.0` 検証ビルド時の撮影です（`v1.1.1` 色味補正前の画像のため、最新の毛色・目元・耳先・巻き尾の仕上がりは上の「1. 毛色切替」ギャラリーを参照してください）。

## v1.0.6 アクセサリギャラリー（Unity Play Mode 実撮影）

`v1.0.6` で統合した非破壊 Modular Avatar アクセサリ全 5 種の実機撮影シート（NDMF＋lilToon ビルド後・Unity Play Mode）です。各アクセサリはすべて既定 OFF で、Expression Menu から切り替えられます。

### 1. サングラス（不透明ブラックレンズ・`380 tris`）
正面・斜め 45°・暗所での見え方（旧透過ステートを除去した不透明ブラック lilToon レンズ仕様）。

![v1.0.6 サングラス（正面・斜め 45°・暗所）](docs/images/v106_sunglasses.png)

### 2. お揃い唐草バンダナ（本体＋四足ペット・4 柄切替・各 `512 tris`）
二足柴犬本体と四足ペットの両方に専用フィットし、緑唐草・赤唐草・豆絞り・柴柄の 4 柄を連動切替できます（前垂れ先 PhysBone 揺れ対応）。

![v1.0.6 お揃い唐草バンダナ（本体・ペット 4 柄）](docs/images/v106_bandana.png)

### 3. 口にくわえるセット（骨・長い枝・焼き芋・計 `910 tris`）
3 種の排他切替に対応しています。正面・通常横顔および発話時（`aa 100` Viseme）の見え方です。

![v1.0.6 口にくわえるセット（骨・長い枝・焼き芋）](docs/images/v106_mouth_props.png)

### 4. 「ひろってください」段ボール（床クリアランス調整後・`80 tris`）
手書き風「ひろってください」入りのクラフト段ボールです。立位（下端 `+20.8 cm`）・歩行・腕上げに加え、深しゃがみ（腰 `-20 cm`）でも床を貫通しにくい底面高（下端 `+0.8 cm`）へ調整済みです。

![v1.0.6 「ひろってください」段ボール（正面・背面・各ポーズ）](docs/images/v106_cardboard_box.png)

### 5. 頭上「！」「？」アイコン（排他切替・計 `208 tris`）
PS2 ローポリ風のリアクションアイコンです。周期 `2.4s` のサイン波往復（`±29°` スイング＋`±1.2 cm` 上下浮遊）により、横向き時にも「？」の視認性を保ちます。

![v1.0.6 頭上「！」「？」アイコン（スイング・浮遊モーション）](docs/images/v106_head_icons.png)

## 動作環境（事前に VCC で導入してください）

本配布パッケージは **クリーンルーム構成** です。以下の前提依存パッケージは同梱していないため、事前に **VRChat Creator Companion (VCC)** から各自導入してください。

- **Unity 2022.3.22f1**
- **VRChat Creator Companion (VCC)** Avatars プロジェクト
  1. **VRChat SDK - Avatars**（SDK3）
  2. **lilToon**（シェーダー）
  3. **Modular Avatar 1.18.0 以上**（必須）
     - `v1.0.6` より、`ShibaBipedPS2_BodyOnly` / `ShibaBipedPS2_WithPet` の**両方**に非破壊 MA アクセサリが初期装着されているため、単体利用時も含めて **Modular Avatar の導入が必須** です。

## 導入・アップロード手順（PC 専用）

1. [ダウンロード](#ダウンロード)から[3 ステップ導入手順](#3-ステップ導入手順)の手順 2 まで進め、Unity を開きます。
2. `v1.1.0` 以前のフォルダが残っていないことを確認し、`ShibaBipedPS2_v1.1.2.unitypackage` をすべて Import します。
   - **更新時の注意（本体 UV 非互換）**: `v1.1.1` で本体の UV 配置を変更したため、`v1.1.0` 以前の本体テクスチャ（赤柴・黒柴・改変済み）は非互換です。更新時は同一ビルドの次の **3 点**を揃え、旧版と混ぜないでください。
     - `ShibaBipedPS2.fbx`（本体）
     - `ShibaBiped_Albedo.png`（赤柴）
     - `ShibaBiped_Albedo_Kuroshiba.png`（黒柴）
   - 四足ペットは従来版をそのまま使用できます。
3. `Assets/ShibaBipedPS2/ShibaBipedPS2_Upload.unity` をダブルクリックして開きます。
   - 単体で使いたい場合は、`ShibaBipedPS2_WithPet` を消して `ShibaBipedPS2_BodyOnly.prefab` をシーンに配置してください。
   - 不要なアクセサリを外して軽量化する場合は、**アップロード用シーンを複製し、対象アバターの Prefab インスタンスを `Unpack Completely` してから**不要な `*_MA` 子オブジェクトを削除してください（元の Prefab Asset は保持してください）。
     - `WithPet` の本体バンダナ（`ShibaBandana_MA`）を外す場合は、パラメータ定義・Expression Menu を共有しているペット側 **`ShibaBandanaPet_MA`** も一緒に外してください。
     - 第二弾 3 枠（`ShibaHeadTopProps_MA` / `ShibaCautionSign_MA` / `ShibaFuroshikiPack_MA`）をすべて外す場合は、空になる **`ShibaWave2Menu_MA`** も一緒に削除してください（一部を残す場合は残してください）。
     - ゲーム内で OFF にするだけでは VRChat SDK のパフォーマンスランク集計からは除外されません。
4. 上部メニュー `VRChat SDK` → `Show Control Panel` を開き、VRChat アカウントでログインします。
5. Builder タブでアバター名・サムネイルを設定し、**Build & Publish** でアップロードします（Blueprint ID は空にしてあります）。

## 主な特徴（v1.1.2）

- **赤柴／黒柴の毛色切替（`Coat Color`・本体＋四足ペット連動）**: `Red Shiba`（赤柴・既定）と `Black Shiba`（黒柴）を同期切替できます（`8 bits`）。`WithPet` では本体と四足ペットの毛色が連動します（`v1.1.1` で口周り・目元・耳先・巻き尾・胸肩細線・ペット鼻上の色味を補正済み）。
- **非破壊 Modular Avatar アクセサリ 8 枠（全種既定 OFF・`BodyOnly` / `WithPet` 両方に初期装着）**:
  - **頭乗せ 3 種（`ShibaHeadTopProps_MA.prefab`）**: みかん（`184 tris`）・温泉タオル（`216 tris`）・カラーコーン（`60 tris`）の排他切替（計 `460 tris`・`Head` ボーン追従）。
  - **猛犬注意プラカード（`ShibaCautionSign_MA.prefab`）**: 右手に持つ両面プラカード（表面「猛犬注意」／裏面「なで待ち」・`68 tris`・`RightHand` ボーン追従）。
  - **おつかい唐草風呂敷包み（`ShibaFuroshikiPack_MA.prefab`）**: 背負うタイプの唐草模様風呂敷包み（`596 tris`・`Chest` ボーン追従）。第二弾 3 枠は共有アトラス 1 枚を使用します。
  - **専用フィット PS2 ウェリントン型サングラス（`ShibaSunglasses_MA.prefab`）**: 不透明ブラックレンズ lilToon 仕様のショートテンプルサングラス（`380 tris`・`Head` ボーン追従）。
  - **「ひろってください」段ボール（`ShibaCardboardBox_MA.prefab`）**: 手書き風「ひろってください」入りクラフト段ボール箱（`80 tris`・`Hips` ボーン追従・深いしゃがみでも床貫通しにくい底面高）。
  - **頭上「！」「？」アイコン（`ShibaHeadIcons_MA.prefab`）**: PS2 ローポリ風の頭上リアクションアイコン（計 `208 tris`・`Head` ボーン追従・`!` / `?` 排他切替・左右 `±29°` スイング＋上下揺れアニメーション）。
  - **口にくわえるセット（`ShibaMouthProps_MA.prefab`）**: 大きな骨（Big Bone）・長めの枝（Long Branch）・焼き芋（Sweet Potato）の 3 種排他切替（計 `910 tris`・`Head` ボーン追従）。
  - **お揃い唐草バンダナ（`ShibaBandana_MA.prefab` / `ShibaBandanaPet_MA.prefab`）**: 二足柴犬本体（`Chest` 追従）と四足ペット（ペット `Chest` 追従）の首元それぞれに専用フィットする三角バンダナ（各 `512 tris`・前垂れ先に軽量 PhysBone 揺れ）。本体・ペット同時に ON/OFF と 4 柄（緑唐草・赤唐草・豆絞り・柴ネタ柄）を切り替えられます。
    - **注記**: `ShibaBandanaPet_MA.prefab` はパラメータ定義と Expression Menu を `ShibaBandana_MA.prefab` と共有する設計のため、**`ShibaBandanaPet_MA` 単体では利用できません**（必ず `ShibaBandana_MA` と併用してください）。
- **15 Viseme リップシンク対応**: 口内・舌・唇の造形を調整済みで、声に合わせて自然に口が動きます。
- **自動瞬き（Blink / VRChat EyeLook）対応**: BlendShape による自然な自動まばたきに対応しています。
- **質感・陰影の改善**: 脇・顎下・股などの黒ずみ影を除去した 512px テクスチャと、柔らかい lilToon 陰影を採用しています。
- **コンパニオンペット柴犬（四足）**:
  - **ワールド固定・距離追従**: その場で後ろを向いても回り込まず、一定距離離れると歩行して追従
  - **遠隔追従同期**: 他プレイヤー視点でも通常追従・高速追従と歩行アニメーションが同期
  - **AutoIdle**: 静止時に自然な待機・お座り・伏せモーションへ遷移
  - **ポーズ中の追従停止**: お座り・伏せ等の固定ポーズ中は滑らずその場で待機
  - 頭をなでると自動でリアクションします。

## インゲーム機能（Expression Menu）

直下項目数は `BodyOnly` が **7 項目**、`WithPet` が **8 項目**（いずれも VRChat 上限 8 項目以内）です。

- **`Coat Color`** サブメニュー（`Red Shiba` 赤柴・既定 / `Black Shiba` 黒柴・`WithPet` では本体とペットが連動）
- **`Wave 2 Props`** サブメニュー（全 3 枠・既定 OFF・毛色やバンダナと併用可能）
  - **`Head Top`**: `OFF` / `Mikan`（みかん）/ `Onsen Towel`（温泉タオル）/ `Traffic Cone`（カラーコーン）
  - **`Caution Sign`**: 右手プラカード ON/OFF（表面「猛犬注意」／裏面「なで待ち」）
  - **`Furoshiki Pack`**: おつかい唐草風呂敷包み ON/OFF
- **`Sunglasses`**: 不透明ブラックレンズ PS2 サングラスの ON/OFF トグル（既定 OFF）
- **`Cardboard Box`**: 「ひろってください」段ボールの ON/OFF トグル（既定 OFF）
- **`Head Icon`** サブメニュー（排他切替・既定 OFF）
  - **`! (Exclamation)`** / **`? (Question)`**
- **`Mouth Props`** サブメニュー（排他切替・既定 OFF）
  - **`OFF`** / **`Big Bone`** / **`Long Branch`** / **`Sweet Potato`**
- **`Bandana`** サブメニュー（本体＋四足ペットお揃い連動・PhysBone 揺れ）
  - **`Show`**: 表示 ON/OFF（既定 OFF）
  - **`Karakusa Green` / `Karakusa Red` / `Mameshibori` / `Shiba Crest`**: 4 柄切替（緑唐草が既定）
- **`Shiba Dog`** メニュー（`WithPet` のみ・シンプルな 4 項目）
  - **`Show`**: 表示 ON/OFF（既定 ON）
  - **`Carry`**: 抱っこ ON/OFF
  - **`Poses`**: ポーズ切替（`Idle / Walk`, `Stand`, `Sit`, `Lie Down`, `Belly Up`, `Lie Flat`）
  - **`Scale`**: サイズ変更
  - 自動歩行・距離追従は `Idle / Walk` で有効です（固定ポーズ選択中は追従を停止します）。

## スペック・注意事項（Post-NDMF 実測値）

- **バージョン**: `v1.1.2`
- **対応プラットフォーム**: PC 専用（Quest / Android 非対応）
- **全高**: 約 0.70m（小型二足 Humanoid）

| 項目 | 単体（`ShibaBipedPS2_BodyOnly`） | ペット付き全部入り（`ShibaBipedPS2_WithPet`） |
| :--- | :---: | :---: |
| **ポリゴン数（Triangles）** | `9,876 tris` | `25,388 tris` |
| **Material Slots** | `17` | `19` |
| **Skinned Meshes** | `2` | `4` |
| **Mesh Renderers** | `12` | `12` |
| **PhysBone** | `4` | `8` |
| **Synced Parameters** | `69 / 256 bits` | `92 / 256 bits` |
| **Expression Menu 直下** | `7 / 8` | `8 / 8` |
| **PC パフォーマンスランク目安** | PC Poor 相当 | PC Poor 相当 |

| アクセサリ（全 8 枠・すべて既定 OFF） | Prefab | ポリゴン数 | 追従先ボーン |
| :--- | :--- | :---: | :---: |
| 頭乗せ 3 種（みかん／温泉タオル／カラーコーン） | `ShibaHeadTopProps_MA.prefab` | 計 `460 tris`（`184` / `216` / `60`） | `Head` |
| 猛犬注意プラカード（裏面「なで待ち」） | `ShibaCautionSign_MA.prefab` | `68 tris` | `RightHand` |
| おつかい唐草風呂敷包み | `ShibaFuroshikiPack_MA.prefab` | `596 tris` | `Chest` |
| サングラス（不透明ブラックレンズ） | `ShibaSunglasses_MA.prefab` | `380 tris` | `Head` |
| 「ひろってください」段ボール | `ShibaCardboardBox_MA.prefab` | `80 tris` | `Hips` |
| 頭上「！」「？」アイコン | `ShibaHeadIcons_MA.prefab` | 計 `208 tris` | `Head` |
| 口にくわえるセット（骨・枝・焼き芋） | `ShibaMouthProps_MA.prefab` | 計 `910 tris` | `Head` |
| お揃い唐草バンダナ（本体／ペット） | `ShibaBandana_MA.prefab` / `ShibaBandanaPet_MA.prefab` | 各 `512 tris` | `Chest`（本体／ペット） |

### パフォーマンスランク・軽量化手順

- 両構成とも **Material Slots** が PC Medium の上限 `16` を超えるため、初期装着状態では **PC Poor 相当** です。第二弾 3 枠はアトラス 1 枚を共有しますが、頭乗せ 3 種を含む 5 メッシュで `5` スロットを使用します。
- **Medium を目指す場合**: 上記の複製・`Unpack Completely` 手順で、`ShibaHeadTopProps_MA`、`ShibaCautionSign_MA`、`ShibaFuroshikiPack_MA` と空になる `ShibaWave2Menu_MA` を削除します。計算上は `BodyOnly` が `12`、`WithPet` が `14` スロットになります（一部を残す場合は `ShibaWave2Menu_MA` も残してください）。
- **Good を目指す場合**: `BodyOnly` でさらに `ShibaMouthProps_MA`（`5` スロット）を外すと、計算上は `7` スロットになります。
- ゲーム内の OFF も SDK のパフォーマンスランク集計対象です。軽量化後の総合ランクは VRChat SDK Builder の実測値で確認してください。

### その他仕様

- 前足は丸い犬の手のため指ボーンはありません（ハンドサインの指曲げ非対応）。
- 15 Viseme リップシンクおよび自動瞬き（Blink）に対応しています（喜怒哀楽などの汎用表情シェイプキーは未搭載のシンプル構成です）。
- 耳・巻き尾・バンダナ前垂れに PhysBone が入っています。

## 利用規約

- **本体 UV 非互換の注意**: `v1.1.1` で本体の UV 配置を変更したため、`v1.1.0` 以前の本体テクスチャ（赤柴・黒柴・改変済み）は非互換です。色を改変する場合は、新しい本体テクスチャを元にしてください。
- 個人利用・改変（帽子や小物の追加、表情追加、色変え等）OK です。
- 再配布・販売はご遠慮ください。

## 更新履歴

- **v1.1.2**: 導入ガイドと FAQ を刷新し、Modular Avatar 1.18.0 以上が必須であることと、v1.1.0 以前のフォルダを削除する手順を明記しました。GUID は v1.1.1 以降固定で、3D モデルとテクスチャは v1.1.1 と同一です。
- **v1.1.1**: 茶柴・黒柴の色味違和感および UV 境界を補正（本体 UV 配置変更に伴う非互換あり）
  - 茶柴・黒柴の口周りの黒ずみ（口角の焼き込み影）を裏白になじませるよう補正（鼻・人中・口の合わせ目は維持）
  - 黒柴の目の白リング、耳先・巻き尾の白抜けを補正
  - 本体の UV 島再配置（フィルタ用余白の確保・細い島への黒毛割り当て）により、胸・肩の細線や周辺色の混入を解消
  - 四足ペット（黒柴）の鼻上に残っていた茶色を解消
  - **更新時の注意**: 旧版・改変済みの本体テクスチャは非互換です。同一ビルドの `ShibaBipedPS2.fbx`・`ShibaBiped_Albedo.png`（赤柴）・`ShibaBiped_Albedo_Kuroshiba.png`（黒柴）の 3 点を揃え、旧版と混ぜないでください（四足ペットは従来版をそのまま利用可能）
- **v1.1.0**: 本体とペットの赤柴・黒柴連動切替（`Coat Color`）と `Wave 2 Props`（第二弾 3 枠）を追加
  - `Red Shiba`（赤柴・既定）/ `Black Shiba`（黒柴）の毛色切替を追加（`WithPet` で本体・ペット連動、麻呂眉を裏白に合わせて調整）
  - 頭乗せ 3 種（みかん・温泉タオル・カラーコーン、計 `460 tris`・`Head` 追従）を追加
  - 右手「猛犬注意／なで待ち」プラカード（`68 tris`・`RightHand` 追従）を追加
  - おつかい唐草風呂敷包み（`596 tris`・`Chest` 追従）を追加
  - ギャラリー画像と Post-NDMF 実測値・軽量化手順を更新
- **v1.0.6**: 非破壊 MA アクセサリを一挙拡充・統合（全 5 種を `BodyOnly` / `WithPet` 両 Prefab へ初期装着・既定 OFF）
  - サングラスのレンズを不透明ブラック lilToon 仕様へ改善（旧透過ステート完全除去）
  - 「ひろってください」段ボール（`80 tris`・`Hips` 追従）を追加し、深いしゃがみでの床貫通防止・側面フラップ角度を調整
  - 頭上「！」「？」アイコン（計 `208 tris`・`Head` 追従・排他切替）を追加し、視認性の高い左右 `±29°` スイング＋上下揺れアニメーションへ調整
  - 口にくわえるセット（骨・長めの枝・焼き芋、計 `910 tris`・`Head` 追従）を追加
  - 本体＋四足ペットお揃い唐草バンダナ（各 `512 tris`・4 柄切替・PhysBone 揺れ）を追加
  - Cleanroom 依存検証ゲートおよび `BodyOnly` / `WithPet` 両方の Post-NDMF QA を強化
- **v1.0.5**: 専用フィット PS2 ウェリントン型ショートテンプル非破壊 MA サングラス（`ShibaSunglasses_MA.prefab` / `380 tris` / `Head` ボーン追従 / Expression Menu `Sunglasses` トグル・既定 OFF / WD=OFF）を `BodyOnly` / `WithPet` 両 Prefab へ初期装着・同梱（独立 MA Prefab としても利用可能）
- **v1.0.4**: 口内・舌・唇造形と閉眼時の目元を調整、ペットの遠隔高速追従同期・歩行速度最適化・AutoIdle/ポーズ遷移QA強化
- **v1.0.3**: 15 Viseme リップシンク・VRChat EyeLook 自動瞬き（Blink）追加、全身の黒ずみ影除去＆柔らかい lilToon 陰影、ペットの Write Defaults 競合とポーズ中スライド修正
- **v1.0.2**: Expression Menu を 4 項目（`Show` / `Carry` / `Poses` / `Scale`）へ整理
- **v1.0.1**: ペット追従をワールド固定＋距離追従方式へ刷新
- **v1.0.0**: 初回リリース
