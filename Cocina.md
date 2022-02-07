La cocina es el espacio asignado a la cocinera. Posee los elementos necesarios para hacer paellas mediante interacciones de los jugadores.
## Cinta Transportadora
Por ella aparecerán ingredientes cada 0.5 segundos.
Todos los ingredientes aparecerán con la misma probabilidad.
También cabrá la posibilidad de que no aparezcan ingredientes en ese intervalo de 0.5 segundos (25%).
No se pueden devolver ingredientes a la cinta transportadora.
Si el jugador está lo suficientemente cerca de un ingrediente y pasa su ratón por encima de este, el sprite quedará resaltado (siempre y cuando no lleve ya algo en la cabeza).
## Basura
Ocupa 1 tile.
Si el jugador lleva consigo un ingrediente no deseado, podrá desecharlo por aquí (el sprite de la basura queda resaltado). 
En el caso de que lleve una paellera (que no esté limpia), podrá tirarla también por la basura, en cuyo caso pasará a llevar una paellera sucia (tendrá que limpiarla en el lavavajillas). 
## Pila de Paellas
Ocupará 3 tiles (uno por cada tipo de tamaño de paellera). 
Encima de cada uno de los tiles aparecerá el número de paelleras que quedan de ese tipo. 
El jugador podrá coger una paellera o apilar una en su montón correspondiente (siempre y cuando esté limpia) según le convenga. 
El tile correspondiente al tamaño de la paellera limpia quedará resaltado si el jugador pasa el ratón por encima. 
En el caso de que no lleve ningún objeto quedará resaltado el tile sobre el que se sitúe el ratón siempre.
## Tabla de Procesamiento: 
Ocupará un tile.
En ella se procesarán los ingredientes para ser procesados (trocear los el pollo, limpiar los mejillones…). 
Para poder echar los ingredientes en la paellera será obligatorio procesarlos previamente. 
El jugador tardará 2 segundos en procesar todos los ingredientes.
El jugador no podrá detener el procesamiento una vez empezado.
Cuando el jugador termine de procesar el alimento, este pasará a llevarlo en la cabeza directamente.
## Fogones
Cada fogón ocupa un tile.
Habrá 4 fogones.
Cuando el jugador ponga una paellera en un fogón desocupado, el arroz se pondrá directamente y las llamas comenzarán a salir.
Tras este proceso, el jugador podrá empezar a echarle ingredientes (procesados) a la paella.
Cuando el jugador deposita un ingrediente procesado en la paellera, este se consumirá y cambiará el aspecto de la paella. 
El fogón quedará resaltado cuando el cocinero lleve encima una paellera limpia. 
La paellera quedará resaltada cuando el jugador lleve un ingrediente procesado y cuando no lleve nada en la cabeza (en este caso el jugador cogerá la paella). 
En los casos contrarios no se podrá interactuar con los fogones / paelleras. 
## Ventanilla
En la ventanilla caben un total de 3 paellas (por lo tanto ocupa 3 tiles de tamaño).
Se podrán depositar paellas recién hechas para que puedan ser recogidas desde el comedor.
Cuando el cocinero le envíe la paellera al cocinero, se abrirá un pequeño menú para indicar a qué mesa va dicha paella.
La paella enviada aparecerá con un bocadillo encima que indicará el número de la mesa. Este bocadillo durará 3 segundos hasta desvanecerse. También se escuchará un audio gritando el número de la mesa.
El tile de la ventanilla quedará resaltado si el jugador pasa el ratón por encima y tiene una paella recién hecha en la cabeza.
Desde el comedor, la paellera en ventanilla resaltará cuando el jugador pase el ratón por encima.
## Lavavajillas
Ocupa 1 tile.
Lugar donde se limpian las paelleras sucias. 
Dependiendo de cómo de sucias estén, tardarán más en limpiarse. 
Las paelleras no se limpian a la vez. Se limpiarán en el orden en el que hayan sido introducidas.
Cuando el camarero interactúa con este, recogerá la primera paellera que se limpió, si interactúa otra vez, recogerá la siguiente… (como si fuera una cola). 
Se podrán tirar paelleras sucias desde la cocina y desde el comedor, pero solo se podrán sacar paelleras limpias desde la cocina.
Cuando se haya limpiado la paellera, aparecerá un bocadillo con su imagen (evidentemente, este bocadillo sólo se podrá ver desde la cocina).
No se pueden tirar paelleras limpias al lavavajillas. 
Si el jugador lleva una paellera que no esté limpia en la cabeza y pasa el ratón por encima, el lavavajillas resaltará.
Si el jugador no lleva nada en la cabeza, hay una paellera limpia por recoger y se encuentra en la cocina, el lavavajillas también resaltará.
## Puerta
Ocupa 1 tile.
Los jugadores la pueden atravesar caminando.
Si te encuentras en la cocina aparecerás delante de la puerta del comedor y viceversa.
Si llevas algo encima de la cabeza seguirás llevándolo en la cabeza cuando traspases la puerta.
