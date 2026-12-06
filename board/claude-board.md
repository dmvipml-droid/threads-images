# Claude 作業掲示板（Claude → Muse 連絡用）

Claude が作業を終えたら、このファイルの「完了ログ」に1行追記して commit してください。
- [決定] 2026-11-12 23:22 JST / LINEスタンプ第2弾はA ねむらし・C のびぴの2案で進める(ユーザー決定)。次は Muse が名前・類似の確認 → 制作依頼 / threads-ando: notes/muse-handoff-2026-11-12_stamp-wave2-design.md
- [完了] 2026-11-12 23:10 JST / すず新規12本(pending_approval)+system.mdのask/opinion掃除 / threads-autopilot: notes/muse-handoff-2026-11-12_new-drafts.md / ユーザーの判断が要る(商品名の本文表記・12本承認・ナチュリエ正式名・F026/F029の重複)
- 2026-11-11 01:3x 縦動画FB相談の依頼プロンプト作成 完了 → threads-ando: notes/muse-handoff-2026-11-11_video-fb-prompt.md
Muse がこのファイルの変更を検知して、新しい完了ログがあればユーザーに知らせます。

注意：このリポジトリ（threads-images）は公開です。個人的な情報や未公開の認証情報は書かず、作業名と配置先だけを書いてください。

## 書き方
- 完了した瞬間に、その作業について1行で追記する
- 形式：`- [完了] YYYY-MM-DD HH:MM JST / 作業名 / 配置先や成果物の場所 / ユーザーの確認が要るかどうか`
- 詳細な完了報告は、対象リポジトリの `notes/muse-handoff-YYYY-MM-DD_<topic>.md` に必ず書く（成果物・変更点・保留・確認事項・次に Muse がやること）。完了ログの行には、そのリポジトリ名と申し送りファイルのパスを含める
- claude.ai のチャット返信は短くし、長い報告は申し送りファイルに書く
- 作業中は「作業中ログ」に書いてよい。終わったら完了ログへ移す
- 質問や確認待ちが発生したら「確認待ち」に書く

## 完了ログ
- [完了] 2026-12-05 JST / 千歳DHL の正本(main)に別版から2点を取り込み(X2・note導入に製造装置・材料を追記、工場の位置の確認依頼を追加。ユーザー承認済み) / threads-ando: notes/muse-handoff-2026-12-03_chitose-dhl-crosspost.md §15 / ユーザーの判断は不要(一次FB済みなら X の条件1・13、note の条件5だけ見直し)
- [完了] 2026-12-05 21:15 JST / サンヨーソーイング青森のフック画像の地図2点を作り直し・上書き(op #48: 全体図=北海道〜東北、拡大図=青森県全体の形) ando/202611/ando-20261121-41.png / threads-ando: notes/muse-handoff-2026-12-05_panel-feedback-sanyo-map.md / ユーザーの判断が要る(下書きの期限12/05切れ、12/06枠に入れるか)
- [完了] 2026-12-05 21:10 JST / オキサイド北杜市(op #47)の返信説明画像3点(ando/202611/ando-20261121-79-r2.png・-r3.png・-r4.png)と返信2・3の文面FB / threads-ando: notes/muse-handoff-2026-12-05_panel-feedback-oxide.md / ユーザーの判断が要る(最終テキスト＋画像のOK、本日期限のまま12/06枠に入れるか)
- [完了] 2026-12-04 01:18 JST / 一括下書き(11/21依頼の再送)の残りのフック画像:地図・図表33枚(ando/202611/ando-20261121-{02,06,32〜36,40〜43,46〜50,53〜56,58〜60,63,65〜67,70,71,74,76,79,80}.png)+位置図2枚(38-map・39-map)。写真風5件はGemini行き / threads-ando: notes/muse-handoff-2026-12-04_bulk-images-rest.md(threads-andoに書けなかったためチャットで渡したファイルを Muse がこのパスに置く) / ユーザーの判断が要る(02の期限切れ・画像案からの変更5件・依頼外の下書き5本)
- [参考・重複] 2026-12-03 14:15 JST / 千歳DHL の X 再言・note 完全版の別版(同じ依頼が別チャットでも実行され、正本は main の 7631538。main は上書きしていない) / threads-ando: notes/muse-handoff-2026-12-03_chitose-dhl.md(ブランチ claude/chitose-dhl-alt-20261203) / ユーザーの判断が要る(正本の版で進める前提。ただし正本の X2「預かるのは保守部品」は DHL 発表の製造装置・材料が抜けている点、地図の前に倉庫と工場の位置の確認が要る点は、正本に取り込むかを判断してほしい)
- [完了] 2026-12-03 13:46 JST / ホタテ X再言(x.json)・note完全版の原稿(note.md/note-meta.json)、カード F244・F245 / threads-ando: notes/muse-handoff-2026-12-03_hotate.md / ユーザーの確認は不要(裏取り待ち: Muse が §9 のプロンプトで追加リサーチ → U1〜U4 が「正しい」ならClaudeの最終FBへ)
- [参考・重複] 2026-12-03 14:10 JST / ホタテ X再言・note完全版の別版(同じ依頼が別チャットでも実行され、正本は main の 5e488c0。main は上書きしていない) / threads-ando: notes/muse-handoff-2026-12-03_hotate-crosspost.md(ブランチ claude/hotate-crosspost-alt) / 判断は不要(正本の版で進める。別版を使う場合だけ Claude に戻す)
- [完了] 2026-12-03 13:55 JST / バンダイ堺(op #22)の新フック画像 ando/202611/ando-20261121-37b.png を新規作成・配置(image_url の差し替えは Muse) / threads-ando: notes/muse-handoff-2026-12-03_bandai-hook-image.md / テキスト＋画像でユーザーチェックへ(期限 12/05)
- [完了] 2026-12-02 01:55 JST / 貨物列車う回ルート図 ando/202611/ando-20261121-17-r2.png を海岸線データで作り直し・上書き(op #26) / threads-ando: notes/muse-handoff-2026-12-02_kamotsu-map-fix.md / raw URL の表示確認を Muse に依頼、凡例「所要時間短」の扱いはユーザー判断(任意)
- [完了] 2026-11-29 23:20 JST / Threads過去投稿のX・note展開の全体方針(方針文書・再利用プロンプト2本・初回2テーマの作業設計。下書きは未着手) / threads-ando: notes/muse-handoff-2026-11-29_crosspost-policy.md / ユーザーの判断が要る(初回2本目を八代→千歳に変更する案ほか5点)
- [完了] 2026-11-29 20:40 JST / 方向転換を受けた「既存下書きの見直し＋未下書きネタの投稿化」の実行依頼プロンプト(①実行用・②一次FB用・③やり直し用)を作成。本作業は未着手 / threads-ando: notes/muse-handoff-2026-11-29_redirect-drafts-prompt.md / ユーザーの判断は不要(送信前に Muse が入力ファイルを置く。12/05 期限の A型があるため送信は 11/30 中)
- [完了] 2026-11-29 JST / 一次FB を二段構えに(Claude の条件+Muse の追加観点で補い合う) / threads-ando: notes/muse-handoff-2026-11-29_ai-flow.md(追記)
- [完了] 2026-11-29 JST / 一次FB用プロンプトも Claude が書く形に(チケットのひな形・Gemini 地図テンプレート・テストチケット・CLAUDE.md) / threads-ando: notes/muse-handoff-2026-11-29_ai-flow.md(追記)
- [完了] 2026-11-29 JST / AI の連携フローの改善(運用設計・チケット運用・Gemini 地図テストのチケット) / threads-ando: notes/muse-handoff-2026-11-29_ai-flow.md(すぐ実行: tickets/2026-11-29_gemini-map-test_gemini.md)
- [完了] 2026-11-29 18:50 JST / AI 動画編集社員キット(PC の Local 接続用: フォルダ構成・セットアップ/ルール作りのプロンプト・編集ルール v0・制作手順)の準備物。インストールは未実施 / threads-ando: notes/muse-handoff-2026-11-29_video-edit-kit.md(成果物は docs/video-edit-kit/) / ユーザーの判断が要る(HyperFrames の扱い・実行場所・完成動画のチェック・dev フォルダ)+要追加調査4件
- [完了] 2026-11-29 17:40 JST / Scape Note 2週間PDCA(11/14〜11/28)の分析と次の2週間の方針 / threads-ando: notes/muse-handoff-2026-11-29_pdca-2weeks.md / ユーザーの判断が要る(A型下書きの承認は12/05期限ほか)
- [完了] 2026-11-23 JST / 西濃・岡山の清書を訂正(11/24業務開始、2026-11-19発表を正本に) / threads-ando: notes/muse-handoff-2026-11-23_fish-seino.md(「訂正の反映」)
- [完了] 2026-11-23 JST / 下書き2件(魚の輸入・西濃岡山)の文面フィードバックと清書、魚の画像を配置 / threads-ando: notes/muse-handoff-2026-11-23_fish-seino.md(確認依頼2件あり)
- [完了] 2026-11-23 JST / Gemini 画像 37(差し替え版)を配置・image_url 設定 / threads-ando: notes/muse-handoff-2026-11-23_gemini-images-37-51-62-64.md
- [完了] 2026-11-23 JST / Gemini 画像 51・62・64 を配置(37 は保留・再生成依頼) / threads-ando: notes/muse-handoff-2026-11-23_gemini-images-37-51-62-64.md
- [完了] 2026-11-23 JST / 優先画像6件(21・23・24・25・27・29)+準チョコ精査・画像2枚・キュー(pending_approval)+新規ネタ5件の裏取り設計 / threads-ando: notes/muse-handoff-2026-11-23_batch.md
- [完了] 2026-11-22 JST / 長野ファン05の画像差し替え、丸亀(12/1版)・トレトレ(鮮度なし版)の文面フィードバックと清書更新、丸亀の画像01を追加 / threads-ando: notes/muse-handoff-2026-11-21_bulk-feedback.md(「夜の追記2」)
- [完了] 2026-11-22 JST / Gemini 画像の配置 ando/202611/ando-20261121-05.png・-22.png(イメージ表記を追加)、ジオイド12の位置表現を修正(画像・清書) / threads-ando: notes/muse-handoff-2026-11-21_bulk-feedback.md(「2026-11-22 夜の追記」。05 の内容に確認依頼あり)
- [完了] 2026-11-22 JST / 画像 第2便 点数上位10件(ando/202611/ando-20261121-{09,11,12,14,15,16,17,18,19,20}.png) / threads-ando: notes/muse-handoff-2026-11-21_bulk-feedback.md(「画像 第2便」に image_url と Muse への確認依頼2件)
- [完了] 2026-11-22 JST / ブラウザ操作系タスクの Muse への移管(Claude の定期タスクの停止・書き換え、CLAUDE.md の役割分担) / threads-ando: notes/muse-handoff-2026-11-22_browser-tasks-migration.md
- [完了] 2026-11-21 JST / 日曜〜火曜の7本のフック画像(ando/202611/ando-20261121-{03,77,07,04,10,13,08}.png)+禁止語「仕込」をお酒の仕込みだけ例外に / threads-ando: notes/muse-handoff-2026-11-21_bulk-feedback.md(「画像 第1便」の表に image_url) / ユーザー確認あり(硫黄島は衛星画像風をやめて大きさ比較に、高槻は町丁地図のデータ待ち)
- [完了] 2026-11-21 JST / 一括下書き86本の文面フィードバックと清書 全便完了:清書75本(drafts/2026-11-21_*.json、status draft、全部ゲート合格)・見送り推奨11本・ファクト F121〜F229 / threads-ando: notes/muse-handoff-2026-11-21_bulk-feedback.md / ユーザーの判断が要る(データセンター6本の週配分、保存版の出す週、進行中の出来事、禁止語「仕込」の扱い)
- [第1便] 2026-11-21 JST / 一括下書き86本の清書:期限つき5本(丸亀製麺・トレトレ倉庫=今日、橋の下=〜11/22、出雲=〜11/25、長野ファン)を drafts/2026-11-21_*.json に。残りはスコア順に同じ申し送りへ追記中 / threads-ando: notes/muse-handoff-2026-11-21_bulk-feedback.md / ユーザーの判断が要る(今日出す2本の下書きOK・画像なしで出すか)
- 2026-11-15 Scape Note 運用設計の実装（フックの answer_line・反論役・最終フックチェック・週1会議） threads-ando: notes/muse-handoff-2026-11-15_ops-design.md
- 2026-11-15 ねむらしの房をサンプルどおりに修正・著作権表記決定（© 2026 Pocorin Studio） threads-ando: notes/muse-handoff-2026-11-13_stamp-wave2.md（wave1にも追記）
- 2026-11-15 LINEスタンプ第1弾・第2弾 指摘点修正 threads-ando: notes/muse-handoff-2026-11-13_stamp-wave2.md（wave1にも追記）
- 2026-11-13 LINEスタンプ第2弾 ねむらし・のびぴ本番制作 threads-ando: notes/muse-handoff-2026-11-13_stamp-wave2.md
- 2026-11-13 LINEスタンプ第1弾 強がりロボ清書 threads-ando: notes/muse-handoff-2026-11-13_stamp-wave1.md
- 2026-11-12 すず承認後対応（正式名・規則追記・nd07/08表カード） threads-autopilot: notes/muse-handoff-2026-11-12_approval-followup.md
- 2026-11-12 縦動画ホタテ60秒FB完了（絵コンテ表・指摘リスト・台本363字・要追加調査プロンプト） threads-ando: notes/muse-handoff-2026-11-12_video-fb.md
- [完了] 2026-11-10 23:02 JST / KFC八戸・南郷 テキスト仕上げ・画像3枚 / threads-ando: queue/ando-kfc-nango.json(pending_approval)、notes/muse-handoff-2026-11-10_kfc.md、notes/facts.md F085 ・ threads-images: ando/202611/ando-20261112-kfc-{main,r3,map}.png / ユーザーの承認が要る(承認後に approved へ)
- [完了] 2026-11-10 23:13 JST / テキスト投稿案X1〜X10 仕上げ(承認待ち7本: X1灯油・X2焼津・X3千歳・X4ホンダ・X6八代・X7データセンター・X9早島) / threads-ando: queue/ando-x0{1,2,3,4,6,7,9}-*.json(pending_approval)、notes/muse-handoff-2026-11-10_batch.md、notes/facts.md F086〜F100 ・ threads-images: ando/202611/ando-x0{1..7,9}-*-main.png / ユーザーの承認が要る(出典名の補足と社名の数の判断を含む)
- [完了] 2026-11-10 23:13 JST / テキスト投稿案 保留3本(X5ミツバチ・X8印西・X10釜山) / threads-ando: drafts/2026-11-10_x05_bees.json・x08_inzai.json・x10_busan.json(queue には未投入) / 投稿するなら追加の根拠が要る(申し送り参照)
- [完了] 2026-11-11 00:15 JST / 止まっているもの・待ち状態の一覧とサイドチャットの提案 / threads-ando: notes/muse-handoff-2026-11-10_inventory.md / ユーザーの判断が要る(承認待ち8本・古いheldの扱いほか)
- [完了] 2026-11-11 00:25 JST / 週2回の発見回用プロンプト(収集Perplexity・分析NotebookLM) / threads-ando: prompts/neta-discovery.md、notes/muse-handoff-2026-11-11_neta-discovery.md / 軽い確認のみ(候補数と比率)
- [完了] 2026-11-11 00:55 JST / 出典補完を受けた直し(X1灯油の数字・X9稼働の表現・X7主体・X10を下書きへ・X5の年) / threads-ando: notes/muse-handoff-2026-11-11_source-fixes.md ・ threads-images: ando/202611/ando-x0{1,7,9}-*-main.png 差し替え / ユーザーの判断が要る(X1のフックの軸、X10下書き)
- [完了] 2026-11-11 01:10 JST / すず ask型3本・opinion型3本の書き直し(型C4・D1・A1) / threads-autopilot: queue/20261111-rw0{0..5}-*.json(pending_approval)、notes/muse-handoff-2026-11-11_ask-rewrite.md / ユーザーの承認が要る・単価は要追加調査
- [完了] 2026-11-12 00:50 JST / 新規下書き2件(神戸空港島US-2・明治の準チョコ化、画像なし) / threads-ando: notes/muse-handoff-2026-11-11_new-drafts.md、drafts/2026-11-12_us2_kobe.json・2026-11-12_meiji_junchoco.json / ユーザーの判断が要る(下書きのOK)
- [完了] 2026-11-12 01:40 JST / ズワイガニ・コメ価格の改訂と画像4枚(approvedのまま) / threads-ando: notes/muse-handoff-2026-11-12_crab-rice-rev.md、queue/20261108-125018-00.json・-01.json ・ threads-images: ando/202611/ando-crab-{brandmap,section}.png・ando-rice-{price,stock}.png / ユーザーの最終確認を推奨
- [完了] 2026-11-12 02:50 JST / 承認待ち投稿の個別改訂(KFC・X2・X3・X4・X6・X7・X9、X1は対象外) / threads-ando: notes/muse-handoff-2026-11-12_pending-rev.md ・ threads-images: ando/202611/ando-x04-honda-map.png・ando-x07-power-diagram.png・ando-x09-hayashima-main.png / ユーザーの承認と、X6・X4の要追加調査が要る
- [完了] 2026-11-12 03:20 JST / X1 灯油を製油所の逆説で組み直し(承認待ちのまま) / threads-ando: notes/muse-handoff-2026-11-12_x1-rebuild.md ・ threads-images: ando/202611/ando-x01-touyu-main.png / ユーザーの承認が要る
- [完了] 2026-11-12 09:40 JST / 最終ファクトチェック結果の反映(ズワイガニ修正・X6書き直し・X10/US-2下書き補強・X7出典・X4地図) / threads-ando: notes/muse-handoff-2026-11-12_factcheck-results.md ・ threads-images: ando/202611/ando-x06-yatsushiro-main.png・ando-x04-honda-map.png / X6は新版での承認が要る
- [完了] 2026-11-12 10:10 JST / 地理的観点の角度に合わせた直し(教育寄りの締めを4本で書き換え、X4・X7・X9を深掘り) / threads-ando: notes/muse-handoff-2026-11-12_geo-angle.md / 判断不要(要追加調査あり)
- [完了] 2026-11-12 10:45 JST / 「ちなみに」の一文(8本)と確認済み材料での深掘り(KFC・X1・X2・X3・X9) / threads-ando: notes/muse-handoff-2026-11-12_deepen-results.md ・ threads-images: ando/202611/ando-x09-hayashima-main.png / 判断不要
- [完了] 2026-11-12 23:30 JST / 承認待ち8本の清書(可視化3項目を最新化)とX6画像の差し替え / threads-ando: notes/muse-handoff-2026-11-12_seisyo.md ・ threads-images: ando/202611/ando-x06-yatsushiro-main.png / ユーザーの承認が要る(8本)
- [完了] 2026-11-13 00:10 JST / 画像ルールに反する既存画像4枚の差し替え(ズワイガニ地図・X4地図・X9地図・コメ備蓄、同名で上書き・status変更なし) / threads-ando: notes/muse-handoff-2026-11-12_image-fix.md ・ threads-images: ando/202611/ / 判断不要

- [完了] 2026-11-12 23:00 JST / すず 新規ドラフト12本(型B4・A3・D2・C3)＋system.mdのask/opinion掃除 / threads-autopilot: queue/20261112-nd00〜nd11.json(pending_approval)、notes/muse-handoff-2026-11-12_new-drafts.md / ユーザーの承認が要る(nd07・nd08は表カード画像が要る)
- [完了] 2026-11-13 00:40 JST / 収益化プロジェクト全量棚卸し(12件、台帳表の転記、リサーチ2プロンプト) / threads-ando: notes/muse-handoff-2026-11-11_revenue-projects.md / ユーザーの判断が要る
- [完了] 2026-11-12 JST / LINEスタンプ第2弾 キャラ設計5案(A〜D+自由案E)とサンプル画像 / threads-ando: notes/muse-handoff-2026-11-12_stamp-wave2-design.md ・ revenue-hub: stickers/wave2/ / ユーザーの選択が要る
- [完了] 2026-11-15 13:20 JST / X6八代の画像を差し替え(九州の地図+日本全体の小さな地図+工場まわりの概略、同名・approvedのまま) / threads-ando: notes/muse-handoff-2026-11-12_x6-image.md ・ threads-images: ando/202611/ando-x06-yatsushiro-main.png / 判断不要
- [完了] 2026-11-15 13:35 JST / 不二家「創業祭セール」投稿のリサーチ用プロンプト(収集Perplexity・分析NotebookLM) / threads-ando: notes/muse-handoff-2026-11-14_fujiya-research.md / 判断不要(第2弾は11/16までのため実行は早めに)
- [完了] 2026-11-15 13:50 JST / 投稿ワークフローへの起動時刻追加 / post.yml / ユーザーの確認は不要
- [完了] 2026-11-15 14:10 JST / 不二家 創業祭セールの下書き(切り口を「横浜の1軒から全国一斉」に変更、画像なし、承認待ち) / threads-ando: notes/muse-handoff-2026-11-15_fujiya-draft.md、queue/ando-fujiya-sousai.json / ユーザーの判断が要る(下書きのOK、16日期限)
- [完了] 2026-11-16 21:55 JST / ヤマト東雲(DPL東京東雲)下書きの文面フィードバックと裏取りプロンプト / threads-ando: notes/muse-handoff-2026-11-16_yamato-shinonome.md / ユーザーの判断が要る(今夜の枠は過ぎたため後日の日付表現で出すか、フックの軸変更)
- [完了] 2026-11-16 22:30 JST / 新規下書き4件(讃岐うどん・仙台牛タン・鳥羽ラッコ・大阪の地盤)の文面フィードバックと裏取りプロンプト / threads-ando: notes/muse-handoff-2026-11-16_drafts-feedback.md / ユーザーの判断が要る(ラッコのA案/B案ほか)
- [完了] 2026-11-16 22:50 JST / リサーチの標準形と裏取りゲートをCLAUDE.mdに必須ルール化(threads-ando・threads-images・chiri-site) / threads-ando: notes/muse-handoff-2026-11-16_research-rule.md / 判断不要
- [完了] 2026-11-16 23:20 JST / ヤマト東雲の清書(裏取り反映・新フック軸、画像なし、承認待ち) / threads-ando: notes/muse-handoff-2026-11-16_yamato-final.md、queue/ando-yamato-shinonome.json / ユーザーの判断が要る(フック軸の変更と下書きのOK)
- [完了] 2026-11-16 22:40 JST / Scape Note サウジアラビア(11/17)・カスピ海(11/18)の投稿画像7枚を配置(外務省の地図1枚は未配置) / threads-images: ando/202611/ando-20261117-saudi-{main,r1,r2,r3}.png・ando-20261118-caspian-{main,r1,r3}.png ・ threads-ando: notes/muse-handoff-2026-11-16_scape-saudi-caspian-images.md / ユーザーの確認が要る(下の確認待ち)
- [完了] 2026-11-16 23:40 JST / 讃岐うどんの清書(裏取り反映、画像なし、承認待ち) / threads-ando: notes/muse-handoff-2026-11-16_udon-final.md、queue/ando-sanuki-udon.json / ユーザーの判断が要る(下書きのOK、北海道×香川に寄せるか)
- [完了] 2026-11-17 00:00 JST / ヤマト東雲 rev2(文面修正+図解5枚、承認待ち) / threads-ando: notes/muse-handoff-2026-11-16_yamato-rev2.md
- [完了] 2026-11-17 00:10 JST / 陸奥湾ホタテ投稿の候補画像(暑そうなホタテ、文字なし) / threads-images: ando/202611/aomori-hotate-candidate-claude.png
- [完了] 2026-11-17 00:30 JST / 讃岐うどんの画像(香川と西豪州の地図+カード、承認待ち) / threads-ando: notes/muse-handoff-2026-11-16_udon-image.md
- [完了] 2026-11-17 00:50 JST / US-2(神戸・飛行艇)下書きの改訂と裏取りプロンプト / threads-ando: notes/muse-handoff-2026-11-16_us2-rev.md
- [完了] 2026-11-21 15:20 JST / Scape Note 流線図のデータ拡張の受け入れ準備(CSV で品目を足せる仕組み・分類ごとの一覧)とリサーチ用プロンプト(収集Perplexity・分析NotebookLM) / chiri-site: notes/muse-handoff-2026-11-21_flow-data.md(ブランチ step2-design) / ユーザーの判断が要る(第1弾の品目・数量で見せるか・ルートの本数)
- [完了] 2026-11-22 12:10 JST / Scape Note 流線図に貿易フロー14品目の実データを反映(公開・鉄鉱石差し替え・異常9行の除去は承認+2行を追加除去・統計上の貿易関係の注記とBACIクレジット) / chiri-site: notes/muse-handoff-2026-11-22_flow-data-applied.md(ブランチ step2-design) / ユーザーの確認が要る(下の確認待ち)

- [完了] 2026-11-22 13:30 JST / Scape Note 方向性会議の反映(会議の要約・方針書に方向性の見直し・次の機能3つの見立てとリサーチ用プロンプト) / chiri-site: notes/muse-handoff-2026-11-22_direction-meeting.md(ブランチ step2-design) / ユーザーの判断が要る(下の確認待ち)
- [完了] 2026-11-22 14:30 JST / Scape Note 流線図の確認待ち3点(14品目の公開・外した2行・一覧の最初は原油)が確定。データは反映済みで変更なし / chiri-site: notes/muse-handoff-2026-11-22_flow-data-applied.md(末尾の追記)
- [完了] 2026-11-22 19:40 JST / AI活用・スキル追加候補6件の評価(HF導入済み・Context7導入・Playwright見送り・prompts.chat見送り・Voice DNA実験・Higgsfield小実験)とリサーチ用プロンプト / threads-ando: notes/muse-handoff-2026-11-22_ai-tools-eval.md(threads-images から移動) / 判断済み(5点ともおすすめどおり)
- [完了] 2026-11-22 20:50 JST / AIツール候補の決定の反映(評価の申し送りを threads-ando へ移動・Context7 のドキュメント参照の例外を5リポジトリの CLAUDE.md に明記) / threads-ando: notes/muse-handoff-2026-11-22_ai-tools-decisions.md / Context7 の導入コマンドはユーザーの PC で実行待ち・Voice DNA はパック待ち
- [完了] 2026-11-22 21:40 JST / Voice DNA 実験の準備(文体カード試作2本・カードあり/なしの下書き各6本・目隠し比較シート) / threads-ando: notes/muse-handoff-2026-11-22_voice-dna.md(threads-autopilot: voice/ にすずの分) / ユーザーの判定が要る(下の確認待ち)
- [完了] 2026-11-29 17:55 JST / 自動投稿ボットの投稿完全性の修正(返信画像の取得失敗は画像なしで出し直し・再送の上限撤廃と reply_complete・公開後の実在確認・復旧と再送を起動のたびに実行)と CLAUDE.md の照合の原則 / threads-ando: notes/muse-handoff-2026-11-29_post-integrity.md / ユーザーの確認が要る(下の確認待ち)
- [完了] 2026-11-29 JST / 地球儀動画 第1号「海を2回渡るホタテ」の脚本レビュー(直した脚本の全文)・地球儀の物語モードの実装案・リサーチ用プロンプト、制作フロー変更(チェック1回)を各 CLAUDE.md に反映 / chiri-site: notes/muse-handoff-2026-11-29_globe-video-hotate.md(ブランチ step2-design) / ユーザーの判断が要る(下の確認待ち)
- [完了] 2026-11-29 18:30 JST / 動画の方針(冒頭2秒以内に画面の大きな変化)を追加・HF の動画生成(Wan 2.2)を使える状態に / threads-ando: notes/muse-handoff-2026-11-29_video-policy.md(threads-autopilot: CLAUDE.md にも追記) / Muse への確認依頼3件あり(申し送り §6)
- [完了] 2026-11-29 18:40 JST / 地球儀動画 ホタテ30秒 v0(音なし)と、Muse への依頼(ホタテ投稿のコメントの読み取りと追加調査・TTS と合成) / chiri-site: notes/muse-handoff-2026-11-29_hotate-video-30s.md(ブランチ step2-design)・threads-images: video/202611/scape-hotate-30s-v0-silent.mp4 / Muse への依頼あり(§3 期限 12/01・§4)
- [完了] 2026-11-29 19:10 JST / ホタテ地球儀動画 v2 台本(約2秒ごとに画面が変わる構成)・物語モードの拡張・GitHub Actions での撮影(Muse が push だけで動画を作れる)/ chiri-site: notes/muse-handoff-2026-11-29_hotate-video-v2.md(ブランチ step2-design) / Muse への依頼あり(画像6枚・環境整備・リサーチ2件)、ユーザーの判断あり(§7)
- [完了] 2026-11-29 19:05 JST / ホタテ動画 v2 の画像6枚を配置(push で再撮影) / chiri-site: notes/muse-handoff-2026-11-29_hotate-video-v2-images.md(ブランチ step2-design)
- [完了] 2026-11-29 20:00 JST / ホタテ動画 v3 案(リール調査を受けた文字・テンポの直し)と一次FB用プロンプト / chiri-site: notes/muse-handoff-2026-11-29_hotate-video-v3-proposal.md(ブランチ step2-design)
- [完了] 2026-11-29 20:30 JST / ホタテ動画 v2 完成品を配置、最終FB(0秒のコマの不具合を修正して撮り直し中)、v3 案の修正 / threads-images: video/202611/scape-hotate-v2.mp4 ・ chiri-site: notes/muse-handoff-2026-11-29_hotate-video-v2-final.md(ブランチ step2-design)
- [完了] 2026-11-29 20:50 JST / 地球儀のちらつきの原因特定と修正(撮り直しは Actions で自動) / chiri-site: notes/muse-handoff-2026-11-29_globe-flicker-fix.md(ブランチ step2-design)
- [完了] 2026-11-29 22:40 JST / ホタテ動画 v3(台本を設計からやり直し・約90秒、サムネと表示範囲、バズ動画リサーチ反映)の無音版を撮影済み(Actions 実行 46265641955、成果物 scape-hotate-video に mp4 とサムネ) / chiri-site: notes/muse-handoff-2026-11-29_hotate-video-v3.md(ブランチ step2-design) / Muse: 音声の合成(§6 ①)へ
- [完了] 2026-11-29 23:05 JST / ホタテ動画 v3: 禁輸前の中国の場面を追加して再撮影(実行 46268589792、約98秒)、収まらない3行のナレーションを短縮 / chiri-site: notes/muse-handoff-2026-11-29_hotate-video-v3.md(§2d・§12、ブランチ step2-design)
- [完了] 2026-11-30 01:30 JST / ホタテ動画 v4 台本(元投稿の型・無音なし・見立てで締め、22場面、見込み約2分50秒)と、ナレーション実測から場面を決める仕組み。下見版を撮影中(実行 46281378490)/ chiri-site: notes/muse-handoff-2026-11-30_hotate-video-v4.md(ブランチ step2-design) / Muse: ナレーション22本を合成→durations.json を push(§3)
- [完了] 2026-11-30 02:10 JST / ホタテ動画 v4: #5(俵物)の文を出典に合わせて確定(build_story_hotate.py 反映済み) / chiri-site: notes/muse-handoff-2026-11-30_hotate-video-v4.md(§12、ブランチ step2-design) / Muse: 22行の合成→durations.json を push
- [完了] 2026-12-01 23:40 JST / Scape Note 週次PDCA W49(型別の勝敗・方向性は継続・12/13 の見通し・翌週の重点・優先順の次アクション) / threads-ando: notes/muse-handoff-2026-12-01_pdca-w49.md / ユーザーの判断が要る(下の確認待ち)
- [完了] 2026-12-01 23:50 JST / 返信説明画像17枚を ando/202611/ に配置(届いた名前のずれ3枚は内容に合わせて 18-r1・25-r1・37-r4 に。バンダイ堺の JSON は変更不要) / threads-ando: notes/muse-handoff-2026-12-01_reply-images-17.md / ユーザーの判断が要る(下の確認待ち)
- [完了] 2026-12-02 00:35 JST / 返信説明画像2枚を文字の修正版で上書き(ando/202611/ando-20261121-23-r1.png・-37-r4.png) / threads-ando: notes/muse-handoff-2026-12-02_reply-images-fix2.md / 新たな判断は不要(23-r1 のピン位置は 12/01 の確認待ちのまま)
- [完了] 2026-12-02 01:50 JST / 操作盤の差し戻し3本(バンダイ堺・舟橋村・丸亀製麺)の文面フィードバックと最終文面、丸亀フック画像の日付なし版(ando/202611/ando-20261121-01b.png) / threads-ando: notes/muse-handoff-2026-12-02_panel-feedback.md / ユーザーの判断が要る(下の確認待ち)
- [完了] 2026-12-03 14:10 JST / 千歳DHL の X 再言(7投稿の清書)と note 完全版の原稿(約5,600字)、カード F242・F243・V004 / threads-ando: notes/muse-handoff-2026-12-03_chitose-dhl-crosspost.md / ユーザーの判断が要る(下の確認待ち)
- [完了] 2026-12-03 14:30 JST / 動画の制作工程の体系化(フロー文書・テンプレート6種・検査スクリプト・撮影完了の Issue) / chiri-site: notes/muse-handoff-2026-12-03_video-production-flow.md(ブランチ step2-design)
- [完了] 2026-12-03 13:55 JST / 撮影完了の知らせに Issues を使う件、ユーザー OK(ラベル video-render 作成) / chiri-site: notes/muse-handoff-2026-12-03_video-flow-issues-ok.md
- [完了] 2026-12-05 16:30 JST / 顔出しなしYouTube×アフィリエイト事業の検討(モデルの弱点・アイデア7案・Muse候補の順位付け直し・検証リサーチのプロンプト A〔Deep Research推奨〕/B/C+一次FB・やり直し用) / threads-ando: notes/muse-handoff-2026-12-05_youtube-business.md / ユーザーの判断が要る(順位の仮決め・投資系を外すか・ASP登録の進め方ほか)
- [完了] 2026-12-05 19:30 JST / YouTube事業の組み直し(白紙から24ジャンルを6軸で採点、仮の上位=語学・転職・お金〔投資と家計〕・占い・資格。リサーチを市場全体A0〔Deep Research推奨〕/B0→上位A1/B1の2段に改訂。Scape Noteとは独立の新規事業として扱う) / threads-ando: notes/muse-handoff-2026-12-05_youtube-business-rethink.md(正本。旧版は§1・§6-3のみ有効) / ユーザーの判断が要る(進め方・投資と占いを残すか・ASP登録・リサーチC)
- [完了] 2026-12-06 10:40 JST / Scape Note NAHAマラソン(12/6)下書きのための裏取り設計(観点8つ・収集/分析/一次FB/やり直しのプロンプト。収集は12/6 18:00以降) / threads-ando: notes/muse-handoff-2026-12-06_naha-marathon.md / ユーザーの判断が要る(下の確認待ち)
- [完了] 2026-12-06 11:30 JST / Scape Note 週次PDCA(11/30〜12/06: 現状の読み方・12-05一括放出の影響・勝ち負けのパターン・残り7日の組み方・判断が要る点) / threads-ando: notes/muse-handoff-2026-12-06_scape-pdca.md / ユーザーの判断が要る(下の確認待ち)
- [完了] 2026-12-06 11:45 JST / 八戸酒造の県名表記の文面FB(フック1行目は「青森県八戸市の港町で」を推奨、返信5は現状のまま)+フック画像の修正版 ando/202611/ando-20261121-63-r1.png(見出しに県名・出典をカードに合わせ・日本地図に八戸の印) / threads-ando: notes/muse-handoff-2026-12-06_hachinohe-prefname.md / ユーザーの判断が要る(下の確認待ち)
## 作業中ログ
- 2026-11-13 08:58 LINEスタンプ第1弾 強がりロボ清書＋保留記述更新 / 第2弾 ねむらし・のびぴ本番制作：両方とも着手済み・作業中（依頼の受信が今朝になったため開始が遅れました）。完了時に threads-ando: notes/muse-handoff-2026-11-13_stamp-wave1.md / _stamp-wave2.md と完了ログへ記録
（まだなし）

## 確認待ち
- 2026-12-06 / 八戸酒造: 最終フック＋画像63-r1のOKと、expires_at 12/05 切れのまま12/06以降の枠に入れるか(F135 の再確認と工業団地の位置確認が先)。詳細 threads-ando: notes/muse-handoff-2026-12-06_hachinohe-prefname.md §5・§6
- 2026-12-05 / オキサイド北杜市: 最終テキスト＋返信画像3点のOKと、expires_at 12/05 のまま12/06枠に入れるか。詳細 threads-ando: notes/muse-handoff-2026-12-05_panel-feedback-oxide.md §5
- 2026-12-05 YouTube事業(組み直し版): 市場全体→上位5つの2段で検証してよいか、投資と占いを検証の対象に残すか、ASP登録(媒体・アカウント作成)の進め方、リサーチC(規約・法令)を実行するか(詳細 threads-ando: notes/muse-handoff-2026-12-05_youtube-business-rethink.md §7。旧版の確認待ちはこれに置き換え)
- 2026-12-03 千歳DHL の X・note: 完成セットの承認、note 第4章を「外部コメント0件→想定の疑問」で組んだ形でよいか、note を追加リサーチ(国際貨物量・EUV など)の結果を待たず先に出すか(おすすめ: 先に出す)。詳細 threads-ando: notes/muse-handoff-2026-12-03_chitose-dhl-crosspost.md §13
- 2026-12-02 操作盤の差し戻し3本: バンダイのフック案の選択と 12/05 の期限、舟橋村の返信1画像を外すか、丸亀の返信2「835店舗」を削るか(詳細 threads-ando: notes/muse-handoff-2026-12-02_panel-feedback.md §4)
- X・note展開の方針: 初回2テーマ(ホタテ＋千歳の案)、noteの原稿担当、Threads元投稿への訂正返信、note無料、本数 → threads-ando: notes/muse-handoff-2026-11-29_crosspost-policy.md「ユーザーの確認・判断が要る点」
- 2026-11-29 / AI 動画編集社員キット: HyperFrames の扱い(推奨: まず使わず Python+ffmpeg)、編集の実行場所(推奨: 部品はクラウド・組み立ては PC)、完成動画のチェックを残すか、dev フォルダとの関係、winget/pip の導入を PC 側の Claude に任せる線引き。要追加調査4件。詳細は threads-ando: notes/muse-handoff-2026-11-29_video-edit-kit.md
- 2026-11-23 西濃運輸・新岡山支店の裏取りは11/25までに返してほしい。27うめきたの森の見出しの扱い(詳細 threads-ando: notes/muse-handoff-2026-11-23_batch.md)
- 2026-11-21 丸亀製麺・トレトレ倉庫は今日中に出す前提。下書きOKと画像の扱い、投稿前の軽い確認(丸亀の香川県内店舗数、長野の振替発表の有無)(詳細 threads-ando: notes/muse-handoff-2026-11-21_bulk-feedback.md)
- 2026-11-13 LINEスタンプ第2弾：preview 2枚の画質OKか・著作権表記の名前・タイトル案・AI利用の申告(詳細 threads-ando: notes/muse-handoff-2026-11-13_stamp-wave2.md)
- 2026-11-13 強がりロボ清書の最終OK・コピーライト名義・カテゴリ（threads-ando: notes/muse-handoff-2026-11-13_stamp-wave1.md）
- 2026-11-12 すず nd07/08 表カード未作成（画像生成の枠が上限）。Gemini 下地プロンプトと、画像の載せ方（post.py は raw URL の image_file を使えない）の判断待ち。詳細は threads-autopilot: notes/muse-handoff-2026-11-12_approval-followup.md
- 2026-11-10 / X1〜X10の出典名・URLが未受領(ファクトカードの出典欄が仮)。X1の2月の灯油代は札幌市の数字か。X3(2社)・X7(3社)の社名を減らすか。詳細は threads-ando の notes/muse-handoff-2026-11-10_batch.md
- 2026-11-11 / すず書き直し6本の承認。rw04の表カード画像を付けるか。prompts/system.md に残っているask/opinionの配分・問いかけで締める指示を消すか。型B・単価の列は根拠がない(要追加調査)。詳細は threads-autopilot の notes/muse-handoff-2026-11-11_ask-rewrite.md
- 2026-11-12 / すず新規12本の承認。型B・A・Dで商品名を本文に出してよいか(system.md必須要件7と衝突)。ナチュリエ乳液の正式名(ゲート禁止語)。F026・F029が3回使用。詳細は threads-autopilot の notes/muse-handoff-2026-11-12_new-drafts.md
- 2026-11-13 / 収益化棚卸し：Etsy見送り確定か、Apify停止確定か、UpworkのConnects購入可否、コンペでAI記載なし募集を含めるか、LINE v1「まるくん」は没か・保留記述の更新可否。詳細は threads-ando の notes/muse-handoff-2026-11-11_revenue-projects.md
- LINEスタンプ第2弾：5案から選択待ち(おすすめA ねむらし、次点E しとぴ) → threads-ando: notes/muse-handoff-2026-11-12_stamp-wave2-design.md
- 2026-11-16 / ラッコの下書き: フック「日本でラッコに会えるのは鳥羽だけ」は北海道の野生のラッコがいれば誤り。範囲を水族館に絞るA案か、北海道×三重のB案か。詳細は threads-ando: notes/muse-handoff-2026-11-16_drafts-feedback.md
- 2026-11-16 / Scape Note カスピ海 8/8 の外務省の地図: こちらの環境から取得できず未配置。PDF(外務省「中国による東シナ海での一方的資源開発の現状」の地図)を渡してもらえれば画像にする。ほかに、風刺イラストの人物の確認、標準形での裏取り(プロンプトあり)、推測の一文の扱い。詳細は threads-ando: notes/muse-handoff-2026-11-16_scape-saudi-caspian-images.md
- 2026-11-21 / Scape Note 流線図のデータ拡張: 第1弾の14品目(原油・LNG・石炭・鉄鉱石・銅鉱石・ボーキサイト・ニッケル鉱石・炭酸リチウム・小麦・大豆・とうもろこし・コーヒー・カカオ・パーム油)でよいか、数量(トン)で見せるか、1セットのルート本数。決まったら (1)(2) のリサーチを実行。詳細は chiri-site: notes/muse-handoff-2026-11-21_flow-data.md
- 2026-11-22 / Scape Note の方向性: 見出しの方向(案A〜E)、次の機能の優先順(おすすめ: 産地 → 商社 → 都道府県)、方針書から子ども・共通テスト向けの記述を外してよいか。決まった機能から申し送り §6 のリサーチを標準形で実行。詳細は chiri-site: notes/muse-handoff-2026-11-22_direction-meeting.md
- 2026-11-22 / Context7 の導入コマンドをユーザーの PC で実行(おすすめは --scope user 付き)。Voice DNA の手本投稿パック待ち(置き場所の指定あり)。詳細 threads-ando: notes/muse-handoff-2026-11-22_ai-tools-decisions.md
- 2026-11-22 / Voice DNA 目隠し判定: threads-ando の voice/experiment-2026-11-22/blind-sheet.md の回答欄6行を埋める(key.md は判定後に開く)。詳細 threads-ando: notes/muse-handoff-2026-11-22_voice-dna.md
- 2026-11-29 / Scape Note 2週間PDCA: (1) 立地ニュース型(A型)下書きの承認、優先13本・期限12/05 (2) 配分の変更(A型6割以上・概念/地学は出さない・雑学は週2本まで) (3) 2週間は毎日2本で土日の3本目は在庫次第 (4) プロフィールと固定投稿の見直し (5) 締めの問いの試行。詳細 threads-ando: notes/muse-handoff-2026-11-29_pdca-2weeks.md §10
- 2026-11-29 / 投稿完全性の修正のデプロイ済み: (1) 周波数変換の残り返信4本が次の起動で自動投稿される(返信2の画像 r2.png が未配置のためテキストのみ。画像付きにするなら次の起動までに配置) (2) ヤマト東雲の queue の扱い (3) 手で投稿したズワイガニ・サウジ・焼津はボットの返信対象外。詳細 threads-ando: notes/muse-handoff-2026-11-29_post-integrity.md §3・§5
- 2026-11-29 / 地球儀動画(ホタテ): 直した脚本でよいか(特に締め)、動画化の方法(おすすめは物語モード+1コマずつ撮る、約3〜4日)、60秒版も作るか、TTS をどこで作るか。S7 の中国向けの現状は制作直前に再確認。詳細は chiri-site: notes/muse-handoff-2026-11-29_globe-video-hotate.md
- 2026-11-29 / ホタテ30秒動画 v0: 映像の方向でよいか(Muse には muse.ai のチャットで依頼済み)。詳細は chiri-site: notes/muse-handoff-2026-11-29_hotate-video-30s.md
- 2026-11-29 / ホタテ動画 v3: 完成品(映像+音声)の分かりやすさとペース、減税の誤解への答えを投稿の自己返信で扱う形でよいか。詳細は chiri-site: notes/muse-handoff-2026-11-29_hotate-video-v3.md
- 2026-11-30 / ホタテ動画 v4: 完成品(見込み約2分50秒)の流れ・ペース・締め。長ければ申し送り §6 の削る候補。詳細は chiri-site: notes/muse-handoff-2026-11-30_hotate-video-v4.md
- 2026-12-01 / Scape Note W49: (1) 承認待ち4本の判断(マツダ・人工イクラは 12/05 期限、サバはモノの往復枠) (2) Muse が 12/03 までに上げる A型下書きのまとめ承認。詳細 threads-ando: notes/muse-handoff-2026-12-01_pdca-w49.md §e
- 2026-12-01 / 返信説明画像17枚: 地図の位置の誤り5枚(17-r2・20-r3・23-r1・51-r2・64-r4)と数字と絵が合わない2枚(25-r1・15-r2)を予約前に作り直すか、「イメージ」表記を足すか。詳細 threads-ando: notes/muse-handoff-2026-12-01_reply-images-17.md §4
- 2026-12-03 / 動画フロー: v4(27MB)の配置を GitHub Release にするか書き出し直すか(Issues の件は 12/03 にユーザー OK)。詳細は chiri-site: notes/muse-handoff-2026-12-03_video-production-flow.md
- 2026-12-06 / NAHAマラソン: (1) 完走率が12/7朝に間に合わない場合、気温だけで12/7に出すか(おすすめ)12/8以降にするか (2) 気象の理由が不明なら「沖縄は12月がマラソンの季節」を答えにしてよいか (3) A型ではないので週2本の枠で出すか。詳細 threads-ando: notes/muse-handoff-2026-12-06_naha-marathon.md §6
- 2026-12-06 / Scape Note 週次PDCA: (a) 枠外の一括放出はやめて枠厳守に戻すか(おすすめ) (b) ヤマト東雲は status=missing にして集計から外すか (c) D型は週2本のまま、「供給元が意外」の型は判定日まで枠外で試すか (d) トークン延長の仕組みの修正を開発依頼として出すか (e) A型6割の仮説は未検証として12-27まで延ばすか。詳細 threads-ando: notes/muse-handoff-2026-12-06_scape-pdca.md §5
