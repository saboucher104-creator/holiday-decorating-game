<!DOCTYPE html>  
<html lang="en">  
<head>  
  <meta charset="UTF-8" />  
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />  
  <title>Holiday Decorating Game</title>  
  <script src="https://cdnjs.cloudflare.com/ajax/libs/fabric.js/5.3.0/fabric.min.js"></script>  
  <style>  
    body {  
      font-family: system-ui, -apple-system, BlinkMacSystemFont, sans-serif;  
      background: #f0f8ff;  
      display: flex;  
      flex-direction: column;  
      align-items: center;  
      margin: 0;  
      padding: 1rem;  
    }  
  
    h1 {  
      margin-bottom: 0.5rem;  
    }  
  
    #toolbar {  
      display: flex;  
      gap: 0.5rem;  
      margin-bottom: 0.75rem;  
      flex-wrap: wrap;  
      justify-content: center;  
    }  
  
    button {  
      padding: 0.5rem 0.75rem;  
      font-size: 1rem;  
      border-radius: 10px;  
      border: none;  
      cursor: pointer;  
      background: #ffffff;  
      box-shadow: 0 2px 4px rgba(0,0,0,0.15);  
    }  
  
    button:hover {  
      background: #e6f2ff;  
    }  
  
    canvas {  
      border-radius: 16px;  
      background: #ffffff;  
      box-shadow: 0 4px 10px rgba(0,0,0,0.2);  
      touch-action: none;  
    }  
  
    #footer {  
      margin-top: 0.75rem;  
      font-size: 0.9rem;  
      opacity: 0.7;  
    }  
  </style>  
</head>  
<body>  
  
  <h1>Decorate the Christmas Tree 🎄</h1>  
  
  <div id="toolbar">  
    <button onclick="addOrnament()">➕ Ornament</button>  
    <button onclick="addStar()">⭐ Star</button>  
    <button onclick="addLight()">💡 Light</button>  
    <button onclick="resetCanvas()">🔄 Reset</button>  
    <button onclick="saveImage()">💾 Save My Picture</button>  
    <button onclick="switchMode()">🍪 Gingerbread</button>  
  </div>  
  
  <canvas id="gameCanvas" width="360" height="480"></canvas>  
  
  <div id="footer">Drag, resize, and rotate decorations</div>  
  
  <script>  
    const canvas = new fabric.Canvas('gameCanvas', {  
      selection: true  
    });  
  
    let mode = 'tree';  
  
    function drawTree() {  
      canvas.clear();  
      const tree = new fabric.Triangle({  
        width: 260,  
        height: 320,  
        fill: '#2e8b57',  
        left: 50,  
        top: 100,  
        selectable: false  
      });  
  
      const trunk = new fabric.Rect({  
        width: 50,  
        height: 60,  
        fill: '#8b4513',  
        left: 155,  
        top: 420,  
        selectable: false  
      });  
  
      canvas.add(tree, trunk);  
      canvas.sendToBack(tree);  
    }  
  
    function drawGingerbreadHouse() {  
      canvas.clear();  
  
      const house = new fabric.Rect({  
        width: 220,  
        height: 180,  
        fill: '#d2a679',  
        left: 70,  
        top: 200,  
        selectable: false  
      });  
  
      const roof = new fabric.Triangle({  
        width: 260,  
        height: 140,  
        fill: '#c97c5d',  
        left: 50,  
        top: 90,  
        selectable: false  
      });  
  
      canvas.add(roof, house);  
      canvas.sendToBack(roof);  
    }  
  
    function addOrnament() {  
      const ornament = new fabric.Circle({  
        radius: 12,  
        fill: randomColor(),  
        left: 170,  
        top: 200  
      });  
      canvas.add(ornament);  
    }  
  
    function addStar() {  
      const star = new fabric.Polygon([  
        { x: 10, y: 0 }, { x: 14, y: 7 }, { x: 22, y: 8 },  
        { x: 16, y: 14 }, { x: 18, y: 22 }, { x: 10, y: 18 },  
        { x: 2, y: 22 }, { x: 4, y: 14 }, { x: -2, y: 8 }, { x: 6, y: 7 }  
      ], {  
        fill: 'gold',  
        left: 170,  
        top: 120,  
        scaleX: 1.5,  
        scaleY: 1.5  
      });  
      canvas.add(star);  
    }  
  
    function addLight() {  
      const light = new fabric.Rect({  
        width: 14,  
        height: 18,  
        rx: 6,  
        ry: 6,  
        fill: randomColor(),  
        left: 180,  
        top: 240  
      });  
      canvas.add(light);  
    }  
  
    function resetCanvas() {  
      if (mode === 'tree') drawTree();  
      else drawGingerbreadHouse();  
    }  
  
    function switchMode() {  
      if (mode === 'tree') {  
        mode = 'gingerbread';  
        document.querySelector('h1').innerText = 'Decorate the Gingerbread House 🍪';  
        drawGingerbreadHouse();  
      } else {  
        mode = 'tree';  
        document.querySelector('h1').innerText = 'Decorate the Christmas Tree 🎄';  
        drawTree();  
      }  
    }  
  
    function saveImage() {  
      const dataURL = canvas.toDataURL({  
        format: 'png',  
        quality: 1  
      });  
  
      const link = document.createElement('a');  
      link.href = dataURL;  
      link.download = mode === 'tree' ? 'my_christmas_tree.png' : 'my_gingerbread_house.png';  
      document.body.appendChild(link);  
      link.click();  
      document.body.removeChild(link);  
    }  
  
    function randomColor() {  
      const colors = ['#ff4d4d', '#ffd633', '#66ccff', '#cc66ff', '#66ff99'];  
      return colors[Math.floor(Math.random() * colors.length)];  
    }  
  
    drawTree();  
  </script>  
  
</body>  
</html>  
