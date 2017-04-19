<?php

$data =array();
session_start();

$titulo      = $_POST['titulo'];
$start_date  = $_POST['start_date'];
$allDay      = $_POST['allDay'];
$end_date    = $_POST['end_date'];
$end_hour    = $_POST['end_hour'];
$start_hour  = $_POST['start_hour'];
$idusuario   =$_SESSION['id'];
$data['msg']=get_persons($titulo, $start_date, $allDay ,$end_date , $end_hour, $start_hour, $idusuario );

echo json_encode($data);
//echo $_SESSION['pass'];
//echo $_SESSION['id'];
function get_persons($titulo, $start_date, $allDay ,$end_date , $end_hour, $start_hour, $idusuario  ) {

  $host = 'localhost';
  $database = 'calendario';
  $username = 'root';
  $password = '';

  $conexion = new mysqli($host, $username, $password, "calendario");

  if ($conexion->connect_errno){
      return "No se pudo conectar a la BBDD: (" . $mysqli->connect_errno . ") " . $mysqli->connect_error;
  }else {

            $consulta ="INSERT INTO agenda (`id`, `titulo`, `fechainicio`, `horainicio`, `fechafin`, `horafin`, `diacompleto`, `idusuario`)
            VALUES (NULL, '$titulo', '$start_date', '$start_hour', '$end_date', '$end_hour', '$allDay', '$idusuario')";
            $resultado = mysqli_query( $conexion, $consulta ) or die ( "no se pudo crear el usuario");

          return "OK";
      }
}
 ?>
