<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>じゃんけんゲーム</title>
  <style>
    body { font-family: sans-serif; text-align: center; padding: 20px; }
    button { font-size: 20px; padding: 15px; margin: 5px; }
    #result { font-size: 32px; font-weight: bold; }
  </style>
</head>
<body>
  <h1>じゃんけんゲーム</h1>

  <button onclick="play(0)">✊ グー</button>
  <button onclick="play(1)">✌️ チョキ</button>
  <button onclick="play(2)">✋ パー</button>

  <p id="hands">手を選んでね</p>
  <p id="result"></p>
  <p id="score">勝ち：0　負け：0　あいこ：0</p>

  <button onclick="reset()">リセット</button>

  <script>
    const names = ["✊ グー", "✌️ チョキ", "✋ パー"];
    let win = 0;
    let lose = 0;
    let draw = 0;

    // ボタンを押したときの動き（me は 0:グー 1:チョキ 2:パー）
    function play(me) {
      const cpu = Math.floor(Math.random() * 3); // 相手の手を0〜2から選ぶ
      let result;

      if (me === cpu) {
        result = "あいこ";
        draw++;
      } else if ((me + 1) % 3 === cpu) {
        result = "勝ち！";
        win++;
      } else {
        result = "負け…";
        lose++;
      }

      document.getElementById("hands").textContent =
        "あなた：" + names[me] + "　相手：" + names[cpu];
      document.getElementById("result").textContent = result;
      showScore();
    }

    // 回数を画面に表示する
    function showScore() {
      document.getElementById("score").textContent =
        "勝ち：" + win + "　負け：" + lose + "　あいこ：" + draw;
    }

    // すべて最初の状態に戻す
    function reset() {
      win = 0;
      lose = 0;
      draw = 0;
      document.getElementById("hands").textContent = "手を選んでね";
      document.getElementById("result").textContent = "";
      showScore();
    }
  </script>
</body>
</html>