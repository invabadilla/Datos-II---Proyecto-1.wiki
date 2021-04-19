- startServer(): Esta función inicia un socket server que se encarga de escuchar en un puerto especificado por el usuario esperando cualquier mensaje mandado por un cliente mandado en forma de string con formato Json. No solamente recibe el mensaje, si no que también lo descodifica y comprende y envía una respuesta al cliente dependiendo de las acciones que se debieron tomar.

- startCliente(): Está función inicia un cliente socket, el cual tiene como función principal enviar mensajes a un servidor que está escuchando en un puerto en específico, este puerto es definido por el usuario en el inicio de la aplicación. El cliente envía mensajes en strings con formato Json, y luego de enviar un mensaje espera una respuesta del server para actualizar la GUI.

- Compile(): Este algoritmo fue creado para entender y validar lo escrito en el IDE por el usuario, por lo mismo utiliza funciones como Divide() o validename() para hacer más fácil la compresión de cada línea de código y realizar las validaciones necesarias. Aparte de lo anterior también es el encargado de llamar al cliente para enviar mensajes al server.

- Split_getline(): Un algoritmo creado para separar y realizar operaciones encontradas en un string, es utilizado cuando se debe entender algún tipo de operación aritmética dada al servidor. 

- parseJson(): Función la cual convierte una lista de strings en un Json. Utilizada para darle el formato Json a los mensajes que van a ser utilizados en la comunicación entre sockets

- LtoS(): Algoritmo que recorre un vector nodo por nodo para acceder a ciertas características de cada uno para terminar uniéndolas en un solo string que corresponde a la RAM view que se le mostrara al usuario.

- UpdateGUI(): Función que actualiza la GUI brindada al usuario, esta se ejecuta cada vez que una línea de codigo y mantiene actualizado al usuario con las siguientes cosas: el std_out, el log y el RAM view.

