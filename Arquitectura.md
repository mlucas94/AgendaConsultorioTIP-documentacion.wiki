## Caso de uso de prueba: Guardar un nuevo turno agendado.

## FRONT 
### agenda.js
Enviar datos del turno para la request al componente correspondiente.

### api.js
Genera POST request y lo envia al back

## BACK

### WebService / Controller
Recibe el request y le pasa los datos al service. Dependiendo de lo que devuelva el service, enviara en la response una confirmación de que se agendo el turno, o que no se pudo guardar.

### Service
Recibe los datos de la request y se los pasa al persitence. Devuelve los datos necesarios para la respuesta del request. Si ocurre algun error, arrojara una excepcion. 

### Persistence
Realiza la inserción del turno en la base de datos a partir de los datos recibidos.
