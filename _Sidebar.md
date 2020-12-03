# **Introducción**
## **MIPS**
Mips (Microprocessor without Interlocked Pipeline Stages) desarrollado por MIPS Computer Systems que después de un tiempo pasó a llamarse MIPS technologies  y que después fue vendida a Imagination technologies.

La familia de MIPS se conforma por una gran cantidad de procesadores RISC desde su primer procesador MIPS I  R2000 en el año de 1986 hasta el MIPS 64 20K en el año 2000.

En este caso al que le vamos a dar importancia es al MIPS 32 ya que es de lo que va a estar conformado nuestro proyecto en la que redactamos partes importantes de lo que conforma el MIPS 32.

## **Características Generales**

* Cuenta con instrucciones de tamaño fijo para poder realizar una decodificación rápida de las instrucciones.
* Su almacenamiento en memoria se conforma en ser big-endian o little endian.
* Las operaciones aritmeticas y logicas utilizan un formato de 3 operandos para permitirle a los compiladores que puedan optimizar las expresiones complejas.
* Para el producto y la división cuenta con unidades independientes que contienen los registros HI y LO que son utilizados para almacenar el resultado de dichas operaciones.
* Opciones de control de caché bien definidas, con un tamaño de las caches de instrucciones y datos que varían entre 256 bytes y 4MB. 
* Contiene saltos retardados para reducir los bloqueos de control.

## **Elementos**

**El MIPS está conformado por varias fases:**
* IF(Instruction Fetch) que es el encargado de la búsqueda de la instrucción.
> **Internamente está compuesto por:**
> * Memoria de instrucciones.
> * PC(Program Counter).
> * Adder y mux 2-1.
* ID(Instruction Decode)que se encarga de decodificar la instrucción y la lectura de los registros.
> **Internamente está compuesto por:**
> * Banco de registros.
> * Sign extend.
* EX(Execute)Se encarga de ejecutar las operaciones aritmeticas y logicas.
> **Internamente está compuesto por:**
> * ALU y Zero Flag.
> * Shift left 2.
> * Mux 2-1.
* MEM(Memory)Se obtiene datos de la memoria que fue influenciada por las etapas de decodificación y ejecución.
> **Internamente está compuesto por:**
> * Memoria de datos.
* WB(Write Back)Se encarga de escribir los datos en el banco de registro.
> **Internamente está compuesto por:**
> * Mux 2-1.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/e/ea/MIPS_Architecture_%28Pipelined%29.svg/1920px-MIPS_Architecture_%28Pipelined%29.svg.png)



