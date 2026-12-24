# Shiba Biped PS2（四足柴犬ペット付き）— v1.0.5

![Shiba Biped PS2 プレビュー（二足柴犬＋四足ペット）](docs/images/shiba_angle.png)

PS2 時代のローポリゲーム風・小型二足歩行柴犬（全高 約 0.70m）の **VRChat PC 専用アバター** です。  
**15 Viseme リップシンク**・**自動瞬き（Blink / VRChat EyeLook）**・黒ずみ影を除去した柔らかい lilToon 陰影に対応しています。  
デフォルトで連れ歩きの四足柴犬ペット（Modular Avatar 対応）が **ワールド固定・距離追従** でついてきます（その場で後ろを向いても回り込まず、離れるとトコトコ歩いて追いかけてきます）。二足柴犬単体の Prefab も同梱しています。  
**v1.0.5** より、専用フィットの **PS2 ウェリントン型ショートテンプル非破壊 MA サングラス**（Expression Menu `Sunglasses` トグル・既定 OFF）を両 Prefab に初期装着・同梱しました。

## 外観プレビュー

| サングラス ON（斜め） | 背面（巻き尾＋四足ペット） |
| :---: | :---: |
| ![サングラス ON・斜め](docs/images/shiba_sunglasses_angle.png) | ![背面・巻き尾＋四足ペット](docs/images/shiba_back.png) |

| 顔アップ（通常） | 顔アップ（サングラス ON） |
| :---: | :---: |
| ![顔アップ・通常](docs/images/shiba_face.png) | ![顔アップ・サングラス ON](docs/images/shiba_sunglasses_face.png) |

## ダウンロード

最新の配布パッケージは [**Releases**](https://github.com/somtum1120/shiba-biped-ps2/releases/latest) からダウンロードしてください。

- **`ShibaBipedPS2_v1.0.5.zip`** — `.unitypackage` ＋ 日本語説明書（`README_JA.txt`）のセット（おすすめ）
- **`ShibaBipedPS2_v1.0.5.unitypackage`** — Unity に直接ドラッグ＆ドロップしたい方向け

## 動作環境（事前に VCC で導入してください）

本配布パッケージは **クリーンルーム構成** です。以下の前提依存パッケージは同梱していないため、事前に **VRChat Creator Companion (VCC)** から各自導入してください。

- **Unity 2022.3.22f1**
- **VRChat Creator Companion (VCC)** Avatars プロジェクト
  1. **VRChat SDK - Avatars**（SDK3）
  2. **lilToon**（シェーダー）
  3. **Modular Avatar**（四足柴犬ペットおよび非破壊 MA サングラスの動作に必須）
     - 二足柴犬単体（`ShibaBipedPS2_BodyOnly`）からサングラスを外して使う場合は Modular Avatar なしでも動作します。

## 導入・アップロード手順（PC 専用）

1. VCC から新規 Avatars プロジェクトを作成し、**lilToon** と **Modular Avatar** を追加して Unity を開きます。
2. ダウンロードした `ShibaBipedPS2_v1.0.5.unitypackage` を Unity にドラッグ＆ドロップしてすべて Import します。
3. `Assets/ShibaBipedPS2/ShibaBipedPS2_Upload.unity` をダブルクリックして開きます。
   - 単体で使いたい場合は、`ShibaBipedPS2_WithPet` を消して `ShibaBipedPS2_BodyOnly.prefab` をシーンに配置してください。
4. 上部メニュー `VRChat SDK` → `Show Control Panel` を開き、VRChat アカウントでログインします。
5. Builder タブでアバター名・サムネイルを設定し、**Build & Publish** でアップロードします（Blueprint ID は空にしてあります）。

## 主な特徴（v1.0.5）

- **専用フィット非破壊 MA サングラス（v1.0.5 新規）**:
  - PS2 ウェリントン型ショートテンプル仕様（`ShibaSunglasses_MA.prefab` / `380 tris` / `Head` ボーン追従 / WD=OFF）
  - `ShibaBipedPS2_BodyOnly` / `ShibaBipedPS2_WithPet` の両 Prefab に初期装着済み（既定 OFF）で、独立 MA Prefab としても利用可能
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

- **`Sunglasses`**: 専用サングラスの表示 ON/OFF トグル（既定 OFF）
- **`Shiba Dog`** メニュー（シンプルな 4 項目）
  - **`Show`**: 表示 ON/OFF（デフォルト ON）
  - **`Carry`**: 抱っこ ON/OFF
  - **`Poses`**: ポーズ切替（`Idle / Walk`, `Stand`, `Sit`, `Lie Down`, `Belly Up`, `Lie Flat`）
  - **`Scale`**: サイズ変更
  - 自動歩行・距離追従は `Idle / Walk` で有効です（固定ポーズ選択中は追従を停止します）。

## スペック・注意事項

- **バージョン**: `v1.0.5`
- **対応プラットフォーム**: PC 専用（Quest / Android 非対応）
- **モデル情報（PC）**:
  - **単体（`ShibaBipedPS2_BodyOnly`）**: `6,662 tris`（同梱サングラス `380 tris` 込み `7,042 tris`） / PhysBone 3（耳・巻き尾） / マテリアル 1（＋サングラス用マテリアル）
  - **ペット付き（`ShibaBipedPS2_WithPet`）**: 約 `21,662 tris`（単体＋四足柴犬ペット、同梱サングラス込み約 `22,042 tris`） / PhysBone 6（追従は VRCConstraint + Contact 方式）
  - **専用サングラス（`ShibaSunglasses_MA.prefab`）**: `380 tris` / `Head` ボーン追従 / 非破壊 MA 構成（WD=OFF・既定 OFF）
  - **パフォーマンスランク（PC）**: VRChat SDK Builder の実測値に準拠
- **全高**: 約 0.70m（小型二足 Humanoid）
- 前足は丸い犬の手のため指ボーンはありません（ハンドサインの指曲げ非対応）。
- 15 Viseme リップシンクおよび自動瞬き（Blink）に対応しています（喜怒哀楽などの汎用表情シェイプキーは未搭載のシンプル構成です）。
- 耳・巻き尾に PhysBone が入っています。

## 利用規約

- 個人利用・改変（帽子や小物の追加、表情追加、色変え等）OK です。
- 再配布・販売はご遠慮ください。

## 更新履歴

- **v1.0.5**: 専用フィット PS2 ウェリントン型ショートテンプル非破壊 MA サングラス（`ShibaSunglasses_MA.prefab` / `380 tris` / `Head` ボーン追従 / Expression Menu `Sunglasses` トグル・既定 OFF / WD=OFF）を `BodyOnly` / `WithPet` 両 Prefab へ初期装着・同梱（独立 MA Prefab としても利用可能）
- **v1.0.4**: 口内・舌・唇造形と閉眼時の目元を調整、ペットの遠隔高速追従同期・歩行速度最適化・AutoIdle/ポーズ遷移QA強化
- **v1.0.3**: 15 Viseme リップシンク・VRChat EyeLook 自動瞬き（Blink）追加、全身の黒ずみ影除去＆柔らかい lilToon 陰影、ペットの Write Defaults 競合とポーズ中スライド修正
- **v1.0.2**: Expression Menu を 4 項目（`Show` / `Carry` / `Poses` / `Scale`）へ整理
- **v1.0.1**: ペット追従をワールド固定＋距離追従方式へ刷新
- **v1.0.0**: 初回リリース
