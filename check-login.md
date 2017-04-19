<?php
require("Conect.php");
require("User.php");
try{
  $usr_login = $_REQUEST["usr_login"];
  $pass = md5($_REQUEST["pass"] + ":::");

  $conect = new Conect();
  $on = $conect->initConexion("agenda_virtual_db") == "OK";
  if($on){
    $data = $conect->consultar(["USERS"], ["*"],"WHERE ID_LOGIN = '${usr_login}' AND PASS = '${pass}'");
    $on = $conect->cerrarConexion();
    if($data->num_rows > 0){
      session_start();
      $_SESSION["usr_login"] = $usr_login;
      echo '{"msg":"OK"}';
    }
    else{
      echo '{"msg":"'.$usr_login.' no exists. Pass-> '.$pass.'"}';
    }
  }
}catch(Exception $ex){
  echo $ex;
}

//conexión realizada//

$php_response =array();
$php_response['username']  = $_POST['username'];
$php_response['password']  = $_POST['password'];


if( isset($_POST['username']) ) {
    $php_response['msg']= get_persons($php_response['username'], $php_response['password'] );
} else {
  $php_response['msg']="ingresa un usuario valido";
}
echo json_encode($php_response);

      function get_persons($usuario, $pass ) {
        $host = 'localhost';
        $database = 'calendario';
        $username = 'root';
        $password = '';
        //$usuario="hola";
        //$pass="hola";
        $conexion = new mysqli($host, $username, $password, "calendario");

        if ($conexion->connect_errno){
            return "No se pudo conectar a la BBDD: (" . $mysqli->connect_errno . ") " . $mysqli->connect_error;
        }else {

              $consulta = "SELECT * FROM usuarios WHERE nombre LIKE '$usuario' AND contrasena LIKE '$pass'"; //AND contraseña LIKE '$pass'
              $resultado = mysqli_query( $conexion, $consulta ) or die ( "Algo ha ido mal en la consulta a la base de datos");

              if ($columna = mysqli_fetch_array( $resultado ))
                {

                session_start();
                $_SESSION['usuario']  = $columna['nombre'];
                $_SESSION['pass']  = $columna['contrasena'];
                $_SESSION['id']  = $columna['id'];
                  return "OK";
                }else {
                return "EL USUARIO NO ESTA REGISTRADO";
                }

            }
      }
 ?>
