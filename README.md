<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>FocusFlow — Timer & Tasks</title>
  <style>
    :root {
      --bg: #0f1115;
      --card: #181c24;
      --text: #f3f4f6;
      --muted: #9ca3af;
      --accent: #6366f1;
      --accent-hover: #4f46e5;
      --border: #262b36;
    }
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      font-family: system-ui, -apple-system, sans-serif;
      background: var(--bg);
      color: var(--text);
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 20px;
    }
    .container {
      width: 100%;
      max-width: 420px;
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 28px;
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
    }
    h1 {
      font-size: 1.25rem;
      text-align: center;
      margin-bottom: 20px;
      letter-spacing: 0.5px;
    }
    .modes {
      display: flex;
      gap: 8px;
      margin-bottom: 24px;
    }
    .mode-btn {
      flex: 1;
      padding: 8px;
      border: 1px solid var(--border);
      background: transparent;
      color: var(--muted);
      border-radius: 8px;
      cursor: pointer;
      font-weight: 600;
      transition: 0.2s;
    }
    .mode-btn.active {
      background: var(--accent);
      color: #fff;
      border-color: var(--accent);
    }
    .timer {
      font-size: 4rem;
      font-weight: 700;
      text-align: center;
      font-variant-numeric: tabular-nums;
      margin-bottom: 24px;
    }
    .controls {
      display: flex;
      gap: 10px;
      margin-bottom: 28px;
    }
    .btn {
      flex: 1;
      padding: 12px;
      border: none;
      border-radius: 10px;
      font-size: 1rem;
      font-weight: 600;
      cursor: pointer;
      transition: 0.2s;
    }
    .btn-primary { background: var(--accent); color: #fff; }
    .btn-primary:hover { background: var(--accent-hover); }
    .btn-secondary { background: var(--border); color: var(--text); }
    .btn-secondary:hover { background: #323947; }

    .tasks-section {
      border-top: 1px solid var(--border);
      padding-top: 20px;
    }
    .task-form {
      display: flex;
      gap: 8px;
      margin-bottom: 14px;
    }
    .task-input {
      flex: 1;
      padding: 10px 12px;
      border-radius: 8px;
      border: 1px solid var(--border);
      background: var(--bg);
      color: var(--text);
      outline: none;
    }
    .task-input:focus { border-color: var(--accent); }
    .task-list {
      list-style: none;
      display: flex;
      flex-direction: column;
      gap: 8px;
      max-height: 200px;
      overflow-y: auto;
    }
    .task-item {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 10px 12px;
      background: var(--bg);
      border-radius: 8px;
      font-size: 0.95rem;
    }
    .task-item.done span {
      text-decoration: line-through;
      color: var(--muted);
    }
    .task-item span { cursor: pointer; flex: 1; }
    .delete-btn {
      background: none;
      border: none;
      color: var(--muted);
      cursor: pointer;
      font-size: 1.1rem;
      padding-left: 10px;
    }
    .delete-btn:hover { color: #ef4444; }
  </style>
</head>
<body>
  <div class="container">
    <h1>FocusFlow</h1>

    <div class="modes">
      <button class="mode-btn active" data-minutes="25">Focus</button>
      <button class="mode-btn" data-minutes="5">Short Break</button>
      <button class="mode-btn" data-minutes="15">Long Break</button>
    </div>

    <div class="timer" id="timer">25:00</div>

    <div class="controls">
      <button class="btn btn-primary" id="startBtn">Start</button>
      <button class="btn btn-secondary" id="resetBtn">Reset</button>
    </div>

    <div class="tasks-section">
      <form class="task-form" id="taskForm">
        <input type="text" class="task-input" id="taskInput" placeholder="Add a quick task..." required />
        <button type="submit" class="btn btn-primary" style="flex: 0; padding: 10px 16px;">+</button>
      </form>
      <ul class="task-list" id="taskList"></ul>
    </div>
  </div>

  <script>
    let duration = 25 * 60;
    let timeLeft = duration;
    let timerId = null;

    const timerDisplay = document.getElementById("timer");
    const startBtn = document.getElementById("startBtn");
    const resetBtn = document.getElementById("resetBtn");
    const modeBtns = document.querySelectorAll(".mode-btn");

    function updateDisplay() {
      const mins = String(Math.floor(timeLeft / 60)).padStart(2, "0");
      const secs = String(timeLeft % 60).padStart(2, "0");
      timerDisplay.textContent = `${mins}:${secs}`;
      document.title = `${mins}:${secs} — FocusFlow`;
    }

    function stopTimer() {
      clearInterval(timerId);
      timerId = null;
      startBtn.textContent = "Start";
    }

    startBtn.addEventListener("click", () => {
      if (timerId) {
        stopTimer();
      } else {
        startBtn.textContent = "Pause";
        timerId = setInterval(() => {
          if (timeLeft > 0) {
            timeLeft--;
            updateDisplay();
          } else {
            stopTimer();
            alert("Session complete!");
          }
        }, 1000);
      }
    });

    resetBtn.addEventListener("click", () => {
      stopTimer();
      timeLeft = duration;
      updateDisplay();
    });

    modeBtns.forEach((btn) => {
      btn.addEventListener("click", () => {
        modeBtns.forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");
        stopTimer();
        duration = Number(btn.dataset.minutes) * 60;
        timeLeft = duration;
        updateDisplay();
      });
    });

    // LocalStorage Task List
    const taskForm = document.getElementById("taskForm");
    const taskInput = document.getElementById("taskInput");
    const taskList = document.getElementById("taskList");
    let tasks = JSON.parse(localStorage.getItem("focusflow_tasks") || "[]");

    function renderTasks() {
      taskList.innerHTML = "";
      tasks.forEach((task, i) => {
        const li = document.createElement("li");
        li.className = `task-item ${task.done ? "done" : ""}`;
        li.innerHTML = `<span>${task.text}</span><button class="delete-btn" aria-label="Delete">&times;</button>`;
        li.querySelector("span").addEventListener("click", () => {
          tasks[i].done = !tasks[i].done;
          saveTasks();
        });
        li.querySelector(".delete-btn").addEventListener("click", () => {
          tasks.splice(i, 1);
          saveTasks();
        });
        taskList.appendChild(li);
      });
    }

    function saveTasks() {
      localStorage.setItem("focusflow_tasks", JSON.stringify(tasks));
      renderTasks();
    }

    taskForm.addEventListener("submit", (e) => {
      e.preventDefault();
      const text = taskInput.value.trim();
      if (!text) return;
      tasks.push({ text, done: false });
      taskInput.value = "";
      saveTasks();
    });

    updateDisplay();
    renderTasks();
  </script>
</body>
</html>
