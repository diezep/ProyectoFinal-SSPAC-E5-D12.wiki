El objetivo principal con el proyecto que vamos a realizar es hacer una simulación del procesador MIPS que realice instrucciones de 32 bits.

Para poder realizar esto requeriremos de 2 herramientas, para el diseño haremos uso del lenguaje de verilog y para las simulaciones que puedan demostrar el funcionamiento de nuestro diseño usaremos ModelSim.

Para empezar a organizarnos primero lo dividiremos en 2 fases, que la primera trataremos de implementar un DataPath que sea capaz de ejecutar instrucciones tipo R, para ello ocuparemos implementar varias cosas nuevas a nuestros diseño que no estaban implementadas en las practicas que hicimos individualmente, el mas importante de ellos el ciclo fetch.

En la 2 fase trataremos de implementar en el diseño que ya tenemos que realiza instrucciones R ahora trataremos que pueda ejecutar dos tipos de instrucciones, las instrucciones tipo I y J. Lo mas importante a implementar en esta fase son los buffers para tener un control con el flujo de datos.