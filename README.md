# AnibalFRO.github.io
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Modelo 3D en AR</title>
  <script type="module" src="https://unpkg.com/@google/model-viewer/dist/model-viewer.min.js"></script>
  <style>
    body {
      margin: 0;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      background: #f0f0f0;
      height: 100vh;
      font-family: sans-serif;
    }
    model-viewer {
      width: 100%;
      height: 80vh;
    }
    button {
      margin-top: 10px;
      padding: 12px 24px;
      border: none;
      border-radius: 8px;
      background: #007bff;
      color: white;
      font-size: 16px;
      cursor: pointer;
    }
    button:hover {
      background: #0056b3;
    }
  </style>
</head>
<body>
  <model-viewer
    src="modelo.glb"
    ios-src="modelo.usdz"
    ar
    ar-modes="webxr scene-viewer quick-look"
    camera-controls
    auto-rotate
    shadow-intensity="1"
  ></model-viewer>

  <button onclick="window.location.href='https://tusitio.com/info.html'">
    Más información
  </button>
</body>
</html>
