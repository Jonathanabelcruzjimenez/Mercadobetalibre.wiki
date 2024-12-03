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

// Validar la entrada del usuario (ID de imagen)
if (!isset($_GET['id']) || !is_numeric($_GET['id'])) {
    http_response_code(400); // Código de error 400: Solicitud inválida
    echo "ID de imagen inválido.";
    exit;
}

$imagen_id = intval($_GET['id']);

// Consulta para obtener la URL de la imagen desde la base de datos
$sql = "SELECT url_imagen FROM imagenes_producto WHERE imagen_id = ?";
$stmt = $Conexion->prepare($sql);
$stmt->bind_param("i", $imagen_id);
$stmt->execute();
$resultado = $stmt->get_result();

if ($resultado->num_rows > 0) {
    $fila = $resultado->fetch_assoc();
    
    // Aquí obtenemos la URL de la imagen desde la base de datos
    $rutaImagen = '../imagenes/' . $fila['url_imagen']; // Asumiendo que 'url_imagen' contiene solo el nombre del archivo de la imagen

    if (file_exists($rutaImagen)) {
        // Determinamos el tipo de contenido basado en la extensión del archivo
        $fileInfo = pathinfo($rutaImagen);
        $extension = strtolower($fileInfo['extension']);

        switch ($extension) {
            case 'jpg':
            case 'jpeg':
                header("Content-Type: image/jpeg");
                break;
            case 'png':
                header("Content-Type: image/png");
                break;
            case 'gif':
                header("Content-Type: image/gif");
                break;
            default:
                http_response_code(415); // Código de error 415: Tipo de medio no soportado
                echo "Tipo de archivo no soportado.";
                exit;
        }

        // Enviar cabecera de la imagen y su contenido al navegador
        readfile($rutaImagen);
    } else {
        // Imagen no encontrada en el servidor
        http_response_code(404); // Código de error 404
        echo "La imagen no existe en el servidor.";
    }
} else {
    // Imagen no encontrada en la base de datos
    http_response_code(404);
    echo "La imagen solicitada no existe en la base de datos.";
}
?>
