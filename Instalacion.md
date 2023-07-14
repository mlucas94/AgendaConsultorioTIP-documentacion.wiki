## Backend

### Requisitos

- Java JDK 1.8

- Compilador de Java

### Correr

Clonar el repositorio: [Backend](https://github.com/mlucas94/AgendaConsultorioTIP-backend)

En en archivo FileHandlerUtil, dentro de la carpeta utils del proyecto, modificar la variable estatica 'localFileServerPath' para que apunte a la carpeta donde se almacenaran los archivos del proyecto

En el archivo WebConfig, de la carpeta principal del proyecto, dentro del método addCorsMapping, en allowed origins, agregar la url sobre la que se levanta el frontend.


## Frontend

### Requisitos 

- Node.js versión 18.16.1 en adelante

###Correr

Clonar el repositorio: [Backend](https://github.com/mlucas94/AgendaConsultorioTIP-frotnend)

En el archivo .env, reemplazar el valor de la variable de entorno contenida por un string con la URL donde estará levantada la API.

En una consola, sobre la carpeta base, ejecutar el comando 'npm install' para instalar los módulos necesarios.

Ejecutar el comando 'npm start' para inicializar la aplicación.