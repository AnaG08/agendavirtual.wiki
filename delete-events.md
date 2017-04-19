<?php

$data =array();
session_start();

$id  = $_POST['id'];

$data['msg']=get_persons($id);
echo json_encode($data);

function get_persons($id ) {

  $host = 'localhost';
  $database = 'calendario';
  $username = 'root';
  $password = '';

  $conexion = new mysqli($host, $username, $password, "calendario");

  if ($conexion->connect_errno){
      return "No se pudo conectar a la BBDD: (" . $mysqli->connect_errno . ") " . $mysqli->connect_error;
  }else {

            $consulta ="DELETE FROM agenda WHERE id LIKE '$id'";
            $resultado = mysqli_query($conexion, $consulta ) or die ( "no se pudo crear el usuario");
            return "OK";
      }
}


 ?>
