# Ex.07 Restaurant Website
## Date:

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:
[Ex7_Drawing_Application_Main.html](https://github.com/user-attachments/files/36078156/Ex7_Drawing_Application_Main.html)
```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>JSdrawing</title>
  <style>
:root {
  --bg: #f3f5f7;
  --surface: #ffffff;
  --text: #1d2733;
  --muted: #5b6876;
  --line: #cfd6dd;
  --accent: #1f6feb;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #12161b;
    --surface: #1b2128;
    --text: #e6ebf0;
    --muted: #97a3b0;
    --line: #33404d;
    --accent: #58a6ff;
    color-scheme: dark;
  }
}

* {
  box-sizing: border-box;
}

body {
  margin: 0;
  background: var(--bg);
  color: var(--text);
  font: 16px/1.5 system-ui, -apple-system, "Segoe UI", sans-serif;
}

main {
  max-width: 860px;
  margin: 0 auto;
  padding: 20px 16px;
}

h1 {
  font-size: 1.6rem;
  margin: 0 0 4px;
}

p {
  margin: 0 0 16px;
  color: var(--muted);
}

.bar {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
  align-items: center;
  margin-bottom: 12px;
}

label {
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 600;
}

select,
button,
input[type="color"] {
  font: inherit;
  color: var(--text);
  background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 6px;
  padding: 6px 10px;
  min-height: 38px;
}

input[type="color"] {
  padding: 2px;
  width: 44px;
}

button {
  cursor: pointer;
}

select:focus-visible,
button:focus-visible,
input:focus-visible,
canvas:focus-visible {
  outline: 2px solid var(--accent);
  outline-offset: 2px;
}

.canvaswrap {
  border: 1px solid var(--line);
  border-radius: 8px;
  background: #ffffff;
  overflow: hidden;
}

canvas {
  display: block;
  width: 100%;
  height: auto;
  cursor: crosshair;
  touch-action: none;
}

#status {
  margin-top: 10px;
  font-size: 0.9rem;
  color: var(--muted);
}

</style>
</head>
<body>
  <main>
    <h1>JSdrawing</h1>
    <p>Pick a shape, then press, drag and release on the canvas.</p>

    <div class="bar">
      <label for="shape">Shape
        <select id="shape">
          <option value="line">Line</option>
          <option value="rectangle">Rectangle</option>
          <option value="circle">Circle</option>
        </select>
      </label>
      <label for="color">Color <input type="color" id="color" value="#1f6feb"></label>
      <button id="undo" type="button">Undo</button>
      <button id="clear" type="button">Clear canvas</button>
    </div>

    <div class="canvaswrap">
      <canvas id="canvas" width="800" height="500" tabindex="0" aria-label="Drawing area"></canvas>
    </div>

    <div id="status">Ready. Nothing drawn yet.</div>
  </main>

  <script>
// Get the canvas and its 2D drawing context
var canvas = document.getElementById("canvas");
var ctx = canvas.getContext("2d");

var shapeSel = document.getElementById("shape");
var colorSel = document.getElementById("color");
var statusEl = document.getElementById("status");

var shapes = [];   // all finished shapes
var start = null;  // starting point set on mousedown

// Convert mouse position to canvas coordinates
function pos(e) {
  var r = canvas.getBoundingClientRect();
  return {
    x: (e.clientX - r.left) * canvas.width / r.width,
    y: (e.clientY - r.top) * canvas.height / r.height
  };
}

// Draw one shape based on its type
function drawShape(s) {
  ctx.strokeStyle = s.color;
  ctx.lineWidth = 3;
  ctx.lineCap = "round";
  ctx.beginPath();

  if (s.type === "line") {
    ctx.moveTo(s.x1, s.y1);
    ctx.lineTo(s.x2, s.y2);
    ctx.stroke();
  } else if (s.type === "rectangle") {
    ctx.strokeRect(s.x1, s.y1, s.x2 - s.x1, s.y2 - s.y1);
  } else {
    var radius = Math.hypot(s.x2 - s.x1, s.y2 - s.y1);
    ctx.arc(s.x1, s.y1, radius, 0, Math.PI * 2);
    ctx.stroke();
  }
}

// Repaint the canvas, optionally with a dashed preview shape
function redraw(preview) {
  ctx.fillStyle = "#ffffff";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  shapes.forEach(drawShape);

  if (preview) {
    ctx.save();
    ctx.setLineDash([6, 6]);
    drawShape(preview);
    ctx.restore();
  }
}

// Build a shape object from the start point and the current point
function makeShape(p) {
  return {
    type: shapeSel.value,
    color: colorSel.value,
    x1: start.x,
    y1: start.y,
    x2: p.x,
    y2: p.y
  };
}

// Capture the starting coordinates when the mouse button is pressed
canvas.addEventListener("mousedown", function (e) {
  start = pos(e);
});

// Show a dashed preview while dragging
canvas.addEventListener("mousemove", function (e) {
  if (start) redraw(makeShape(pos(e)));
});

// Capture the ending coordinates when the mouse button is released
window.addEventListener("mouseup", function (e) {
  if (!start) return;

  var s = makeShape(pos(e));
  start = null;

  // Ignore a click with no drag
  if (s.x1 === s.x2 && s.y1 === s.y2) {
    redraw();
    return;
  }

  shapes.push(s);
  redraw();
  statusEl.textContent =
    "Drew a " + s.type + ". " + shapes.length + " shape" +
    (shapes.length === 1 ? "" : "s") + " on canvas.";
});

// Touch support: map touch events to the mouse handlers above
function touchHandler(type) {
  return function (e) {
    var t = e.changedTouches[0];
    e.preventDefault();
    canvas.dispatchEvent(new MouseEvent(type === "mouseup" ? "mousemove" : type, {
      clientX: t.clientX,
      clientY: t.clientY,
      bubbles: true
    }));
    if (type === "mouseup") {
      window.dispatchEvent(new MouseEvent("mouseup", {
        clientX: t.clientX,
        clientY: t.clientY
      }));
    }
  };
}
canvas.addEventListener("touchstart", touchHandler("mousedown"), { passive: false });
canvas.addEventListener("touchmove", touchHandler("mousemove"), { passive: false });
canvas.addEventListener("touchend", touchHandler("mouseup"), { passive: false });

// Undo the last shape
document.getElementById("undo").addEventListener("click", function () {
  shapes.pop();
  redraw();
  statusEl.textContent = shapes.length
    ? "Removed the last shape. " + shapes.length + " left."
    : "Removed the last shape. Canvas is empty.";
});

// Clear everything
document.getElementById("clear").addEventListener("click", function () {
  shapes = [];
  redraw();
  statusEl.textContent = "Canvas cleared.";
});

// Initial paint
redraw();

</script>
</body>
</html>
```

## OUTPUT:


## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
