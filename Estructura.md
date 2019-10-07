## Estructura
***

**Endpoints:**
Un endpoint es una entrada en el backend que nos devolvera un objeto o procesara una peticion que le hagamos, las aplicaciones front end se deben comunicar con el back end mediante dichos endpoint, por lo tanto, mientras el front tiene que "pegarle" a un url, el back va a estar escuchando las peticiones y las procesara cuando estas vayan a una direccion en particular (un endpoint) y el back se encargara de devolver o procesar lo que le pidieron.

De momento los Endpoint se encuentran en la clase `ApiController.java`

Para acceder al ENDPOINT de prueba una vez corriendo la aplicacion spring dirigirnos al host: `http://localhost:8080/controller/getTest`