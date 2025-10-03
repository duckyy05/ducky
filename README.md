# ducky
for noah
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Open When 💌</title>
  <style>
    body {
      background: linear-gradient(135deg, #d2b48c, #a67b5b, #8b5e3c);
      font-family: 'Segoe UI', sans-serif;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
      height: 100vh;
      margin: 0;
      text-align: center;
      color: #3e2c23;
    }

    h1 {
      color: #3e2c23;
      font-size: 2.5em;
      margin-bottom: 20px;
    }

    #messageBox {
      font-size: 1.2em;
      padding: 30px;
      margin: 20px;
      max-width: 600px;
      background: #fffdf5;
      border-radius: 10px;
      box-shadow: 0 6px 15px rgba(0,0,0,0.2);
      border: 2px dashed #a67b5b;
      color: #3e2c23;
      font-family: 'Georgia', serif;
      line-height: 1.6;
      background-image: repeating-linear-gradient(
        #fffdf5, #fffdf5 28px,
        #f3e6d0 29px
      );
      min-height: 180px;
      display: flex;
      justify-content: center;
      align-items: center;
      white-space: pre-line;
    }

    #catPic {
      max-width: 300px;
      margin-top: 20px;
      border-radius: 10px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);
    }

    button {
      background: #8b5e3c;
      color: white;
      font-size: 1.2em;
      padding: 12px 25px;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      transition: 0.3s;
      display: flex;
      align-items: center;
      gap: 10px;
    }

    button:hover {
      background: #6b442c;
      transform: scale(1.05);
    }

    button span {
      font-size: 1.5em;
    }
  </style>
</head>
<body>
  <h1>Open When 💌</h1>
  <button onclick="showMessage()">
    <span>❤️</span> Click when you miss me
  </button>

  <div id="messageBox">Click the heart button to open a love note 💕</div>
  <img id="catPic" src="" alt="" style="display:none;"/>

  <script>
    const messages = [
      "Noah, you are my favorite person in the whole world 💙",
      "I love the way you make me smile even on my worst days.",
      "You are perfect to me in every single way.",
      "No matter how far apart we are, you’re always in my heart.",
      "I’m so lucky to call you mine 💕",
      "You’re the most amazing boyfriend I could ever ask for.",
      "You make the distance worth it every single day.",
      "I adore you more than words could ever explain.",
      "Whenever I think of happiness, I think of you 🌙",
      "You are my safe place, my comfort, my love.",
      "Every time I talk to you, my whole day gets brighter.",
      "You’re my forever and always 💍",
      "I never stop being grateful for you.",
      "Your heart is the most beautiful thing about you.",
      "If I could, I’d hug you forever.",
      "I love you endlessly, Noah 💙",
      "You are my best friend and my soulmate.",
      "Even when you’re quiet, I still feel your love.",
      "I can’t wait for all the memories we’ll make together.",
      "Distance means nothing when someone means everything 💫",
      "You are the reason I believe in love.",
      "The thought of you makes my heart race.",
      "You’re not just my boyfriend—you’re my everything.",
      "I’m proud of the person you are and the person you’re becoming.",
      "You make life so much sweeter, Noah 💕",
      "I’d choose you again and again, always."
    ];

    const catPics = [
      "https://placekitten.com/300/200",
      "https://placekitten.com/301/200",
      "https://placekitten.com/300/201",
      "https://placekitten.com/302/200",
      "https://placekitten.com/300/202",
      "https://placekitten.com/303/200",
      "https://placekitten.com/300/203"
    ];

    let index = 0;
    function showMessage() {
      // message
      document.getElementById("messageBox").innerText = messages[index];
      index = (index + 1) % messages.length;

      // random cat
      const randomCat = catPics[Math.floor(Math.random() * catPics.length)];
      const catImg = document.getElementById("catPic");
      catImg.src = randomCat;
      catImg.style.display = "block";
    }
  </script>
</body>
</html>
