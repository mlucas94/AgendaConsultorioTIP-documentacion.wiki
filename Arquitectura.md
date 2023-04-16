## Caso de uso de prueba: Guardar un nuevo turno agendado.

![Arquitectura TIP 2021](https://user-images.githubusercontent.com/48971394/232326041-fa8f017b-09c3-4938-b1a9-c1bc9114bf4b.jpeg)

## FRONT 
### NuevoTurno.js
Contiene elementos de formulario en los cuales se introducen los datos del turno para agendar. Se realizan validaciones básicas sobre los datos ingresados. Función handleAgendarTurno es llamada al oprimir 'Guardar', la cual a su vez llama a la función agendarTurno de Api.js. Al usuario se le da entonces la opción de ingresar un nuevo turno, o volver al listado de turnos.

### Api.js
Genera POST request con los datos del nuevo turno mediante axios, y envía la request al endpoint 'turnos/' en el back.

## BACK

### TurnoController
Recibe la request en el endpoint de POST '/turnos', lo que ejecutara el metodo 'crearTurno', que extrae del body de la request los datos del nuevo turno. Llama entonces a la funcion 'guardarTurno' de TurnoService, a la cual le pasa dichos datos.

### TurnoService
Recibe los datos enviados por el controller y chequea que los datos del turno sean validos, luego se los pasa al TurnoDAO mediante el método 'save'. Si no se cumplen las validaciones u ocurre algún error, arrojara una excepción que contendrá un mensaje explicando que validación fallo, o que error ocurrió. 

### TurnoDAO
Realiza la inserción del turno en la base de datos a partir de los datos recibidos.

## DB

### Tabla Turnos
Tabla donde se persisten los turnos agendados. Contiene 5 datos:
- id: un Long, que sirve como clave primaria de la entidad
- horario_inicio: Timestamp que indica el horario en el que será el turno.
- horario_fin: Timestamp que indica el horario para el cual se espera haber finalizado con el turno.
- tipo: String. Indica que el proposito del turno.
- paciente_id: Long. Clave foránea con la que se identifica a que paciente  pertenece el turno agendado.
