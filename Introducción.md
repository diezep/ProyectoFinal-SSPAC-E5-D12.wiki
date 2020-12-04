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

## **Set de instrucciones**
**El set de instrucciones cuenta con una extensa cantidad de instrucciones con funciones diferentes, dentro de esto las más importantes que se encuentran son:**
* 21 instrucciones aritméticas.
* 8 instrucciones lógicas.
* 8 instrucciones para la manipulación de bits.
* 12 instrucciones de comparación.
* 25 instrucciones de salto y branch.
* 15 instrucciones de carga.
* 10 instrucciones de almacenamiento.
* 8 instrucciones de desplazamiento.

**Además de las que se mostró anteriormente existen una gran cantidad de instrucciones más, pero en la que nos centraremos más detenidamente son en las instrucciones que implementaremos en nuestro diseño que son:**

### **Tipo R:**
* **ADD:** Esta instrucción es la suma aritmética de RS con RT que al final se guarda en la dirección de RD.
>>> **RD<-RS + RT**
* **SUB:** Esta instrucción es la resta aritmética de RS con RT que al final se guarda en la dirección RD. 
>>> **RD<-RS - RT**
* **MULT:** Esta instrucción es para realizar una multiplicación aritmética de RS con RT y la palabra de 32 bits de orden inferior se guarda en el registro especial LO y el de orden superior en HI. 
>>> **(HI,LO)<-RS * RT**
* **DIV:** Esta instrucción es la división aritmética de RS con RT y el cociente se guarda en el registro especial LO y el residuo en HI.
>>> **(HI,LO)<-RS / RT**
* **OR:** Esta instrucción es la operación lógica OR de RS con RT que al final se guarda en la dirección RD. 
>>> **RD<- RS or RT**
* **AND:** Esta instrucción es la operación lógica AND de RS con RT que al final se guarda en la dirección RD.  
>>> **RD<- RS and RT**
* **SLT:** Esta instrucción es para realizar una comparación entre RS y RT para poder demostrar si RS es menor a RT, si esto ocurre el resultado será 1 en caso contrario el resultado será 0 y se guardará en la dirección RD.  
>>> **RD<- RS < RT**
* **NOP:** Esta instrucción significa que no se realiza ninguna operación.   

### **Tipo I:**
* **ADDI:** Esta instrucción es para realizar la suma aritmética pero de manera inmediata.
>>> **RT<-RS + IMMEDIATE**
* **SUBI:** Esta instrucción es para realizar la resta aritmética pero de manera inmediata.
>>> **RT<-RS - IMMEDIATE**
* **ORI:** Esta instrucción es para realizar la operación lógica or pero de manera inmediata.
>>> **RT<-RS or IMMEDIATE**
* **ANDI:**  Esta instrucción es para realizar la operación lógica and pero de manera inmediata.
>>> **RT<-RS and ZERO_EXTEND(IMMEDIATE)**
* **LW:** Esta instrucción es para cargar una palabra de la memoria como valor con signo.
>>> **RT<- MEMORY[BASE+OFFSET]**
* **SW:** Esta instrucción es para almacenar una palabra en la memoria.
>>> **MEMORY[BASE+OFFSET]<-RT**
* **SLTI:** Esta instrucción es para registrar el resultado de una comparación menor que con una constante.
>>> **RT<-RS and SIGN_EXTEND(IMMEDIATE)**
* **BEQ:** Esta instrucción compara que RS y RT sean iguales entonces se bifurca a la dirección de destino efectiva después de que se ejecuta la instrucción en la ranura de retardo.
>>> **IF RS=RT THEN BRANCH**
* **BNE:** Esta instrucción compara que RS y RT no sean iguales entonces se bifurca a la dirección de destino efectiva después de que se ejecuta la instrucción en la ranura de retardo.
>>> **IF RS!=RT THEN BRANCH**
* **BGTZ:** Esta instrucción observa que RS sea mayor a 0 entonces se bifurca a la dirección de destino efectiva después de que se ejecuta la instrucción en la ranura de retardo.
>>> **IF RS>0 THEN BRANCH**

### **Tipo J:**
* **J:** Ejecuta la instrucción que sigue al salto, en la ranura de retardo, antes de ejecutar el salto en sí.

**Como lo observamos anteriormente las instrucciones se dividen por tipos que son:**
* **Tipo R:** Este tipo ejecuta operaciones lógicas y aritméticas.
* **Tipo I:** Este tipo transfiere datos entre registros, lleva en ejecución las operaciones inmediatas aritméticas y lógicas, además de que se encarga de hacer branches.
* **Tipo J:** Este tipo realiza saltos entre instrucciones.

**Sus 32 bits se dividen dependiendo del tipo de instrucción de manera distinta:**
## Formatos de instrucciones
**Tipo R:**
|  **OP**  |  **RS**  |  **RT**  |  **RD**  |  **SHAMT**  |  **FUNCT**  | 
|------|------|------|------|---------|---------|
|6 bits|5 bits|5 bits|5 bits| 5 bits  |  6 bits |

**Tipo I:**
|  **OP**  |  **RS**  |  **RT**  |  **ADDRESS/IMMEDIATE**  | 
|------|------|------|-------|
|6 bits|5 bits|5 bits|16 bits|

**Tipo J:**
|  **OP**  |  **TARGET ADDRESS**  | 
|------|------|
|6 bits|26 bits|