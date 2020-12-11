# **Objetivos:**
En esta fase tenemos el objetivo de implementar 3 cosas muy
importantes en nuestro datapath, buffers que nos permitirán el flujo
de datos de manera correcta y lo que son la implementación en
nuestro diseño para que pueda realizar instrucciones tipo I y tipo J.

# **Desarrollo:**

### **Nuevos módulos que se implementaron:**

### **Shift left 2**
Módulo designado elaborar un corrimiento de 2 bits en la que se establecen una
entrada y una salida, la cual el valor de la entrada es el que recibe este corrimiento
de bits guardándose en la salida.

Aqui estan los codigos:

[SL2](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/SL2.v)

[SL2 J](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/SL2J.V)

### **Adder by shift left**
Realiza una Operación de tipo adición para la el valor resultante del shift left esto con la finalidad de que si se cumple las condiciones de una instrucción branch, este resultado va a pasar a través de un mux que se dirigirá al pc haciendo un salto de instrucción.

Aqui esta el codigo:

[Adder SL2](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/addsl2.v)

### **Sign Extend**
Aumenta el valor de bits que recibe su módulo que además conserva el signo (positivo/negativo) del número correspondiente así como su valor en binario. Añadiendo del lado más significativo del número una cantidad de bits de acuerdo al signo designado.

Aqui esta el codigo:

[Sign Extend](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/SIGNEXTEND.v)


### **Buffers**
Módulo principalmente regulador de la constancia de subida y bajada de bits para el
flujo de datos dentro de toda nuestra Arquitectura principalmente llamado ciclo de
reloj este módulo se encarga de administrar todo lo referente a ello.

5 ciclos de reloj
todas las arquitecturas del tipo risc (reducidas) dividen la ejecución de sus
instrucciones en 5 ciclos de reloj
● Instruction Fetch
● Instruction Decoder
● Execution
● Memoria Write Back

Aquí están los codigos:

[Instruction Fetch](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/IF_ID.v)

[Instruction Decoder](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/ID_EX.v)

[Execution](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/EX_MEM.v)

[Memoria Write Back](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/MEM_WB.v)

### **Módulos que se modificaron:**

### **Unidad de control** 
La unidad de control será muy importante en nuestro diseño ya que es ella la que nos va indicar por medio de su entrada el cual recibirá el código de operación de la instrucción que le dará la memoria de instrucciones y esta procederá a tomar en este caso que estamos hablando de instrucciones tipo R, y ahora sabiendo que es una instrucción tipo R este le mandara valores a cada una de sus salidas que estarán conectadas a selectores de multiplexores o de módulos para que nuestro diseño pueda trabajar de la manera que corresponde al tipo de instrucción R.
### (NEW)
En esta nueva fase se agregaron instrucciones de tipo I y J por lo tanto se requirió poner los nuevos op codes de que cada instrucción implementada para que después de esto le diera los valores correspondientes de a sus “banderas” y realizará lo correspondiente a cada una.

Aqui esta el codigo:

[Unidad de control](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/UC.v)

### **ALU Control**
Lo único nuevo que se agregó en este módulo fue que agregamos más instrucciones las cuales fueron el nop, multiplicación y división, a estas les estableceremos que dependiendo del código que venga en funct le va a mandar lo que representa esta operación en el selector de la ALU.
### (NEW)
Debido a las implementaciones de instrucciones tipo I estas se establecerán de manera diferente en el ALU control en comparación a la de las instrucciones tipo R, estas no necesitan de un func para evaluar qué operación son y decirle a la ALU que lo haga, sino que desde la unidad de control hace esto ya que esta ya le indica qué tipo de operación es por su op code.

Aqui esta el codigo:

[ALU Control](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/ALUC.v)

### **ALU**
Como hablamos anteriormente se agregaron las instrucciones de nop, multiplicación y división, así que estableceremos que dependiendo del selector de la ALU le diga qué operación hacer, la definiremos en un bloque always y para el nop como significa no operation le damos como instrucción que siempre que sea esta sea un 0 la salida, para la división y multiplicación que ya las habíamos manejado con anterioridad se utiliza el " * / " para poderlas definir.
### (NEW)
En la ALU se implementó solo la operación XOR y consecuente a esto se aumentó el tamaño de bus a 4 bits

**La lista de las instrucciones tipo R que realiza nuestra ALU son:**
- Suma
- Resta
- División
- Multiplicación
- SLT
- NOP
- Xor
**La lista de las instrucciones tipo I que realiza nuestra ALU son:**
- Addi
- Subbi
- Ori
- Andi
- Lw
- Sw
- Slti
- beq
 
**La lista de las instrucciones tipo J que realiza nuestra ALU son:**
- Jump

Aquí esta el código:

[ALU](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/ALU.v)

### **Datapath Completo**
Este datapath viene a representar nuestro producto final resultado de trabajar durante una semana y 2 fases. Este trabaja con instrucciones igual que el datapath R, en el formato utilizado en MIPS32 y a diferencia de el datapath R, se desarrolla bajo instrucciones de tipo J y I además de R. Se han integrado como se menciona anteriormente, los buffers que ayudan en la sincronización del flujo de datos dentro del datapath.

Aquí esta el código:

[Datapath Completo](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/DATAPATH_COMPLETE.v)

### **Resultados esperados**
![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/RE.png)

### **Resultados obtenidos**
![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/R1.png)
### **Resultados Fase 1 pero con buffers implementados**

---------------------------------------------------------------------------------------------------------

### **Resultados Test Fase 2**
![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/r2.png)
### **Banco de registros**

![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/R3.png)
### **Memoria de datos**
