## Pool de datos a-priori
Para esta estrategia se realizo el tutorial de Mockaroo, en el cual se hacia el ejercicio de eleccion de datos con 
el tipo de dato que se queria representar, tantos datos se quisiera, y se realizaba una peticion de cantidad de lineas ejemplo a generar, luego se realizaba la generacion de datos para poder ser descargado en formato JSON.

Luego para aplicarlo al codigo se leia el archivo y se realizaba una eleccion aleatoria de una de las lineas de datos para realizar el ejercicio de la prueba.

## Pool de datos (pseudo) aleatorio dinámico
Para esta estrategia se realizo el tutorial de Mockaroo, en el cual se hacia el ejercicio de eleccion de datos con el tipo de dato que se queria representar, tantos datos se quisiera, y se realizaba una peticion de cantidad de lineas ejemplo a generar, luego se realizaba la creacion de un esquema. 

Luego se realizaba la creacion de un api el cual generaba un link al cual se debia realizar el request para obtener los datos aleatorios.

Por ultimo para aplicarlo al codigo se realizaba el request del archivo, y cuando la peticion respondia se seguia con el mismo proceso, se realizaba una eleccion aleatoria de una de las lineas de datos y se realizaba el ejercicio de la prueba.

## Escenario aleatorio
Para esta estrategia se realizo el tutorial de faker.js, el cual solo se debia realizar una instalacion sobre el proyecto de cypress, llamar a la libreria, y por ultimo solo cuando se necesitaba generar un tipo de dato se llamaba, no se tenia que hacer mas (siempre que se llamaba a la funcion se generaba un dato aleatorio)