# TO-DO-LIST
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>To-Do List</title>
  <style>
    body { font-family: sans-serif; max-width: 400px; margin: 40px auto; }
    li { margin: 8px 0; cursor: pointer; }
    li.done { text-decoration: line-through; color: gray; }
    button { margin-left: 8px; }
  </style>
</head>
<body>
  <h1>My To-Do List</h1>
  <input id="task" placeholder="Add a task...">
  <button onclick="addTask()">Add</button>
  <ul id="list"></ul>

  <script>
    let tasks = JSON.parse(localStorage.getItem("tasks") || "[]");

    function save() { localStorage.setItem("tasks", JSON.stringify(tasks)); }

    function render() {
      const list = document.getElementById("list");
      list.innerHTML = "";
      tasks.forEach((t, i) => {
        const li = document.createElement("li");
        li.textContent = t.text;
        if (t.done) li.className = "done";
        li.onclick = () => { t.done = !t.done; save(); render(); };
        const del = document.createElement("button");
        del.textContent = "x";
        del.onclick = (e) => { e.stopPropagation(); tasks.splice(i, 1); save(); render(); };
        li.appendChild(del);
        list.appendChild(li);
      });
    }

    function addTask() {
      const input = document.getElementById("task");
      if (!input.value.trim()) return;
      tasks.push({ text: input.value.trim(), done: false });
      input.value = "";
      save(); render();
    }

    document.getElementById("task").addEventListener("keydown", e => {
      if (e.key === "Enter") addTask();
    });

    render();
  </script>
</body>
</html>
