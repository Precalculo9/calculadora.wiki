<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vectores R3</title>
    <script src="https://cdn.plot.ly/plotly-latest.min.js"></script>
    <link href="https://cdn.jsdelivr.net/npm/tailwindcss@2.2.19/dist/tailwind.min.css" rel="stylesheet">
</head>
<body class="bg-gray-100 w-90 p-4">
    <div class="max-w-md mx-auto card p-4 rounded-lg shadow-md">
        <h1 class="text-2xl font-semibold mb-4">Operaciones entre Vectores R3</h1>
        <div class="mb-4">
            <label for="vector1" class="block font-medium mb-2">Vector 1 (Formato: x, y, z)</label>
            <input type="text" id="vector1" class="w-full p-2 border rounded" placeholder="Ejemplo: 1, 2, 3">
        </div>
        <div class="mb-4">
            <label for "vector2" class="block font-medium mb-2">Vector 2 (Formato: x, y, z)</label>
            <input type="text" id="vector2" class="w-full p-2 border rounded" placeholder="Ejemplo: 4, 5, 6">
        </div>
        <div class="mb-4">
            <label for="operation" class="block font-medium mb-2">Operación</label>
            <select id="operation" class="w-full p-2 border rounded">
                <option value="suma">Suma</option>
                <option value="resta">Resta</option>
                <option value="producto-cruz">Producto Cruz</option>
                <option value="producto-escalar">Producto Escalar</option>
            </select>
        </div>
        <button id="calcular" class="bg-blue-500 text-white p-2 rounded hover:bg-blue-600">Calcular</button>
        <div class="mt-4">
            <p id="resultado" class="font-semibold mb-2">Resultado:</p>
        </div>
    </div>
    <div id="plotly-plot" class="plotly-plot w-full"></div>
    <script src="script.js"></script>
</body>
</html>