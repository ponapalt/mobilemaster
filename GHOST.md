# GHOST.md

このゴーストに固有の情報です。AI エージェントは作業の前に、`ukagaka-developer` スキルの指示（`AGENTS.md` のスタブが案内します）とあわせて読みます。
作者が自由に書き換えるファイルで、スキルの更新で上書きされることはありません。

## このゴーストについて

- 名前（`ghost/master/descript.txt` の `name`）: the "MobileMaster"（`id` は空、`title` は MobileMaster）
- キャラクター（`sakura.name` / `kero.name`）: `\0` はマリ、`\1` は CRTゅう
- 作者（`craftman` / `craftmanw`）: [SSPBT/GL04]Team "GhostHackers"（readme の著作権表示は SSPBT/GL04研 / Cherry Pot）。連絡先は https://github.com/ponapalt/mobilemaster （`craftmanurl`）
- 配布先・ネットワーク更新の URL: ゴーストは https://ponadocs.shillest.net/mobilemaster/ （GitHub Pages）、同梱バルーン switch_L は https://ponadocs.shillest.net/mobilemaster/switch_L/
- 元にしたテンプレートやゴースト: 「ゴーストテンプレート」（`aya_aitalk.dic` の見出し）。簡易記法は「あやりりす/EX」（yaya-dic の `aya_lilith`）
- SHIORI: YAYA（`yaya.dll` 6.08.11.0、Tc608-11 = 600 系）。辞書の文字コードは Shift_JIS、SHIORI の出力は UTF-8（`ghost/master/yaya.txt` の `charset.*`）。保存ファイルは UTF-8
- YAYA の仕様書: https://yaya-shiori.github.io/yaya-docs/ （文法と関数は推測で書かず、ここで確かめる）

## 管理方法

- 以前は SVN（`svn://svn.shillest.net/ghost/trunk/mobilemaster`）で管理していた。GitHub の git 管理に移行した。履歴は引き継いでいない
- SVN の `work` フォルダはこのリポジトリに含めていない
- システム辞書 `ghost/master/system` は yaya-dic の submodule。clone 直後は `git submodule update --init` が要る
- コミットと push は、作者が頼んだときだけ行う
- `profile/`、`var`、`yaya_variable.cfg`、`ssp_shiori_log.txt`、`updates2.dau`、`ngm.dat` などの実行時のファイルは git で管理していない（`.gitignore`）

## ライセンス

- 辞書: `ghost/master/` 以下のスクリプトは自由に利用できる（`readme.txt`）。ゴーストの二次利用の可否は `readme.txt` の「ゴースト著作権意識についての質問」に書かれている
- シェル: フリーシェル「窗子」（MADOKO、Cherry Pot 作、http://cherrypot.myweb.hinet.net/ ）を改変して使用している。元は改変可のフリーシェル。マスターシェルを素材として使うときは、シェル作者に確認すること
- バルーン switch_L: Wiz★さん作成のものを、許可を得て同梱している（`readme.txt`）。メニューなどのバルーンの画像は Silk Icons（http://www.famfamfam.com/lab/icons/silk/ ）を改造して使っている

## 辞書の構成

- 読み込む辞書（`ghost/master/yaya.txt` の `dic` / `dicdir`）: `system_config.txt` と `lilith_config.txt`（`include`）、`aya_googlecalc.dic`、`aya_tips.dic`、`aya_word.dic`、`aya_string.dic`、`aya_aitalk.dic`、`aya_bootend.dic`、`aya_mouse.dic`、`aya_menu.dic`、`yaya_anchor_lib.txt`、`yaya_anchor.txt`、`aya_etc.dic`、`aya_change.dic`、`aya_music.dic`、`aya_battery.dic`、`aya_property.dic`、`aya_gainer.dic`、`aya_dstore.ayc`。`aya_app.dic` は読み込んでいない（コメントアウト）
- `aya_dstore.ayc` は暗号化された辞書。編集しない
- 緊急モード（`yaya_emerg.txt`）: ない
- システム辞書（`ghost/master/system/`）: yaya-dic の submodule。`system_config.txt` の `dicdir, system/yaya_base` と、`lilith_config.txt` の `dicdir, system/aya_lilith` で読む。中は書き換えない（変更が要るなら上流の yaya-dic に提案する）
- `yaya_config.txt` は YAYA の設定辞書。`lilith_config.txt`、`aya_lilith_config.dic`、`aya_lilith_ex_config.dic` は、あやりりす（簡易記法）の設定
- あやりりす EX の設定（`aya_lilith_ex_config.dic`）: `\0` の行頭は「ま」、`\1` の行頭は「し」、標準表情は `\0` が 0、`\1` が 10。サーフェス番号の変換で、`\0` 側では 10〜19 を 0〜9 に、`\1` 側では 0〜9 を 10〜19 に直す
- 改行コードは LF（`.gitattributes` の `text=auto eol=lf`）。辞書の文字コードは Shift_JIS のまま。UTF-8 前提の道具で辞書を編集しない

## イベントと辞書ファイルの対応

| ファイル | 主な中身 |
|---|---|
| `aya_aitalk.dic` | `OnTalk`、ランダムトーク（`ランダムトーク通常` など）、連続トーク（`CHAIN_*`） |
| `aya_bootend.dic` | 初回起動と名前入力、起動・終了・バルーン変更のトーク |
| `aya_mouse.dic` | マウス操作（ダブルクリック、マウスジェスチャー） |
| `aya_menu.dic` | メニュー（`OpenMenu` と `Choice_*`）、バルーンのツールチップ |
| `aya_change.dic` | ゴースト切り替え時のトーク（`＊…へ変更`、`＊…から変更`） |
| `aya_etc.dic` | `OnSurfaceRestore`、キー入力、インストールや消滅のイベント |
| `aya_music.dic` | 音楽関連（iTunes など） |
| `aya_battery.dic` | バッテリー |
| `aya_property.dic` | プロパティシステムを使った反応と、模擬戦闘（`BATTLE.*`） |
| `aya_gainer.dic` | Gainer（タイマー、LED）関連 |
| `aya_googlecalc.dic` | GoogleCalc |
| `aya_tips.dic` | 敬称の処理、HTTP 実行の完了、起動時間、着せ替え通知、その他の小物 |
| `aya_word.dic` | 単語群 |
| `aya_string.dic` | SHIORI の resource（`On_username`、`On_homeurl`、ボタンの名前など） |
| `yaya_anchor.txt`、`yaya_anchor_lib.txt` | アンカー（用語解説） |

新しいイベントに反応させるときに書く場所: 起動・終了・切り替えは `aya_bootend.dic`、`aya_change.dic`、マウスは `aya_mouse.dic`、そのほかのイベントは `aya_etc.dic`。ランダムトークは `aya_aitalk.dic`。

## キャラクターとサーフェス

| スコープ | キャラクター | 人物像（一人称、口調、性格） | 使えるサーフェス |
|---|---|---|---|
| `\0` | マリ | 標準語の丁寧語。メガネとアンテナの付いた女の子（`readme.txt` に MiSP 規格の型番がある） | 0〜9、21、24、26、27、40 など |
| `\1` | CRTゅう | 関西弁。ブラウン管のモニター（`kero.name` のとおり） | 10〜13 |

- 当たり判定（`surfaces.txt` の `collision`）: Head、Face、Bust、Body、Leg、Foot、Horn、Ribbon、Ponytail、Power、Screen
- トークで使わないサーフェス（アニメーション用の部品など）: `surfacetable.txt` の `__disabled` グループに、100 番台、400 番台、500 番台、700 番台、800 番台、5000 番台の部品が並んでいる
- シェルの一覧（`shell/` 以下と、その作者）: `shell/master`（フリーシェル「窗子」を改変したもの。Cherry Pot 作）

## トークの書き方

- トークは、あやりりす EX の簡易記法で書く。「ヘッダ + サーフェス番号 + 区切り（`：` か `「」`）+ 台詞」の形で、ヘッダが `ま` なら `\0`（マリ）、`し` なら `\1`（CRTゅう）の台詞になる。`ま０７：…` は `\0\s[7]…`、`し１１「…」` は `\1\s[11]…` に変換される（詳しくは yaya-dic の `docs/manual_aya_lilith_ex.md`。サーフェス番号は `aya_lilith_ex_config.dic` の `あやりりすEXSurfaceTranslate` で、`\1` 側の 0〜9 は 10 を足した番号に、`\0` 側の 10〜19 は 10 を引いた番号に直される）
- 例（`aya_aitalk.dic`）:

  ```
  ま００「昔、PCソフトの自動販売機があったんだって。」
  し１０「TAKERUか、何もかも懐かしい。」
  ```

- さくらスクリプトで直接書く形（`\h\s[9]\n\n…\w9\w9\u\s[10]…`）のトークもある
- 注意: 簡易記法の細かい約束は、推測で書かない。足すときは近くの既存のトークに合わせる

## 配布の仕組み

- push → `auto check` が通る → `auto deploy`（`.github/workflows/auto_deploy.yml`）が、`build-site.ps1` でサイトを作って Pages に出す。nar は Releases（タグ `latest`）にも置く
- nar は 2 つ。`mobilemaster.nar`（バルーン同梱のゴースト本体。`build-site.ps1` が作る）と、`mobilemaster-balloon.nar`（バルーン switch_L 単体）。単体の nar は `build-nar.ps1` がゴーストのルートしか受け付けないので、`git archive --format=zip` で `switch_L/` の追跡ファイルを zip にして作る（`install.txt` が最上位に来る）
- バルーンは自前の更新ファイルを持つ（`switch_L/descript.txt` に自前の `homeurl`）。`.updateignore` の `/switch_L/` で、ゴーストの更新ファイルからは外している。更新ファイルは Pages の `switch_L/` に出る

## 独自のルール

- `ghost/master/descript.txt` の `homeurl`、`aya_string.dic` の `On_homeurl`、`switch_L/descript.txt` の `homeurl`、`.ukagaka/descript.txt` の `homeurl` は、配布先 URL（上の「このゴーストについて」）をそろえる。ゴーストの起動中は `On_homeurl` が優先される
- 以前の配布先（http://ssp.shillest.net/ghost/mobilemaster/ と http://ssp.shillest.net/ghost/mobilemaster-balloon/）から更新している利用者がいる。移るまでは、旧配布先の更新ファイルを残す（`references/workflows/pages.md` の「homeurl を移す」）
- metainfo（`.ukagaka/`）の UUID は、metainfo のフォルダの URL（https://ponadocs.shillest.net/mobilemaster/.ukagaka/ ）から計算した。URL を変えたら計算し直す
