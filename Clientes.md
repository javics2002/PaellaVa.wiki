Los comensales irán en grupos de 1 a 8 personas. Todos los comensales que pertenezcan al mismo grupo tendrán el mismo sprite (o sprites muy similares con los cuales el jugador entienda que pertenecen al mismo grupo). 

Cada grupo de comensales tendrá un nivel de tolerancia:
Empieza al 100%. 
El nivel de tolerancia irá bajando poco a poco cuando el grupo se encuentre en estado de espera. 
El jugador podrá ver el nivel de tolerancia de los comensales siempre que quiera, pasando el ratón por encima del grupo (o de la mesa en la que están sentados). 
El nivel de tolerancia será representado por un bocadillo con un emoticono.
Cada grupo de comensales tendrá un factor de bajada de nivel de tolerancia distinto (aleatorio).
Máximo: -0,5%/s
Mínimo: -0,2%/s

Ciclo de vida típico de un grupo de comensales:
Entran por la puerta y se ponen al final de la cola (espera: OFF)
Esperan en la cola (espera: ON)
El camarero coge al grupo de comensales y los lleva en la cabeza hasta su mesa (espera: OFF)
Esperan en la mesa a que el camarero les tome nota (espera: ON)
El camarero les toma nota (espera: ON). Durante este proceso aparecerá un bocadillo encima del grupo de comensales con un icono que hará referencia a una característica de la/las paella/paellas que quieran comer, el icono cambiará cada 0,5 segundos. Estos iconos saldrán en el siguiente orden:
Para cuántas persona es la paella (1 - 3)
Ingrediente nº 1
Ingrediente nº 2
Ingrediente nº 3
Siguiente paella (vuelta al punto 1)
…
Check de confirmación (pedido completado)
Esperan en la mesa a que el camarero les traiga la comida (espera: ON)
El camarero les trae la paella:
Si no quedan paellas por traer → espera: OFF
Si quedan paellas por traer → espera: ON
Comensales comiendo:
Si están comiendo todos los comensales → espera: OFF
Si algún comensal ya ha terminado de comer (existe, al menos una paella sin acabar) → espera: ON
Todos los comensales del grupo han terminado de comer y esperan la cuenta (espera: ON)
El camarero les toma la cuenta (espera: OFF)
El camarero coge al grupo de comensales y los lleva hasta la puerta (espera: OFF)

Si se llega a completar el ciclo de vida típico la puntuación podrá subir o bajar dependiendo de su nivel de tolerancia final:

>75
+1
<= 75 y > 50
+0.5
<= 50 y > 25
+0
<= 25 y > 0
-1


Esta puntuación por servicio se sumará a la puntuación por la paella. Estas puntuaciones se sumarán en el momento que los clientes salgan por la puerta.

Interacciones (con los comensales):

Fila de comensales: 
El camarero podrá coger a un grupo de comensales de la cola y pasará a llevarlo encima en la cabeza, siempre y cuando no lleve ya algo en la cabeza (cuando pase el cursor por encima, el grupo de comensales resaltará).
Cuando el camarero coja a un grupo de comensales, los comensales se quedarán en la cola pero en modo “fantasma”.
Si el camarero lleva a un grupo de comensales consigo, las mesas posibles a las que puedan ir los comensales quedarán resaltadas (es decir, mesas no ocupadas, mesas con un número de sillas >= número de comensales del grupo y mesas sin ninguna paellera por recoger) .
El camarero podrá interactuar con las mesas posibles, para sentar a los comensales en las sillas.
Al ponerlos en sus sillas, los sprites fantasma de la cola desaparecerán.
Los comensales que se encontrasen detrás del grupo fantasma comenzarán a caminar hasta que no queden huecos en la cola.
No podrás seleccionar a un grupo de comensales que esté caminando.  
El camarero podrá coger a cualquier grupo de la cola (es decir, tiene total libertad de “colar” a gente).
El camarero tendrá libertad de echar a un grupo de comensales del restaurante si lleva al grupo de comensales interactuando con la puerta (la puerta quedará resaltada).
El jugador podrá devolver al grupo de comensales a la cola interactuando con el grupo fantasma (el grupo fantasma quedará resaltado).
Echar a un grupo de comensales en la cola tendrá una penalización de 0,5 puntos.

Mesas:
En este caso el cocinero podrá interactuar con las mesas cuando colisione con alguna de las sillas asociadas a esta (o con la mesa misma).
Si los clientes están a la espera de que les tomen el pedido, al interactuar comenzarán a contarle al camarero lo que quieren (ciclo de vida de un grupo de comensales → apartado 6).
Si, durante este estado, el camarero se aleja, los clientes dejarán de contarle el pedido al camarero (dejarán de salir bocadillos).
Si, durante este estado, el camarero vuelve a interactuar con la mesa, los clientes volverán a decirle el pedido desde el principio.
Si, durante este estado, otro camarero interactúa con tu misma mesa, los clientes también volverán a repetir el pedido desde el principio. 
Si están a la espera de la comida (teniendo en cuenta que pueden estar comiendo, pero a la espera de más paellas) y el camarero lleva una paella recién hecha en la cabeza, podrá elegir en qué tile poner la paellera, siempre y cuando el tile no esté ocupado (el tile seleccionado quedará resaltado, siempre y cuando sea un tile válido). 
Si ya han terminado de comer, podrás volver a coger al grupo de comensales, para llevarlos encima hasta la puerta (los sprites resaltarán cuando pases el ratón por encima y la puerta, cuando cojas al grupo).
Cuando hayas “acompañado” al grupo de comensales a la puerta, las mesas quedarán sin limpiar, el camarero podrá interactuar con estas para recoger las paelleras sucias (las paellas resaltará cuando el jugador pase el ratón por encima).
