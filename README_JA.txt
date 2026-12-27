============================================================
Shiba Biped PS2（四足柴犬ペット・MA アクセサリ 8 枠付き）VRChat PC アバター説明書
Version: 1.1.2
============================================================

■ 概要
PS2 時代のローポリゲーム風・小型二足歩行柴犬（全高 約 0.70m）の
VRChat PC 専用アバターです。
15 Viseme リップシンク（口内・舌・唇造形調整済み）、自動瞬き
（Blink / VRChat EyeLook）、黒ずみ影を除去した柔らかい lilToon 陰影に
対応しています。
デフォルトで連れ歩きの四足柴犬ペット（Modular Avatar 対応）が
ワールド固定・距離追従でついてきます（その場で後ろを向いても回り込まず、
離れるとトコトコ歩いて追いかけてきます）。二足柴犬単体の Prefab と
非破壊 Modular Avatar アクセサリ 8 枠も同梱しています。

■ かんたん導入ガイド（まずはここから）

■ ダウンロード

右上の緑ボタン <> Code → Download ZIP は押さないでください（画像と説明書しか入っていません）。

Releases（最新版）の Assets を開き、次のどちらかをダウンロードしてください。
https://github.com/somtum1120/shiba-biped-ps2/releases/latest

- ShibaBipedPS2_v1.1.2.zip（おすすめ）を展開すると、日本語説明書と Unity 用の .unitypackage が入っています。
- ShibaBipedPS2_v1.1.2.unitypackage を直接ダウンロードした場合は、展開不要です。

■ ⚠️ 昔の柴犬が入っているプロジェクトをお使いの方へ（重要）

v1.1.0 以前の柴犬に上書きすると、Unity の内部識別子（GUID）の違いで小物類（MA アクセサリ）の参照が壊れることがあります。

- 最もおすすめの方法は、VRChat Creator Companion（VCC）で新規 Avatars プロジェクトを作ることです。
   元のプロジェクトも残せます。
- 既存のプロジェクトを使う場合は、改変データを含めてバックアップし、インポート前に Unity の Project ウィンドウで Assets/ShibaBipedPS2 フォルダを丸ごと削除してください。
   旧版の本体テクスチャも混ぜないでください。
- v1.1.1 以降は GUID を固定しています。
   v1.1.1 から v1.1.2 への更新では、この削除は不要です。

■ 3 ステップ導入手順

1. VCC にリポジトリ（パッケージの配布元）を 2 つ登録します。
   各公式ページの「VCC に追加（Add to VCC）」ボタンを押し、VCC で追加を確定します。
   VCC が開かない場合は、VCC の Settings → Packages → Add Repository に手動追加用 URL を 1 つずつ貼り付けます。
   - lilToon 公式ページ（VCC に追加ボタンあり）
     https://lilxyzw.github.io/lilToon/
     手動追加用 URL: https://lilxyzw.github.io/vpm-repos/vpm.json
   - Modular Avatar 公式ページ（VCC に追加ボタンあり）
     https://modular-avatar.nadena.dev/ja
     手動追加用 URL: https://vpm.nadena.dev/vpm.json
2. プロジェクトに 3 つのパッケージを入れます。
   VCC で新規 Avatars プロジェクト（Unity 2022.3.22f1）を作ります。
   新規・既存ともに、Manage Project で VRChat SDK - Avatars・lilToon・Modular Avatar（1.18.0 以上必須）を確認します。
   未導入のものは ＋ で追加し、既存プロジェクトでは導入済みのものも Update で最新版にします。
3. Unity で取り込んでアップロードします。
   VCC から Unity を開き、ShibaBipedPS2_v1.1.2.unitypackage を Project ウィンドウにドラッグ＆ドロップします。
   すべてにチェックを入れて Import を押し、Assets/ShibaBipedPS2/ShibaBipedPS2_Upload.unity をダブルクリックします。
   上部の VRChat SDK → Show Control Panel からログインし、Builder で名前とサムネイルを設定して Build & Publish を押します。

■ うまく入らない・小物が出ないときのチェックリスト（FAQ）

- 小物が見えない／入っていない気がする
   全 8 枠とも装着済みで 既定 OFF です。
   Unity のシーンでも最初は非表示が正常です。
   VRChat 内の Expression Menu で、まず Sunglasses を ON にしてみてください。
   頭乗せ・プラカード・風呂敷は Wave 2 Props にあります。
- 小物だけ Missing／エラーが出る／メニューに出ない
   VCC で Modular Avatar が導入済みか、1.18.0 以上かを確認し、必要なら追加・更新します。
   v1.1.0 以前に上書きした場合は、新規プロジェクトでやり直すか、バックアップ後に Assets/ShibaBipedPS2 を丸ごと削除して再インポートしてください。
- アバターがピンク色になる
   VCC で対象プロジェクトに lilToon を追加し、Unity を再起動してください。
- .zip を Unity に入れても取り込めない
   .zip を展開し、中の .unitypackage をドラッグ＆ドロップしてください。
- Quest / Android でアップロードできない
   このアバターは PC 専用です。

■ 動作環境・クリーンルーム注記（事前に VCC で導入してください）
本パッケージはクリーンルーム構成です。以下の前提依存パッケージは
同梱していないため、事前に VCC から各自導入してください。
- Unity 2022.3.22f1
- VRChat Creator Companion (VCC) Avatars プロジェクト
  1. VRChat SDK - Avatars（SDK3）
  2. lilToon（シェーダー）
  3. Modular Avatar 1.18.0 以上（必須）
     ※ v1.0.6 より、二足柴犬単体（ShibaBipedPS2_BodyOnly）にも
        非破壊 MA アクセサリが初期装着されているため、単体利用時を含め
        Modular Avatar の導入が必須です。

■ 同梱内容（Assets/ 配下に展開されます）
- Assets/ShibaBipedPS2/
  - ShibaBipedPS2_Upload.unity    … アップロード用シーン（ペット付き配置済み）
  - ShibaBipedPS2_WithPet.prefab  … 二足柴犬＋四足柴犬ペット＋全アクセサリ付き Prefab
  - ShibaBipedPS2_BodyOnly.prefab … 二足柴犬単体＋本体アクセサリ付き Prefab
  - Model/                        … FBX モデル・テクスチャ（512px Bilinear）
  - PetFollow/                    … 後方追従・歩行用 FX コントローラー・クリーンメニュー
  - Sunglasses/                   … 不透明レンズ PS2 サングラス MA Prefab・FX・メニュー
  - CardboardBox/                 … 「ひろってください」段ボール MA Prefab・FX・メニュー
  - HeadIcons/                    … 頭上「！」「？」アイコン MA Prefab・FX・メニュー
  - MouthProps/                   … 口にくわえるセット（骨・枝・焼き芋）MA Prefab・FX・メニュー
  - Wave2Props/                   … 第二弾 3 枠の MA Prefab・FX・メニュー
  - CoatColor/                    … 本体とペットの毛色切替 FX・メニュー
  - Bandana/                      … 本体＋ペットお揃い唐草バンダナ MA Prefab・FX・メニュー
  - Materials/                    … lilToon マテリアル
- Assets/ShibaCompanionPet/       … 連れ歩き四足柴犬ペット一式（MA Prefab）

■ 導入・アップロード手順（PC 専用）
1. 上の「3 ステップ導入手順」の手順 2 まで進め、Unity を開きます。
2. v1.1.0 以前のフォルダが残っていないことを確認し、
   ShibaBipedPS2_v1.1.2.unitypackage をすべて Import します。
   ※ 更新時の注意（本体 UV 非互換）：
      v1.1.1 で本体の UV 配置を変更したため、v1.1.0 以前の本体テクスチャ（赤柴・黒柴・
      改変済み）は非互換です。更新時は同じビルドの次の 3 点を揃え、
      旧版と混ぜないでください。
      - `ShibaBipedPS2.fbx`（本体）
      - `ShibaBiped_Albedo.png`（赤柴）
      - `ShibaBiped_Albedo_Kuroshiba.png`（黒柴）
      四足ペットは従来版をそのまま使用できます。
3. `Assets/ShibaBipedPS2/ShibaBipedPS2_Upload.unity` をダブルクリックして開きます。
   - ペットなしの単体で使いたい場合は、`ShibaBipedPS2_WithPet` を消して
     `ShibaBipedPS2_BodyOnly.prefab` をシーンに配置してください。
   - 不要なアクセサリを外して軽量化する場合は、アップロード用シーンを複製し、
     対象アバターの Prefab インスタンスを `Unpack Completely` してから
     不要な `*_MA` 子オブジェクトを削除してください（元 Prefab Asset は保持）。
     ※ `WithPet` の本体バンダナ（`ShibaBandana_MA`）を外す場合は、
        ペット側 `ShibaBandanaPet_MA` も一緒に外してください。
     ※ 第二弾 3 枠（`ShibaHeadTopProps_MA` / `ShibaCautionSign_MA` /
        `ShibaFuroshikiPack_MA`）をすべて外す場合は、空になる
        `ShibaWave2Menu_MA` も一緒に削除してください（一部を残す場合は残す）。
     ※ ゲーム内で OFF にするだけでは SDK ランク集計から除外されません。
4. 上部メニュー `VRChat SDK` → `Show Control Panel` を開き、
   VRChat アカウントでログインします。
5. Builder タブでアバター名・サムネイルを設定し、
   「Build & Publish」でアップロードします。
   ※ Blueprint ID は空にしてあるため、そのまま新規アップロードできます。

■ インゲーム機能（Expression Menu・アクセサリ・ペット仕様）
直下項目数は BodyOnly が 7 項目、WithPet が 8 項目（上限 8 項目以内）です。

- `Coat Color` で `Red Shiba`（赤柴・既定）と `Black Shiba`（黒柴）を切り替えます。
  `WithPet` では本体とペットの毛色が連動します。
- `Wave 2 Props`（全 3 枠、既定 OFF。毛色やバンダナと併用できます）
  - `Head Top` で `OFF` / `Mikan`（みかん）/ `Onsen Towel`（温泉タオル）/
    `Traffic Cone`（カラーコーン）から 1 つ選びます（計 460 tris・Head 追従）。
  - `Caution Sign` で右手に「猛犬注意」プラカードを持ちます。裏面は「なで待ち」です
    （68 tris・RightHand 追従）。
  - `Furoshiki Pack` でおつかい用の唐草風呂敷包みを背負います
    （596 tris・Chest 追従）。
- `Sunglasses`：不透明ブラックレンズ仕様の専用フィット PS2 ウェリントン型
  ショートテンプルサングラスの ON/OFF トグル（380 tris・既定 OFF・Head 追従）
- `Cardboard Box`：手書き風「ひろってください」入り段ボール箱の
  ON/OFF トグル（80 tris・既定 OFF・Hips 追従・深いしゃがみ対応の底面高）
- `Head Icon` サブメニュー（頭上リアクションアイコン・計 208 tris・既定 OFF・Head 追従・
  左右 ±29° スイング＋上下揺れアニメーション）
  - `! (Exclamation)` / `? (Question)`：排他切替
- `Mouth Props` サブメニュー（口にくわえるセット・計 910 tris・既定 OFF・Head 追従）
  - `OFF` / `Big Bone`（大きな骨）/ `Long Branch`（長めの枝）/ `Sweet Potato`（焼き芋）
- `Bandana` サブメニュー（本体＋四足ペットお揃い連動・各 512 tris・前垂れ PhysBone 揺れ）
  - `Show`：表示 ON/OFF（既定 OFF）
  - `Karakusa Green` / `Karakusa Red` / `Mameshibori` / `Shiba Crest`：
    4 柄切替（緑唐草が既定・赤唐草・豆絞り・柴ネタ柄）
  ※ `ShibaBandanaPet_MA.prefab` はパラメータ・Expression Menu を
     `ShibaBandana_MA.prefab` と共有する設計のため、単体では利用できません。
     必ず `ShibaBandana_MA` と併用してください。
- `Shiba Dog` メニュー（WithPet のみ・シンプルな 4 項目）
  - `Show`：表示 ON/OFF（既定 ON）
  - `Carry`：抱っこ ON/OFF
  - `Poses`：ポーズ切替（Idle / Walk、Stand、Sit、Lie Down、Belly Up、Lie Flat）
  - `Scale`：サイズ変更
- コンパニオンペット柴犬の主な挙動：
  - ワールド固定・距離追従（その場で後ろを向いても回り込まず、離れると歩行して追従）
  - 遠隔追従同期（他プレイヤー視点での追従・歩行表示に対応）
  - AutoIdle（自然な待機モーション）
  - ポーズ中の追従停止（お座り・伏せ等の固定ポーズ中は滑らずその場で待機）
  - 頭をなでると自動でリアクション（自動歩行は Idle / Walk で有効です）

■ スペック・注意事項（Post-NDMF 実測値）
- バージョン：v1.1.2
- 対応プラットフォーム：PC 専用（Quest / Android 非対応）
- 表情・質感：
  - 15 Viseme リップシンク対応（口内・舌・唇造形調整済み）
  - 自動瞬き（Blink / VRChat EyeLook）対応
  - 黒ずみ影除去済みテクスチャ＆柔らかい lilToon 陰影
- モデル情報（PC・全 8 枠初期装着時 / Post-NDMF 実測）：
  - BodyOnly（単体） 9,876 tris / Material Slots 17 / Skinned Meshes 2 / Mesh Renderers 12 / PhysBone 4 / Synced Parameters 69/256 bits / Menu 直下 7/8
  - WithPet（ペット付き） 25,388 tris / Material Slots 19 / Skinned Meshes 4 / Mesh Renderers 12 / PhysBone 8 / Synced Parameters 92/256 bits / Menu 直下 8/8
  - アクセサリ内訳（全 8 枠・すべて既定 OFF）：
    - 頭乗せ 3 種（みかん 184 / 温泉タオル 216 / カラーコーン 60）：計 460 tris（Head 追従）
    - 猛犬注意プラカード（裏面「なで待ち」）                     ：68 tris（RightHand 追従）
    - おつかい唐草風呂敷包み                                       ：596 tris（Chest 追従）
    - サングラス（Head 追従）                                      ：380 tris
    - 「ひろってください」段ボール（Hips 追従）                    ：80 tris
    - 頭上「！」「？」アイコン（Head 追従）                        ：計 208 tris
    - 口にくわえるセット（Head 追従）                              ：計 910 tris
    - お揃い唐草バンダナ（本体／ペット）                           ：各 512 tris（Chest 追従）
  - パフォーマンスランク目安・軽量化手順：
    - 両構成とも Material Slots が PC Medium の上限 16 を超えるため、
      PC Poor 相当です。第二弾の 3 枠はアトラス 1 枚を共有しますが、
      頭乗せ 3 種を含む 5 メッシュで 5 スロットを使います。
    - Medium を目指す場合は、上記の複製・Unpack 手順で
      `ShibaHeadTopProps_MA`、`ShibaCautionSign_MA`、`ShibaFuroshikiPack_MA` と
      空になる `ShibaWave2Menu_MA` を削除します。計算上は BodyOnly が 12、
      WithPet が 14 スロットになります。一部を残す場合は `ShibaWave2Menu_MA` も
      残してください。
    - Good を目指す場合は BodyOnly でさらに `ShibaMouthProps_MA`（5 スロット）を
      外すと、計算上は 7 スロットになります。ゲーム内の OFF も集計対象です。
      軽量化後の総合ランクは VRChat SDK Builder で確認してください。
- 全高：約 0.70m（小型二足 Humanoid）
- 前足は丸い犬の手のため指ボーンはありません（ハンドサインの指曲げ非対応）。
- 喜怒哀楽などの汎用表情シェイプキーは未搭載のシンプル構成です
  （15 Viseme リップシンク・自動瞬きのみ搭載）。
- 耳・巻き尾・バンダナ前垂れに PhysBone が入っています。

■ 改変・利用について
- v1.1.1 で本体の UV 配置を変更したため、v1.1.0 以前の本体テクスチャ（赤柴・黒柴・
  改変済み）は非互換です。色を改変する場合は、新しい本体テクスチャを
  元にしてください。
- 個人利用・改変（帽子や小物の追加、表情追加、色変え等）OK です。
- 再配布・販売はご遠慮ください。

■ 更新履歴
- v1.1.2: 導入ガイドと FAQ を刷新し、Modular Avatar 1.18.0 以上が必須であることと、v1.1.0 以前のフォルダを削除する手順を明記しました。GUID は v1.1.1 以降固定で、3D モデルとテクスチャは v1.1.1 と同一です。
- v1.1.1: 茶柴・黒柴の色味違和感および UV 境界を補正（本体 UV 非互換あり）
          - 茶柴・黒柴の口周りの黒ずみ（口角の焼き込み影）を裏白になじませる
            よう補正（鼻・人中・口の合わせ目は維持）
          - 黒柴の目の白リング、耳先・巻き尾の白抜けを補正
          - 本体の UV 島再配置（フィルタ用余白の確保・細い島への黒毛割り当て）
            により、胸・肩の細線や周辺色の混入を解消
          - 四足ペット（黒柴）の鼻上に残っていた茶色を解消
          - 旧版・改変済みの本体テクスチャとは非互換のため、更新時は同一ビルドの
            `ShibaBipedPS2.fbx`・`ShibaBiped_Albedo.png`（赤柴）・
            `ShibaBiped_Albedo_Kuroshiba.png`（黒柴）の 3 点を揃えてください
            （四足ペットは従来版をそのまま利用可能）
- v1.1.0: 本体とペットの赤柴・黒柴連動切替と Wave 2 Props の 3 枠を追加
          - Red Shiba（赤柴・既定）/ Black Shiba（黒柴）の毛色切替を追加
            （WithPet で本体・ペット連動）
          - 頭乗せ 3 種（みかん・温泉タオル・カラーコーン、計 460 tris・Head 追従）を追加
          - 右手「猛犬注意／なで待ち」プラカード（68 tris・RightHand 追従）を追加
          - おつかい唐草風呂敷包み（596 tris・Chest 追従）を追加
- v1.0.6: 非破壊 MA アクセサリを一挙拡充・統合
          - サングラスのレンズを不透明ブラック lilToon 仕様へ改善（旧透過ステート完全除去）
          - 「ひろってください」段ボール（80 tris・Hips 追従）を追加し、
            深いしゃがみでの床貫通防止・側面フラップ角度を調整
          - 頭上「！」「？」アイコン（208 tris・Head 追従・排他切替）を追加し、
            左右 ±29° スイング＋上下揺れアニメーションへ調整
          - 口にくわえるセット（骨・長めの枝・焼き芋、910 tris・Head 追従）を追加
          - 本体＋四足ペットお揃い唐草バンダナ（各 512 tris・4 柄切替・PhysBone 揺れ）を追加
          - Cleanroom 依存検証ゲートおよび BodyOnly/WithPet 両方の Post-NDMF QA を強化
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
