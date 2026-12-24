============================================================
Shiba Biped PS2（四足柴犬ペット付き）VRChat PC アバター説明書
Version: 1.0.5
============================================================

■ 概要
PS2 時代のローポリゲーム風・小型二足歩行柴犬（全高 約 0.70m）の
VRChat PC 専用アバターです。
15 Viseme リップシンク（口内・舌・唇造形調整済み）、自動瞬き
（Blink / VRChat EyeLook）、黒ずみ影を除去した柔らかい lilToon 陰影に
対応しています。
デフォルトで連れ歩きの四足柴犬ペット（Modular Avatar 対応）が
ワールド固定・距離追従でついてきます（その場で後ろを向いても回り込まず、
離れるとトコトコ歩いて追いかけてきます）。二足柴犬単体の Prefab も同梱しています。
v1.0.5 より、専用フィットの PS2 ウェリントン型ショートテンプル非破壊 MA
サングラス（Expression Menu `Sunglasses` トグル・既定 OFF）を
BodyOnly / WithPet 両 Prefab へ初期装着・同梱しました。

■ 動作環境・クリーンルーム注記（事前に VCC で導入してください）
本パッケージはクリーンルーム構成です。以下の前提依存パッケージは
同梱していないため、事前に VCC から各自導入してください。
- Unity 2022.3.22f1
- VRChat Creator Companion (VCC) Avatars プロジェクト
  1. VRChat SDK - Avatars（SDK3）
  2. lilToon（シェーダー）
  3. Modular Avatar（四足柴犬ペットおよび非破壊 MA サングラスの動作に必須）
     ※ 二足柴犬単体（ShibaBipedPS2_BodyOnly）からサングラスを外して使う場合は
        Modular Avatar なしでも動作します。

■ 同梱内容（Assets/ 配下に展開されます）
- Assets/ShibaBipedPS2/
  - ShibaBipedPS2_Upload.unity    … アップロード用シーン（ペット付き配置済み）
  - ShibaBipedPS2_WithPet.prefab  … 二足柴犬＋四足柴犬ペット付き Prefab（サングラス初期装着・既定 OFF）
  - ShibaBipedPS2_BodyOnly.prefab … 二足柴犬単体 Prefab（サングラス初期装着・既定 OFF）
  - ShibaSunglasses_MA.prefab     … 専用フィット非破壊 MA サングラス（独立利用も可能）
  - Model/                        … FBX モデル・テクスチャ（512px Bilinear）
  - PetFollow/                    … 後方追従・歩行用 FX コントローラー・クリーンメニュー
  - Materials/                    … lilToon マテリアル
- Assets/ShibaCompanionPet/       … 連れ歩き四足柴犬ペット一式（MA Prefab）

■ 導入・アップロード手順（PC 専用）
1. VCC から新規 Avatars プロジェクトを作成し、
   「lilToon」と「Modular Avatar」を追加して Unity を開きます。
2. `ShibaBipedPS2_v1.0.5.unitypackage` を Unity にドラッグ＆ドロップして
   すべて Import します。
3. `Assets/ShibaBipedPS2/ShibaBipedPS2_Upload.unity` をダブルクリックして開きます。
   （ペットなしの単体で使いたい場合は、`ShibaBipedPS2_WithPet` を消して
    `ShibaBipedPS2_BodyOnly.prefab` をシーンに配置してください）
4. 上部メニュー `VRChat SDK` → `Show Control Panel` を開き、
   VRChat アカウントでログインします。
5. Builder タブでアバター名・サムネイルを設定し、
   「Build & Publish」でアップロードします。
   ※ Blueprint ID は空にしてあるため、そのまま新規アップロードできます。

■ インゲーム機能（Expression Menu・ペット仕様）
- `Sunglasses`：専用サングラスの表示 ON/OFF トグル（既定 OFF）
- `Shiba Dog` メニュー（シンプルな 4 項目）
  - `Show`：表示 ON/OFF（デフォルト ON）
  - `Carry`：抱っこ ON/OFF
  - `Poses`：ポーズ切替（Idle / Walk、Stand、Sit、Lie Down、Belly Up、Lie Flat）
  - `Scale`：サイズ変更
- コンパニオンペット柴犬の主な挙動：
  - ワールド固定・距離追従（その場で後ろを向いても回り込まず、離れると歩行して追従）
  - 遠隔追従同期（他プレイヤー視点での追従・歩行表示に対応）
  - AutoIdle（自然な待機モーション）
  - ポーズ中の追従停止（お座り・伏せ等の固定ポーズ中は滑らずその場で待機）
  - 頭をなでると自動でリアクション（自動歩行は Idle / Walk で有効です）

■ スペック・注意事項
- バージョン：v1.0.5
- 対応プラットフォーム：PC 専用（Quest / Android 非対応）
- 表情・質感：
  - 15 Viseme リップシンク対応（口内・舌・唇造形調整済み）
  - 自動瞬き（Blink / VRChat EyeLook）対応
  - 黒ずみ影除去済みテクスチャ＆柔らかい lilToon 陰影
- モデル情報（PC）：
  - 単体　　　：6,662 tris（同梱サングラス 380 tris 込み 7,042 tris）
                / PhysBone 3（耳・巻き尾） / マテリアル 1（＋サングラス用）
  - ペット付き：約 21,662 tris（単体＋四足柴犬ペット、同梱サングラス込み約 22,042 tris）
                / PhysBone 6（追従は VRCConstraint + Contact 方式）
  - サングラス：380 tris / Head ボーン追従 / 非破壊 MA 構成（WD=OFF・既定 OFF）
  - パフォーマンスランク：VRChat SDK Builder の実測値に準拠
- 全高：約 0.70m（小型二足 Humanoid）
- 前足は丸い犬の手のため指ボーンはありません（ハンドサインの指曲げ非対応）。
- 喜怒哀楽などの汎用表情シェイプキーは未搭載のシンプル構成です
  （15 Viseme リップシンク・自動瞬きのみ搭載）。
- 耳・巻き尾に PhysBone が入っています。

■ 改変・利用について
- 個人利用・改変（帽子や小物の追加、表情追加、色変え等）OK です。
- 再配布・販売はご遠慮ください。

■ 更新履歴
- v1.0.5: 専用フィット PS2 ウェリントン型ショートテンプル非破壊 MA サングラス
          （ShibaSunglasses_MA.prefab / 380 tris / Head ボーン追従 /
          Expression Menu Sunglasses トグル・既定 OFF / WD=OFF）を
          BodyOnly / WithPet 両 Prefab へ初期装着・同梱（独立 MA Prefab としても利用可能）
- v1.0.4: 口内・舌・唇造形の調整、遠隔追従同期・AutoIdle・ポーズ中の追従停止を含む
          コンパニオンペット挙動のブラッシュアップ、配布ドキュメントを v1.0.4 仕様へ最新化
- v1.0.3: 15 Viseme リップシンク・VRChat EyeLook 自動瞬き（Blink）を追加、
          全身の黒ずみ影除去と柔らかい lilToon 陰影へ調整、
          ペット柴犬の Write Defaults 競合とポーズ中スライド不具合を修正
- v1.0.2: Expression Menu を 4 項目（Show / Carry / Poses / Scale）に整理し、
          無効だった Left Side や不要な Settings メニューを削除
- v1.0.1: ペット追従をワールド固定＋距離追従方式へ刷新
          （振り返っても回り込まず、移動と歩行アニメーションが同期するよう改善）
- v1.0.0: 初回リリース
