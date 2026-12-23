# Shiba Biped PS2（四足柴犬ペット付き）

PS2 時代のローポリゲーム風・小型二足歩行柴犬（全高 約 0.70m）の **VRChat PC 専用アバター** です。  
デフォルトで連れ歩きの四足柴犬ペット（Modular Avatar 対応）が **ワールド固定・距離追従** でついてきます（その場で後ろを向いても回り込まず、離れるとトコトコ歩いて追いかけてきます）。二足柴犬単体の Prefab も同梱しています。

## ダウンロード

最新の配布パッケージは [**Releases**](https://github.com/somtum1120/shiba-biped-ps2/releases/latest) からダウンロードしてください。

- **`ShibaBipedPS2_vX.Y.Z.zip`** — `.unitypackage` ＋ 日本語説明書（`README_JA.txt`）のセット（おすすめ）
- **`ShibaBipedPS2_vX.Y.Z.unitypackage`** — Unity に直接ドラッグ＆ドロップしたい方向け

## 動作環境（事前に VCC で導入してください）

- **Unity 2022.3.22f1**
- **VRChat Creator Companion (VCC)** Avatars プロジェクト
  1. **VRChat SDK - Avatars**（SDK3）
  2. **lilToon**（シェーダー）
  3. **Modular Avatar**（四足柴犬ペット付きを使う場合に必須）
     - 二足柴犬単体（`ShibaBipedPS2_BodyOnly`）のみ使う場合は Modular Avatar なしでも動作します。

## 導入・アップロード手順（PC 専用）

1. VCC から新規 Avatars プロジェクトを作成し、**lilToon** と **Modular Avatar** を追加して Unity を開きます。
2. ダウンロードした `ShibaBipedPS2_vX.Y.Z.unitypackage` を Unity にドラッグ＆ドロップしてすべて Import します。
3. `Assets/ShibaBipedPS2/ShibaBipedPS2_Upload.unity` をダブルクリックして開きます。
   - 単体で使いたい場合は、`ShibaBipedPS2_WithPet` を消して `ShibaBipedPS2_BodyOnly.prefab` をシーンに配置してください。
4. 上部メニュー `VRChat SDK` → `Show Control Panel` を開き、VRChat アカウントでログインします。
5. Builder タブでアバター名・サムネイルを設定し、**Build & Publish** でアップロードします（Blueprint ID は空にしてあります）。

## インゲーム機能（Expression Menu）

- **`Shiba Dog`** メニュー（シンプルな 4 項目）
  - **`Show`**: 表示 ON/OFF（デフォルト ON）
  - **`Carry`**: 抱っこ ON/OFF
  - **`Poses`**: ポーズ切替（`Idle / Walk`, `Stand`, `Sit`, `Lie Down`, `Belly Up`, `Lie Flat`）
  - **`Scale`**: サイズ変更
  - 頭をなでると自動でリアクションします。自動歩行は `Idle / Walk` で有効です。

## スペック・注意事項

- **対応プラットフォーム**: PC 専用（Quest / Android 非対応）
- **モデル情報（PC）**:
  - ペット付き: 21,442 tris / PhysBone 6（追従は VRCConstraint + Contact 方式）
  - 単体: Excellent（6,442 tris / VRAM 0.67 MB / PhysBone 3）
- **全高**: 約 0.70m（小型二足 Humanoid）
- 前足は丸い犬の手のため指ボーンはありません（ハンドサインの指曲げ非対応）。
- 表情シェイプキー・リップシンクは未搭載のシンプル構成です。
- 耳・巻き尾に PhysBone が入っています。

## 利用規約

- 個人利用・改変（帽子や小物の追加、表情追加、色変え等）OK です。
- 再配布・販売はご遠慮ください。
