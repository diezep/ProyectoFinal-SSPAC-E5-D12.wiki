

## Tabla de contenido
* [1. Introducción y objetivos](#1-introducción-y-objetivos)
* [2. Desarrollo](Fase-1#2-desarrollo)
  * [2.1 Unidad de Control](#21-Unidad-de-Control)
  * [2.2 ALU Control](#22-alu-control)
  * [2.3 ALU](#23-alu)
  * [2.4 MUX 2-1](#24-mux2_1)
  * [2.5 Banco de registros](#25-banco-de-registros)
  * [2.6 Memoria de instrucciones](#26-memoria-de-instrucciones)
  * [2.7 Program Counter (PC)](#27-program-counter-pc)
  * [2.8 Adder](#28-adder)
  * [2.9 Datapath Instrucciones R](#29-datapath-instrucciones-r)
  * [2.10 TestBench Datapath R](#210-testbench-datapath-r)
##  **1. Introducción y objetivos**

El objetivo que queremos cumplir en esta fase es que nuestro diseño pueda hacer las instrucciones tipo R que queremos, para ello tuvimos que agregar varias cosas a nuestro diseño que fueron muy importantes, algunas no se utilizan todavía por lo de que son algunas para otro tipo de instrucción pero aun así fuimos conectándolas por el escaso de tiempo que tenemos por el fin de semestre y además por que para hacer el diseño e irnos guiando usamos la imagen que la mostraremos a continuación, ya que esto nos ayuda para intuirnos que módulos nuevos íbamos a realizar, que cambios iban a sufrir algunas cosas de nuestro diseño con el que iniciamos, ya que algunos módulos ya los teníamos por practicas pasadas pero para esta fase ocuparon algunas cambios, las conexiones, funcionamiento como tal del programa para todo esto nos ayudo.

![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/DATAPATH%20R.png?raw=true)

## 2. Desarrollo

Primero hablemos de los módulos que ya teníamos hechos pero sufrieron cambios que son casi todos exceptuando el banco de registros.
### **2.1 Unidad de Control**
La unidad de control será muy importante en nuestro diseño ya que es ella la que nos va indicar por medio de su entrada el cual recibirá el código de operación de la instrucción que le dará la memoria de instrucciones y esta procederá a tomar en este caso que estamos hablando de instrucciones tipo R, y ahora sabiendo que es una instrucción tipo R este le mandara valores a cada una de sus salidas que estarán conectadas a selectores de multiplexores o de módulos para que nuestro diseño pueda trabajar de la manera que corresponde al tipo de instrucción R.
En este [link](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/UC.v) se encuentra el archivo alojado.
```verilog
module UC(
	input [5:0]inscod,
	output reg RegDist,
	output reg Branch,
	output reg MemRead,
	output reg Memtoreg,
	output reg [2:0]ALUop,
	output reg MemWrite,
	output reg ALUsrc,
	output reg Regwrite
);
//Definimos los reg y wires

always@*
begin
	case(inscod) 
	 6'b000000: 
		begin
			RegDist=1;
			Regwrite=1;
			MemWrite=0;
			Memtoreg=0;
			ALUsrc=0;
			Branch=0;
			MemRead=0;
			ALUop=3'b111;
		end
	endcase
end
endmodule
```

### **2.2 ALU control**
Lo único nuevo que se agregar en este modulo fue que agregamos mas instrucciones las cuales fueron el nop, multiplicación y división, a estas les estableceremos que dependiendo del código que venga en funct le va a mandar lo que representa esta operación en el selector de la ALU.

En este [link](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/ALUC.v) se encuentra el archivo alojado.
Aquí esta como se vería el código:

```verilog
module ALUC (
    input[5:0] func,
    input[2:0] UC_aluOp,
    output reg[2:0] ALU_aluOp
);


always @*
    begin
        case(UC_aluOp)
            3'b111: 
                begin
                    case(func)
                        // AND
                        6'b100100: 
                            ALU_aluOp <= 3'b000;
                        // OR
                        6'b100101: 
                            ALU_aluOp <= 3'b001;
                        // ADD
                        6'b100000: 
                            ALU_aluOp <= 3'b010;
                        // SUB
                        6'b100010: 
                            ALU_aluOp <= 3'b011;
                        // SLT
                        6'b101010: 
                            ALU_aluOp <= 3'b100;
                        // DIV
                        6'b011010: 
                            ALU_aluOp <= 3'b101;
                        // NOP
                        6'b000000: 
                            ALU_aluOp <= 3'b110;
                        // MULT
                        6'b011000: 
                            ALU_aluOp <= 3'b111;
                    endcase
                end
        endcase
    end
endmodule
```

### **2.3 ALU**
Como hablamos anteriormente se agregaron las instrucciones de nop, multiplicación y división, así que estableceremos que dependiendo del selector de la ALU le diga que operación hacer, la definiremos en un bloque always y para el nop como significa no operation le damos como instrucción que siempre que sea esta sea un 0 la salida, para la división y multiplicación que ya las habíamos manejado con anterioridad se utiliza el " * / " para poderlas definir.

La lista de las instrucciones tipo R que realiza nuestra ALU son:
* Suma
* Resta
* División
* Multiplicación
* SLT
* NOP 
En este [link](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/ALU.v) se encuentra el archivo alojado.
Aquí está como se vería el código:  
```verilog
module ALU(
	input[31:0] OP1,
	input[31:0] OP2,
	input[2:0] OP,
	output reg[31:0] OPS,
	output reg ZF
);

always @*
begin

	case(OP)
		3'b000:
			OPS = OP1 & OP2;
		3'b001:
			OPS = OP1 | OP2;
		3'b010:
			OPS = OP1 + OP2;
		3'b011:
			OPS = OP1 - OP2;	
		3'b100:
			OPS = OP1 < OP2 ? 1 : 0;
		3'b101:
			OPS = OP1 / OP2;
		3'b110:
			OPS = 32'd0;
		3'b111:
			OPS = OP1 * OP2;
	endcase

	if(OPS==0)
		ZF = 1;
	else 
		ZF = 0;
end
endmodule
```
 
### **2.4 Mux2_1**
En este diseño ocuparemos el uso de 4 multiplexores 2_1 que tres serán de 32 bits sus entradas exceptuando el selector y salidas, y solo uno será con entradas exceptuando al selector nuevamente y salida de 5 bits que este Mux es dependiendo del selector decide que entrada tomar de las 2 instrucciones y le diga al banco de registros donde se guardaran los datos.
En cuestión de módulos solo usamos 2 que es el de 32bits y 5 ya que aunque sean 3 de 32 bits podemos instanciar este modulo 3 veces para así no tener que hacer otros 2 Mux mas, solo fijándonos bien en que conexiones debería de ir cada cosa.

Aquí están los códigos:

Link de [Mux2_1 [32 bits]](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/MUX2_1.v) y de [Mux2_1 [5 bits]](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/muxrdst.v)
_Solo se presenta el código de uno porque funcionan de la misma manera.._
```verilog
module MUX2_1(
    input SELOP,
    input [31:0]OP0,
    input [31:0]OP1,
    output reg [31:0]OPS
);

always @* 
begin
  if(SELOP)
    OPS<=OP1;
  else
    OPS<=OP0;
end
endmodule
```
### 2.5 **Banco de registros**
Este modulo no sufrió cambio alguno ya que su función es la misma, va a escribir y leer datos, le va a pasar a la ALU dos números que leerá la dirección en la memoria dependiendo de la instrucción, la dirección en la que se guardara será regulada por un Mux que es el que le dirá que dirección escribir lo que venga del write data que su valor provendrá de otro Mux que le dirá si tomar el resultado de la ALU o un numero de la memoria de datos.

Tiene un ancho de palabra de 32 bits y 32 espacios, La entrada donde se escribirán los datos es 32 bits junto con las salidas, las entradas que leera el la dirección 1 y 2, además de la que le va a decir en que dirección se guardara lo que se vaya a escribir es de 5 bits y por ultimo su selector es de 1 bit.

Link de [Banco de registros[32 bits]](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/bank.v) 

Aquí esta como se vería el código:
```verilog
module BR(
    input [31:0]din, 
    input [4:0]ra1,
    input [4:0]ra2,
    input [4:0]wa,
    input rw,
    output reg [31:0]dr1,
    output reg [31:0]dr2
);

reg [31:0]br[0:31];

always@*
begin
    if(rw==1)
    begin
        br[wa]=din;
        dr1<=br[ra1];
        dr2<=br[ra2];
    end
    else
    begin
        dr1<=br[ra1];
        dr2<=br[ra2];
    end
end
endmodule
```

## **Ahora en este apartado irán las nuevos módulos que se implementaron**

### 2.6 **Memoria de instrucciones**
Una de la nuevas implementaciones que vamos a hacer en nuestro diseño es la incorporación de la memoria de instrucciones que como su nombre lo dice esta nos permitirá mandar las instrucciones que nuestro diseño va a implementar ya sea una suma con tales números en la dirección tal, esta es la que nos va a decir, pero para esto la memoria de instrucciones tiene características muy importantes, una de ellas es que tiene un ancho de entrada de 8 bits por lo que la memoria ira leyendo por cada dirección 8 bits, pero como nuestras instrucciones son de 32 bits entonces tenemos que hacer uso de la concatenación para que este pueda sacar los 32 bits de instrucción.

Por lo consiguiente cada instrucción estará divida en 4 direcciones de memoria de 8 bits y para poder pasar de 1 instrucción a otra tendremos que hacer uso de otras cosas que se describirán mas adelante, para eso sirve el ciclo fetch.

Como ya lo hablamos tiene un ancho de palabra de 8 bits la memoria y va a tener 512 espacios para las instrucciones, como por instrucción se utilizan 4 espacios esto significaría a que en total se podrían ejecutar 128 instrucciones, tiene una entrada de 8 bits que será la que nos indicara en que dirección de la entrada se tomara y una salida de 32 bits para las instrucciones ya concatenadas.
Link a [Memoria de instrucciones](https://raw.githubusercontent.com/diezep/ProyectoFinal-SSPAC-E5-D12/main/mem.v)
Aquí esta como se vería el código:
```verilog
module MEM(
    input [31:0]dati,
    input memwrite,
    input memread,
    input [31:0]dir,
    output reg [31:0]dato
);

    reg [31:0]memo[0:511];


always @*
begin
    if(memwrite==1)
    begin
        memo[dir]=dati;
    end

    if(memread==1)
    begin
        dato=memo[dir];
    end
end
endmodule
```

### 2.7 **Program Counter (PC)**
Este modulo lo que se va a encargar de hacer es indicarle a la memoria de instrucciones la dirección que se va ejecutar por lo tanto la instrucción, por lo consiguiente este modulo solo va a recibir múltiplos de 4 como valores, por consiguiente debe establecerse que inicie en 0 y por cada x ciclo de reloj este ira cambiando de 4 en 4 para ir pasando de instrucciones, así que esta es la que le permitirá a la instrucción de memoria estar cambiando de dirección, aunque la pregunta aquí es ¿Cómo cambia de 4 en 4?, para eso requerimos del uso de un sumador que será del siguiente que describiremos.

Este modulo tiene 2 entradas, una para el reloj y otra de 32 bits donde recibirá el nuevo valor de la dirección de la instrucción y su salida será de 32 bits también por que es donde se lo dirá a la memoria de instrucciones.
Link a [Program Counter](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/pc.v)
Aquí esta como se vería el código:
```verilog
module PC(
    input clk,
    input [31:0] pc,
    output reg [31:0] opc 
);


reg [31:0] value = 8'd0;

initial
begin
  opc = 0;
end

always @(pc) begin
    value=pc;
end

always @(posedge clk) begin
    opc = value;
end
endmodule
```

### 2.8 **Adder**
Este es el Adder que nos va a permitir que PC vaya aumentando de 4 en 4 ya que lo que va a hacer es recibir en su unica entrada lo que valga PC que por eso definimos que valga 0 desde un inicio para que lo que valga pc sume los 4 que van a estar indicados en el Adder y ahora en la salida del Adder salga el valor de 4 el cual recorrerá hasta un Mux que dependiendo del selector decidirá que dejar pasar y entregar a lo que es la entrada del program counter.

La entrada seria de 32 bits y una salida de 31 bits el cual saldrá siempre como lo hablamos anteriormente la suma de su entrada + 4.
Link a [Adder PC](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/add.v)
Aquí esta como se vería el código:
```verilog
module ADD(
    input [31:0]OP,
    output reg[31:0]OPS    
);

always @* begin
    OPS = OP+8'd4;
end

endmodule
```

### 2.9 **Datapath instrucciones R**
En este apartado no tiene mucho misterio solo unimos por instancias todos los módulos en sus respectivas conexiones, utilizando una gran cantidad de cables con sus buses respectivos del que se fueran a conectar, para así que todo funcione a la perfección, cabe recalcar que instanciamos también módulos que todavía no se usan para este tipo de instrucciones pero que en la siguiente fase los describiremos mas a detalle.

Este modulo solo contiene una entrada que será la del reloj que nos servirá para verificar el funcionamiento de todo en el test bench.

Link a [Datapath instrucciones R](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/datapath.v)
Aquí esta como se vería el código:
```verilog
module DATAPATH(
    input clk
);


wire [31:0] PCtoINSTMEManADDER;
wire [31:0] INSTMEM_instruction;
wire UCtoBR_regWrite;
wire UCtoMUX_regDist;
wire [4:0] MUXtoBR_OPS;
wire [2:0] UCtoALUC_aluOp;
wire UCtoMUX_ALUsrc;
wire [31:0] BRtoMUX_dr2;
wire [31:0] SIGNEXTENDtoMUXandSF_ex32;
wire [31:0] BRtoALU_OP1;
wire [31:0] MUXtoALU_OP2;
wire [2:0] ALUCtoALU_ALUOP;
wire UCtoMEM_MEMREAD;
wire [31:0]ALUtoMEM_OPSDIR;
wire UCtoMUX2_1MEMTOREG;
wire [31:0]MEMtoMUX2_1READATA;
wire [31:0]MUX2_1toBR_DIN;
wire UCtoMEM_MEMWRITE;
wire CAND1;
wire CAND2;
wire UCtoMUX2_1_BRANCH;
wire [31:0]MUXtoPC_IN;
wire [31:0]ADDtoMUX2_1_OUT;
wire [31:0]ADD_SLtoMux2_1;
wire [31:0]SHIFTLEFTtoADDER_adder;
wire [31:0]ADDSL2toMUXPC;

assign UCtoMUX2_1_BRANCH = CAND1&CAND2; 

PC pc(
    .clk(clk),
    .pc(MUXtoPC_IN),
    .opc(PCtoINSTMEManADDER)
);

INSTMEM intructionMemory(
    .readA(PCtoINSTMEManADDER),
    .instruction(INSTMEM_instruction)
);

UC unidadControl(
    	.inscod(INSTMEM_instruction[31:26]),
	.RegDist(UCtoMUX_regDist),
	.Branch(CAND1),
	.MemRead(UCtoMEM_MEMREAD),
	.Memtoreg(UCtoMUX2_1MEMTOREG),
	.ALUop(UCtoALUC_aluOp),
	.MemWrite(UCtoMEM_MEMWRITE),
	.ALUsrc(UCtoMUX_ALUsrc),
	.Regwrite(UCtoBR_regWrite)
);

muxrdst MUXtoBR(
    .SEL_RDST(UCtoMUX_regDist),
    .OP0(INSTMEM_instruction[20:16]),
    .OP1(INSTMEM_instruction[15:11]),
    .OPS(MUXtoBR_OPS)
);

BR bancoRegistros(
    .din(MUX2_1toBR_DIN), 
    .ra1(INSTMEM_instruction[25:21]),
    .ra2(INSTMEM_instruction[20:16]),
    .wa(MUXtoBR_OPS),
    .rw(UCtoBR_regWrite),
    .dr1(BRtoALU_OP1),
    .dr2(BRtoMUX_dr2)
);

SIGNEXTEND signExtend(
    .ex16(INSTMEM_instruction[15:0]),
    .ex32(SIGNEXTENDtoMUXandSF_ex32)
);

ALUC aluControl(
    .func(INSTMEM_instruction[5:0]),
    .UC_aluOp(UCtoALUC_aluOp),
    .ALU_aluOp(ALUCtoALU_ALUOP)
);

MUX2_1 muxBRandSIGNEXTENDtoALU_OP2(
    .SELOP(UCtoMUX_ALUsrc),
    .OP0(BRtoMUX_dr2),
    .OP1(SIGNEXTENDtoMUXandSF_ex32),
    .OPS(MUXtoALU_OP2)
);
MUX2_1 muxALURESULTtoDIRtoMUX(
    .SELOP(UCtoMUX2_1MEMTOREG),
    .OP0(ALUtoMEM_OPSDIR),
    .OP1(MEMtoMUX2_1READATA),
    .OPS(MUX2_1toBR_DIN)
);


ALU alu(
    .OP1(BRtoALU_OP1),
    .OP2(MUXtoALU_OP2),
    .OP(ALUCtoALU_ALUOP),
    .OPS(ALUtoMEM_OPSDIR),
    .ZF(CAND2)
);

MEM MEMDATA(
    .dati(BRtoMUX_dr2),
    .memwrite(UCtoMEM_MEMWRITE),
    .memread(UCtoMEM_MEMREAD),
    .dir(ALUtoMEM_OPSDIR),
    .dato(MEMtoMUX2_1READATA)
);

ADD pctoMuxAdder(
    .OP(PCtoINSTMEManADDER),
    .OPS(ADDtoMUX2_1_OUT)    
);
MUX2_1 MUXtoPC(
    .SELOP(UCtoMUX2_1_BRANCH),
    .OP0(ADDtoMUX2_1_OUT),
    .OP1(ADDSL2toMUXPC),
    .OPS(MUXtoPC_IN)    
);

SL2 shiftLeft(
  .datain(SIGNEXTENDtoMUXandSF_ex32),
  .dataout(SHIFTLEFTtoADDER_adder)
);

addsl2 AdderSL2(
    .OP(ADDtoMUX2_1_OUT),
    .OP1(SHIFTLEFTtoADDER_adder),
    .OPS(ADDSL2toMUXPC)
);

endmodule
```

### **2.10 TestBench Datapath R**
En este test bench le estableceremos que el reloj valga 1 y que por cada 5 nanosegundos este valga 0 contralando el flujo de las instrucciones de nuestro diseño, además de que los valores que utilizaremos para el banco de registros y las instrucciones que adquirirá la memoria de instrucciones serán leídos por un $readmemb que se encargara de leer lo que esta introducidos en esos archivos y los mandara a la memoria del banco de registros y de la memoria de instrucciones.
Link a [Test Bench Datapath R](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/test_datapath.v)

Aquí esta como se vería el código:
```verilog
  
`timescale 1ns/1ns
module test_datapath ();
    
reg clk_tb = 1;

DATAPATH datapath(
    .clk(clk_tb)
);

always 
begin
    #5 clk_tb =! clk_tb;    
end

initial 
begin
    $readmemb("TestF1_BReg.mem", datapath.bancoRegistros.br);
    $readmemb("TestF1_MemInst.mem", datapath.intructionMemory.Imem);
end

endmodule
```
Adjunto imagen de lo que se espera que este en banco de registros
 
![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/Resultados%20esperados.png)

Adjunto imagen de como se ve en el banco de registros y en la wave.

![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/Wave%20R.png)

### **Wave**

![](https://github.com/diezep/ProyectoFinal-SSPAC-E5-D12/blob/main/Images/Banco%20de%20registros%20R.png) 

### **Banco de registros**