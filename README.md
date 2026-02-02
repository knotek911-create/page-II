<!DOCTYPE html>
<html lang="de">
<head>
    <meta charset="UTF-8">
    <title>Valentinstag 😏</title>
    <style>
        body {
            height: 100vh;
            margin: 0;
            display: flex;
            justify-content: center;
            align-items: center;
            background: linear-gradient(135deg, #ff0033, #ff4d6d);
            font-family: Arial, Helvetica, sans-serif;
            color: white;
            overflow: hidden;
        }

        .container {
            text-align: center;
        }

        h1 {
            font-size: 2.4rem;
            margin-bottom: 35px;
        }

        button {
            padding: 15px 35px;
            font-size: 1.1rem;
            border: none;
            border-radius: 12px;
            cursor: pointer;
            margin: 10px;
        }

        #yes {
            background-color: #00c853;
            color: white;
        }

        #no {
            background-color: #ff1744;
            color: white;
            position: absolute;
        }
    </style>
</head>
<body>

<div class="container">
    <h1>
        Okay pass auf 😏<br>
        Valentinstag steht an.<br>
        Ich + Du = gutes Date.<br><br>
        Also… bist du dabei oder was?
    </h1>

    <button id="yes" onclick="alert('Wusst ich 😎 Zieh dich schick an.')">
        Ja klar 😌
    </button>

    <button id="no">
        Niemals 🙄
    </button>
</div>

<script>
    const noButton = document
