<?php
session_start();
$data= array();

if (isset($_SESSION['usuario']) and isset($_SESSION['pass'])) {
  # code...

  $data['msg']="OK";
  $data['eventos']=get_persons( $_SESSION['id'] );
  echo json_encode($data);
  //echo   $data['msg'];#
}else {
  $data['msg']="Primero registrate";
  echo json_encode($data);
  //echo   $data['msg'];# code...
}

function get_persons( $idusuario ) {
  $host = 'localhost';
  $database = 'calendario';
  $username = 'root';
  $password = '';
  //$usuario="hola";
  $datos= array();
  $i=0;
  //$pass="hola";
  $conexion = new mysqli($host, $username, $password, "calendario");

  if ($conexion->connect_errno){
      return "No se pudo conectar a la BBDD: (" . $mysqli->connect_errno . ") " . $mysqli->connect_error;
  }else {

        $consulta = "SELECT * FROM agenda WHERE idusuario LIKE '$idusuario' "; //AND contraseña LIKE '$pass'
        $resultado = mysqli_query( $conexion, $consulta ) or die ( "Algo ha ido mal en la consulta a la base de datos");

           while ($columna = mysqli_fetch_array( $resultado ))
          {
            $datos[$i]['title']=$columna['titulo'];
            $datos[$i]['start']=$columna['fechainicio'];

            $datos[$i]['allDay']=$columna['diacompleto'];

            $datos[$i]['end']=$columna['fechafin'];
            $datos[$i]['id']=$columna['id'];
          //  echo  $columna['id']." ".$columna['titulo']."---".$i."</br>";

            $i++;
          }
          return $datos;
      }
}
 ?>
