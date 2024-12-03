<?php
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
