## Caso de uso de prueba: Guardar un nuevo turno agendado.

## FRONT 
### Turno.js
Envia datos del nuevo turno para la request al componente Api.js.

### api.js
Genera POST request con los datos del nuevo turno mediante axios, y envia la request al endpoint 'turnos/' en el back.

## BACK

### TurnoController
Recibe la request y le pasa los datos a TurnoService. Dependiendo de lo que devuelva el service, enviara en la response una confirmación de que se agendo el turno, o un aviso de que no se pudo guardar.

### TurnoService
Recibe los datos enviados por el controller y se los pasa al TurnoDAO. Devuelve el turno creado. Si ocurre algún error, arrojara una excepción. 

### TurnoDAO
Realiza la inserción del turno en la base de datos a partir de los datos recibidos.

## DB

### Tabla Turnos
Tabla donde se encuentran persistidos los turnos agendados. Posee 5 datos: id, horario_inicio, horario_fin, tipo, paciente_id 
