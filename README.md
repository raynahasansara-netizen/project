<!DOCTYPE html>
<html lang="en">

<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>8 Months With You</title>
  <style>
    body {
      margin: 0;
      padding: 0;
      font-family: 'Georgia', serif;
      background: linear-gradient(to bottom right, #ffd1dc, #ffe6f0);
      color: #333;
      text-align: center;
    }

    header {
      padding: 50px 20px;
    }

    h1 {
      font-size: 3em;
      margin-bottom: 10px;
      color: #d63384;
    }

    p {
      font-size: 1.2em;
      max-width: 700px;
      margin: 10px auto;
      line-height: 1.6;
    }

    .love-letter,
    .reasons,
    .surprise {
      background: #fff0f5;
      margin: 40px auto;
      padding: 30px;
      border-radius: 20px;
      max-width: 800px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
    }

    ul {
      text-align: left;
      padding: 0 20px;
      list-style: none;
    }

    ul li::before {
      content: "💗 ";
    }

    button {
      padding: 10px 20px;
      background-color: #d63384;
      color: white;
      border: none;
      border-radius: 30px;
      font-size: 1em;
      cursor: pointer;
      margin-top: 15px;
    }

    #hidden-message {
      display: none;
      margin-top: 20px;
      font-weight: bold;
      color: #b3005f;
    }

    #play-music {
      margin-top: 20px;
      padding: 10px 20px;
      background: #d63384;
      color: white;
      border: none;
      border-radius: 20px;
      cursor: pointer;
      font-size: 1em;
    }

    footer {
      margin: 50px 0 20px;
      font-size: 0.9em;
      color: #555;
    }
  </style>
</head>

<body>

  <!-- Background Music -->
  <audio id="bg-music" loop>
    <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg" />
    Your browser does not support the audio element.
  </audio>

  <button id="play-music">Play Music 🎵</button>

  <!-- Welcome -->
  <header>
