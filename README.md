<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Stopwatch Web Application</title>
  <style>
    body {
      font-family: "Segoe UI", Arial, sans-serif;
      background: linear-gradient(135deg, #0077b6, #00b4d8);
      color: white;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      margin: 0;
    }

    h1 {
      margin-bottom: 30px;
      font-size: 2.5em;
      letter-spacing: 1px;
    }

    .stopwatch {
      background: rgba(255, 255, 255, 0.15);
      padding: 25px 40px;
      border-radius: 15px;
      box-shadow: 0 8px 20px rgba(0, 0, 0, 0.2);
      text-align: center;
    }

    #display {
      font-size: 2.5em;
      margin-bottom: 20px;
      letter-spacing: 2px;
    }

    .buttons button {
      background: #fff;
      color: #0077b6;
      border: none;
      border-radius: 8px;
      padding: 10px 20px;
      margin: 5px;
      font-size: 1em;
      font-weight: bold;
      cursor: pointer;
      transition: background 0.3s, transform 0.2s;
    }

    .buttons button:hover {
      background: #00b4d8;
      color: #fff;
      transform: scale(1.05);
    }

    .laps {
      margin-top: 20px;
      max-height: 150px;
      overflow-y: auto;
      text-align: left;
      width: 200px;
    }

    .lap-item {
      background: rgba(255, 255, 255, 0.2);
      margin: 5px 0;
      padding: 6px 10px;
      border-radius: 6px;
      font-size: 0.95em;
    }
  </style>
</head>
<body>

  <h1>⏱ Stopwatch</h1>
  <div class="stopwatch">
    <div id="display">00:00:00</div>
    <div class="buttons">
      <button id="startBtn">Start</button>
      <button id="pauseBtn">Pause</button>
      <button id="resetBtn">Reset</button>
      <button id="lapBtn">Lap</button>
    </div>
    <div class="laps" id="laps"></div>
  </div>

  <script>
    let startTime = 0;
    let elapsedTime = 0;
    let timerInterval;
    const display = document.getElementById("display");
    const lapsContainer = document.getElementById("laps");

    function formatTime(ms) {
      const totalSeconds = Math.floor(ms / 1000);
      const hours = Math.floor(totalSeconds / 3600);
      const minutes = Math.floor((totalSeconds % 3600) / 60);
      const seconds = totalSeconds % 60;

      return (
        String(hours).padStart(2, "0") + ":" +
        String(minutes).padStart(2, "0") + ":" +
        String(seconds).padStart(2, "0")
      );
    }

    function startTimer() {
      startTime = Date.now() - elapsedTime;
      timerInterval = setInterval(() => {
        elapsedTime = Date.now() - startTime;
        display.textContent = formatTime(elapsedTime);
      }, 1000);
    }

    function pauseTimer() {
      clearInterval(timerInterval);
    }

    function resetTimer() {
      clearInterval(timerInterval);
      elapsedTime = 0;
      display.textContent = "00:00:00";
      lapsContainer.innerHTML = "";
    }

    function recordLap() {
      if (elapsedTime === 0) return;
      const lapTime = formatTime(elapsedTime);
      const lapItem = document.createElement("div");
      lapItem.className = "lap-item";
      lapItem.textContent = "Lap: " + lapTime;
      lapsContainer.prepend(lapItem);
    }

    document.getElementById("startBtn").addEventListener("click", startTimer);
    document.getElementById("pauseBtn").addEventListener("click", pauseTimer);
    document.getElementById("resetBtn").addEventListener("click", resetTimer);
    document.getElementById("lapBtn").addEventListener("click", recordLap);
  </script>

</body>
</html>
