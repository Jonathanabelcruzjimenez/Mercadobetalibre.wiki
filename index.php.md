?php
// Conexión a la base de datos
$Servidor = "localhost";
$Usuario = "root";
$Clave = "";
$baseDeDatos = "mercadolibre_db";
$Conexion = new mysqli($Servidor, $Usuario, $Clave, $baseDeDatos, 3306);

if ($Conexion->connect_error) {
    die("Error en la conexión: " . $Conexion->connect_error);
}

// Lógica de búsqueda
$busqueda = isset($_GET['buscar']) ? $Conexion->real_escape_string($_GET['buscar']) : '';
$sql = "SELECT * FROM productos";
if (!empty($busqueda)) {
    $sql .= " WHERE nombre LIKE '%$busqueda%' OR descripcion LIKE '%$busqueda%'";
}
$resultado = $Conexion->query($sql);
?>
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mercado Mejorado</title>
    <style>
        body { font-family: Arial, sans-serif; background-color: #f5f5f5; margin: 0; padding: 0; }
        header { background-color: #ffdb00; padding: 10px 20px; display: flex; align-items: center; justify-content: space-between; }
        header input { width: 60%; padding: 8px; border-radius: 4px; border: 1px solid #ccc; }
        header button { padding: 8px 15px; border: none; background-color: #ff3b30; color: white; border-radius: 4px; cursor: pointer; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 15px; }
        .card { background-color: white; border: 1px solid #ddd; border-radius: 8px; padding: 15px; text-align: center; cursor: pointer; transition: transform 0.2s; }
        .card:hover { transform: scale(1.05); }
        .card img { max-width: 100%; height: auto; border-radius: 5px; }
        .price { color: #ff3b30; font-weight: bold; }
        .discount { color: #888; text-decoration: line-through; }
    </style>
</head>
<body>

<header>
    <form action="" method="GET">
        <input type="text" name="buscar" placeholder="Buscar en Mercado Libre" value="<?= htmlspecialchars($busqueda) ?>">
        <button type="submit">Buscar</button>
    </form>
    <div><span>Ubicación: CP 93608</span></div>
</header>

<div class="section">
    <h3>Productos recomendados</h3>
    <div class="grid">
        <?php if ($resultado->num_rows > 0): ?>
            <?php while ($producto = $resultado->fetch_assoc()): ?>
                <?php
                // Validar campos antes de usarlos
                $nombre = isset($producto['nombre']) ? htmlspecialchars($producto['nombre']) : 'Producto sin nombre';
                $descripcion = isset($producto['descripcion']) ? htmlspecialchars($producto['descripcion']) : 'Sin descripción';
                $imagen = isset($producto['imagen']) && !empty($producto['imagen']) ? htmlspecialchars($producto['imagen']) : 'imagenes/Par de calaveras de platina.png';
                $precio = isset($producto['precio']) && $producto['precio'] > 0 ? number_format($producto['precio'], 2) : 
                $descuento = isset($producto['descuento']) && $producto['descuento'] > 0 ? number_format($producto['descuento'], 2) : null;
                // Validar campos antes de usarlos
                $nombre = isset($producto['nombre']) ? htmlspecialchars($producto['nombre']) : 'Aspiradora robot';
                $descripcion = isset($producto['descripcion']) ? htmlspecialchars($producto['descripcion']) : 'Sin descripción';
                $imagen = isset($producto['imagen']) && !empty($producto['imagen']) ? htmlspecialchars($producto['imagen']) : 'imagenes/Aspiradora robot.jpg';
                $precio = isset($producto['precio']) && $producto['precio'] > 0 ? number_format($producto['precio'], 2) : '';
                $descuento = isset($producto['descuento']) && $producto['descuento'] > 0 ? number_format($producto['descuento'], 2) : null;
                ?>
                <div class="card">
                    <img src="<?= $imagen ?>" alt="<?= $nombre ?>" onerror="this.src='placeholder.png';">
                    <p><?= $nombre ?></p>
                    <?php if ($descuento): ?>
                        <p><span class="discount">$<?= $descuento ?></span> <span class="price">$<?= $precio ?></span></p>
                    <?php else: ?>
                        <p class="price">$<?= $precio ?></p>
                    <?php endif; ?>
                </div>
            <?php endwhile; ?>
        <?php else: ?>
            <p>No se encontraron productos.</p>
        <?php endif; ?>
    </div>
</div>

</body>
</html>

