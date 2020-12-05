###  **INTRODUCCIÓN Y OBJETIVOS**

El objetivo que queremos cumplir en esta fase es que nuestro diseño pueda hacer las instrucciones tipo R que queremos, para ello tuvimos que agregar varias cosas a nuestro diseño que fueron muy importantes, algunas no se utilizan todavía por lo de que son algunas para otro tipo de instrucción pero aun así fuimos conectándolas por el escaso de tiempo que tenemos por el fin de semestre y además por que para hacer el diseño e irnos guiando usamos la imagen que la mostraremos a continuación, ya que esto nos ayuda para intuirnos que módulos nuevos íbamos a realizar, que cambios iban a sufrir algunas cosas de nuestro diseño con el que iniciamos, ya que algunos módulos ya los teníamos por practicas pasadas pero para esta fase ocuparon algunas cambios, las conexiones, funcionamiento como tal del programa para todo esto nos ayudo.

![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/DATAPATH%20R.png?raw=true)

## Desarrollo

Primero hablemos de los módulos que ya teníamos hechos pero sufrieron cambios que son casi todos exceptuando el banco de registros.

### **ALU control**
Lo único nuevo que se agregar en este modulo fue que agregamos mas instrucciones las cuales fueron el nop, multiplicación y división, a estas les estableceremos que dependiendo del código que venga en funct le va a mandar lo que representa esta operación en el selector de la ALU.

Aquí esta como se vería el código:

[ALU control](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/aluc.v)

### **ALU**
Como hablamos anteriormente se agregaron las instrucciones de nop, multiplicación y división, así que estableceremos que dependiendo del selector de la ALU le diga que operación hacer, la definiremos en un bloque always y para el nop como significa no operation le damos como instrucción que siempre que sea esta sea un 0 la salida, para la división y multiplicación que ya las habíamos manejado con anterioridad se utiliza el " * / " para poderlas definir.

La lista de las instrucciones tipo R que realiza nuestra ALU son:
* Suma
* Resta
* División
* Multiplicación
* SLT
* NOP 

Aquí esta como se vería el código:

[ALU](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/alu.v) 
 
### **Mux2_1**
En este diseño ocuparemos el uso de 4 multiplexores 2_1 que tres serán de 32 bits sus entradas exceptuando el selector y salidas, y solo uno será con entradas exceptuando al selector nuevamente y salida de 5 bits que este Mux es dependiendo del selector decide que entrada tomar de las 2 instrucciones y le diga al banco de registros donde se guardaran los datos.
En cuestión de módulos solo usamos 2 que es el de 32bits y 5 ya que aunque sean 3 de 32 bits podemos instanciar este modulo 3 veces para así no tener que hacer otros 2 Mux mas, solo fijándonos bien en que conexiones debería de ir cada cosa.

Aquí están los códigos:

[Mux2_1 [32 bits]](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/mux2_1.v)

[Mux2_1 [5 bits]](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/muxrdst.v)

### **Banco de registros**
Este modulo no sufrió cambio alguno ya que su función es la misma, va a escribir y leer datos, le va a pasar a la ALU dos números que leerá la dirección en la memoria dependiendo de la instrucción, la dirección en la que se guardara será regulada por un Mux que es el que le dirá que dirección escribir lo que venga del write data que su valor provendrá de otro Mux que le dirá si tomar el resultado de la ALU o un numero de la memoria de datos.

Tiene un ancho de palabra de 32 bits y 32 espacios, La entrada donde se escribirán los datos es 32 bits junto con las salidas, las entradas que leera el la dirección 1 y 2, además de la que le va a decir en que dirección se guardara lo que se vaya a escribir es de 5 bits y por ultimo su selector es de 1 bit.

Aquí esta como se vería el código:

[Banco de registros](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/bank.v)


## **Ahora en este apartado irán las nuevos módulos que se implementaron**

### **Memoria de instrucciones**
Una de la nuevas implementaciones que vamos a hacer en nuestro diseño es la incorporación de la memoria de instrucciones que como su nombre lo dice esta nos permitirá mandar las instrucciones que nuestro diseño va a implementar ya sea una suma con tales números en la dirección tal, esta es la que nos va a decir, pero para esto la memoria de instrucciones tiene características muy importantes, una de ellas es que tiene un ancho de entrada de 8 bits por lo que la memoria ira leyendo por cada dirección 8 bits, pero como nuestras instrucciones son de 32 bits entonces tenemos que hacer uso de la concatenación para que este pueda sacar los 32 bits de instrucción.

Por lo consiguiente cada instrucción estará divida en 4 direcciones de memoria de 8 bits y para poder pasar de 1 instrucción a otra tendremos que hacer uso de otras cosas que se describirán mas adelante, para eso sirve el ciclo fetch.

Como ya lo hablamos tiene un ancho de palabra de 8 bits la memoria y va a tener 512 espacios para las instrucciones, como por instrucción se utilizan 4 espacios esto significaría a que en total se podrían ejecutar 128 instrucciones, tiene una entrada de 8 bits que será la que nos indicara en que dirección de la entrada se tomara y una salida de 32 bits para las instrucciones ya concatenadas.

Aquí esta como se vería el código:

[Memoria de instrucciones]()

### **Program Counter (PC)**
Este modulo lo que se va a encargar de hacer es indicarle a la memoria de instrucciones la dirección que se va ejecutar por lo tanto la instrucción, por lo consiguiente este modulo solo va a recibir múltiplos de 4 como valores, por consiguiente debe establecerse que inicie en 0 y por cada x ciclo de reloj este ira cambiando de 4 en 4 para ir pasando de instrucciones, así que esta es la que le permitirá a la instrucción de memoria estar cambiando de dirección, aunque la pregunta aquí es ¿Cómo cambia de 4 en 4?, para eso requerimos del uso de un sumador que será del siguiente que describiremos.

Este modulo tiene 2 entradas, una para el reloj y otra de 32 bits donde recibirá el nuevo valor de la dirección de la instrucción y su salida será de 32 bits también por que es donde se lo dirá a la memoria de instrucciones.

Aquí esta como se vería el código:

[Program Counter](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/pc.v)

### **ADDER**
Este es el Adder que nos va a permitir que PC vaya aumentando de 4 en 4 ya que lo que va a hacer es recibir en su unica entrada lo que valga PC que por eso definimos que valga 0 desde un inicio para que lo que valga pc sume los 4 que van a estar indicados en el Adder y ahora en la salida del Adder salga el valor de 4 el cual recorrerá hasta un Mux que dependiendo del selector decidirá que dejar pasar y entregar a lo que es la entrada del program counter.

La entrada seria de 32 bits y una salida de 31 bits el cual saldrá siempre como lo hablamos anteriormente la suma de su entrada + 4.

Aquí esta como se vería el código:

[ADDER PC](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/add.v)

### **Datapath instrucciones R**
En este apartado no tiene mucho misterio solo unimos por instancias todos los módulos en sus respectivas conexiones, utilizando una gran cantidad de cables con sus buses respectivos del que se fueran a conectar, para así que todo funcione a la perfección, cabe recalcar que instanciamos también módulos que todavía no se usan para este tipo de instrucciones pero que en la siguiente fase los describiremos mas a detalle.

Este modulo solo contiene una entrada que será la del reloj que nos servirá para verificar el funcionamiento de todo en el test bench.

Aquí esta como se vería el código:

[Datapath instrucciones R](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/datapath.v)

### **Test Bench Datapath R**
En este test bench le estableceremos que el reloj valga 1 y que por cada 5 nanosegundos este valga 0 contralando el flujo de las instrucciones de nuestro diseño, además de que los valores que utilizaremos para el banco de registros y las instrucciones que adquirirá la memoria de instrucciones serán leídos por un $readmemb que se encargara de leer lo que esta introducidos en esos archivos y los mandara a la memoria del banco de registros y de la memoria de instrucciones.

Aquí esta como se vería el código:

[Test Bench Datapath R](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/test_datapath.v)

Adjunto imagen de lo que se espera que este en banco de registros
 
![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/Resultados%20esperados.png)

Adjunto imagen de como se ve en el banco de registros y en la wave.

![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/Wave%20R.png)

### **Wave**

![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/Banco%20de%20registros%20R.png) 

### **Banco de registros**