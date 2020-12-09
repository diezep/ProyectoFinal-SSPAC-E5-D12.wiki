# Nuevos módulos que se implementaron. **(FASE 2)**
## Shift left DOS ()
Módulo designado elaborar un corrimiento de bits en la instrucción que recibe de 26 bit  añadiendo 2 bits a la derecha para tener una salida de 28 y posteriormente concatenar su resultado con el del Adder.
### (NEW)
Debido a la implementación de las nuevas instrucciones tipo “I”(Addi, Subbi, Ori, Andi, Lw, Sw, Slti, beq, bne y bgtz) y la de tipo “J” (jump) es necesario hacer una modificación en la cantidad de bits que manejamos para el correcto procesamiento de la unidad de control con estas nuevas implementaciones.
## Adder by shift left ()
Realiza una Operación de tipo adición para la el valor resultante del shift left esto con la finalidad de su posterior procesamiento en los módulos correspondientes.
## Sign extend ()
Aumenta el valor de bits que recibe su módulo con la finalidad de conservar el signo (positivo/negativo) del número correspondiente además de su valor en binario. Añadiendo del lado más significativo del número una cantidad de bits de acuerdo al signo designado.
## Buffers()
Módulo principalmente regulador de la constancia de subida y bajada de bits para el flujo de datos dentro de toda nuestra Arquitectura principalmente llamado ciclo de reloj este módulo se encarga de administrar todo lo referente a ello.5 ciclos de reloj todas las arquitecturas del tipo risc (reducidas) dividen la ejecución  de sus instrucciones en 5 ciclos de reloj
- 1 ciclo fetch
- 1 decodificación -unidad de control
- 1 ejecución 
- 1 memoria
- 2 read back
## Unidad de control 
La unidad de control será muy importante en nuestro diseño ya que es ella la que nos va indicar por medio de su entrada el cual recibirá el código de operación de la instrucción que le dará la memoria de instrucciones y esta procederá a tomar en este caso que estamos hablando de instrucciones tipo R, y ahora sabiendo que es una instrucción tipo R este le mandara valores a cada una de sus salidas que estarán conectadas a selectores de multiplexores o de módulos para que nuestro diseño pueda trabajar de la manera que corresponde al tipo de instrucción R.
### (NEW)
Debido a la implementación de las nuevas instrucciones tipo “I”(Addi, Subbi, Ori, Andi, Lw, Sw, Slti, beq, bne y bgtz) y la de tipo “J” (jump) es necesario hacer una recopilación de módulos previamente explicados y añadirlos en esta nueva fase. Los módulos extras que tuvimos que implementar para el funcionamiento de esta nueva instrucción son mux, shift left 26 entrada y 28.
## ALU Control
Lo único nuevo que se agregó en este módulo fue que agregamos más instrucciones las cuales fueron el nop, multiplicación y división, a estas les estableceremos que dependiendo del código que venga en funct le va a mandar lo que representa esta operación en el selector de la ALU.
### (NEW)
Debido a la implementación de las nuevas instrucciones tipo “I”(Addi, Subbi, Ori, Andi, Lw, Sw, Slti, beq, bne y bgtz) y la de tipo “J” (jump) es necesario hacer una modificación en la cantidad de bits que manejamos para el correcto procesamiento de la unidad de control con estas nuevas implementaciones.Los módulos extras que tuvimos que implementar para el funcionamiento de esta nueva instrucción son mux, shift left 26 entrada y 28.
## ALU
Como hablamos anteriormente se agregaron las instrucciones de nop, multiplicación y división, así que estableceremos que dependiendo del selector de la ALU le diga qué operación hacer, la definiremos en un bloque always y para el nop como significa no operation le damos como instrucción que siempre que sea esta sea un 0 la salida, para la división y multiplicación que ya las habíamos manejado con anterioridad se utiliza el " * / " para poderlas definir.
### (NEW)
Debido a la implementación de las nuevas instrucciones tipo “I”(Addi, Subbi, Ori, Andi, Lw, Sw, Slti, beq, bne y bgtz) y la de tipo “J” (jump) es necesario hacer una modificación en la cantidad de bits que manejamos para el correcto procesamiento de la unidad de control con estas nuevas implementaciones.Los módulos extras que tuvimos que implementar para el funcionamiento de esta nueva instrucción son mux, shift left 26 entrada y 28.

**La lista de las instrucciones tipo R que realiza nuestra ALU son:**
- Suma
- Resta
- División
- Multiplicación
- SLT
- NOP
**La lista de las instrucciones tipo I que realiza nuestra ALU son:**
- Addi
- Subbi
- Ori
- Andi
- Lw
- Sw
- Slti
- beq
- bne
- bgtz
 
**La lista de las instrucciones tipo J que realiza nuestra ALU son:**
- Jump






