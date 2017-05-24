<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <link href="http://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">
  <link type="text/css" rel="stylesheet" href="css/materialize.min.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/customColors.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/ion.rangeSlider.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/ion.rangeSlider.skinFlat.css"  media="screen,projection"/>
  <link type="text/css" rel="stylesheet" href="css/estilos.css"  media="screen,projection"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>

  <title>NOTAS ESTUDIANTES</title>
</head>

<body background="img/universidad.jpg" >

  <div class="contenedor">
    <div class="card rowTitulo">
      <h1>NOTAS ESTUDIANTES</h1>
    </div>
    <div class="colFiltros">
      <form action="index.php" method="post" id="formulario">
        <div class="filtrosContenido">
            <div class="filtroNombre input-field">
              <br>
              <br>
              <br>
              <br>

            <button id="boton1" class="btn waves-effect waves-light" type="button" name="NuevoEstudiante">Registrar Estudiante      <i class="material-icons right"></i>
    </button>

                  <button id="boton2" class="btn waves-effect waves-light" type="button" name="limpiar">Mostrar/
Ocultar Tabla

            <i class="material-icons right"></i>
          </button>
          <br>
                    <button id="boton3" class="btn waves-effect waves-light" type="button" name="promedio">Promedio de Notas
          <i class="material-icons right"></i>
        </button>
        <br>
              <button id="boton4" class="btn waves-effect waves-light" type="button"name="Mayor">Nota Mayor
        <i class="material-icons right"></i>
      </button>
      <button id="boton5" class="btn waves-effect waves-light" type="button"name="menor" >Nota Menor
<i class="material-icons right"></i>
</button>

            </div>

      </div>
    </form>

  </div>

      <div class="colContenido">
      <div class="tituloContenido card">

        <div class="registrar">
          <h5><center>Registro Estudiante</center></h5>

<form name="formulario">
           <p>Codigo:</p>
           <br>
           <input type="number" id="codigo" name="codigo" value="" readonly="readonly">
           <br>
           <p>Nombre:</p>
           <br>
           <input type="text" id="nombre" name="nombre" value="">
           <br>
           <p>Nota:</p>
           <br>
           <input type="number" id="nota" name="nota"name="nota" min=0 max=5 step="any">
            <br>
            </form>
            </div>
            <div class="lista">
            <center><h5>Listado de Estudiantes</h5></center>
            <p id="p1"></p>
          </div>

</div>


  <script type="text/javascript" src="js/jquery-3.0.0.js"></script>
  <script type="text/javascript" src="js/ion.rangeSlider.min.js"></script>
  <script type="text/javascript" src="js/materialize.min.js"></script>
  <script type="text/javascript" src="js/Estudiantes.js"></script>
  <script src="js/jquery.js"></script>
  </body>


</html>

