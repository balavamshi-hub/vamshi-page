<!DOCTYPE html>
<html>
<head>
    <title>Love Message</title>

    <style>
        body {
            background: linear-gradient(to right, pink, violet);
            text-align: center;
            font-family: Arial;
        }

        h1 {
            color: red;
            animation: glow 1s infinite alternate;
        }

        @keyframes glow {
            from { text-shadow: 0 0 10px white; }
            to { text-shadow: 0 0 20px red; }
        }

        h2 {
            color: blue;
        }

        button {
            padding: 12px 25px;
            font-size: 16px;
            border: none;
            border-radius: 10px;
            background-color: yellow;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <h1>❤️ I LOVE YOU BABY ❤️</h1>

    <h2 id="sorryText">NENU KUDA SORRY</h2>

    <p id="msg">Plz forgive me 🥺</p>

    <button onclick="changeText()">Click Me 💖</button>

    <script>
        function changeText() {
            document.getElementById("msg").innerHTML = "You are my everything ❤️";
            document.getElementById("sorryText").innerHTML = "I MISS YOU 😔";
        }
    </script>

</body>
</html>
