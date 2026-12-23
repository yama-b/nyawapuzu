# 引き継ぎメモ / Hand-off

## 12月23日 ショップ・画質・分類
- ショップだけカート（再読込で空）。個別購入も維持。残高不足、削除、取消、服と壁紙の一括決済、所持確認済み。ショップと家具ガチャは左上に白背景の⊘、中央揃え。
- カチューシャは高密度の切り抜きを描画、既存の座標を保持。setup26点、棚・壁・部屋の輪郭調整。room/thumbは横320px。所持・未所持別に種類ごとに整列。

## カチューシャのアーチ調整
- 両端固定で中央を38px持ち上げ、7色共通のカーブ。

## 12月23日 染色・バレンタインカチューシャ
- dye.unlockedで色追加。以前の最終色と基本色も無料。コーデの色は個別保持。旧データと0枚時をテスト。12/23のお知らせは既存の翌日まとめ設定に従う。
- 女子帽子12★2。浅い水色の原画5を共通形状に7色、茶色を維持しリボンを淡く。下書き残り男子帽子・男女ピアス。

## コーデ保存一覧
- 保存済み枠のみ削除ボタンを追加。番号確認後にその枠を空にする。取消・削除・別枠維持・再読み込み確認済み。

## 12月22日 バレンタイン男子小物・女子靴
- 男子帽子10★2、靴8★1を追加。赤茶の帽子と靴、ピンクと白の帽子は補完生成。男女の履き口・つば裏を透過。男子素材はart-src/valentine-outfits/boy-accessories。服は男女各★2と★1が各1点不足。家具10点。下書き継続。

## 12月22日 バレンタイン女子の小物
- 髪飾り24★2・靴34★1を各1枠で追加。セットアップと個別に染色可能。ピンク2点は元画像を参考に生成。元データと出力処理はart-src/valentine-outfits/accessories。各7色の試着と染色・保存を確認。ガチャ本体は下書き継続。

## 12月22日 バレンタイン衣装の7色対応
- 男女とも赤×茶を基本に、新素材のピンク・紫・緑・水色・黄色・白を登録。各1枠。元の色番号1〜3を維持。全14枚を800×1020の可逆WebPで出力。再作成はnode art-src/valentine-outfits/pack.cjs。全色試着、7番の染色・再読込、既存ショップ確認済み。ガチャ下書き継続。

## 12月22日 バレンタイン衣装
- ★3 女子43・男子44を各1枠。基本赤×茶、女子ピンク・緑、男子紫・緑。素材と配置処理はart-src/valentine-outfits。女子赤は4.png右側を参考に透過再作画。無料試着、所持後の染色と保存、ショップ9色維持を確認。
- ガチャは下書き継続。次は男女各★2帽子系2点・★1小物2点。公開時にお知らせを追加。12/23再開予約は前倒しにつき停止済み。

## 12月22日 服ガチャの足元
- 同じ服の再表示・画面比変更で拡大解除。拡大中は全身表示ボタンで服を維持。正月女子34で394、320、820幅を確認。

## 12月22日 ルーム・コーデとお知らせ
- 12月23日付の通常NEWSだけ日本時間24日0時に自動で1件にまとめる。23日も更新は通常通り公開し、NEWSの日付を23日にする。既読・ギフト・友達には干渉しない。
- 保存10枠の画像・番号表示、座布団の同色複数配置（従来の1枚＋seats、dupOf参照）。Chromiumで上限、試し置き、保存呼出、コーデ画像、日付境界を確認。
- ライト27/28調整、28は天井なしの透過再作画。試し置き解除位置修正。画像エラーは再試行。青い？の実機原因は未確定。チョーカー・ピアスの一覧は元絵の拡大素材に変更。

## 女子の晴れ着5着
- 着用時のみ34〜38番を8px下げ、帯下を色別に調整。各色の草履と合わせて足首が隠れることを確認。

## iPad動作確認用コイン
- 指定フレンド限定で復元後に100万コインを1回だけ加算。旧10万の処理を置換。受取記録はipadTest1221。別ID・復元前・再判定のテスト済み。実機受取は未確認。

## お正月家具とバレンタイン素材
- お正月家具に金屏風★2・座布団5色★1。季節グループで同時配置可能。試し置き・保存確認済み。
- バレンタインはバナー登録済み（1/15〜2/14）。家具10点を登録。衣装待ちでガチャは下書き。残りは同型のソファ2点を除き18点をショップへ。art-src/valentine-2027/catalog.json 参照。

## トップ上端と画像負荷
- 端末上端からホームを36px離した。iPhone実機は未確認。ショップとガチャの衣装は一覧の近くから描画し、着せ替えの一覧用キャッシュに上限を設定。不要なルームセット全件の先読みを廃止。390px幅でショップ初回の衣装描画46→3件。

## フレーム一覧の達成表示
- すべてのごほうび獲得時は白い枠を外し右揃え。未達成時は従来どおり。

## プロフィールアイコン設定
- 見本を最大112px、描画を560pxに変更。顔アップのみ約6%下げた。320・390・430px幅で見出しと下の項目の余白を確認。

## 模様替えに壁紙なしを追加
- 壁紙の先頭の丸に斜線で窓とセットを外し、外の景色と床・家具を表示。保存と再表示、写真、通常壁紙への変更を確認。

## トップのガチャバナー
- 15日開始の新着と開催中の特別ガチャを5秒ごとに切り替え。12月26日はお正月のみ固定を確認。タップで該当ガチャをおすすめに表示。

## 外の景色の試し置き
- ショップ・家具ガチャで窓も開口部もない時だけ壁を隠し、床と家具は維持。再タップ、別商品、保存内容不変をスマホ幅のChromiumで確認。

## 壁紙・数字・起動ロゴ（反映依頼済み）
- 和室19の中央を透過し、壁34の右壁に左側を反転配置。ショップとガチャの数値を淡いグレーに変更。更新時もロゴ再生済みの印を付ける。スマホ幅のChromiumで確認。反映依頼でmainに反映。見本画像は表示されないため今後は依頼がなければ出さず、文章で報告。

## 家具ガチャの部屋表示
- 部屋を元の比率のまま左右いっぱいに広げ、上端に白のグラデーションを追加。各ガチャのチケット枚数・コイン数・確率を濃いグレーに統一。幅375、390、430で確認。iPhone実機は未確認。Claude側は再公開が必要。

## 服ガチャの背景とチケット
- 試着背景は同テーマの★3景品を薄く表示。お正月は白い和室、雪は月と雲、クリスマスは夜景。チケットとコインの数字を濃いグレーに。3テーマで左のチケットから説明を開き、ダブり交換後に表示枚数が増えることを確認。iPhone実機未確認。Claude側は再公開が必要。

## Codex — 新着印・プロフィール・試着・ガチャ（546）
- 着せ替えで新規の購入品・ガチャ景品・おまけ・配布靴と種類にピンクの丸。タップした品だけ既読。服と靴の購入後に開き直し、服だけ既読にする動作を確認。プロフィール下段中央はショップへ。戻る動作も確認。
- 試着は読み込み完了まで前の絵を保持、古い再描画を取消。商品画像のメモリを削減。男子12着の画像・試着と連打を確認。おすすめ上下をグラデーションにしておすすめと残高を26px上へ。iPhone実機は未確認。Claude側は再公開が必要。

## ガチャのおすすめ背景
- 上のおすすめだけ画面上端と左右まで広げ、メニューの下に表示。残高、一覧、ボタン位置は維持。320、390、430幅で両端と戻るボタンを確認し、おすすめ切替後に家具ガチャが開くことを確認。Claude側は再公開が必要。

## ガチャの終了案内
- 14日から10日前に変更。一覧バナー右下に「残り○日」、最終日「本日まで」。日付差11・10・1・0を確認。

## 今後のガチャ追加時の決まり
- 下の一覧用バナーは好評。今後もガチャ用に受け取った画像から毎回同じ形で作る。詳細はCLAUDE.md末尾。

## Codex — 男子12着の襟とガチャの残高
- ショップの男子セットアップ12着を個別に首の中心・高さに合わせ、腰より下は固定。owner-avatar.js?v=545。全12着の首元を拡大確認。
- ガチャ残高をおすすめ右上に小さく横並び。320・390幅で表示とチケット説明を確認。iPhone実機未確認。Claude側は再公開が必要。

## Codex — ガチャのトップと試着の切り替え
- 開催中の全ガチャを4.5秒ごとに横送り。左右スワイプ、停止、一覧から直接開く操作に対応。開催日・価格・確率は変更なし。
- ガチャとショップで同じ品を再タップするとその試着だけ解除。スマホ幅で5つの自動巡回・一時停止・一覧の行き先、服と靴を個別に外す動作を確認。iPhone実機は未確認。Claude側は再公開が必要。

## Codex — チョーカーの首回り調整
- 女子6点・男子2点を着用時だけ元の54%にして、上端を3px上へ。男女の首元を拡大して全点確認。商品画像は維持。owner-avatar.js?v=544。Claude側は再公開が必要。

## Codex — ガチャの一覧を白に統一
- レート色の背景を廃止。星1は金、2は青、3はピンク。試着中だけ星を含め青い四角で囲む。スマホ幅で服ガチャの3段階を確認。Claude側は再公開が必要。

## Codex — 商品一覧の枠
- ショップ・ガチャ・着せ替え・家具・プロフィールの一覧は選択中のみ青枠。4列とガチャのレート色・星は維持。スマホ幅でショップ・服ガチャ・前髪の選択切替を確認。Claude側は再公開が必要。

## Codex — チョーカーと着せ替えの染色（543）
- ショップ限定で女子6点、男子は下段左・中央の赤2点。各1,000コイン。ショップ背景を水色の光に変更。ガチャ以外の個別商品背景を白に。
- 購入済みの対応品は着せ替えで染色ボタンと残数を表示。チケット印からも開ける。スマホ幅で男女の購入・試着、女子の服の染色と再読み込み後の色・残数を確認。iPhone実機は未確認。Claude側は再公開が必要。

## Codex — 着せ替え一覧全体に適用
- 下の各見本から着用中の帽子・ヘアアクセを外す処理を共通化。上の着用状態と商品単体は維持。スマホ幅で髪・目・眉・口・服・靴・帽子・ヘアアクセ等の表示を確認。owner-avatar.js?v=542。Claude側は再公開が必要。

## Codex — 前髪の位置と髪型見本を修正
- 上の前髪プレビューを同じ倍率で上に移動。前後の髪型一覧を同じ高さにし、帽子・ヘアアクセを除外。owner-avatar.js?v=541。
- スマホ幅で帽子・ヘアアクセ各着用時、上に残り一覧の前髪26・後ろ髪25点には出ないことを確認。iPhone実機未確認。Claude側は再公開が必要。

## Codex — 購入とガチャのボタン統一
- 単品購入、染色対応品、服・家具ガチャの下部ボタンを同じ大きさにし、金額を下段に配置。足跡を削除。幅320・390で確認。iPhone実機未確認。Claude側は再公開が必要。

## Codex — 染色の一重枠とショップ表示
- 色ボタンの間隔を広げて二重枠を解消。カテゴリー見出しを隠してALLを縮小。買うと価格を上下に配置。幅320と390で色選択と文字の収まりを確認。iPhone実機未確認。Claude側は再公開が必要。

## Codex — 商品欄を拡大
- ショップ・服ガチャ・家具ガチャの絵を正方形に統一。幅390で各80×80、価格と星、染色試着の開閉と家具選択を確認。iPhone実機未確認。Claude側は再公開が必要。

## Codex — ショップ配置を見本通り変更
- コインが上、染色チケットが下。商品マークは右下。購入と試着は左右に余白を残して約6対4。遊び方も更新。
- 幅320・390で左右の間隔を確認。試着画面の開閉、対象外でボタンが消えることを確認。Claude側は再公開が必要。

## Codex — 左右に余白を残す方針
- 共通ルールに記録。ショップの購入と試着は約6対4、画面幅390で左右約25ずつの余白を取った見本を作成。残高の上下入れ替え・商品マーク右下も含めてゲームは未変更。

## Codex — 染色試着のちらつき修正
- 次の色が描けるまで前の姿を残し、表示後に決定可能に変更。スマホ幅で服・靴を連続切替し、各40画面で空白なし、最後の色と残数を確認。Claude側の公開版は再公開が必要。

## Codex — ショップに染色チケット残数を表示
- 左下のコインの上に常時表示。遊び方にも追記。スマホ幅で0・2・10枚の表示と更新、コインとの間隔を確認。Claude側の公開版は再公開が必要。

## Codex — バレンタインの服と靴・染色チケットを実装
- 下の未実装メモは過去のもの。ショップのみで服3,000・靴1,000コイン。各9色、試着無料、1点ごとに変更1回1枚。マークはピンク枠、薄い水色の中に虹色のしずく。owner-avatar.js?v=540。
- 初回2枚、以降連続30日ごと2枚。途切れた次のログインを1日目にする。最大10枚、9枚なら1枚だけ。
- Chromiumで購入、別々の染色、保存と再読込、残数0・9・10、30日・60日と中断を確認。iPhone実機未確認。Claude側の公開版は再公開が必要。

## Codex — 新作のショップ価格を修正
- 男女ともバレンタインのセットアップは3,000コイン、靴は1,000コインで別売り。価格見本を更新。ゲームはまだ未変更。

## Codex — 染色チケットの配布ルール決定（未実装）
- 初回のみ2枚、連続ログイン30日ごとに2枚。欠席で連続日数リセット。販売なし。①ピンク枠の虹色のしずくを採用。
- 次は男女の服と靴（各9色）と染色機能。見本では初期色は白。まだゲームへの追加・配布なし。

## Codex — 染色チケットの9色を記録
- 白・水色・ピンク・黄色・緑・紫・赤・黒・ネイビー。CLAUDE.md に画像から見た色合いの目安を記載。チケットは全色共通。ゲームは未変更。

## Codex — カラーチケットの方針を更新（未実装）
- 現在の衣装は対象外。今後追加する対象品だけにマークを付ける。用意した色から選び、全色共通のチケットを変更1回につき1枚使う。元の色や以前の色に戻すときも1枚。試着は無料。
- 制作メモのみ更新。ゲームの変更は依頼待ち。

## Codex — カラーチケットの方針を記録
- CLAUDE.md に将来の色違いとチケットの方針を保存。髪・目・眉・肌・メイク・メガネは自由に色変更。服や靴、メガネ以外のアクセサリーは用意した色違いから選ぶ。
- 服の色変更バーの削除とメガネの色変更は見本のみ。ゲーム・保存データは変更なし。実装は依頼待ち。

## Codex — 帽子・ヘアアクセは全身固定に変更
- 前回の拡大維持を変更。ガチャで調整開始時、着せ替えで帽子・ヘアアクセを選んだ時に全身へ戻して固定。ガチャの単品の帽子・髪飾りも対応。遊び方更新。owner-avatar.js?v=539。
- Chromiumで両画面の帽子・ヘアアクセの移動、拡大、回転中の全身固定、解除後の拡大を確認。iPhone実機未確認。artifact needs a republish.

## Codex — ガチャ試着中の帽子・髪飾り
- 調整ボタンを押しても倍率を戻さず、操作中はアバターの位置と大きさを固定。再タップで解除。遊び方を更新。owner-avatar.js?v=538。
- Chromium 390×844でサンタ帽と星月夜のヘッドドレスを移動・拡大・回転し、アバターの位置と倍率が不変であること、解除・元の服への復帰を確認。iPhone実機未確認。artifact needs a republish.

## Codex — サウンドの音量調節
- 設定にBGMと鳴き声・効果音の音量バーを追加。各0〜100％、初期値は従来音量の100％。既存スイッチを維持し端末に保存。遊び方・お知らせ更新。
- Chromium 390×844で表示、個別の無音、スイッチ、再読み込み後の音量を確認。実機での試聴は未確認。artifact needs a republish.

## Codex — みんなのコーデのちらつき修正
- いいね時に同じ投稿の写真を再利用し、アバターの描き直しによる空白を防止。写真の内容が変わった場合は作り直す。
- Chromiumのローカルお手本で追加・取消・人気順の移動・約3秒後の再表示を確認。実際の他ユーザーへの送信なし。artifact needs a republish.

## Codex — 服ガチャの試着画面
- 上端を白になじませ、右下に「元の服に戻す」と「帽子を動かす」を同じサイズで縦並びに変更。320・390幅で確認。artifact needs a republish.
- 次はみんなのコーデのいいね時にアバターが消える現象を調査中。

## 2026-12-21 Codex — 服ガチャ・着せ替え
- 服と靴を全身表示。足元の拡大・縮小、ガチャの「元の服に戻す」を追加。遊び方・お知らせ更新。owner-avatar.js?v=537。
- Chromium 390×844で晴れ着と草履の試着、元の服への復帰、着せ替えの服・靴と2本指の操作を確認。実機未確認。artifact needs a republish.

## Codex — 晴れ着のお正月・服ガチャ
- ★3晴れ着・羽織袴、★2かんざし・男子ピアス、★1草履のみ。草履10点は最後。確率画面は抽選と同じ性別に合わせ、遊び方・お知らせを更新。
- 男女の一覧と確率をブラウザで確認。抽選処理もテストし、★3/2/1は10/20/70%。家具は変更なし。artifact needs a republish.

## Codex — ショップの並び替え完了
- 承認済み。ショップだけ価格の高い順に変更。同額は従来順。価格・ガチャは変更なし。遊び方も更新。
- ChromiumでALL 283点と各売り場の表示を確認。季節は0点。artifact needs a republish.

## Codex — 女子のクローゼット
- ヘアアクセ6・8・9・11を一覧から外し、ブラウザで並びを確認。保存済みコーデは維持。owner-avatar.js?v=536。artifact needs a republish.
- ショップの並べ替えは上記で対応済み。

## Codex — ショップの価格変更
- 女子8着、男子11着を見本どおりに変更。ピアスは700コイン。遊び方も更新。並び順は維持。
- Chromium で店頭24点を確認。購入確認・残高不足・支払額もテスト用残高で確認。
- 男子の正月髪飾りは追加なし。バレンタイン衣装と靴は保留。artifact needs a republish.

## 2026-12-23 Claude — finished the Codex requests that hit Codex's limit
- Smaller shop buttons, category icons without circles, see-through smaller なし, no names under 模様替え/着せ替え tiles, wall なし 「?」 fix, 所持品一覧 (ウェア/家具). All on main (site auto-published). Details at the bottom of CLAUDE.md. owner-avatar.js?v=560. The claude.ai artifact was NOT republished (Codex work since v1240 isn't in it either).

## 2026-12-20 (late) Claude — handing over to Codex
- Done + on main (site auto-published): ピアス 右/左/両方 (look.earSide), boy さくら房ピアス ear-01..05 in 晴れ着のお正月 ★1, girl ear-04..08 in the shop (500), old girl ear 1-3 hidden, shop ★1 = 500, girl 晴れ着 V collar (tools/girl_kimono_vneck.py), try-on zoom fills the frame. Details: bottom of CLAUDE.md.
- Open / next: Valentine clothes (when the owner sends them) → cut shoes off + back cut (rule in CLAUDE.md). Boy 和小物 hair art may still come from ChatGPT (would be お正月 ★1).
- Cache keys now: owner-avatar.js?v=535 (next 536), atlas sheets ?v62 (next ?v63), girl setup ?s6, boy setup ?s21. New earring art: tools/earrings.py (sheets in art-src/*-earrings/src.png), then python3 tools/pack_atlas.py and paste tools/atlas.json into `const ATLAS=` (one-line regex).
- The claude.ai artifact can only be updated by Claude; Codex just pushes to main (the public site updates by itself).

## 2026-12-20 Claude — earlier
Done 12/19-12/20 (all published: artifact v1240, owner-avatar.js v=526 → next v=527; site synced):
- Home: square にゃんパズ/わんパズ icon buttons (owner logos) + あそぶ, bubble see-through, gear 8px higher, paler bg top, sharper dancer.
- わんパズ (矢印キューブ): logo on top (blue), yellow background, お題 above the message band with pop/hop/clear.
- にゃんパズ: board frame removed, 連続クリア/難しい badges in their own strip, top-left = トップ art button (わんパズ too).
- Auto site publish: push/merge to main → site updates by itself (.github/workflows/publish-site.yml, secret SITE_TOKEN).
Next: NOTHING open. Wait for the owner's request.
- 男の子のセットアップのズレ修正 is ON HOLD — do it ONLY when the owner asks (「これは後にして」).
- RULE: never change finished things as a side effect; change only what the owner names now. Always show a before/after image first.
- Codex: you cannot update the claude.ai artifact; write here 「artifact needs a republish」 when you change the game.

## 2026-12-19 Claude — stopped by the owner (「一旦作業ストップ」)
Done today (all published, last v1240, owner-avatar.js v=526, next v=527; 写真館 お部屋 bg → ルームの写真; also birthday gift receivable for 1 week + gift notices in お知らせ): brows 15-19 + order + gap tweaks, 鼻光/チークの濃さ sliders,
わんパズ (矢印キューブ) simple design + リニューアルオープン for everyone (missions, ranking, tickets, guide, NEWS),
profile card わんパズ = prog().arrow, わんパズ line icons instead of emoji.
(old) Next: 男の子のセットアップのズレ修正 — ON HOLD until the owner asks — overview boy-setups.png (all visible boy setups, made by scratchpad setall.js).
Then keep fixing わんパズ design while it is public.


Newest entry on top. Each AI writes one entry when it stops.

## 2026-12-19 Claude — hair tuning (paused, owner resumes 14:50)

Done (all published, artifact v1164, site synced):
- Boy hair done for now. Girl 前髪 「一旦OK」 (bob fronts 11-20 narrowed 4mm each side, wolf shine ring girl 23/26 + boy 12/16, girl wolf/short order like boy, new girl front 28 くろウルフ).
- Girl 後ろ髪 tuning via tools/girl_back_move.py (source premove-girl-back-NN.webp; TOPDOWN / NOTCH / SCALE / LEFT_OUT / NARROW / MOVE). Done: crown 3mm lower (1-3, 6-8, 11-14, 16-18), 2 outline gaps, 17 -10mm, 13/19/20 -3mm, 16 -5mm, 18 -6mm, 19 down 2mm, 26 くろウルフ x1.06 + top inside canvas + left +1mm.

Next:
- Continue girl 後ろ髪 tuning with the owner (she refers to the numbers of the overview image: list order 1-22, 23 = くろウルフ file 26, 24 = レイヤーウルフ file 23, 25 = ツートンウルフ file 24).
- Caches: girl back ?b37 → next ?b38, girl front ?gf13 → ?gf14, boy ?h117 → ?h118, owner-avatar.js?v=472 → 473.
- LATER: boy default eye looks white around the eye.

## 2026-12-18 Claude (2)

Done:
- 矢印キューブ: 💤ねむり (2 taps, stage 12+) and 🔒/🔑 pairs (stage 20+: 1 pair, 40+: 2 pairs). Always clearable; solver-checked.
- 図鑑 dog card text rewritten (なかよし info; リニューアル中 for non-creators).
- Artifact republished, site synced.

Next:
- LATER (owner 12/19): boy default eye looks white around the eye (big eye white) — look at it after the hair work.
- Add a わんパズ section to the guide when わんパズ opens to everyone (WAN_RENEWAL=false).
- Owner: check iPhone smoothness at stage 60+ and how 💤/🔒 feel.
- Ideas if the owner wants more: 🧊 ice (needs 2 hits from neighbours), rainbow わんこ for お題.

## 2026-12-18 — Claude
- Done: わんパズ prototype 矢印キューブ (owner art backs, coins/★, stage list, tutorial, count up every stage, pinch zoom,
  full screen, no hint, お題 linked to 図鑑, faster rendering). Still creator-only (`WAN_RENEWAL=true`, `CREATOR_IDS`).
- Next ideas (owner agreed direction): special blocks for later stages (locked / 2-tap), rewrite the 図鑑 dog text
  (still says the old 「3匹くっつくと育つ」) and add a guide section when わんパズ opens to everyone.
- Owner to check: iPhone smoothness on big stages (60+).
- Artifact: up to date (v1021). Site: up to date.

## 2026-12-19 Claude
- Boy 後ろ髪: 01 ふわふわショート / 02 まるマッシュ replaced by ChatGPT redraws (tools/back_redraw.py). 03-10 slimmed (width x0.86, bottom +24px) and some right halves widened (RIGHT_EACH). Boy hair cache ?h22.
- Owner thinks the redraws for the rest may not be needed any more; she tunes width/height per hair by message ("右側を少し広げて" = screen right).


## 2026-12-19 (later)
- Hair work finished for now: owner 「髪の毛は一旦全部OK！」 (boy + girl, front + back). Tools: tools/girl_back_move.py (all girl back moves, see its tables), tools/girl_back_keep.py (takes numbers), tools/girl_front28_wide.py, tools/front_tune.py (boy fronts), tools/back_crown.py.
- Published v1170. Caches: boy hair ?h117, girl front ?gf14, girl back ?b43, owner-avatar.js?v=478.
- Remembered for later: boy default eye looks white around the eye (owner 「目は後にしよう」).

## 12/20 Claude: auto site publish
- New: `.github/workflows/publish-site.yml` — every push to main updates the public site automatically. Owner added the secret SITE_TOKEN (12/20).
- Codex flow: work → commit/push to main (or PR → owner merges) → site updates in 1-2 min. The claude.ai artifact needs a Claude republish next time.
