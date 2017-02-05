# UF4-Tarea 1. Definición de Protocolos.  
  
## Consideraciones previas.

Con el fin de que varios clientes se puedan conectar a la vez al servidor sin interferirse entre ellos se plantea que el cliente primero haga un registro en el servidor para crear un usuario.  
Para el planteamiento de la solución del servidor de agenda se proponen las siguiente clases:
* **Clase Usuario**, almacena los usuarios de cada cliente que se conecta al servidor, los Objetos Usuario se pueden almacenar en un HashMap de Usuarios en el servidor.   
* **Clase Contacto**, esta clase tiene 3 atributos de tipo String, el nombre, la dirección y el teléfono, cada Objeto Usuario tendrá un HashMap o estructura de almacenamiento similar para guardar los contactos.   
* **Clase Interfaz Gráfica de Login**, es la clase que contiene los objetos gráficos para que el cliente introduzca y envíe los datos de usuario con el fin de registrarse y hacer login.   
* **Clase Interfaz Gráfica de Agenda**, contiene los objetos gráficos para que el cliente cree, modifique y muestre los datos de los contactos.   
* **Clase para crear el Servidor**, como se verá más adelante el socket será de tipo Datagram.   
* **Clase para crear el Cliente**, en este caso el Socket también será de tipo Datagram.   
* **Clase interface**, a implementar por el servidor, tendrá los métodos que debe incluir la clase Servidor.    

## 1. Funciones del servidor
* La función básica del servidor será almacenar una agenda de contactos que guarde el nombre, dirección y teléfono de los mismos, y además cada contacto estará asociado al usuario que lo crea. La forma de almacenar los datos será temporal, en una estructura de almacenamiento del tipo ArrayList, Hashmap, o similar. Los clientes se conectan al servidor para subir nuevos contactos al servidor, eliminar un contacto, modificar los datos de los que ya existen, o bien mostrar por pantalla la información de los contactos.   
* Con el fin de gestionar los contactos de varios usuarios, el servidor también será capaz de crear Usuarios y comprobar el login del cliente, verificando que el nombre de usuario y password existen en la lista de usuarios.   
* La interacción con el cliente es sencila con intercambios simples de petición-respuesta, por tanto no es necesario mantener una conexión abierta con el cliente.   
* El servidor atenderá a múltiples clientes a la vez.   

## 2. Tecnología de comunicaciones
Al tratarse de una aplicación sencilla con intercambio de mensajes, relativamente cortos, de petición-respuesta, y no ser preciso mantener una conexión abierta con el servidor, se opta por un modelo de comunicación basado en Sockets Datagram. De esta forma se prima la rapidez y eficiencia a costa de la posibilidad de perder algún dato.

## 3. Protocolo de nivel de aplicación  
El cliente realiza 6 peticiones al servidor, que son contestadas por 6 respuestas del mismo.

**Mensaje 1:**  
* **¿Quién lo envía?.** El cliente.   
* **¿Cuándo se envía?.** En el momento en el que el cliente inicia la aplicación, para crear un usuario.   
* **¿Qué contiene?.** Un String que contendrá a su vez 3 palabras o conjunto de palabras, separadas por un símbolo, por ejmplo '&', las 3 palabras contenidas serán una palabra clave, por ejemplo, "registrar", que el servidor identificará para saber como procesar la respuesta, otra palabra con el nombre de usuario, y por último la contraseña. Cuando el servidor reciba este String separará las 3 palabras contenidas en el mismo con los métodos Split o StringTokenizer.   
`String peticion1 = "registrar&nombre de suario&password de usuario";`
  
**Mensaje 2:**    
* **¿Quién lo envía?.** El servidor.    
* **¿Cuándo se envía?**. Como respuesta al cliente cuando envía la petición de registro.    
* **¿Qué contiene?.** Un String con la palabra "ok" si el registro se ha realizado, o con la palabra "error" si ya existe el nombre de usuario.    
  
**Mensaje 3:** 
* **¿Quién lo envía?.** El cliente.   
* **¿Cuándo se envía?.** En cualquier momento tras crear el usuario en el servidor el usuario puede hacer login para identificarse.   
* **¿Qué contiene?.** El mismo String que el mensaje 1, pero con la palabra clave "login".   
* El cliente puede de esta forma cerrar la aplicación y volver a entrar con el usuario creado, mientras no cierre el servidor.   
`String peticion2 = "login&nombre de suario&password de usuario";`  
   
**Mensaje 4:** 
* **¿Quién lo envía?.** El servidor.   
* **¿Cuándo se envía?.** Como respuesta a la petición de login del cliente.   
* **¿Qué contiene?.** Un String con la palabra "correcto" si el usuario y contraseña pertenecen a un usuario creado. dentro del mismo String y separados por '&' se incluirán los nombres de los contactos que tenga el usuario en su lista, si el usuario no tiene ningún contacto se enviará sólo "correcto". En caso de no existir el usuario envía un String con la palabra "incorrecto".   

**Mensaje 5:** 
* **¿Quién lo envía?.** El cliente.    
* **¿Cuándo se envía?.** En cualquier momento, cuando el cliente envía los datos al servidor para crear un nuevo contacto.    
* **¿Qué contiene?.** Un String con 5 palabras o conjunto de palabras separadas por el símbolo '&'. La primera es la palabra clave "nuevo", que el servidor identifica para crear un nuevo contacto en el objeto Usuario que  coincide con la segunda palabra del String, el nombre de usuario. Las otras 3 palabras o conjunto de palabras son el nombre del contacto, la dirección y el teléfono.    
   
**Mensaje 6:**  
* **¿Quién lo envía?.** El servidor.    
* **¿Cuándo se envía?.** Como respuesta a la petición de crear un nuevo contacto del cliente.    
* **¿Qué contiene?.** Un String con la palabra "ok" si el contacto se ha guardado, o con la palabra "error" si el nombre de contacto ya existe.    
   
**Mensaje 7:** 
* **¿Quién lo envía?.** El cliente.    
* **¿Cuándo se envía?.** En cualquier momento, cuando el cliente envía los datos al servidor para modificar un contacto.    
* **¿Qué contiene?.** Un String con 6 palabras o conjunto de palabras separadas por el símbolo '&'. La primera es la palabra clave "modificar", que el servidor identifica para modificar un contacto del objeto Usuario que coincide con la segunda palabra del String, siendo esta el nombre de usuario. Las otras 4 palabras o conjunto de palabras son el nombre original del contacto, el nombre que figura en el cuadro de texto, que puede haber sido modificado por el usuario, la dirección y el teléfono modificados.    
     
**Mensaje 8:**  
* **¿Quién lo envía?.** El servidor.    
* **¿Cuándo se envía?.** Como respuesta a la petición del cliente de modificar un contacto.    
* **¿Qué contiene?.** Un String con la palabra "ok" si los datos se han actualizado, o con la palabra "error" si se pretende modificar el nombre del contacto y éste ya existe en la agenda.     
    
**Mensaje 9:**  
* **¿Quién lo envía?.** El cliente.    
* **¿Cuándo se envía?.** En cualquier momento, cuando el cliente desea eliminar un contacto de un usuario.    
* **¿Qué contiene?.** Un String con 3 palabras o conjunto de palabras separados por un símbolo, por ejemplo '&'. La primera es una palabra clave, que podrías ser "borrar". Después le seguirían el nombre del usuario y el nombre del contacto, separados siempre por el mismo símbolo '&'.   
    
**Mensaje 10:**  
* **¿Quién lo envía?.** El servidor.    
* **¿Cuándo se envía?.** Como respuesta a la petición del cliente del mensaje 10, para enviar la confirmación o error en el proceso de borrado del contacto.    
* **¿Qué contiene?.** Un String con la palabra "ok" si el contacto se ha eliminado, o con la palabra "error" si no se ha conseguido borrar el contacto.  
    
**Mensaje 11:**  
* **¿Quién lo envía?.** El cliente.    
* **¿Cuándo se envía?.** En cualquier momento, cuando el cliente realiza una petición para ver los datos de un contacto.    
* **¿Qué contiene?.** Un String con 3 palabras o conjunto de palabras separados por un símbolo, por ejemplo '&'. La primera es una palabra clave, que podrías ser "mostrar". Después le seguirían el nombre del usuario y el nombre del contacto.    
  
**Mensaje 12:**  
* **¿Quién lo envía?.** El servidor.    
* **¿Cuándo se envía?.** Como respuesta a la petición del cliente del mensaje 11, para enviar la información del contacto.    
* **¿Qué contiene?.** Un String con la dirección y teléfono del contacto separados por el símbolo '&'. El nombre del contacto ya estaría mostrándose en la aplicación del cliente.    
  

