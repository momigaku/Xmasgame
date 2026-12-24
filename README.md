[Xmasgame.html](https://github.com/user-attachments/files/36823289/Xmasgame.html)
<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<meta name="theme-color" content="#0b1735">
<meta http-equiv="Cache-Control" content="no-cache">
<meta name="robots" content="noindex">
<title>もみとがくからの試練</title>

<script>
/* ╔══════════════════════════════════════════════════════════════╗
   ║  設定部分（書き換えるのは、ここから「設定ここまで」までだけ） ║
   ╚══════════════════════════════════════════════════════════════╝

   ■ "enc:〜" と書かれた文字列について
     答えなどが読めないように変換（符号化）した文字列です。
     このページのURLの最後に ?parent=1 を付けて開くと、
       ・いま設定されている答え・コード・封筒に入れるカードの一覧
       ・新しい答えを "enc:〜" に変換する道具
     が使えます。変換した文字列を、ここの "enc:〜" と丸ごと置き換えてください。
     （"enc:" を付けずに普通の文字で書いても動きます。ただしソースから読めます）

   ■ 正解を複数にしたい時は、変換する前の文字を「|」で区切ります。 例： 10|10こ|じゅう
   ■ 文の途中で改行したい時は \n と書きます。                                        */

const 設定 = {

  // タイトル画面に「テスト」欄を出す（答えも見られます）。 ★本番の前に必ず false にしてください
  テストボタンを表示: false,

  // 画面や封筒に出す呼び名（設定の中では「中一」「小三」で区別しています）
  呼び名: { 中一: "ふみ", 小三: "いと" },


  /* ───────── 謎1〜謎5 ─────────
     仮          : true の間、画面に「（仮）」が付きます。決まったら false にしてください
     カード      : 封筒に入れる、その人用のカード（親の準備用メモ。ゲーム画面には出ません）
     隠し場所    : 親の準備用メモ（中一用と小三用で別の場所。封筒は全部で10個）
     場所        : 封筒を探すためのなぞなぞ文
     問題        : 封筒を見つけた後に出る問題文
     答え        : 正解（符号化）
     ヒント      : [ 場所のヒント, 考え方, ほぼ答え ]
     写真        : 写真問題にする時だけ書く（謎3を参照）
     キーワード  : 中一だけ。クリアすると記録され、最後の画面に並ぶ
     かけら      : 小三だけ。答えの中の [ ] でかこんだ文字が「かけら」になる。全部ならべかえると行く日になる
     入力        : "数字"（数字キーボード） / "文字" / "色"（色ボタン）              */

  謎: [
    { // ── 手紙さがし（お散歩のあとに出る）
      仮: false,
      中一: {
        隠し場所: "enc:sPTIbxTOcBksVyE7JUV+VFh5AkFf5pyywnybx660wOf7uO7DhuvcZusBfQciais9",
        カード: "enc:sPfQbxbNcBsPUBoHIFFSVFlSBXhb4ouLwnyQx6yyxsXduPz7huv2ZuoScy0mbh8p",
        場所: "一日のうちで、ふみが一番いる場所。\nその場所に、手紙は眠っている。",
        問題: "手紙に、キーワードが書いてある。\n\nそのキーワードを入力しよう。",
        入力: "文字",
        答え: "enc:sPT5bxficBkvz3o5ZzFYBDpcSYW2b2I=",           // ★手紙に書いたキーワードと同じにする
        ヒント: [
          "裏。",
          "手紙をすみずみまで読もう。ひらがな3文字の言葉が書いてあるはずだ。",
          "enc:sPbnbxbCcBkOVyEWIFNwUlx7BXh84oi+wnybx660xsfOu8rUhujgY/A1diUiaiovW0kwMFpEFXlDEkOCFJiB07mX"
        ]
      },
      小三: {
        隠し場所: "enc:sPf/bxTOcBkIUBg3IFNUVFhSBXhV5LO/wn+Vx62oxsbpvebHhuj5Y+IN",
        カード: "enc:sPfQbxbNcBsPUBoHIFFSVFlSBXh24oi0wnyQx6yyxsXduPz7huv2ZuoScy0mbh8p",
        場所: "もみと がくが お座りしている。\nそこに 手紙が かくされて いるよ！",
        問題: "手紙に キーワードが 書いて あるよ。\n\nキーワードを 入れてね。",
        入力: "文字",
        答え: "enc:sPTUbxTdcBkvz3o4SjFYOzpcSQ==",  // ★手紙に書いたキーワードと同じにする
        ヒント: [
          "",                              // 空にすると、ヒントボタンは出ません
          "手紙を よく 読んでね。ひらがな 3文字の ことばが あるよ。",
          "enc:sPXxbxTYcBgtUBgwIFBSlzpfSRpemeqZnx6drwzcpNSs38+g5NqRBMtuFyxOCSk="
        ]
      }
    }
  ],

  // 「色」の問題で出すボタン（名前・画面に出す文字・色）
  色ボタン: [
    { 名前: "赤", 表示: "赤",   色: "#d3303a", 文字色: "#ffffff" },
    { 名前: "緑", 表示: "みどり", 色: "#1d7f4c", 文字色: "#ffffff" },
    { 名前: "金", 表示: "金",   色: "#f2bf45", 文字色: "#2a1c00" },
    { 名前: "青", 表示: "青",   色: "#2563c9", 文字色: "#ffffff" }
  ],

  /* ───────── アクション1「お散歩」───────── */
  散歩: {
    タイトル: { 中一: "もみの散歩", 小三: "がくの散歩" },   // 説明画面の見出し
    犬の名前: { 中一: "もみ", 小三: "がく" },               // 説明文の中の呼び名
    ゴールの距離: 300,               // m
    指の動きの倍率: 1.2,             // 大きいほど、少しの指の動きで大きく動く
    当たった後の無敵秒: 1.2,

    // 難しさ（役割別）
    難易度: {
      中一: {
        速さ: 5.6,                   // スタートの速さ（1秒に進むm）
        最後の速さ: 7.0,             // ゴールに近づくと、この速さになる
        障害物の間隔: 5.2,           // m。小さいほど多い
        障害物が2つ並ぶ割合: 0.75,   // 0〜1
        犬の追いかける力: 38,        // 小さいほど遅れてついてくる
        犬の揺れの止まりやすさ: 4.4, // 小さいほど大きく振れる
        匂いに引かれる間隔秒: 6,
        匂いに引かれる強さ: 60       // 横に寄る量
      },
      小三: {
        速さ: 4.7,
        最後の速さ: 5.6,
        障害物の間隔: 7.0,
        障害物が2つ並ぶ割合: 0.3,
        犬の追いかける力: 54,
        犬の揺れの止まりやすさ: 9,
        匂いに引かれる間隔秒: 10,
        匂いに引かれる強さ: 32
      }
    },

    // 犬の位置（画面の横幅を360とした時の大きさ）
    犬の横ずれ: 44,                  // 女の子から右へどれだけずれるか（マイナスで左）
    犬の後ろずれ: 78,
    リードの長さ: 118,
    犬の当たり判定の半径: 14,

    // 画像（背景透過PNG・後ろ姿）。ファイルが無ければ仮の絵で動きます
    女の子の画像: { ファイル: "girl.png", 幅: 66, 高さ: 88,
      手の位置: { 横: 0.86, 縦: 0.62 } },     // 画像の左上を0、右下を1とした位置
    犬の毛色: { 中一: "赤柴", 小三: "黒柴" },     // 仮の絵の色。"赤柴" か "黒柴"
    犬の画像:     { ファイル: { 中一: "dog.png", 小三: "dog-black.png" },  幅: 54, 高さ: 70,
      首輪の位置: { 横: 0.50, 縦: 0.36 } },

    // 称号：当たった回数が「まで」以下なら、その称号になる（上から順に判定）
    称号: [
      { まで: 0,   中一: "完璧なお散歩！",         小三: "かんぺきな おさんぽ！" },
      { まで: 3,   中一: "上手なお散歩",           小三: "じょうずな おさんぽ" },
      { まで: 999, 中一: "泥んこだけど無事到着！", 小三: "どろんこだけど ぶじ とうちゃく！" }
    ]
  },

  /* ───────── アクション2「煩悩縄跳び」───────── */
  縄跳び: {
    難易度: {
      中一: {
        目標回数: 50,
        最初の1周の秒数: 1.15,       // 大きいほどゆっくり
        最後の1周の秒数: 0.92,       // 目標回数に近づくと、この速さになる
        浮く秒数: 0.45,
        判定のおまけ秒: 0.09,        // 早すぎ・遅すぎを許す秒数。大きいほどやさしい
        着地後に跳べない秒数: 0.24,  // 連打だけでクリアできないようにする間
        合図を出す: false            // 跳ぶタイミングでボタンを光らせる
      },
      小三: {
        目標回数: 30,
        最初の1周の秒数: 1.5,
        最後の1周の秒数: 1.5,
        浮く秒数: 0.55,
        判定のおまけ秒: 0.12,
        着地後に跳べない秒数: 0.32,
        合図を出す: true
      }
    },
    主人公の画像: { ファイル: "hero.png", 幅: 74, 高さ: 96 },   // 無ければ仮の絵
    煩悩: {                          // 10回ごとに上から1つずつ消える
      中一: ["物欲", "眠気", "スマホ", "おかし", "二度寝"],
      小三: ["おかし いっぱい 食べたい", "ゲーム もっと したい", "まだ ねむい", "しゅくだい 後で", "だらだら"]
    }
  },

  /* ───────── 最終暗号（プレゼントの場所）─────────
     プレゼント場所は ひらがな で書くのがおすすめです（漢字・数字は暗号にならずそのまま出ます）。
     ずらす数は 1〜45。2人で違う数にしてください。                                        */
  最終暗号: {
    // 仮: true の間は「（仮）」と表示されます。場所が決まったら false に
    // 縄跳びをクリアすると出る、プレゼントのヒント
    中一: { 仮: false, 方式: "指令",
      見出し: "もみとがくからの最後の指令",
      プレゼント場所: "enc:sPbsbxbCcBsgUBspJVx5VFhFCUVe",
      ひとこと: "この家のどこかにいるパンダが、プレゼントを持ってるよ。",
      ボタン: "🎁 見つけた！",
      最後の言葉: "試練クリア、おめでとう！\nメリークリスマス！ ワン！" },
    小三: { 仮: false, 方式: "指令",
      見出し: "もみとがくからの おしらせ",
      プレゼント場所: "enc:YkebEB1DpX43FnYHSzdHKDpcbhpeh++PhBKjrXBRw/L4t+bJjM7aZuo1tUwMBUgxKygwVTRWcg==",
      ひとこと: "これが 僕たちからの プレゼントだよ！",
      ボタン: "🐬 やったー！",
      最後の言葉: "しれん クリア、おめでとう！\n12月26日を たのしみに してね！ ワン！" }
  },

  /* ───────── 間違えた時のもみとがくの言葉（順番に出る）───────── */
  はげまし: {
    中一: [
      "ワン！ 惜しい！ もう一度、手紙をよく見てみて。",
      "あわてなくて大丈夫。僕たちはずっと待ってるよ。",
      "クゥーン…ちがうみたい。手紙をすみずみまで読んでみて。",
      "ゆっくりでいいよ。ワン！"
    ],
    小三: [
      "ワン！ おしい！ もういちど 見てみてね。",
      "だいじょうぶ、ゆっくりで いいよ。",
      "クゥーン… ちがう みたい。手紙を よく 読んでね。",
      "ゆっくりで いいよ。ワン！"
    ]
  },

  親メニューを開く長押しの秒数: 3     // タイトルの文字を長押し
};
/* ═════════════════════ 設定ここまで ═════════════════════ */
</script>

<style>
:root{
  --night:#0b1735; --night2:#1a2f66; --paper:#fff6df; --paper2:#f3e5c1; --ink:#1b2444; --sub:#5c5570;
  --red:#c2232e; --red-d:#8d1520; --gold:#f5c24b; --gold-d:#b98512; --green:#1d7f4c; --snow:#eef4ff;
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
[hidden]{display:none!important}
html{-webkit-text-size-adjust:100%;background:var(--night)}
body{margin:0;min-height:100vh;min-height:100dvh;color:var(--snow);font-size:17px;line-height:1.7;overflow-x:hidden;touch-action:manipulation;
  font-family:"Hiragino Maru Gothic ProN","BIZ UDPGothic","Hiragino Sans","Noto Sans JP","Noto Sans CJK JP","Yu Gothic UI",Meiryo,sans-serif;
  background:
    radial-gradient(1.5px 1.5px at 12% 14%,#fff 99%,transparent),radial-gradient(1.5px 1.5px at 78% 9%,#fff 99%,transparent),
    radial-gradient(2px 2px at 34% 31%,#ffe9ad 99%,transparent),radial-gradient(1.5px 1.5px at 91% 38%,#fff 99%,transparent),
    radial-gradient(1.5px 1.5px at 7% 58%,#fff 99%,transparent),radial-gradient(2px 2px at 66% 72%,#fff 99%,transparent),
    linear-gradient(180deg,var(--night),var(--night2)) fixed}
body.kid{font-size:20px;line-height:1.75;word-break:keep-all;overflow-wrap:anywhere}
body.playing{overflow:hidden;position:fixed;inset:0}
#app{max-width:520px;margin:0 auto;padding:calc(10px + env(safe-area-inset-top)) 14px calc(32px + env(safe-area-inset-bottom))}
h1,h2,h3,p{margin:0}
button,input,textarea{font:inherit;color:inherit}
button{cursor:pointer}
button:focus-visible,input:focus-visible,textarea:focus-visible{outline:3px solid var(--gold);outline-offset:3px}
.btn{display:block;width:100%;min-height:60px;padding:12px 18px;border:0;border-radius:16px;font-weight:700;font-size:1.1em;line-height:1.4;
  background:var(--red);color:#fff;box-shadow:0 5px 0 var(--red-d)}
.btn:active{transform:translateY(4px);box-shadow:0 1px 0 var(--red-d)}
.btn.gold{background:var(--gold);color:#2a1c00;box-shadow:0 5px 0 var(--gold-d)}
.btn.gold:active{box-shadow:0 1px 0 var(--gold-d)}
.btn.line{background:transparent;color:var(--ink);border:2px solid #8f86a0;box-shadow:none}
.btn:disabled{opacity:.45}
.kid .btn{min-height:70px}
.stack{display:grid;gap:16px}

/* 上の進み具合 */
.top{display:flex;align-items:center;gap:8px;margin-bottom:14px}
.icon{flex:none;width:44px;height:44px;border-radius:12px;border:1px solid #4d62a0;background:#13234f;color:#fff;font-size:20px;line-height:1;padding:0}
.stamps{flex:1;display:flex;justify-content:space-between;align-items:center;gap:3px;list-style:none;margin:0;padding:0;min-width:0}
.stamps li{flex:0 1 34px;aspect-ratio:1;display:grid;place-items:center;border-radius:50%;border:2px dashed #7c8fc6;color:#c3cfef;font-size:15px;font-weight:700;line-height:1}
.stamps li.act{border-radius:9px}
.stamps li.now{border-style:solid;border-color:var(--gold);color:var(--gold)}
.stamps li.on{border:2px solid #ff9ca2;background:var(--red);color:#fff;transform:rotate(-9deg)}
.stamps li.act.on{background:var(--green);border-color:#8be0b1;transform:none}
.stamps li .e{filter:grayscale(1) opacity(.75)}
.stamps li.on .e{filter:none}

/* 配達伝票カード */
.slip{position:relative;background:var(--paper);color:var(--ink);border-radius:6px;padding:0 18px 22px;box-shadow:0 14px 34px #0007;
  -webkit-mask:radial-gradient(circle at 50% 100%,transparent 5px,#000 5.5px) 0 0/16px 100% repeat-x;mask:radial-gradient(circle at 50% 100%,transparent 5px,#000 5.5px) 0 0/16px 100% repeat-x}
.slip-h{margin:0 -18px 18px;padding:9px 18px;background:var(--red);color:#fff;display:flex;justify-content:space-between;align-items:baseline;gap:10px;font-weight:700}
.slip-h small{white-space:nowrap;font-size:14px;font-weight:700;opacity:.95}
.q{font-size:1.18em;font-weight:700;line-height:1.75;white-space:pre-line}
.body{white-space:pre-line}
.rule{border:0;border-top:2px dashed #cdb98a;margin:18px 0}
.field{display:block;width:100%;min-height:62px;padding:10px 14px;border-radius:12px;border:2px solid #8f86a0;background:#fff;color:var(--ink);font-size:1.35em;font-weight:700;text-align:center}
label.lb{display:block;font-weight:700;margin-bottom:6px}
.msg{margin-top:12px;padding:12px 14px;border-radius:12px;background:#e6edff;color:var(--ink);font-weight:700}
.msg::before{content:"🐾 "}
.hint{margin-top:10px;padding:12px 14px;border-left:6px solid var(--gold);background:#fff;border-radius:0 10px 10px 0}
.hint b{display:block;color:#7a5200;font-size:.82em}
.codebox{text-align:center;background:#13234f;color:#fff;border-radius:14px;padding:14px 10px}
.codebox strong{display:block;font-size:2.3em;line-height:1.4;color:var(--gold);letter-spacing:.08em}
.kk{background:var(--gold);color:#2a1c00;border-radius:8px;padding:0 6px;margin:0 2px}
.memo{margin-top:16px;padding:10px 14px;border:1px solid #5a70b3;border-radius:12px;background:#13234fcc;font-size:.86em;text-align:center}
.memo b{color:var(--gold);font-size:1.25em;margin-left:.3em}
.award{text-align:center;font-size:1.4em;font-weight:700;color:var(--red)}

/* 色ボタン */
.slots{display:flex;gap:8px;justify-content:center;margin-bottom:16px}
.slots i{flex:0 1 46px;aspect-ratio:1;border-radius:50%;border:3px dashed #b3a27a}
.slots i.f{border:3px solid #0003}
.colors{display:grid;grid-template-columns:1fr 1fr;gap:12px}
.colors button{min-height:84px;border:0;border-radius:18px;font-weight:700;font-size:1.25em;box-shadow:inset 0 -6px 0 #0003}
.colors button:active{transform:scale(.96)}

/* 写真問題 */
.photo{position:relative;margin-top:14px;aspect-ratio:4/3;border:6px solid #fff;box-shadow:0 3px 12px #0005;overflow:hidden;background:#cfd6e6}
.photo .zoom,.photo svg,.photo img{display:block;width:100%;height:100%}
.photo img{object-fit:cover;-webkit-touch-callout:none;pointer-events:none}
.photo small{position:absolute;right:6px;bottom:6px;background:#0b1735cc;color:#fff;font-size:12px;line-height:1;padding:5px 7px;border-radius:6px}

/* 五十音表 */
.kana{display:grid;grid-template-columns:repeat(5,1fr);gap:4px;margin-top:8px}
.kana button{border:1px solid #cdb98a;background:#fff;border-radius:8px;padding:3px 0 5px;min-height:48px;font-size:21px;font-weight:700;line-height:1.15;color:var(--ink)}
.kana button small{display:block;font-size:12px;color:var(--sub);font-weight:400}
.kana button.sel{background:var(--gold);border-color:var(--gold-d)}
.cipher{display:flex;flex-wrap:wrap;gap:6px;justify-content:center;margin:10px 0 4px}
.cipher span{min-width:42px;height:50px;padding:0 4px;display:grid;place-items:center;background:var(--ink);color:var(--gold);border-radius:8px;font-size:26px;font-weight:700;white-space:nowrap}
.cipher span.two{letter-spacing:-.38em;padding-right:.38em}
.cipher span.raw{background:transparent;color:var(--ink);border:2px solid var(--ink)}
.teach{background:var(--green);color:#fff;border-radius:14px;padding:16px 14px;text-align:center}
.teach .big{font-size:1.45em;font-weight:700;line-height:1.5}
.teach .big em{font-style:normal;color:#ffe08a;font-size:1.5em}
.strip{display:flex;justify-content:center;align-items:center;gap:3px;margin-top:10px;font-weight:700;font-size:17px}
.strip span{background:#fff;color:var(--ink);border-radius:7px;flex:0 1 34px;line-height:36px}
.strip span.a{background:var(--gold)}

/* タイトル */
.title{text-align:center;padding-top:8px}
.title svg{display:block;width:100%;height:auto;margin-bottom:-6px}
.title h1{font-size:clamp(34px,10.6vw,50px);line-height:1.25;font-weight:800;color:#fff;text-shadow:0 3px 0 var(--red),0 6px 18px #000a;padding:8px 0;
  user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;touch-action:none}
.title .lead{margin:4px 0 20px;color:#d9e3ff}
.role{display:block;width:100%;text-align:left;border:0;border-radius:16px;padding:16px 18px;background:var(--paper);color:var(--ink);box-shadow:0 5px 0 #c9b681}
.role:active{transform:translateY(4px);box-shadow:none}
.role b{display:block;font-size:34px;line-height:1.4}
.role em{display:block;margin-top:6px;font-style:normal;font-weight:700;color:var(--red);font-size:16px}
.role span{font-size:16px}
rt{font-size:.45em;font-weight:700}

.test{margin-top:30px;padding:16px;border:2px dashed #7c8fc6;border-radius:16px;font-size:16px}
.test h2{font-size:19px;color:var(--gold)}
.tr{display:grid;grid-template-columns:1fr 78px 78px;gap:8px;align-items:center;margin-top:8px;text-align:left;font-weight:700}
.tr small{display:block;font-size:13px;line-height:1.45;font-weight:400}
.tr b{text-align:center;font-size:14px;line-height:1.35}
.tbar{margin-bottom:12px;padding:8px 10px;border:2px dashed var(--gold);border-radius:12px;background:#13234f;font-size:15px;line-height:1.6}
.tbarh{display:flex;gap:8px;align-items:center}.tbarh b{flex:1}
.tbar summary{min-height:40px;line-height:40px;cursor:pointer;color:var(--gold);font-weight:700}.tbar details p{white-space:pre-line}
.mini{line-height:1.4}.test .mini{min-height:52px;padding:4px}

/* アクション */
#action{position:fixed;inset:0;z-index:20;background:#0b1735;touch-action:none;user-select:none;-webkit-user-select:none;-webkit-touch-callout:none;overflow:hidden}
#action canvas{position:absolute;inset:0;width:100%;height:100%;display:block}
.hud{position:absolute;left:0;right:0;top:0;padding:calc(10px + env(safe-area-inset-top)) 12px 0;display:flex;gap:10px;align-items:flex-start;pointer-events:none}
.hud .box{flex:1;background:#0b1735d9;border-radius:14px;padding:7px 14px 9px;color:#fff;font-weight:700;font-size:17px;line-height:1.4}
.hud .row{display:flex;justify-content:space-between;gap:8px}
.hud .bar{height:9px;border-radius:9px;background:#3a4d86;margin-top:5px;overflow:hidden}
.hud .bar i{display:block;height:100%;width:0;background:var(--gold)}
.hud .icon{pointer-events:auto;height:52px;width:52px}
#toast{position:absolute;left:12px;right:12px;top:25%;text-align:center;font-weight:800;font-size:clamp(24px,7.4vw,36px);line-height:1.35;color:#fff;
  -webkit-text-stroke:7px #0b1735;paint-order:stroke fill;pointer-events:none;opacity:0;white-space:pre-line}
#toast.go{animation:pop 1.7s ease-out}
@keyframes pop{0%{opacity:0;transform:scale(.6)}14%{opacity:1;transform:scale(1.08)}22%,75%{opacity:1;transform:scale(1)}100%{opacity:0;transform:translateY(-18px)}}
#jump{position:absolute;left:16px;right:16px;bottom:calc(18px + env(safe-area-inset-bottom));height:21%;min-height:100px;border-radius:26px;display:grid;place-items:center;
  font-size:40px;font-weight:800;color:#fff;background:var(--red);box-shadow:0 8px 0 var(--red-d);pointer-events:none}
#jump.down{transform:translateY(6px);box-shadow:0 2px 0 var(--red-d)}
#jump.cue{background:var(--gold);color:#2a1c00;box-shadow:0 8px 0 var(--gold-d)}
#pause{position:absolute;inset:0;background:#0b1735e6;display:grid;place-content:center;gap:18px;padding:24px;text-align:center}
#pause h2{color:#fff;font-size:30px}
#pause .btn{width:min(300px,80vw)}
#pause .btn.line{color:#fff;border-color:#8fa2da}
#confetti{position:fixed;inset:0;width:100%;height:100%;pointer-events:none;z-index:50}

/* 親用 */
.par{background:#fff;color:#1b2444;border-radius:14px;padding:18px;margin-bottom:16px;font-size:16px;line-height:1.65}
.par h2{font-size:20px;margin-bottom:8px}
.par textarea{width:100%;min-height:80px;border:2px solid #8f86a0;border-radius:10px;padding:10px;font-size:16px;background:#fff}
.par .out{word-break:break-all;background:#eef2fb;border-radius:10px;padding:10px;min-height:46px;margin:10px 0;font-family:ui-monospace,Menlo,monospace;font-size:15px;user-select:all;-webkit-user-select:all}
.par dl{margin:0}.par dt{font-weight:700;margin-top:12px}.par dd{margin:0;word-break:break-word}
.par .warn{color:#a3131f;font-weight:700}
.jumpRow{display:grid;grid-template-columns:1fr 92px 108px;gap:8px;align-items:center;padding:6px 0;border-bottom:1px solid #dfe3ee}
.jumpRow button,.mini{min-height:48px;border-radius:10px;border:1px solid #5a6fae;background:#eef2fb;color:#1b2444;font-size:15px;font-weight:700;padding:4px 10px}
@media (prefers-reduced-motion:reduce){#toast.go{animation-timing-function:step-end}}
</style>
</head>
<body>
<main id="app"></main>

<div id="action" hidden>
  <canvas id="cv"></canvas>
  <div class="hud">
    <div class="box"><div class="row"><span id="hudL"></span><span id="hudR"></span></div><div class="bar"><i id="hudBar"></i></div></div>
    <button class="icon" id="pauseBtn" aria-label="一時停止">⏸</button>
  </div>
  <div id="toast" aria-live="polite"></div>
  <div id="jump" hidden></div>
  <div id="pause" hidden><h2 id="pauseT"></h2><button class="btn gold" id="resume"></button><button class="btn line" id="quit"></button></div>
</div>
<canvas id="confetti" hidden></canvas>

<script>
"use strict";
/* ═════════ 文字の道具 ═════════ */
const $ = s => document.querySelector(s);
const esc = s => String(s).replace(/[&<>"']/g, c => "&#" + c.charCodeAt(0) + ";");
const KEY = [83, 110, 111, 119, 121, 78, 105, 103, 104, 116];
const mask = b => b.map((v, i) => v ^ ((KEY[i % KEY.length] + i * 7) & 255));
function encode(s) {
  return "enc:" + btoa(String.fromCharCode(...mask(new TextEncoder().encode(s))));
}
function D(s) {                                   // enc: が付いていれば元に戻す
  s = String(s == null ? "" : s);
  if (!s.startsWith("enc:")) return s;
  try {
    return new TextDecoder("utf-8", { fatal: true }).decode(mask(Uint8Array.from(atob(s.slice(4).trim()), c => c.charCodeAt(0))));
  } catch (e) { return "（設定エラー：enc文字列がこわれています）"; }
}

const KANA = [..."あいうえおかきくけこさしすせそたちつてとなにぬねのはひふへほまみむめもやゆよらりるれろわをん"];
const SMALL = { ぁ:"あ", ぃ:"い", ぅ:"う", ぇ:"え", ぉ:"お", っ:"つ", ゃ:"や", ゅ:"ゆ", ょ:"よ", ゎ:"わ", ゕ:"か", ゖ:"け" };
function toHira(s) {
  return s.replace(/゛/g, "\u3099").replace(/゜/g, "\u309A").normalize("NFKC")
    .replace(/[\u30A1-\u30F6]/g, c => String.fromCharCode(c.charCodeAt(0) - 0x60))
    .replace(/[ぁぃぅぇぉっゃゅょゎゕゖ]/g, c => SMALL[c]);
}
function norm(s) {                                // 全角半角・カタカナ・空白などの違いを吸収
  return toHira(String(s)).toLowerCase().replace(/[‐‑‒–—―−\-~〜]/g, "ー").replace(/[\s\u200B・、。,.!?'"「」『』()]/g, "");
}
const isRight = (input, answer) => norm(input) !== "" && D(answer).split("|").some(a => norm(a) === norm(input));

function cipherCells(text, shift) {               // 五十音をずらして1文字ずつの配列にする
  const out = [];
  for (const c of toHira(text).replace(/\s/g, "").normalize("NFD")) {
    if (c === "\u3099" || c === "\u309A") {
      if (out.length) {
        const p = out[out.length - 1], j = (p.t + c).normalize("NFC");
        p.t = [...j].length === 1 ? j : p.t + (c === "\u3099" ? "゛" : "゜");
      }
      continue;
    }
    const i = KANA.indexOf(c);
    out.push(i < 0 ? { t: c, raw: c !== "ー" } : { t: KANA[(((i + shift) % 46) + 46) % 46], raw: false });
  }
  return out;
}

/* ═════════ 保存 ═════════ */
const params = new URLSearchParams(location.search);
const URL_ROLE = { chu1: "中一", sho3: "小三" }[params.get("role")] || null;   // ?role=chu1 / ?role=sho3 で係を固定
const SAVE = "santa-haitatsu-miss" + (params.get("slot") ? "-" + params.get("slot") : "") + (URL_ROLE ? "-" + params.get("role") : "");
const fresh = () => ({ role: null, stage: 0, phase: "story", hints: 0, best: 0, hits: 0, sound: false });
// 中一と小三は、進み具合を別々に保存する（1台のスマホを順番に使ってもよい）
const KEY_OF = r => SAVE + "-" + r;
function loadChild(r) {
  const o = Object.assign(fresh(), { role: r });
  try { Object.assign(o, JSON.parse(localStorage.getItem(KEY_OF(r)) || "{}")); } catch (e) {}
  o.role = r; if (!(o.stage >= 0 && o.stage <= STAGES.length)) Object.assign(o, fresh(), { role: r }); return o;
}
try {                                             // 前の版の保存を引き継ぐ
  const old = JSON.parse(localStorage.getItem(SAVE) || "null");
  if (old && old.role && !localStorage.getItem(KEY_OF(old.role))) localStorage.setItem(KEY_OF(old.role), JSON.stringify(old));
  localStorage.removeItem(SAVE);
} catch (e) {}
let S = URL_ROLE ? loadChild(URL_ROLE) : fresh();
let testKeep = null;                              // テスト中は、本来の進み具合をここに預けて保存を止める
function save() { if (testKeep || !S.role) return; try { localStorage.setItem(KEY_OF(S.role), JSON.stringify(S)); } catch (e) {} }

/* ═════════ 進行 ═════════ */
const STAGES = [{ k: "散歩" }, { k: "謎", n: 0 }, { k: "縄跳び" }];   // お散歩 → 手紙さがし → 煩悩縄跳び → 最後
const LAST = STAGES.length;                       // = 最終暗号
const kari = o => o && o.仮 ? "（仮）" : "";          // まだ決まっていない項目の印
const SOLO = true;               // true なら1人ずつ遊ぶ
const other = r => r === "中一" ? "小三" : "中一";
const L = (a, b) => S.role === "小三" ? b : a;    // 記録担当用, 捜索担当用
const codeOf = (i, role) => {
  const s = STAGES[i];
  const c = s.k === "謎" ? 設定.謎[s.n][role].相方コード : (設定[s.k].相方コード || {})[role];
  return D(c || "");
};
const stageName = i => i === LAST ? "最後の指令" : STAGES[i].k === "謎" ? "手紙さがし"
  : STAGES[i].k === "散歩" ? "お散歩" : "煩悩縄跳び";
const NM = r => 設定.呼び名[r] || r;
const ROLE = () => NM(S.role) + L("へ", " へ");
const nameFor = i => L(stageName(i), i === LAST ? "さいごの おしらせ" : STAGES[i].k === "謎" ? "手紙さがし" : STAGES[i].k === "散歩" ? "おさんぽ" : "ぼんのう なわとび");
function go(stage, phase) { Object.assign(S, { stage, phase, hints: 0 }); save(); render(); }

/* ═════════ 画面 ═════════ */
const app = $("#app");
let wrongN = 0, picked = [];
function page(html) { app.innerHTML = html; scrollTo(0, 0); }

function topBar() {
  const done = S.stage + (S.phase === "clear" ? 1 : 0);
  return `<header class="top"><button class="icon" data-do="home" aria-label="タイトルへ">🏠</button><ol class="stamps" aria-label="進み具合">` +
    STAGES.map((s, i) => {
      const c = (s.k === "謎" ? "" : "act ") + (i < done ? "on" : i === S.stage ? "now" : "");
      const t = s.k === "散歩" ? `<span class="e">🐕</span>` : s.k === "縄跳び" ? `<span class="e">➰</span>` : i < done ? "済" : "✉";
      return `<li class="${c}" aria-label="${stageName(i)}${i < done ? " クリア" : ""}">${t}</li>`;
    }).join("") +
    `</ol><button class="icon" data-do="sound" aria-label="音のオンオフ">${S.sound ? "🔊" : "🔇"}</button></header>`;
}
// 先に進んだ後でも、相方が困らないように直前の自分のコードを出しておく
function memo() {
  const i = Math.min(S.stage, LAST - 1) - 1;
  if (i < 0 || SOLO) return "";
  return `<p class="memo">${L("相方に伝えるコード（" + stageName(i) + "）", "あいかたに つたえる コード")}<b>${esc(codeOf(i, S.role))}</b></p>`;
}
const slip = (l, r, body) => `<section class="slip"><div class="slip-h"><span>${l}</span><small>${r}</small></div>${body}</section>`;

function render() { renderMain(); if (testKeep) testBar(); }
function renderMain() {
  document.body.classList.toggle("kid", S.role === "小三");
  if (!S.role) return title();
  if (S.phase === "story") return story();
  if (S.stage === LAST) return S.phase === "done" ? ending() : final();
  if (S.phase === "clear") return clear();
  STAGES[S.stage].k === "謎" ? puzzle() : intro();
}

function title() {
  document.body.classList.remove("kid");
  page(`<div class="title">
  <svg viewBox="0 0 360 190" aria-hidden="true">
    <circle cx="272" cy="58" r="40" fill="#f8e2a0"/><circle cx="260" cy="48" r="6" fill="#e6c977"/><circle cx="284" cy="70" r="9" fill="#e6c977"/>
    <g transform="translate(214 24)" fill="#0a1433" stroke="#0a1433" stroke-linecap="round" stroke-linejoin="round">
      <path d="M2 44q0-14 10-12q6 1 6 10h34q4-18 16-20q6 0 4 6q-3 24-16 30H22Q6 58 2 44z"/><path d="M-4 70h66q12 0 12-12M16 58v12M50 58v12" fill="none" stroke-width="3.4"/>
      <path d="M22 42q0-20 13-21q13 1 13 21z"/><circle cx="34" cy="15" r="7.5"/><path d="M26 12q4-14 18-9l6 7" stroke-width="3"/><circle cx="51" cy="11" r="2.6"/><path d="M46 32l14-5" stroke-width="5"/><path d="M50 42q-2-18 10-24q14 6 8 22z" fill="#c2232e" stroke="none"/></g>
    <g fill="#fff6df"><path d="M196 92l20 5-5 22-20-5z"/><path d="M150 84l17-8 9 19-17 8z"/><path d="M112 118l22 0 0 22-22 0z" transform="rotate(14 123 129)"/><path d="M232 112l16-9 10 18-16 9z"/></g>
    <g stroke="#c2232e" stroke-width="2.4"><path d="M199 99l11 3M198 105l9 2M156 86l9-4M159 92l8-4M117 126l12 3M116 132l9 2M240 113l8-5M243 118l7-4"/></g>
    <path d="M0 190V150l36-26 36 26v-14l44-30 44 30v18l34-24 36 24v-8l46-32 46 32v6l20-14 18 12v40z" fill="#101f49"/>
    <path d="M0 152l36-28 36 28M72 138l44-32 44 32M160 156l34-26 36 26M230 148l46-34 46 34M322 154l20-15 18 13" fill="none" stroke="#eef4ff" stroke-width="7" stroke-linecap="round" stroke-linejoin="round"/>
    <g fill="#f5c24b"><path d="M28 156h16v16H28zM96 148h14v16H96zM122 148h14v16h-14zM187 162h14v14h-14zM262 152h12v18h-12zM280 152h12v18h-12z"/></g>
  </svg>
  <h1 id="ttl">もみとがく<br>からの試練</h1>
  <p class="lead">じぶんの ボタンを おしてね</p>
    <div class="stack">${[["中一", NM("中一"), "🎁", "お散歩・手紙さがし・縄跳び"], ["小三", NM("小三"), "🎁", "おさんぽ・手紙さがし・なわとび"]].map(([r, n, ic, sub]) => {
      const c = loadChild(r), started = !!localStorage.getItem(KEY_OF(r));
      const st = !started ? "はじめから" : c.phase === "done" ? "クリア！ 🎄" : "つづきから：" + (c.phase === "story" ? "はじめ" : stageName(c.stage));
      return `<button class="role" data-role="${r}"><b>${ic} ${n}</b><span>${sub}</span><em>${st}</em></button>`; }).join("")}
    </div>${設定.テストボタンを表示 ? `<section class="test"><h2>テスト（親用）</h2><p>更新：${VERSION}<br>進み具合には影響しません</p>
      <div class="tr"><span></span><b>${NM("中一")}</b><b>${NM("小三")}</b></div>
      ${TESTS.map(([n, stage, phase]) => `<div class="tr"><span>${n}${rowKari(stage, phase)}${placeNote(stage, phase)}</span>${["中一", "小三"].map(r =>
        `<button class="mini" data-test="${stage},${phase}" data-as="${r}" aria-label="${n.replace("<br>", " ")} ${NM(r)}">開く</button>`).join("")}</div>`).join("")}</section>` : ""}</div>`);
  const h = $("#ttl"); let tm = 0;
  h.addEventListener("pointerdown", () => { clearTimeout(tm); tm = setTimeout(parentMenu, 設定.親メニューを開く長押しの秒数 * 1000); });
  for (const e of ["pointerup", "pointercancel", "pointerleave"]) h.addEventListener(e, () => clearTimeout(tm));
  h.addEventListener("contextmenu", e => e.preventDefault());
}

function story() {
  page(slip("もみとがくからの試練", ROLE(), `
  <p class="q" style="text-align:center">🐕 🐕‍🦺</p>
  <p class="body" style="text-align:center;font-size:1.15em;font-weight:700;margin-top:8px">${L("プレゼントは僕たちが隠した！\n今からゲームをクリアして\nプレゼントをゲットしてね！", "プレゼントは 僕たちが 隠した！\n今から ゲームを クリアして\nプレゼントを ゲットしてね！")}</p>
  <hr class="rule"><button class="btn" data-do="begin">${L("試練をはじめる", "しれんを はじめる！")}</button>`));
}

const kanaTable = () => {
  const cells = []; KANA.forEach((c, i) => {
    cells.push(`<button type="button" data-kana><small>${i + 1}</small>${c}</button>`);
    if (c === "や" || c === "ゆ") cells.push("<span></span>");
  });
  return `<div class="kana">${cells.join("")}</div>`;
};
const form = (name, label, num, btn) => `<form data-form="${name}"><label class="lb" for="ans">${label}</label>
  <input class="field" id="ans" autocomplete="off" autocapitalize="off" autocorrect="off" spellcheck="false" enterkeyhint="done" ${num ? 'inputmode="numeric"' : ""}>
  <div style="height:14px"></div><button class="btn">${btn}</button><div id="msg" role="status"></div></form>`;

function puzzle() {
  const n = STAGES[S.stage].n, q = 設定.謎[n][S.role], finding = S.phase !== "quiz";
  const names = [L("場所のヒント", "ばしょの ヒント"), L("考え方", "考え方"), L("ほぼ答え", "ほとんど 答え")];
  const from = finding ? 0 : 1, max = finding && D(q.ヒント[0]) ? 1 : 0, shown = Math.max(S.hints, from);   // ヒントは「場所のヒント」だけ（空なら出さない）
  const hints = q.ヒント.slice(from, shown).map((h, i) => `<div class="hint"><b>${names[from + i]}</b>${esc(tpl(D(h)))}</div>`).join("");
  const hintBtn = shown < max ? `<div style="height:14px"></div><button class="btn line" data-do="hint">💡 ${L("ヒントを見る", "ヒントを 見る")}</button>` : "";
  const no = "✉ " + L("手紙さがし", "手紙さがし") + kari(設定.謎[n]);
  if (finding) {
    page(topBar() + slip(no, L("手紙を探せ", "手紙を さがそう"), `<p class="q">${esc(D(q.場所))}</p><hr class="rule">
      <button class="btn" data-do="found">✉️ ${L("手紙を見つけた！", "手紙を 見つけた！")}</button>${hints}${hintBtn}`) + memo());
  } else {
    picked = [];
    const isColor = q.入力 === "色";
    page(topBar() + slip(no, L("問題", "もんだい"), `<p class="q">${esc(D(q.問題))}</p>${q.写真 ? `<div class="photo" id="photo"></div>` : ""}<hr class="rule">` +
      (isColor ? `<div class="slots" id="slots"></div><div class="colors">${設定.色ボタン.map((c, i) =>
          `<button type="button" data-color="${i}" style="background:${c.色};color:${c.文字色}">${esc(c.表示)}</button>`).join("")}</div>
          <div style="height:14px"></div><button class="btn line" data-do="undo">↩ ひとつ もどす</button><div id="msg" role="status"></div>`
        : form("answer", L("答え", "答え"), q.入力 === "数字", L("答え合わせ", "答え合わせ"))) +
      (q.五十音表 ? `<hr class="rule"><p class="lb"><b>五十音表</b></p>${kanaTable()}` : "") + hints + hintBtn) + memo());
    if (isColor) drawSlots();
    if (q.写真) drawPhoto(q.写真);
  }
}
// 写真問題：ヒントを見るたびに、写真が少しずつ引いて見える
function drawPhoto(f) {
  const z0 = Math.max(1, f.拡大), z = 1 + (z0 - 1) * [1, 1, .42, .12][Math.min(3, S.hints)], box = $("#photo");
  const show = (inner, note) => { box.innerHTML = `<div class="zoom">${inner}</div>${note}`; const k = box.firstChild; k.style.transformOrigin = `${f.横 * 100}% ${f.縦 * 100}%`; k.style.transform = `scale(${z})`; };
  const art = () => show(PHOTO_ART[f.仮の絵] || PHOTO_ART.A, '<small>仮の絵</small>');
  if (!f.ファイル) return art();
  const im = new Image(); im.alt = "問題の写真";
  im.onload = () => { if (!box.isConnected) return; show("", ""); box.firstChild.append(im); }; im.onerror = () => { if (box.isConnected) art(); };
  im.src = f.ファイル;
}
const PHOTO_ART = {
  D: (() => {   // 台所（仮の絵）
    let o = '<rect width="400" height="300" fill="#f4efe6"/>'; for (let x = 0; x < 400; x += 32) for (let y = 0; y < 150; y += 32) o += `<rect x="${x + 1}" y="${y + 1}" width="30" height="30" fill="#ffffff" stroke="#d9d2c4"/>`;
    o += '<rect y="150" width="400" height="18" fill="#9aa3ad"/><rect y="168" width="400" height="132" fill="#c99b62"/><path d="M0 230H400" stroke="#a8804f" stroke-width="3"/><circle cx="120" cy="200" r="6" fill="#6b4b2a"/><circle cx="280" cy="200" r="6" fill="#6b4b2a"/>';
    o += '<rect x="40" y="120" width="150" height="30" rx="4" fill="#2f3439"/><circle cx="80" cy="135" r="11" fill="#555c63"/><circle cx="150" cy="135" r="11" fill="#555c63"/><path d="M58 96h44v24H58z" fill="#c0392b"/><path d="M50 96h60" stroke="#8e2a20" stroke-width="5"/><rect x="74" y="86" width="12" height="10" rx="3" fill="#8e2a20"/>';
    o += '<rect x="240" y="104" width="120" height="46" rx="6" fill="#dfe6ec"/><path d="M300 104V78q0-12 14-12" fill="none" stroke="#9aa3ad" stroke-width="6"/><rect x="214" y="60" width="18" height="58" rx="4" fill="#7a5233"/><path d="M200 118h46" stroke="#555" stroke-width="5"/>';
    return `<svg viewBox="0 0 400 300" preserveAspectRatio="xMidYMid slice" aria-hidden="true">${o}</svg>`;
  })(),
  C: (() => {   // 玄関（仮の絵）
    let o = '<rect width="400" height="300" fill="#efe6d6"/><rect x="40" y="0" width="200" height="190" fill="#8b5a33"/><rect x="58" y="18" width="164" height="70" rx="4" fill="#7a4d2b"/><rect x="58" y="102" width="164" height="70" rx="4" fill="#7a4d2b"/><circle cx="214" cy="110" r="8" fill="#d9b25a"/><rect x="200" y="104" width="30" height="8" rx="4" fill="#d9b25a"/>';
    o += '<rect y="190" width="400" height="110" fill="#9a9389"/>'; for (let x = 0; x < 400; x += 50) o += `<path d="M${x} 190V300" stroke="#7d776e" stroke-width="3"/>`; o += '<path d="M0 245H400" stroke="#7d776e" stroke-width="3"/><rect x="250" y="168" width="150" height="24" fill="#c9bfae"/>';
    o += '<rect x="70" y="205" width="150" height="70" rx="8" fill="#3f6e8c"/><path d="M80 215h130M80 230h130M80 245h130M80 260h130" stroke="#5b8cac" stroke-width="5"/>';
    for (const [x, y, c] of [[262, 214, "#c2232e"], [312, 220, "#c2232e"], [262, 262, "#2b2b33"], [314, 266, "#2b2b33"]]) o += `<path d="M${x} ${y}q0-14 14-14h14q10 0 14 12l6 6q2 8-6 8h-36q-6 0-6-12z" fill="${c}"/><rect x="${x}" y="${y + 10}" width="50" height="5" rx="2" fill="#fff"/>`;
    return `<svg viewBox="0 0 400 300" preserveAspectRatio="xMidYMid slice" aria-hidden="true">${o}</svg>`;
  })(),
  A: (() => {
    const col = ["#b23a48", "#2f6690", "#e9c46a", "#3a7d44", "#6d597a", "#f1e3c6", "#d9772b", "#264653"]; let o = '<rect width="400" height="300" fill="#d9c7a7"/><rect x="30" y="10" width="340" height="280" fill="#7a4a28"/>';
    [22, 112, 202].forEach((y, j) => { o += `<rect x="42" y="${y}" width="316" height="78" fill="#3d2413"/>`; let x = 44, i = j * 3;
      while (x < 336) { const w = 15 + (i * 7) % 12, h = 56 + (i * 11) % 19, c = col[i % 8]; o += `<g><rect x="${x}" y="${y + 78 - h}" width="${w}" height="${h}" fill="${c}"/><rect x="${x}" y="${y + 78 - h + 8}" width="${w}" height="4" fill="#fff8"/><rect x="${x + w / 2 - 2}" y="${y + 78 - h + 18}" width="4" height="${h - 34}" fill="#fff9"/><rect x="${x + w - 2}" y="${y + 78 - h}" width="2" height="${h}" fill="#0003"/></g>`; x += w + 1; i++; } });
    return `<svg viewBox="0 0 400 300" preserveAspectRatio="xMidYMid slice" aria-hidden="true">${o}</svg>`;
  })(),
  B: (() => {
    let o = '<rect width="400" height="300" fill="#d7ecf2"/>'; for (let x = 0; x < 400; x += 40) o += `<path d="M${x} 0V230" stroke="#fff" stroke-width="3"/>`; for (let y = 0; y < 230; y += 40) o += `<path d="M0 ${y}H400" stroke="#fff" stroke-width="3"/>`;
    o += '<rect y="236" width="400" height="64" fill="#b9c7cf"/><path d="M60 40h26v70" fill="none" stroke="#8d99a3" stroke-width="9"/><path d="M72 108h28l8 20H64z" fill="#8d99a3"/><rect x="40" y="168" width="330" height="104" rx="26" fill="#fff"/><path d="M58 182H352V206Q205 222 58 206z" fill="#63bfe0"/><path d="M70 192q16-7 32 0t32 0 32 0 32 0 32 0 32 0 32 0 32 0" fill="none" stroke="#d8f4ff" stroke-width="4"/>';
    o += '<ellipse cx="262" cy="182" rx="34" ry="19" fill="#ffd23f"/><circle cx="284" cy="158" r="17" fill="#ffd23f"/><path d="M299 156l18 5-17 7z" fill="#f08a24"/><circle cx="289" cy="153" r="3" fill="#222"/><path d="M240 178q16 18 34 2q-12-10-34-2z" fill="#eeb500"/><path d="M228 196q36 12 72 0" stroke="#d8f4ff" stroke-width="4" fill="none"/>';
    for (const [x, y, q] of [[120, 178, 13], [142, 172, 17], [166, 179, 12], [330, 178, 11]]) o += `<circle cx="${x}" cy="${y}" r="${q}" fill="#fffd" stroke="#bfe3ee"/>`;
    return `<svg viewBox="0 0 400 300" preserveAspectRatio="xMidYMid slice" aria-hidden="true">${o}</svg>`;
  })()
};
// 小三の「行く日」を文に入れる
function tpl(t) {
  const f = 設定.最終暗号.小三, m = D(f.月), d = D(f.日);
  return String(t).replace(/\{月\}/g, m).replace(/\{日\}/g, d).replace(/\{曜日\}/g, D(f.曜日)).replace(/\{日-1\}/g, +d - 1).replace(/\\n/g, "\n");
}
function answerOf(q) {
  if (q.答え === "=日" || q.答え === "=月") { const v = D(設定.最終暗号.小三[q.答え.slice(1)]); return [v, v + "本", v + "ほん", v + "こ", v + "個", v + q.答え.slice(1)].join("|"); }
  return D(q.答え);
}
function drawSlots() {
  const len = D(設定.謎[STAGES[S.stage].n][S.role].答え).split(",").length;
  $("#slots").innerHTML = Array.from({ length: len }, (_, i) => picked[i] == null ? "<i></i>" : `<i class="f" style="background:${設定.色ボタン[picked[i]].色}"></i>`).join("");
}
function say(text) { const m = $("#msg"); if (m) m.innerHTML = `<p class="msg">${esc(text)}</p>`; }
function wrong() { const a = 設定.はげまし[S.role]; say(a[wrongN++ % a.length]); beep(220, .15); }

function intro() {
  const name = 設定.散歩.犬の名前[S.role];
  if (STAGES[S.stage].k === "散歩") {
    page(topBar() + slip(L("特別任務", "とくべつ にんむ"), "アクション1", `<p class="award"><span${設定.散歩.犬の毛色[S.role] === "黒柴" ? ' style="filter:grayscale(1) brightness(.45)"' : ""}>🐕</span> ${esc(設定.散歩.タイトル[S.role])}</p><hr class="rule">
    <p class="q">${L("女の子ではなく、犬が当たらないように守ろう。", "女の子じゃなくて、犬が 当たらないように まもってね。")}</p>
    <p class="body" style="margin-top:12px">${L(
`画面を指でなぞると、女の子が左右に動く。
${esc(name)}はリードに引かれて、少し遅れてついてくる。急に曲がると大きく振れるので注意。
「くんくん…」と出たら、匂いにつられて横へ寄る合図だ。

ゴールまで${設定.散歩.ゴールの距離}m。当たっても大丈夫、最後まで歩ける。`,
`がめんを ゆびで なぞると、女の子が うごくよ。
${esc(name)}は 少し おくれて ついて くるよ。
「くんくん…」と 出たら、よこに 行こうと するよ。

ゴールまで ${設定.散歩.ゴールの距離}メートル。ぶつかっても だいじょうぶ！`)}</p><hr class="rule">
    <button class="btn" data-do="walk">${L("お散歩に出発", "おさんぽに しゅっぱつ！")}</button>`) + memo());
  } else {
    const r = 設定.縄跳び.難易度[S.role];
    page(topBar() + slip(L("特別任務", "とくべつ にんむ"), "アクション2", `<p class="award">➰ ${L("煩悩縄跳び", "ぼんのう なわとび")}</p><hr class="rule">
    <p class="q">${L(`${r.目標回数}回連続で跳べ！`, `${r.目標回数}回 つづけて とぼう！`)}</p>
    <p class="body" style="margin-top:12px">${L(
`縄が足元に来る瞬間に、画面をタップして跳ぶ。画面のどこを押してもいい。
着地するまで次は跳べない。連打ではなくリズムが大事だ。

引っかかったら0回からやり直し。だんだん速くなるぞ。`,
`なわが 足の ところに 来たら、ボタンを おして とぶよ。
ボタンが 黄色く 光ったら「今！」の あいず。

ひっかかったら 0回から もういちど。
あせらなくて いいからね。`)}</p>${S.best ? `<p class="msg">${L("最高記録", "さいこう きろく")}：${S.best}${L("回", "回")}</p>` : ""}<hr class="rule">
    <button class="btn" data-do="rope">${L("縄跳びを始める", "なわとびを はじめる！")}</button>`) + memo());
  }
}

function clear() {
  const s = STAGES[S.stage], lastPuzzle = S.stage === LAST - 1;
  let extra = "";
  if (s.k === "散歩") {
    const t = 設定.散歩.称号.find(t => S.hits <= t.まで) || 設定.散歩.称号[設定.散歩.称号.length - 1];
    extra = `<p class="award">${esc(t[S.role])}</p><p style="text-align:center">${L("当たった回数", "ぶつかった 回数")}：${S.hits}${L("回", "回")}</p>`;
  } else if (s.k === "縄跳び") extra = `<p class="award">${L("煩悩、退散！", "ぼんのうが きえた！")}</p>`;
  else {
    const q = 設定.謎[s.n][S.role];
    extra = `<p class="award">${L("キーワード確認！", "キーワード、せいかい！")}</p>` +
      (q.キーワード ? `<div class="codebox" style="margin-top:12px">キーワードを記録した<strong>${esc(D(q.キーワード))}</strong></div>` : "") +
      (q.かけら ? `<div class="codebox" style="margin-top:12px">${L("答えの中の光った字が<br>記録のかけらだ", "こたえの 中の 光った 字が<br>メモの かけらだよ")}<strong>${D(q.かけら).replace(/\[([^\]]*)\]|([^\[]+)/g, (m, a, b) => a ? `<span class="kk">${esc(a)}</span>` : `<span style="opacity:.55">${esc(b)}</span>`)}</strong></div>` : "");
  }
  page(topBar() + slip("クリア！", nameFor(S.stage), extra + `<hr class="rule">` + (lastPuzzle
    ? `<p class="q">${L("全ての試練を乗りこえた！\nもみとがくから最後の指令が届いてるよ。", "ぜんぶ クリア！\nもみと がくから おしらせが 来て いるよ。")}</p><div style="height:18px"></div>
       <button class="btn" data-do="final">${L("最後の指令を見る", "おしらせを 見る")}</button>`
    : SOLO ? `<button class="btn" data-do="next">${L("次へ進む", "つぎへ すすむ")}</button>`
    : `<div class="codebox">${L("相方にこの言葉を教えよう", "あいかたに この ことばを 教えてね")}<strong>${esc(codeOf(S.stage, S.role))}</strong></div><hr class="rule">` +
      form("code", L("相方のスマホに出た言葉", "あいかたの スマホに 出た ことば"), false, L("次へ進む", "つぎへ すすむ")))) + (lastPuzzle ? memo() : ""));
}

function final() {
  if (設定.最終暗号[S.role].方式 === "ならべかえ") return reveal();
  if (設定.最終暗号[S.role].方式 === "指令") return order();
  const me = 設定.最終暗号[S.role], n = 設定.最終暗号[SOLO ? S.role : other(S.role)].ずらす数;
  const ex = 10 + n < 46 ? 10 + n : 45, strip = [];
  for (let i = ex; i >= ex - n; i--) strip.push(`<span class="${i === ex - n ? "a" : ""}">${KANA[i]}</span>`);
  const shortStrip = strip.length > 7 ? [strip[0], "…", strip[strip.length - 1]] : strip;
  page(topBar() + `<div class="stack">` + slip(L("最後の記録", "さいごの メモ") + kari(me), L("君のプレゼントの場所", "きみの プレゼントの ばしょ"), `
    <p class="q">${L("暗号になっていて、このままでは読めない。", "あんごうに なって いて、読めないよ！")}</p>
    <div class="cipher">${cipherCells(D(me.プレゼント場所), me.ずらす数).map(c => `<span class="${c.raw ? "raw" : c.t.length > 1 ? "two" : ""}">${esc(c.t)}</span>`).join("")}</div>
    ${keywordsBox()}<p class="body" style="margin-top:8px">${SOLO ? L("サンタの解読メモが下にある。それを使って読もう。", "下の サンタの メモを 見て 読んでね。") : L("解き方は、相方のスマホにだけ出ている。教えてもらおう。", "読み方は、あいかたの スマホに だけ 出て いるよ。教えて もらおう。")}</p><hr class="rule">` +
    form("place", L("読めた場所を入力（ひらがなでOK）", "読めた ばしょを 入れてね"), false, L("この場所だ！", "ここだ！")) +
    `<hr class="rule"><p class="lb"><b>${L("五十音表", "ひらがなの ひょう")}</b></p><p class="body" style="font-size:.86em">${L(
      "数字の順に数える。「あ」の前は「ん」に戻る。「゛」「゜」は付けたまま読む。文字を押すと印が付く。",
      "数字の じゅんに 数えるよ。「あ」の 前は「ん」だよ。「゛」「゜」は そのまま つけてね。おすと しるしが つくよ。")}</p>${kanaTable()}`) +
    `<section class="teach"><p>${SOLO ? L("サンタの解読メモ", "サンタの ひみつの メモ") : L("相方に教える解読コード", "あいかたに 教えて あげてね")}</p>
      <p class="big">${SOLO ? "この" : L("相方", "あいかた") + "の"}${L("暗号", "あんごう")}は、<br><em>${n}</em>${L("文字もどして", "文字 もどして ")}<br>${L("読むんだよ", "読むんだよ")}</p>
      <div class="strip">${shortStrip.reverse().join("←")}</div>
      <p style="margin-top:8px">${L("例", "れい")}：「${KANA[ex]}」→「${KANA[ex - n]}」</p></section></div>` + memo());
}

function keywordsBox() {
  const k = 設定.謎.map(q => q[S.role].キーワード).filter(Boolean).map(D);
  return k.length ? `<p class="body" style="margin-top:10px">これまでに記録したキーワード</p><div class="cipher">${k.map(w => `<span class="raw" style="padding:0 10px;font-size:22px">${esc(w)}</span>`).join("")}</div>` : "";
}
// 中一：キーワードを並べて、最後の指令を出す
function order() {
  const f = 設定.最終暗号[S.role];
  page(topBar() + slip(L("最後の指令", "さいごの おしらせ"), "もみとがくより", `<p class="q">${L("全ての試練を乗りこえた！", "ぜんぶ クリア！ すごいぞ！")}</p><hr class="rule">
    <p style="text-align:center">${esc(f.見出し || "")}</p>
    <p class="award" style="font-size:1.8em;line-height:1.45;margin:6px 0 4px;white-space:pre-line">${esc(placeText(S.role))}</p>
    <p class="body" style="text-align:center">${esc(f.ひとこと || "")}</p><hr class="rule">
    <button class="btn gold" data-do="gotit">${esc(f.ボタン || "OK")}</button>`));
}
// 小三：集めたかけらを ならべかえて、行く日を当てる
let tiles = [], placed = [];
function reveal() {
  const f = 設定.最終暗号[S.role];
  const parts = []; 設定.謎.forEach(q => { const k = q[S.role].かけら; if (k) D(k).replace(/\[([^\]]*)\]/g, (m, a) => parts.push(a)); });
  if (!tiles.length || tiles.length !== parts.length) { tiles = parts.map((t, i) => ({ t, i })).sort((a, b) => ((a.i * 7 + 3) % 11) - ((b.i * 7 + 3) % 11)); placed = []; }
  page(topBar() + slip(L("最後の指令", "さいごの おしらせ"), "もみとがくより", `<p class="q">${esc(f.説明 || "")}</p>
    <div class="cipher" style="min-height:58px;margin-top:14px">${tiles.map((x, j) => `<span class="raw" style="padding:0">${placed.includes(j) ? "" : `<button type="button" data-tile="${j}" style="all:unset;display:block;min-width:52px;line-height:50px;font-size:26px;text-align:center;cursor:pointer">${esc(x.t)}</button>`}</span>`).join("")}</div>
    <p class="body" style="text-align:center">${L("↓ 順番に押していこう", "↓ じゅんばんに おしてね")}</p>
    <div class="cipher" style="min-height:58px">${placed.map(j => `<span>${esc(tiles[j].t)}</span>`).join("") || '<span class="raw" style="opacity:.4">？</span>'}</div>
    <p class="body" style="text-align:center;font-size:.86em">${esc(f.形 || "")}</p>
    <div id="msg" role="status"></div><hr class="rule"><button class="btn line" data-do="untile">↩ ひとつ もどす</button>`));
}
function ending() {
  page(`<div style="text-align:center;padding:22px 0 16px"><p style="font-size:64px;line-height:1.2" aria-hidden="true">🎄</p>
    <h1 style="font-size:clamp(30px,9vw,42px);line-height:1.35;color:var(--gold)">メリー<br>クリスマス！</h1></div>` +
    slip(L("試練クリア！", "しれん クリア！"), "もみとがくより", `<p>${esc(設定.最終暗号[S.role].見出し || "")}</p>
    <p class="award" style="font-size:1.6em;white-space:pre-line">${esc(placeText(S.role))}${kari(設定.最終暗号[S.role])}</p><hr class="rule">
    <p class="body">${SOLO ? 設定.最終暗号[S.role].最後の言葉 || L("見事じゃ。君はもう立派なサンタじゃな。\nさあ、迎えに行っておいで。", (設定.最終暗号[S.role].方式 === "ならべかえ" ? "よく がんばったのう！ もう りっぱな サンタじゃ。\nたのしみに して いるんじゃぞ！" : "よく がんばったのう！ もう りっぱな サンタじゃ。\nさあ、とりに 行って おいで！")) + "</p>" : L("見事じゃ。2人とも、もう立派なサンタじゃな。\nさあ、迎えに行っておいで。", "よく がんばったのう！ もう りっぱな サンタじゃ。\nさあ、とりに 行って おいで！") + `</p><hr class="rule">
    <p class="body">${L("相方がまだ解いている途中なら、解読コードを教えてあげよう。", "あいかたが まだ といて いたら、教えて あげてね。")}</p>
    <div style="height:12px"></div><button class="btn line" data-do="again">${L("解読コードをもう一度見る", "教える コードを もういちど 見る")}</button>`}`));
}

/* ═════════ 操作 ═════════ */
app.addEventListener("click", e => {
  const b = e.target.closest("button"); if (!b) return;
  if (b.dataset.role) { S = loadChild(b.dataset.role); save(); return render(); }
  if (b.dataset.kana != null) { const on = b.classList.contains("sel"); app.querySelectorAll(".kana .sel").forEach(x => x.classList.remove("sel")); if (!on) b.classList.add("sel"); return; }
  if (b.dataset.color) return tapColor(+b.dataset.color);
  if (b.dataset.tile) { placed.push(+b.dataset.tile); beep(500 + placed.length * 60, .08);
    if (placed.length === tiles.length) { const w = placed.map(j => tiles[j].t).join("");
      if (isRight(w, D(設定.最終暗号[S.role].正解))) { tiles = []; placed = []; go(LAST, "done"); party(260); buzz([80, 60, 80, 60, 240]); return jingle(); }
      reveal(); say(L("ホッホッホ、惜しいのう。順番を変えてみよう。", "ホッホッホ、おしいのう。「〇〇がつ 〇〇にち」の じゅんばんに して みよう。")); placed = []; setTimeout(() => { if (S.phase === "final" && $("#msg")) reveal(); }, 1600); beep(220, .15); return; }
    return reveal(); }
  if (b.dataset.test) return startTest(b.dataset.test, b.dataset.as);
  switch (b.dataset.do) {
    case "endtest": return endTest();
    case "home": return testKeep ? endTest() : title();
    case "skip": return testSkip();
    case "begin": return go(0, "place");
    case "found": return go(S.stage, "quiz");
    case "hint": { const y = scrollY, v = $("#ans") && $("#ans").value, p = picked;
      S.hints = Math.max(S.hints, S.phase === "quiz" ? 1 : 0) + 1; save(); render();
      if (v) $("#ans").value = v; if (p.length && $("#slots")) { picked = p; drawSlots(); } return scrollTo(0, y); }
    case "undo": picked.pop(); return drawSlots();
    case "walk": return launch("walk");
    case "rope": return launch("rope");
    case "final": return go(LAST, "final");
    case "next": return go(S.stage + 1, "place");
    case "untile": placed.pop(); return reveal();
    case "gotit": go(LAST, "done"); party(260); buzz([80, 60, 80, 60, 240]); return jingle();
    case "again": return go(LAST, "final");
    case "sound": S.sound = !S.sound; save(); b.textContent = S.sound ? "🔊" : "🔇"; return beep(660, .12);
  }
});
function tapColor(i) {
  const ans = D(設定.謎[STAGES[S.stage].n][S.role].答え).split(",").map(s => s.trim());
  if (picked.length >= ans.length) return;
  picked.push(i); drawSlots(); beep(440 + i * 90, .1);
  if (picked.length === ans.length) {
    const ok = picked.every((p, k) => 設定.色ボタン[p].名前 === ans[k]), at = S.stage;
    setTimeout(() => { if (S.stage !== at || S.phase !== "quiz" || !$("#slots")) return;
      if (ok) win(); else { wrong(); picked = []; drawSlots(); } }, 450);
  }
}
app.addEventListener("submit", e => {
  e.preventDefault();
  const v = $("#ans").value, f = e.target.dataset.form;
  if (!norm(v)) return say(L("まずは入力してみよう。", "まずは 答えを 入れてみよう。"));
  if (f === "answer") return isRight(v, answerOf(設定.謎[STAGES[S.stage].n][S.role])) ? win() : wrong();
  if (f === "code") {
    if (isRight(v, codeOf(S.stage, other(S.role)))) { beep(880, .15); return go(S.stage + 1, "place"); }
    if (isRight(v, codeOf(S.stage, S.role))) return say(L("それは君のコードじゃ。相方のスマホに出た言葉を聞いておくれ。", "それは きみの ことばじゃよ。あいかたの スマホを 見せて もらおう。"));
    return say(L("その言葉ではないようじゃ。相方もクリアできたか、声をかけてごらん。", "ちがう みたいじゃ。あいかたに もういちど 聞いて ごらん。"));
  }
  if (f === "place") {
    { const f = 設定.最終暗号[S.role]; if (!isRight(v, D(f.プレゼント場所)) && !(f.別の正解 && isRight(v, D(f.別の正解)))) return wrong(); }
    go(LAST, "done"); party(260); buzz([80, 60, 80, 60, 240]); jingle();
  }
});
function win() { go(S.stage, "clear"); party(110); buzz([60, 40, 120]); jingle(); }

/* ═════════ 音・振動・紙吹雪 ═════════ */
let AC = null;
function beep(f, d = .1, type = "triangle", when = 0, vol = .12) {
  if (!S.sound) return;
  try {
    AC = AC || new (window.AudioContext || window.webkitAudioContext)(); if (AC.state !== "running") AC.resume();
    const o = AC.createOscillator(), g = AC.createGain(), t = AC.currentTime + when;
    o.type = type; o.frequency.value = f; g.gain.setValueAtTime(vol, t); g.gain.exponentialRampToValueAtTime(.001, t + d);
    o.connect(g).connect(AC.destination); o.start(t); o.stop(t + d + .02);
  } catch (e) {}
}
const jingle = () => [659, 784, 988, 1319].forEach((f, i) => beep(f, .28, "triangle", i * .11));
const buzz = p => { try { navigator.vibrate && navigator.vibrate(p); } catch (e) {} };
let bits = [], bitRun = false;
function party(n) {
  if (matchMedia("(prefers-reduced-motion:reduce)").matches) n = Math.round(n / 5);
  const c = $("#confetti"), col = ["#f5c24b", "#e2434d", "#39a86c", "#ffffff", "#7fb2ff"];
  c.hidden = false; c.width = innerWidth; c.height = innerHeight;
  for (let i = 0; i < n; i++) bits.push({ x: Math.random() * c.width, y: -20 - Math.random() * c.height * .7, v: 130 + Math.random() * 190, s: 6 + Math.random() * 7, a: Math.random() * 6, w: 2 + Math.random() * 5, c: col[i % 5] });
  if (bitRun) return; bitRun = true;
  let last = performance.now(); const x = c.getContext("2d");
  (function f(t) {
    const dt = Math.max(0, Math.min(.05, (t - last) / 1000)); last = t; x.clearRect(0, 0, c.width, c.height);
    for (const b of bits) { b.y += b.v * dt; b.a += b.w * dt; x.save(); x.translate(b.x + Math.sin(b.a) * 14, b.y); x.rotate(b.a); x.scale(1, Math.cos(b.a * 1.7)); x.fillStyle = b.c; x.fillRect(-b.s / 2, -b.s / 3, b.s, b.s * .66); x.restore(); }
    bits = bits.filter(b => b.y < c.height + 30);
    if (bits.length) requestAnimationFrame(f); else { bitRun = false; c.hidden = true; }
  })(last);
}

/* ═════════ アクション共通 ═════════
   画面の幅360・高さ520以上の仮想の大きさで計算し、端末の画面に合わせて拡大する */
const cv = $("#cv"), cx = cv.getContext("2d"), act = $("#action");
const IMG = {};
for (const [k, c] of [["girl", 設定.散歩.女の子の画像], ["dog中一", { ファイル: 設定.散歩.犬の画像.ファイル.中一 }], ["dog小三", { ファイル: 設定.散歩.犬の画像.ファイル.小三 }], ["hero", 設定.縄跳び.主人公の画像]]) {
  if (!c.ファイル) continue;
  const im = new Image(); im.onload = () => { if (im.naturalWidth) IMG[k] = im; }; im.src = c.ファイル;
}
let A = null;
function fit() {
  if (!A) return;
  const w = act.clientWidth, h = act.clientHeight, dpr = Math.min(window.devicePixelRatio || 1, 2.5);
  cv.width = Math.round(w * dpr); cv.height = Math.round(h * dpr);
  A.scale = Math.min(w / 360, h / 520); A.W = w / A.scale; A.H = h / A.scale; A.px = A.scale * dpr; A.ox = (A.W - 360) / 2;
}
function launch(kind) {
  document.body.classList.add("playing"); act.hidden = false; $("#pause").hidden = true; $("#toast").className = "";
  $("#jump").hidden = kind !== "rope"; $("#jump").textContent = L("跳ぶ！", "とぶ！"); $("#jump").className = "";
  $("#pauseT").textContent = L("一時停止中", "ちょっと きゅうけい"); $("#resume").textContent = L("続ける", "つづける"); $("#quit").textContent = testKeep && testDirect ? "タイトルへ戻る" : L("説明に戻る", "せつめいに もどる");
  A = { kind, paused: false, time: 0, toastEnd: 0, ptr: null, keys: {} }; fit();
  A.g = kind === "walk" ? newWalk() : newRope();
  let last = performance.now(); const me = A;
  requestAnimationFrame(function loop(t) {
    if (A !== me) return;
    const dt = Math.max(0, Math.min(.05, (t - last) / 1000)); last = t;
    if (!A.paused) { A.time += dt; A.g.update(dt); if (A !== me) return; }
    cx.setTransform(A.px, 0, 0, A.px, A.px * A.ox, 0); A.g.draw();
    requestAnimationFrame(loop);
  });
}
// [表示名, ステージ番号, 画面]　"play" はアクションをすぐ始める
const VERSION = "12月24日 10:35<br>いと：もみとがくがお座り";
const TESTS = [["はじめの画面", 0, "story"], ["🐕 お散歩", 0, "play"], ["お散歩の説明", 0, "place"], ["✉ 手紙さがし", 1, "place"],
  ["➰ 縄跳び", 2, "play"], ["縄跳びの説明", 2, "place"], ["最後の指令", LAST, "final"], ["🎄 エンディング", LAST, "done"]];
const rowKari = (i, ph) => i === LAST ? kari({ 仮: 設定.最終暗号.中一.仮 || 設定.最終暗号.小三.仮 }) : ph !== "story" && STAGES[i].k === "謎" ? kari(設定.謎[STAGES[i].n]) : "";
const placeNote = (i, ph) => ph === "place" && i < LAST && STAGES[i].k === "謎"
  ? `<small>${NM("中一")}：${esc(D(設定.謎[STAGES[i].n].中一.隠し場所).split("（")[0])}<br>${NM("小三")}：${esc(D(設定.謎[STAGES[i].n].小三.隠し場所).split("（")[0])}</small>` : "";
const placeText = r => { const f = 設定.最終暗号[r]; return tpl(D(f.表示 || f.プレゼント場所)); };
let testDirect = false;
function startTest(where, role) {
  const [stage, phase] = where.split(",");
  if (!testKeep) testKeep = S;
  S = Object.assign(fresh(), { role, sound: testKeep.sound, stage: +stage, phase });
  testDirect = phase === "play"; testOpen = false;
  if (testDirect) { S.phase = "place"; document.body.classList.toggle("kid", role === "小三"); return launch(STAGES[S.stage].k === "散歩" ? "walk" : "rope"); }
  render(); if (phase === "done") party(260);
}
function testSkip() {
  if (S.phase === "story") return go(0, "place");
  if (S.phase === "done") return endTest();
  if (S.phase === "final") return go(LAST, "done");
  if (S.phase === "clear") return S.stage === LAST - 1 ? go(LAST, "final") : go(S.stage + 1, "place");
  go(S.stage, S.phase === "place" && STAGES[S.stage].k === "謎" ? "quiz" : "clear");
}
function testBar() {                              // テスト中だけ画面の上に出る帯
  const s = STAGES[S.stage], o = other(S.role); let t = "";
  if (S.phase === "final") t = 設定.最終暗号[S.role].方式 === "指令" ? `指令：${placeText(S.role)}` : 設定.最終暗号[S.role].方式 ? `ならべ方：${D(設定.最終暗号[S.role].正解).split("|")[0]}\n発表：${placeText(S.role)}` : `自分の暗号：${設定.最終暗号[S.role].ずらす数}文字もどす\n正解：${placeText(S.role)}`;
  else if (!SOLO && S.phase === "clear" && S.stage < LAST - 1) t = `相方のスマホに出るコード：${codeOf(S.stage, o)}`;
  else if ((S.phase === "place" || S.phase === "quiz") && s && s.k === "謎") t = `隠し場所${kari(設定.謎[s.n])}：${D(設定.謎[s.n][S.role].隠し場所)}\n封筒に入れるカード${kari(設定.謎[s.n])}：${D(設定.謎[s.n][S.role].カード)}\n正解${kari(設定.謎[s.n])}：${answerOf(設定.謎[s.n][S.role]).split("|").join(" / ")}`;
  app.insertAdjacentHTML("afterbegin", `<section class="tbar"><div class="tbarh"><b>テスト中：${NM(S.role)}</b>
    <button class="mini" data-do="endtest">タイトル</button><button class="mini" data-do="skip">次の画面 ▶</button></div>
    ${t ? `<details${testOpen ? " open" : ""}><summary>${S.phase === "clear" ? "答えを見る" : "答えを見る"}</summary><p>${esc(t)}</p></details>` : ""}</section>`);
  const d = app.querySelector(".tbar details"); if (d) d.addEventListener("toggle", () => { testOpen = d.open; });
}
let testOpen = false;
function endTest() { if (testKeep) { const on = S.sound; S = testKeep; testKeep = null; S.sound = on; save(); } title(); }
function testResult(kind, role) {
  const t = 設定.散歩.称号.find(t => S.hits <= t.まで) || 設定.散歩.称号[設定.散歩.称号.length - 1];
  page(slip("テスト結果", NM(role), `<p class="award">${kind === "walk" ? esc(t[role]) : 設定.縄跳び.難易度[role].目標回数 + "回連続 達成！"}</p>
    ${kind === "walk" ? `<p style="text-align:center">当たった回数：${S.hits}回</p>` : ""}<hr class="rule">
    <div class="stack"><button class="btn" data-test="${S.stage},play" data-as="${role}">もう一度</button><button class="btn line" data-do="endtest">タイトルへ戻る</button></div>`));
}
function closeAction() { A = null; act.hidden = true; document.body.classList.remove("playing"); }
function pause() { if (!A || A.paused) return; A.paused = true; A.ptr = null; A.keys = {}; $("#pause").hidden = false; }
function finish() { const k = A.kind; closeAction(); if (testKeep && testDirect) { testResult(k, S.role); party(110); jingle(); return; } win(); }
function toast(t) { const e = $("#toast"); e.textContent = t; e.className = ""; void e.offsetWidth; e.className = "go"; if (A) A.toastEnd = A.time + 1.6; }
addEventListener("resize", fit);
document.addEventListener("visibilitychange", () => { if (document.hidden) pause(); });
addEventListener("pagehide", pause); addEventListener("blur", pause);
$("#pauseBtn").onclick = pause;
$("#resume").onclick = () => { if (!A) return; if (A.g.resume) A.g.resume(); A.paused = false; $("#pause").hidden = true; };
$("#quit").onclick = () => { closeAction(); testKeep && testDirect ? endTest() : render(); };
act.addEventListener("pointerdown", e => {
  if (!A || A.paused || e.target.closest("button")) return;
  e.preventDefault();
  if (A.kind === "walk") { if (!A.ptr) A.ptr = { id: e.pointerId, x: e.clientX }; } else A.g.press();
});
addEventListener("pointermove", e => {
  if (!A || !A.ptr || e.pointerId !== A.ptr.id) return;
  A.g.drag((e.clientX - A.ptr.x) / A.scale); A.ptr.x = e.clientX;
});
for (const n of ["pointerup", "pointercancel"]) addEventListener(n, e => { if (A && A.ptr && e.pointerId === A.ptr.id) A.ptr = null; });
act.addEventListener("touchmove", e => e.preventDefault(), { passive: false });
act.addEventListener("contextmenu", e => e.preventDefault());
addEventListener("keydown", e => {                 // パソコンでの確認用：←→ / スペース
  if (!A || A.paused) return; A.keys[e.key] = true;
  if (e.key === " " && A.kind === "rope") { e.preventDefault(); if (!e.repeat) A.g.press(); }
});
addEventListener("keyup", e => { if (A) A.keys[e.key] = false; });

const clamp = (v, a, b) => Math.max(a, Math.min(b, v));
function ell(x, y, rx, ry, c, rot = 0) { cx.fillStyle = c; cx.beginPath(); cx.ellipse(x, y, rx, ry, rot, 0, 7); cx.fill(); }
function rr(x, y, w, h, r, c) { cx.fillStyle = c; cx.beginPath(); cx.moveTo(x + r, y); cx.arcTo(x + w, y, x + w, y + h, r); cx.arcTo(x + w, y + h, x, y + h, r); cx.arcTo(x, y + h, x, y, r); cx.arcTo(x, y, x + w, y, r); cx.fill(); }
function txt(s, x, y, size, c = "#fff", line = "#0b1735") {
  cx.font = `800 ${size}px "Hiragino Maru Gothic ProN","Noto Sans JP","Noto Sans CJK JP",sans-serif`; cx.textAlign = "center"; cx.textBaseline = "middle";
  cx.lineJoin = "round"; if (line) { cx.lineWidth = size / 4; cx.strokeStyle = line; cx.strokeText(s, x, y); } cx.fillStyle = c; cx.fillText(s, x, y);
}
// 画像があれば画像、無ければ仮の絵。中心(x,y)・設定の幅と高さに合わせて描く
function sprite(key, c, x, y, rot, bw, bh, fallback) {
  cx.save(); cx.translate(x, y); cx.rotate(rot);
  if (IMG[key]) cx.drawImage(IMG[key], -c.幅 / 2, -c.高さ / 2, c.幅, c.高さ);
  else { cx.scale(c.幅 / bw, c.高さ / bh); fallback(); }
  cx.restore();
}
// 画像の中の位置（0〜1）を画面の位置に直す
function anchor(c, p, x, y, rot) {
  const a = (p.横 - .5) * c.幅, b = (p.縦 - .5) * c.高さ;
  return { x: x + a * Math.cos(rot) - b * Math.sin(rot), y: y + a * Math.sin(rot) + b * Math.cos(rot) };
}
function girlArt(step) {                            // 66×88 後ろ姿
  const s = Math.sin(step) * 5;
  rr(-14, 24 + Math.max(0, s), 11, 18, 4, "#4b2e22"); rr(3, 24 + Math.max(0, -s), 11, 18, 4, "#4b2e22");
  cx.fillStyle = "#c2232e"; cx.beginPath(); cx.moveTo(-13, -10); cx.lineTo(13, -10); cx.lineTo(23, 29); cx.quadraticCurveTo(0, 35, -23, 29); cx.fill();
  rr(-23, 26, 46, 6, 3, "#fff");
  cx.strokeStyle = "#a81b26"; cx.lineWidth = 9; cx.lineCap = "round"; cx.beginPath(); cx.moveTo(-13, -4); cx.lineTo(-22, 9 + s * .6); cx.moveTo(13, -4); cx.lineTo(23, 9); cx.stroke();
  ell(-23, 12 + s * .6, 5, 5, "#fff"); ell(24, 11, 5, 5, "#fff");
  ell(-15, -15, 4, 5, "#ffdcbd"); ell(15, -15, 4, 5, "#ffdcbd"); ell(0, -17, 15, 13, "#8a5230");
  rr(-12, -8, 24, 8, 4, "#1d7f4c");
  for (const d of [-1, 1]) { for (const [i, y] of [-9, -2, 5].entries()) ell(d * (12 + i), y, 5 - i * .4, 5, "#8a5230"); ell(d * 14.5, 10, 4, 2.5, "#f5c24b"); ell(d * 15, 14, 3, 4, "#8a5230"); }
  cx.strokeStyle = "#6d3f24"; cx.lineWidth = 1.6; cx.beginPath(); cx.moveTo(0, -20); cx.lineTo(0, -7); cx.stroke();
  cx.fillStyle = "#c2232e"; cx.beginPath(); cx.arc(0, -24, 16, Math.PI, 0); cx.fill(); rr(-18, -27, 36, 7, 3.5, "#fff"); ell(0, -40, 4, 4, "#fff");
}
function dogArt(step, t) {                          // 54×70 後ろ姿
  const s = Math.sin(step * 1.5) * 4, black = 設定.散歩.犬の毛色[S.role] === "黒柴";
  const coat = black ? "#26262e" : "#d98a3d", dark = black ? "#15151b" : "#c2752c", foot = black ? "#d79a5c" : "#fbe9cf";
  ell(-12, 24 + s, 6, 8, foot); ell(12, 24 - s, 6, 8, foot); ell(-12, -4 - s, 5, 7, foot); ell(12, -4 + s, 5, 7, foot);
  ell(0, 9, 17, 22, coat); ell(0, 22, 10, 8, "#fbe9cf");
  cx.fillStyle = dark; for (const d of [-1, 1]) { cx.beginPath(); cx.moveTo(d * 15, -20); cx.lineTo(d * 13, -35); cx.lineTo(d * 3, -28); cx.fill(); }
  ell(0, -19, 15, 13, coat); rr(-12, -12.5, 24, 6, 3, "#c2232e"); ell(0, -7, 3, 3, "#f5c24b");
  cx.save(); cx.translate(0, 14); cx.rotate(Math.sin(t * 13) * .3);
  cx.strokeStyle = dark; cx.lineWidth = 9; cx.lineCap = "round"; cx.beginPath(); cx.arc(5, -4, 7, 2.4, 6.4); cx.stroke();
  cx.strokeStyle = "#fbe9cf"; cx.lineWidth = 3.5; cx.beginPath(); cx.arc(5, -4, 7, 3, 6.2); cx.stroke(); cx.restore();
}

/* ═════════ アクション1：お散歩 ═════════ */
function newWalk() {
  const C = 設定.散歩, R = C.難易度[S.role], PX = 40, ROAD_L = 36, ROAD_R = 324, LANES = [72, 144, 216, 288], goal = C.ゴールの距離;
  const gi = C.女の子の画像, di = C.犬の画像;
  const girl = { x: 180 - C.犬の横ずれ / 2, tx: 180 - C.犬の横ずれ / 2, vx: 0 };
  const dog = { x: girl.x + C.犬の横ずれ, oy: C.犬の後ろずれ, vx: 0, vy: 0 }, mid = { x: 180, y: 0, vx: 0, vy: 0, set: false };
  let dist = 0, v = 0, hits = 0, inv = 0, knock = 0, mark = 100, over = 0, sniffT = R.匂いに引かれる間隔秒 * .8, sniff = null, pull = 0, girlRot = 0, dogRot = 0;

  // 障害物：毎列かならず1本は空ける。空きの道は隣の列へ1つずつしか動かないので、必ず通れる
  const obs = []; let safe = 1 + (Math.random() * 2 | 0);
  const kinds = ["puddle", "mud", "snow", "cat", "food"];
  for (let m = 13; m < goal - 9; m += R.障害物の間隔 * (.9 + Math.random() * .25)) {
    const before = safe; safe = clamp(safe + (Math.random() * 3 | 0) - 1, 0, 3);
    const free = [0, 1, 2, 3].filter(l => l !== safe).sort(() => Math.random() - .5);
    if (before !== safe && Math.random() < .7) { free.splice(free.indexOf(before), 1); free.unshift(before); }
    const n = Math.random() < R.障害物が2つ並ぶ割合 ? 2 : 1;
    for (const l of free.slice(0, n)) obs.push({ m, x: LANES[l], k: kinds[Math.random() * 5 | 0], s: Math.random() * 6, hit: false });
  }
  const trees = []; for (let m = -4; m < goal + 20; m += 2.6) trees.push({ m, side: trees.length % 2, d: Math.random() * 12, k: Math.random() });
  const gy = () => A.H * .58, refY = () => gy() + C.犬の後ろずれ;
  const sy = m => refY() - (m - dist) * PX;
  const ox = o => o.x + (o.k === "cat" ? Math.sin(A.time * 1.7 + o.s) * 17 : 0);
  toast(L("犬を守ろう！", "犬を まもってね！"));

  function update(dt) {
    if (A.keys.ArrowLeft) girl.tx -= 260 * dt; if (A.keys.ArrowRight) girl.tx += 260 * dt;
    girl.tx = clamp(girl.tx, 6, 354);
    const gx0 = girl.x; girl.x += (girl.tx - girl.x) * Math.min(1, dt * 20); if (dt) girl.vx = (girl.x - gx0) / dt;
    if (knock > 0) { knock -= dt; v = -3; } else v += ((over ? 0 : R.速さ + ((R.最後の速さ || R.速さ) - R.速さ) * dist / goal) - v) * Math.min(1, dt * 4);
    dist = clamp(dist + v * dt, 0, goal); inv -= dt;

    // 匂い寄り：予告1秒 → 横へ寄る
    if (!over && dist > 12 && dist < goal - 14) {
      sniffT -= dt;
      if (!sniff && sniffT <= 0) sniff = { t: 0, d: dog.x > 180 ? -1 : 1 };
    }
    let want = 0;
    if (sniff) { sniff.t += dt; if (sniff.t > 1) want = sniff.d * R.匂いに引かれる強さ; if (sniff.t > 2.2) { sniff = null; sniffT = R.匂いに引かれる間隔秒 * (.8 + Math.random() * .5); } }
    pull += (want - pull) * Math.min(1, dt * 5);

    // 犬：目標位置をばねのように遅れて追いかける
    const n = Math.max(1, Math.ceil(dt * 120)), h = dt / n;
    for (let i = 0; i < n; i++) {
      const tx = clamp(girl.x + C.犬の横ずれ + pull, ROAD_L + 14, ROAD_R - 14);
      dog.vx += ((tx - dog.x) * R.犬の追いかける力 - dog.vx * R.犬の揺れの止まりやすさ) * h;
      dog.vy += ((C.犬の後ろずれ - dog.oy) * 60 - dog.vy * 10) * h;
      dog.x += dog.vx * h; dog.oy += dog.vy * h;
      // リードの長さ以上には離れない
      const hand = { x: girl.x + (gi.幅 * (gi.手の位置.横 - .5)), y: gi.高さ * (gi.手の位置.縦 - .5) };
      const dx = dog.x - hand.x, dy = dog.oy + di.高さ * (di.首輪の位置.縦 - .5) - hand.y, len = Math.hypot(dx, dy);
      if (len > C.リードの長さ) {
        const ux = dx / len, uy = dy / len, ex = len - C.リードの長さ; dog.x -= ux * ex; dog.oy -= uy * ex;
        const out = dog.vx * ux + dog.vy * uy; if (out > 0) { dog.vx -= ux * out; dog.vy -= uy * out; }
      }
      if (dog.x < ROAD_L + 10) { dog.x = ROAD_L + 10; dog.vx = Math.max(0, dog.vx); } if (dog.x > ROAD_R - 10) { dog.x = ROAD_R - 10; dog.vx = Math.min(0, dog.vx); }
    }
    girlRot += (clamp(girl.vx / 900, -.22, .22) - girlRot) * Math.min(1, dt * 10);
    dogRot += (clamp(dog.vx / 420, -.55, .55) - dogRot) * Math.min(1, dt * 10);

    // 当たり判定（犬だけ）
    if (inv <= 0 && !over) for (const o of obs) {
      if (o.hit) continue;
      const dy = sy(o.m) - (gy() + dog.oy + 2), dx = ox(o) - dog.x;
      if (Math.abs(dy) < 40 && Math.hypot(dx, dy * 1.25) < C.犬の当たり判定の半径 + 17) {
        o.hit = true; hits++; inv = C.当たった後の無敵秒; knock = .3; dog.vy += 120; dog.vx += (dx > 0 ? -1 : 1) * 90;
        toast({ puddle: L("びしょぬれ！", "びしょぬれ！"), mud: "どろんこ！", snow: "ズボッ！", cat: "ニャー！", food: L("ダメ、食べない！", "食べちゃ だめ！") }[o.k]); buzz(60); beep(170, .2, "square"); break;
      }
    }
    if (dist >= mark && mark < goal) { toast(L(`${mark}m！いい調子`, `${mark}メートル！\nいい ちょうし！`)); mark += 100; beep(780, .2); }
    if (dist >= goal && !over) { over = .001; toast(L("到着！", "とうちゃく！")); }
    if (over) { over += dt; if (over > 1.4) { S.hits = hits; return finish(); } }
    $("#hudL").textContent = L("ゴールまで ", "あと ") + Math.ceil(goal - dist) + "m"; $("#hudR").textContent = (hits ? "💦×" + hits : "✨"); $("#hudBar").style.width = dist / goal * 100 + "%";

    // リードの真ん中の点（たるみと揺れ）
    const p = leash(); const slack = Math.max(0, C.リードの長さ - p.len), mx = (p.h.x + p.c.x) / 2, my = (p.h.y + p.c.y) / 2 + slack * .55;
    if (!mid.set) { mid.x = mx; mid.y = my; mid.set = true; }
    for (let i = 0; i < n; i++) { mid.vx += ((mx - mid.x) * 130 - mid.vx * 8) * h; mid.vy += ((my - mid.y) * 130 - mid.vy * 8) * h; mid.x += mid.vx * h; mid.y += mid.vy * h; }
  }
  const bob = k => Math.abs(Math.sin(A.time * 8 + k)) * 3;
  function leash() {
    const h = anchor(gi, gi.手の位置, girl.x, gy() - bob(0), girlRot), c = anchor(di, di.首輪の位置, dog.x, gy() + dog.oy - bob(1), dogRot);
    return { h, c, len: Math.hypot(h.x - c.x, h.y - c.y) };
  }
  function draw() {
    const H = A.H, W = A.W, l = -A.ox;
    cx.fillStyle = "#dfe9fb"; cx.fillRect(l, 0, W, H);
    cx.fillStyle = "#6b7896"; cx.fillRect(ROAD_L, 0, ROAD_R - ROAD_L, H);
    cx.fillStyle = "#7c8aa9"; const off = (dist * PX) % 80; for (let y = -80 + off; y < H + 80; y += 80) { cx.fillRect(116, y, 8, 34); cx.fillRect(236, y + 40, 8, 34); }
    cx.fillStyle = "#fff"; for (const x of [ROAD_L, ROAD_R]) for (let y = -28 + (dist * PX) % 28; y < H + 28; y += 28) { cx.beginPath(); cx.arc(x, y, 11, 0, 7); cx.fill(); }
    for (const t of trees) { const y = sy(t.m); if (y < -60 || y > H + 60) continue; const x = t.side ? 350 + t.d : 10 - t.d;
      if (t.k < .25) { rr(x - 2, y - 30, 5, 34, 2, "#3b4668"); ell(x, y - 32, 15, 15, "#ffd97155"); ell(x, y - 32, 7, 7, "#ffd971"); }
      else { cx.fillStyle = "#1c6b45"; for (const k of [0, 1, 2]) { cx.beginPath(); cx.moveTo(x, y - 46 + k * 12); cx.lineTo(x - 11 - k * 4, y - 20 + k * 12); cx.lineTo(x + 11 + k * 4, y - 20 + k * 12); cx.fill(); } ell(x, y - 43, 4, 4, "#fff"); } }
    const goalY = sy(goal); if (goalY > -70) { for (let i = 0; i < 12; i++) for (let j = 0; j < 2; j++) { cx.fillStyle = (i + j) % 2 ? "#fff" : "#c2232e"; cx.fillRect(ROAD_L + i * 24, goalY - 24 + j * 12, 24, 12); } txt("GOAL", 180, goalY - 46, 30, "#f5c24b"); }
    for (const o of obs) { const y = sy(o.m); if (y > -50 && y < H + 50) obstacle(o, ox(o), y); }
    // リード → 犬 → 女の子
    const p = leash(); ell(dog.x, gy() + dog.oy + di.高さ * .36, 18, 6, "#0b173544"); ell(girl.x, gy() + gi.高さ * .45, 20, 6, "#0b173544");
    if (!(inv > 0 && Math.floor(inv * 10) % 2)) sprite("dog" + S.role, di, dog.x, gy() + dog.oy - bob(1), dogRot + (inv > .5 ? Math.sin(A.time * 30) * .2 : 0), 54, 70, () => dogArt(A.time * 8, A.time));
    cx.strokeStyle = "#8d1520"; cx.lineWidth = 3.4; cx.lineCap = "round"; cx.beginPath(); cx.moveTo(p.h.x, p.h.y); cx.quadraticCurveTo(mid.x, mid.y, p.c.x, p.c.y); cx.stroke();
    sprite("girl", gi, girl.x, gy() - bob(0), girlRot, 66, 88, () => girlArt(A.time * 8));
    if (sniff) { const bx = clamp(dog.x, 62, 298), by = gy() + dog.oy + 56; rr(bx - 58, by - 17, 116, 34, 17, "#fff"); txt((sniff.d < 0 ? "← " : "") + "くんくん…" + (sniff.d > 0 ? " →" : ""), bx, by + 1, 17, "#1b2444", null); }
  }
  function obstacle(o, x, y) {
    if (o.k === "puddle") { ell(x, y, 25, 15, "#2f6fb8"); ell(x - 3, y - 2, 18, 9, "#69aee8"); ell(x - 9, y - 5, 5, 2, "#fff"); }
    else if (o.k === "mud") { ell(x, y, 25, 14, "#4e331f"); ell(x + 12, y + 8, 10, 6, "#4e331f"); ell(x - 14, y - 6, 9, 7, "#4e331f"); ell(x - 4, y - 3, 8, 3, "#83603f"); }
    else if (o.k === "snow") { ell(x, y + 10, 26, 8, "#0b173533"); ell(x, y + 3, 25, 14, "#c9d8f3"); ell(x - 3, y - 4, 19, 14, "#fff"); ell(x + 5, y - 11, 10, 8, "#fff"); }
    else { ell(x, y + 13, 18, 5, "#0b173544"); cx.font = "36px 'Apple Color Emoji','Noto Color Emoji','Segoe UI Emoji',sans-serif"; cx.textAlign = "center"; cx.textBaseline = "middle"; cx.fillStyle = "#000"; cx.fillText(o.k === "cat" ? "🐈" : "🍖", x, y); }
  }
  return { update, draw, drag: d => { girl.tx = clamp(girl.tx + d * C.指の動きの倍率, 6, 354); },
    info: () => ({ dist, hits, girl, dog, obs, sy, ox, dogY: gy() + dog.oy, girlY: gy(), len: leash().len, side: C.犬の横ずれ }) };
}

/* ═════════ アクション2：煩悩縄跳び ═════════ */
function newRope() {
  const C = 設定.縄跳び, R = C.難易度[S.role], hi = C.主人公の画像, btn = $("#jump");
  let wait = .9, now = 0, ph = -.95, count = 0, air = -1, landed = -9, pend = null, state = "run", stT = 0;
  const period = () => R.最初の1周の秒数 + (R.最後の1周の秒数 - R.最初の1周の秒数) * Math.min(1, count / Math.max(1, R.目標回数 - 1));
  toast(L("せーの！", "せーの！"));
  function ok() {
    pend = null; count++; beep(520 + (count % 10) * 30, .07);
    if (count > S.best) { S.best = count; save(); }
    if (count >= R.目標回数) { state = "win"; stT = 0; toast(L(`${count}回達成！`, `${count}回 できた！`)); buzz([50, 50, 150]); return; }
    if (count % 10 === 0) { const a = C.煩悩[S.role]; toast(L(`煩悩「${a[(count / 10 - 1) % a.length]}」が消えた！`, `ぼんのう\n「${a[(count / 10 - 1) % a.length]}」\nが きえた！`)); beep(1046, .4, "sine"); }
  }
  function miss() { state = "miss"; stT = 0; pend = null; toast(L(`引っかかった！\n${count}回`, `ひっかかった！\n${count}回`)); count = 0; buzz(120); beep(150, .3, "square"); }
  function press() {
    if (state === "miss") { if (stT > 1) { state = "run"; wait = .6; ph = -.95; air = -1; landed = -9; toast(L("もう一度！", "もういちど！")); } return; }
    if (state !== "run" || air >= 0 || now - landed < R.着地後に跳べない秒数) return;
    air = 0; btn.classList.add("down"); if (pend !== null) ok();
  }
  function update(dt) {
    now += dt; stT += dt;
    if (air >= 0) { air += dt; if (air >= R.浮く秒数) { air = -1; landed = now; btn.classList.remove("down"); } }
    if (wait > 0) wait -= dt;
    else if (state === "run") {
      ph += dt / period();
      if (ph >= 1 || (ph >= 0 && ph - dt / period() < 0)) {       // 縄が足元を通る瞬間
        if (ph >= 1) ph -= 1;
        if (air >= 0 || now - landed <= R.判定のおまけ秒) ok(); else pend = now + R.判定のおまけ秒;
      }
      if (pend !== null && now > pend) { ph = 0; miss(); }
    } else if (state === "win") { ph = (ph + dt / period()) % 1; if (stT > 1.5) return finish(); }
    const left = (ph < 0 ? -ph : 1 - ph) * period();
    btn.classList.toggle("cue", state === "run" && R.合図を出す && air < 0 && left < R.浮く秒数 * .95 && left > R.浮く秒数 * .05);
    if (state === "miss") btn.textContent = stT > 1 ? L("もう一度", "もういちど") : "…"; else btn.textContent = L("跳ぶ！", "とぶ！");
    $("#hudL").textContent = `${count} / ${R.目標回数}${L("回", "回")}`; $("#hudR").textContent = L("最高 ", "さいこう ") + S.best; $("#hudBar").style.width = count / R.目標回数 * 100 + "%";
  }
  function draw() {
    const H = A.H, W = A.W, l = -A.ox, G = H * .64, hy = G - 62;
    const sky = cx.createLinearGradient(0, 0, 0, G); sky.addColorStop(0, "#0b1735"); sky.addColorStop(1, "#2c4687"); cx.fillStyle = sky; cx.fillRect(l, 0, W, H);
    ell(292, H * .2, 26, 26, "#f8e2a0");
    for (let i = 0; i < 34; i++) { const y = (i * 83 + A.time * (14 + i % 5 * 5)) % G; ell(l + (i * 127.3) % W + Math.sin(A.time + i) * 6, y, 1.6 + i % 3 * .6, 1.6 + i % 3 * .6, "#fffc"); }
    cx.fillStyle = "#e6eefc"; cx.beginPath(); cx.moveTo(l, G - 22); cx.quadraticCurveTo(180, G - 46, l + W, G - 22); cx.lineTo(l + W, H); cx.lineTo(l, H); cx.fill();
    if (A.time > A.toastEnd) txt(String(count), 180, H * .25 + 14, 84, count ? "#f5c24b" : "#8fa2da");
    const a = ph * Math.PI * 2, c = Math.cos(a), off = c > 0 ? 62 * c : 100 * c, front = Math.sin(a) < 0;   // 前から降りてきて足元を通り、後ろへ抜ける
    const rope = () => { cx.strokeStyle = state === "miss" ? "#c2232e" : "#e07b1a"; cx.lineWidth = front ? 6.5 : 4.5; cx.lineCap = "round"; cx.beginPath(); cx.moveTo(46, hy); cx.bezierCurveTo(70, hy + off * 1.333, 290, hy + off * 1.333, 314, hy); cx.stroke(); };
    ell(180, G + 2, 92, 9, `rgba(11,23,53,${.08 + .22 * Math.max(0, c)})`);
    for (const x of [28, 332]) { const d = x < 180 ? 1 : -1; ell(x, G - 14, 22, 19, "#fff"); ell(x, G - 46, 15, 14, "#fff"); rr(x - 11, G - 70, 22, 14, 3, "#1b2444"); rr(x - 16, G - 59, 32, 4, 2, "#1b2444"); ell(x + d * 3, G - 48, 1.8, 2, "#1b2444"); ell(x + d * 9, G - 48, 1.8, 2, "#1b2444"); ell(x + d * 9, G - 43, 5, 2, "#e07b1a");
      cx.strokeStyle = "#7a4d2b"; cx.lineWidth = 3.5; cx.beginPath(); cx.moveTo(x + d * 12, G - 26); cx.lineTo(x + d * 18, hy + Math.cos(a) * 4); cx.stroke(); }
    if (!front) rope();
    const q = air >= 0 ? air / R.浮く秒数 : 0, up = 4 * q * (1 - q) * 44, sq = now - landed < .12 ? 1 : 0;
    ell(180, G + 2, 24 - up * .2, 6, "#0b173555");
    sprite("hero", hi, 180, G - hi.高さ / 2 - up + sq * 3, state === "miss" ? .28 : 0, 74, 96, () => heroArt(up, state));
    if (front) rope();
  }
  function heroArt(up, st) {                        // 74×96 前向き
    const b = up > 1 ? 1 : 0; rr(-16, 28 - b * 3, 13, 20, 5, "#3a2419"); rr(3, 28 - b * 3, 13, 20, 5, "#3a2419");
    cx.strokeStyle = "#a81b26"; cx.lineWidth = 10; cx.lineCap = "round"; cx.beginPath(); cx.moveTo(-16, 2); cx.lineTo(-29, b ? -9 : 15); cx.moveTo(16, 2); cx.lineTo(29, b ? -9 : 15); cx.stroke();
    ell(-29, b ? -10 : 17, 6, 6, "#fff"); ell(29, b ? -10 : 17, 6, 6, "#fff");
    rr(-20, -6, 40, 40, 12, "#c2232e"); rr(-20, 14, 40, 6, 0, "#1b2444"); rr(-5, 12, 10, 10, 2, "#f5c24b"); rr(-20, 28, 40, 7, 3, "#fff");
    ell(0, -18, 18, 17, "#ffdcbd"); cx.fillStyle = "#c2232e"; cx.beginPath(); cx.moveTo(-18, -24); cx.quadraticCurveTo(-8, -50, 18, -44); cx.quadraticCurveTo(15, -32, 18, -24); cx.fill(); rr(-21, -29, 42, 8, 4, "#fff"); ell(20, -42, 5, 5, "#fff");
    if (st === "miss") { cx.strokeStyle = "#1b2444"; cx.lineWidth = 2.2; cx.beginPath(); for (const x of [-7, 7]) { cx.moveTo(x - 3, -18); cx.lineTo(x + 3, -13); cx.moveTo(x + 3, -18); cx.lineTo(x - 3, -13); } cx.stroke(); ell(0, -7, 3, 3, "#8d1520"); }
    else { ell(-7, -15, 2.2, 3, "#1b2444"); ell(7, -15, 2.2, 3, "#1b2444"); ell(-12, -10, 3.4, 2, "#ff9f9f"); ell(12, -10, 3.4, 2, "#ff9f9f"); cx.strokeStyle = "#1b2444"; cx.lineWidth = 2; cx.beginPath(); cx.arc(0, -11, 4.5, .3, 2.8); cx.stroke(); }
  }
  return { update, draw, press, resume() { if (state === "run") { wait = .8; ph = -.95; air = -1; pend = null; landed = -9; btn.className = ""; } },
    info: () => ({ count, state, stT, left: (ph < 0 ? -ph : 1 - ph) * period(), air, R, period: period() }) };
}

/* ═════════ 親用メニュー（タイトル長押し） ═════════ */
function parentMenu() {
  document.body.classList.remove("kid");
  page(`<div class="par"><h2>親用メニュー</h2><p>下の「移動」と「消す」は、選んでいる子にだけ効きます。</p><div style="display:grid;grid-template-columns:1fr 1fr;gap:10px;margin-top:8px">
    ${[["中一", NM("中一")], ["小三", NM("小三")]].map(([r, n]) => `<button class="mini" data-p="role" data-v="${r}" style="${S.role === r ? "background:#f5c24b" : ""}">${S.role === r ? "✔ " : ""}${n}</button>`).join("")}</div>
    <p style="margin-top:8px">${S.role ? NM(S.role) + "：" + (S.phase === "story" ? "はじめ" : S.phase === "done" ? "クリア済み" : stageName(S.stage)) : "上で、どちらの子か選んでください"}</p></div>
  <div class="par"><h2>ステージへ移動</h2><p>「クリア後」はクリアした直後の画面です。縄跳びを代わりに通す時などに使えます。</p>
    ${STAGES.map((s, i) => `<div class="jumpRow"><b>${stageName(i)}</b><button data-p="go" data-v="${i}">最初</button><button data-p="clr" data-v="${i}">クリア後</button></div>`).join("")}
    <div class="jumpRow"><b>最終暗号</b><button data-p="go" data-v="${LAST}">開く</button><span></span></div></div>
  <div class="par"><h2>最初からやり直す</h2><p>選んでいる子の進み具合と縄跳びの記録を消します。</p><button class="btn" style="margin-top:10px" data-p="reset">この子の記録を消す</button><div style="height:10px"></div><button class="btn line" data-p="resetAll">2人とも消す</button></div>
  <button class="btn gold" data-p="close">閉じる</button>`);
}
app.addEventListener("click", e => {
  const b = e.target.closest("[data-p]"); if (!b) return; const v = b.dataset.v;
  if (b.dataset.p === "role") { S = loadChild(v); return parentMenu(); }
  if (b.dataset.p === "go" || b.dataset.p === "clr") {
    if (!S.role) return alert(`先に、${NM("中一")}か${NM("小三")}を選んでください。`);
    return go(+v, +v === LAST ? "final" : b.dataset.p === "clr" ? "clear" : "place");
  }
  if (b.dataset.p === "reset") { if (!S.role) return alert(`先に、${NM("中一")}か${NM("小三")}を選んでください。`); if (!confirm(NM(S.role) + "の記録を消して、最初からにしますか？")) return; try { localStorage.removeItem(KEY_OF(S.role)); } catch (e) {} S = fresh(); return title(); }
  if (b.dataset.p === "resetAll") { if (!confirm("2人とも記録を消して、最初からにしますか？")) return; try { for (const r of ["中一", "小三"]) localStorage.removeItem(KEY_OF(r)); } catch (e) {} S = fresh(); return title(); }
  if (b.dataset.p === "close") return title();
});

/* ═════════ 変換ツール（?parent=1） ═════════ */
function parentTool() {
  document.title = "変換ツール（親用）";
  const rows = []; const row = (n, v) => rows.push(`<dt>${n}</dt><dd>${esc(D(v)) || "（なし）"}${v && !String(v).startsWith("enc:") ? ' <span class="warn">※符号化されていません</span>' : ""}</dd>`);
  設定.謎.forEach((q, i) => { const k = kari(q); for (const r of ["中一", "小三"]) { row(`謎${i + 1} ${NM(r)}の隠し場所${k}`, q[r].隠し場所); row(`謎${i + 1} ${NM(r)}のカード${k}`, q[r].カード); row(`謎${i + 1} ${NM(r)}の答え${k}`, encode(answerOf(q[r]))); row(`謎${i + 1} ${NM(r)}の「ほぼ答え」ヒント${k}`, encode(tpl(D(q[r].ヒント[2]))));  } });
  for (const r of ["中一", "小三"]) { const f = 設定.最終暗号[r]; if (f.方式) { row(`${NM(r)}の${f.方式 === "指令" ? "最後の指令" : "発表"}${kari(f)}`, encode(placeText(r))); continue; } row(`${NM(r)}のプレゼント場所（${f.ずらす数}文字ずらし）${kari(f)}`, f.プレゼント場所); rows.push(`<dd>画面に出る暗号文：${esc(cipherCells(D(f.プレゼント場所), f.ずらす数).map(c => c.t).join(""))}</dd>`); }
  const todo = [...設定.謎.map((q, i) => q.仮 ? "謎" + (i + 1) : ""), ...["中一", "小三"].map(r => 設定.最終暗号[r].仮 ? (r === "小三" ? NM(r) + "の海遊館の日" : NM(r) + "のプレゼント場所") : "")].filter(Boolean);
  page(`<div class="par"><h2>変換ツール（親用）</h2><p>新しい答えを入れると、設定部分に貼り付ける文字列になります。正解が複数ある時は「|」で区切ります。</p>
    <label class="lb" for="plain" style="margin-top:10px">元の文字</label><textarea id="plain" placeholder="例：おしいれのなか"></textarea>
    <p class="lb" style="margin:10px 0 0"><b>貼り付ける文字列</b></p><div class="out" id="out"></div><button class="btn gold" id="copy">コピーする</button><div id="warn"></div></div>
  <div class="par"><h2>元に戻して確かめる</h2><textarea id="back" aria-label="enc文字列" placeholder="enc:〜 を貼り付け"></textarea><div class="out" id="backOut"></div></div>
  <div class="par"><h2>いまの設定（答えの一覧）</h2>${todo.length ? `<p class="warn">まだ（仮）の項目：${todo.join("、")}</p>` : "<p>（仮）の項目はありません。</p>"}<button class="btn line" id="show">一覧を表示する</button><dl id="list" hidden>${rows.join("")}</dl></div>
  <a class="btn" style="text-align:center;text-decoration:none" href="${location.pathname.split("/").pop() || "./"}">ゲームを開く</a>`);
  $("#plain").oninput = () => {
    const v = $("#plain").value.trim(); $("#out").textContent = v ? encode(v) : "";
    const bad = [...new Set(cipherCells(v, 0).filter(c => c.raw).map(c => c.t))];
    $("#warn").innerHTML = v && bad.length ? `<p style="margin-top:12px">プレゼント場所に使う場合：「${esc(bad.join(""))}」は暗号にならず、そのまま見えます。ひらがなで書くのがおすすめです。（謎の答えなら、このままで大丈夫です）</p>` : "";
  };
  $("#copy").onclick = async () => {
    const t = $("#out").textContent; if (!t) return; let done = false;
    try { await navigator.clipboard.writeText(t); done = true; } catch (e) {
      const a = document.createElement("textarea"); a.value = t; document.body.append(a); a.select(); try { done = document.execCommand("copy"); } catch (e) {} a.remove(); }
    $("#copy").textContent = done ? "コピーしました" : "上の文字列を長押しでコピーしてください"; setTimeout(() => { $("#copy").textContent = "コピーする"; }, 1800);
  };
  $("#back").oninput = () => { $("#backOut").textContent = D($("#back").value.trim()); };
  $("#show").onclick = () => { $("#list").hidden = !$("#list").hidden; };
}

/* ═════════ 開始 ═════════ */
if (params.get("parent") === "1") parentTool(); else title();
</script>
</body>
</html>
