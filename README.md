# Shiba Biped PS2（四足柴犬ペット・MA アクセサリ 5 種付き）— v1.0.6

![Shiba Biped PS2 プレビュー（二足柴犬＋四足ペット）](docs/images/shiba_angle.png)

PS2 時代のローポリゲーム風・小型二足歩行柴犬（全高 約 0.70m）の **VRChat PC 専用アバター** です。  
**15 Viseme リップシンク**・**自動瞬き（Blink / VRChat EyeLook）**・黒ずみ影を除去した柔らかい lilToon 陰影に対応しています。  
デフォルトで連れ歩きの四足柴犬ペット（Modular Avatar 対応）が **ワールド固定・距離追従** でついてきます（その場で後ろを向いても回り込まず、離れるとトコトコ歩いて追いかけてきます）。二足柴犬単体の Prefab（`ShibaBipedPS2_BodyOnly`）および非破壊 Modular Avatar アクセサリ 5 種も同梱しています。  
**v1.0.6** では、不透明ブラックレンズへ改良したサングラスに加え、「ひろってください」段ボール・頭上「！」「？」アイコン・口にくわえるセット（骨／長めの枝／焼き芋）・お揃い唐草バンダナ（本体＋四足ペット、4 柄切替・PhysBone 揺れ）の全 5 種非破壊 MA アクセサリを初期装着・統合しました。

## 外観プレビュー

| サングラス ON（斜め） | 背面（巻き尾＋四足ペット） |
| :---: | :---: |
| ![サングラス ON・斜め](docs/images/shiba_sunglasses_angle.png) | ![背面・巻き尾＋四足ペット](docs/images/shiba_back.png) |

| 顔アップ（通常） | 顔アップ（サングラス ON） |
| :---: | :---: |
| ![顔アップ・通常](docs/images/shiba_face.png) | ![顔アップ・サングラス ON](docs/images/shiba_sunglasses_face.png) |

> ※ 上記外観プレビュー画像は `v1.0.5` 時点のものです（`v1.0.6` の改良版サングラスおよび新規追加 4 種のプレビューは下のギャラリーを参照してください）。

## v1.0.6 新アクセサリギャラリー（Unity Play Mode 実撮影）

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

## ダウンロード

最新の配布パッケージは [**Releases**](https://github.com/somtum1120/shiba-biped-ps2/releases/latest) からダウンロードしてください。

- **`ShibaBipedPS2_v1.0.6.zip`** — `.unitypackage` ＋ 日本語説明書（`README_JA.txt`）のセット（おすすめ）
- **`ShibaBipedPS2_v1.0.6.unitypackage`** — Unity に直接ドラッグ＆ドロップしたい方向け

## 動作環境（事前に VCC で導入してください）

本配布パッケージは **クリーンルーム構成** です。以下の前提依存パッケージは同梱していないため、事前に **VRChat Creator Companion (VCC)** から各自導入してください。

- **Unity 2022.3.22f1**
- **VRChat Creator Companion (VCC)** Avatars プロジェクト
  1. **VRChat SDK - Avatars**（SDK3）
  2. **lilToon**（シェーダー）
  3. **Modular Avatar**（**必須**）
     - `v1.0.6` より、`ShibaBipedPS2_BodyOnly` / `ShibaBipedPS2_WithPet` の**両方**に非破壊 MA アクセサリが初期装着されているため、単体利用時も含めて **Modular Avatar の導入が必須** です。

## 導入・アップロード手順（PC 専用）

1. VCC から新規 Avatars プロジェクトを作成し、**lilToon** と **Modular Avatar** を追加して Unity を開きます。
2. ダウンロードした `ShibaBipedPS2_v1.0.6.unitypackage` を Unity にドラッグ＆ドロップしてすべて Import します。
3. `Assets/ShibaBipedPS2/ShibaBipedPS2_Upload.unity` をダブルクリックして開きます。
   - 単体で使いたい場合は、`ShibaBipedPS2_WithPet` を消して `ShibaBipedPS2_BodyOnly.prefab` をシーンに配置してください。
   - 不要なアクセサリを外して軽量化する場合は、**アップロード用シーンを複製し、対象アバターの Prefab インスタンスを `Unpack Completely` してから**不要な `*_MA` 子オブジェクトを削除してください（元の Prefab Asset は保持してください）。
     - `WithPet` の本体バンダナ（`ShibaBandana_MA`）を外す場合は、パラメータ定義・Expression Menu を共有しているペット側 **`ShibaBandanaPet_MA`** も一緒に外してください。
     - ゲーム内で OFF にするだけでは VRChat SDK のパフォーマンスランク集計からは除外されません。
4. 上部メニュー `VRChat SDK` → `Show Control Panel` を開き、VRChat アカウントでログインします。
5. Builder タブでアバター名・サムネイルを設定し、**Build & Publish** でアップロードします（Blueprint ID は空にしてあります）。

## 主な特徴（v1.0.6）

- **非破壊 Modular Avatar アクセサリ 5 種（全種既定 OFF・`BodyOnly` / `WithPet` 両方に初期装着）**:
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

直下項目数は `BodyOnly` が **5 項目**、`WithPet` が **6 項目**（いずれも VRChat 上限 8 項目以内）です。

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

- **バージョン**: `v1.0.6`
- **対応プラットフォーム**: PC 専用（Quest / Android 非対応）
- **全高**: 約 0.70m（小型二足 Humanoid）

| 項目 | 単体（`ShibaBipedPS2_BodyOnly`） | ペット付き全部入り（`ShibaBipedPS2_WithPet`） |
| :--- | :---: | :---: |
| **ポリゴン数（Triangles）** | `8,752 tris`（素体 `6,662` + アクセサリ計 `2,090`） | `24,264 tris` |
| **Material Slots** | `12` | `14` |
| **Skinned Meshes** | `2` | `4` |
| **Mesh Renderers** | `7` | `7` |
| **PhysBone** | `4` | `8` |
| **Synced Parameters** | `51 / 256 bits` | `74 / 256 bits` |
| **Expression Menu 直下** | `5 / 8` | `6 / 8` |
| **PC パフォーマンスランク目安** | 最低 PC Medium 相当 | 最低 PC Medium 相当 |

| アクセサリ（すべて既定 OFF） | Prefab | ポリゴン数 | 追従先ボーン |
| :--- | :--- | :---: | :---: |
| サングラス（不透明ブラックレンズ） | `ShibaSunglasses_MA.prefab` | `380 tris` | `Head` |
| 「ひろってください」段ボール | `ShibaCardboardBox_MA.prefab` | `80 tris` | `Hips` |
| 頭上「！」「？」アイコン | `ShibaHeadIcons_MA.prefab` | 計 `208 tris` | `Head` |
| 口にくわえるセット（骨・枝・焼き芋） | `ShibaMouthProps_MA.prefab` | 計 `910 tris` | `Head` |
| お揃い唐草バンダナ（本体／ペット） | `ShibaBandana_MA.prefab` / `ShibaBandanaPet_MA.prefab` | 各 `512 tris` | `Chest`（本体／ペット） |

- **`BodyOnly`（Material Slots `12`）も `WithPet`（Material Slots `14`・Mesh Renderers `7`）も、Material Slots 構成により最低 PC Medium 相当** です（不要なアクセサリは上記手順で削除して軽量化できます。ゲーム内 OFF のみでは SDK ランク集計から除外されません）。最終的なランクは VRChat SDK Builder の実測値に準拠します。
- 前足は丸い犬の手のため指ボーンはありません（ハンドサインの指曲げ非対応）。
- 15 Viseme リップシンクおよび自動瞬き（Blink）に対応しています（喜怒哀楽などの汎用表情シェイプキーは未搭載のシンプル構成です）。
- 耳・巻き尾・バンダナ前垂れに PhysBone が入っています。

## 利用規約

- 個人利用・改変（帽子や小物の追加、表情追加、色変え等）OK です。
- 再配布・販売はご遠慮ください。

## 更新履歴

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
