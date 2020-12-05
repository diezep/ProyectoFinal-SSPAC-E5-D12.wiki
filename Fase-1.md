###  **INTRODUCCIÓN Y OBJETIVOS**

El objetivo que queremos cumplir en esta fase es que nuestro diseño pueda hacer las instrucciones tipo R que queremos, para ello tuvimos que agregar varias cosas a nuestro diseño que fueron muy importantes, algunas no se utilizan todavía por lo de que son algunas para instrucciones tipo I pero aun así fuimos conectándolas por el escaso de tiempo que tenemos por el fin de semestre y además por que para hacer el diseño e irnos guiando usamos la imagen que la mostraremos a continuación, ya que esto nos ayuda para intuirnos que módulos nuevos íbamos a realizar, que cambios iban a sufrir algunas cosas de nuestro diseño con el que iniciamos, ya que algunos módulos ya los teníamos por practicas pasadas pero para esta fase ocuparon algunas cambios, las conexiones, funcionamiento como tal del programa para todo esto nos ayudo.

![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/DATAPATH%20R.png?raw=true)

### Desarrollo

Primero hablemos de los modulos que ya teniamos hechos pero sufrieron cambios.

El primero es la memoria de datos que este sufrirá 2 cambios considerables, uno es que se agrega otra entrada selectora que esta permitira que ahora este separado por dos selectores lo de si puede leer y escribir, estas iran conectadas a nuestra unidad de control que es la que les dara valores para decirles que hace la memoria de datos.
El otro cambio que sufre es que ahora tendrá 512 espacios en memoria ahora pudiendo almacenar mas datos.
el código quedaría así: 

[Memoria de datos](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/mem.v)

