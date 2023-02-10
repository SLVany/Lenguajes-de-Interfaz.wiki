# 1.1 Importancia de la programación en lenguaje ensamblador
## Lenguaje ensamblador
<p>El lenguaje ensamblador es un lenguaje de bajo nivel. Se utiliza para programar directamente en el lenguaje de maquina de un un procesador especifico. Con el tiempo, la implementación de este lenguaje a disminuido pero se sigue usando en: </p>

<ul>
<li>Optimización de rendimiento</li>
<ul><p>Este lenguaje permite un control mas fino del hardware que permite tener un rendimiento mas eficiente que los lenguajes de alto nivel.</p></ul>
<li>Sistemas embebidos</li>
<ul><p>Se usa aquí ya que en estos sistemas hay recursos es limitado y el tamaño del código es un factor critico.</p></ul>
<li>Reversión de Ingeniería</li>
<ul><p>Este lenguaje se utiliza en la reversión de la ingeniería el cual descompila y analiza el código ejecutable para comprender su funcionamiento.</p></ul>
<li>Entendimiento profundo del hardware</li>
<ul><p>Con este lenguaje uno puede llegar a tener un mayor entendimiento de la arquitectura y funcionamiento del hardware. El tener este tipo de conocimientos es de gran utilidad al momento de hacer alguna investigación y/o desarrollar tecnologías.</p></ul>
</ul>

# 1.2 El procesador y sus registro internos
## Componentes principales de una computadora
<ul>
<li><b>Unidad central de procesamiento (CPU)</b></li>
<ul><p>Es el cerebro de la computadora y se encarga de realizar cálculos y ejecutar programas.</p></ul>
<li><b>Tarjeta Madre</b></li>
<ul><p>Es el componente principal que conecta todos los componentes de la computadora y permite su comunicación.</p></ul>
<li><b>Memoria RAM</b></li>
<ul><p>Almacena los datos y programas que se están utilizando en el momento.</p></ul>
<li><b>Disco Duro y/o SSD</b></li>
<ul><p>Almacena los archivos y programas permanentes de la computadora</p></ul>
<li><b>Tarjeta de Video</b></li>
<ul><p>Se encarga de generar la señal de vídeo para la pantalla.</p></ul>
<li><b>Fuente de poder</b></li>
<ul><p>Proporciona energía a todos los componentes de la computadora.</p></ul>
</ul>

## Zoom al CPU
### Las partes principales de un CPU son:
<ul>
<li>Arquitectura de la CPU</li>
<ul><p>Esta define la forma en que funciona la CPU. Podemos encontrar 7 arquitecturas de CPU las cuales son Arquitectura Von Neumann, Arquitectura Harvard, Arquitectura CISC, Arquitectura RISC, Arquitectura VLIW, Arquitectura EPIC y Arquitectura x86.</p></ul>
<li>Unidades de Ejecución </li>
<ul><p>Estas unidades son clave para llevar acabo operaciones matemáticas y lógicas utilizadas en cálculos y toma de decisiones. Algunos ejemplos son: ALU(Arithmetic Logic Unit), FPU(Floating Point Unit), CU(Control Unit) y SIMD(Single Instruction, Multiple Data).</p></ul>
<li>Registros</li>
<ul><p>Los registros son componentes de memoria de acceso rápido dentro de un procesador que almacenan y acceden a los datos y las instrucciones necesarias para la ejecución de un programa.</p></ul>
<img src="https://dc98d793-a-62cb3a1a-s-sites.googlegroups.com/site/lgiao2018/unidad-1/1-2-el-procesador-y-sus-registros-internos/q1.gif?attachauth=ANoY7cq35KZFCVthZ9gI5Usfxh1dPCPTlvCXWdA0JtFTG55DAcTg2jKFvC57A4-zQVc9DVKB_d-7E3jgXk4gr5hDlU5kvZr2kNzVQ2vIiWPz63OMsF0cxWmvVLOKgA9uGyVF47z2CZux67RmwgCgusbVK1YUahloIrauhb_2KCxOEJ0qcPazNdRDi5yTKtlpG4vrn4StkLRUcrw4LVpcaoYfClsdgFYyrydbsgRVZ1ZAv_2dG6AOY0jjl6uOP_MyxnMEFvElmmWqGR3sBlmFgh2oA7_MwU2Rkw%3D%3D&attredirects=0">
<li>Buses de datos</li>
<ul><p>Los bus de datos son los canales de comunicación que permiten la transferencia de datos y comandos entre las diferentes partes del CPU. Hay diferentes tipos de bus de datos como lo son de datos, de control, de direcciones, frontal, PCI y USB. </p></ul>
<li>Control Unit</li>
<ul><p>Este es uno de los componentes importantes ya que se encarga de controlar y dirigir el flujo de operaciones dentro del sistema. Sus tareas principales son: decodificar instrucciones, generar señales de control, el control de acceso de memoria, control de registros, selección de siguiente instrucción y  manejo de interrupciones.</p></ul>
<li>Cache</li>
<ul><p>Es una pequeña área de memoria en el CPU que guarda datos temporalmente y programas frecuentemente utilizados para aumentar la velocidad del CPU. Aquí la única diferencia es que se encuentra cerca del procesador y es mucha mas rápida que la memorial principal (RAM) o el disco duro.</p></ul>
</ul>

# 1.3 La memoria principal (RAM)
<p>Esta memoria es de acceso aleatorio utilizada en computadoras para almacenar datos y programas en ejecución. Esta memoria se clasifica como volátil ya que cuando se apaga la computadora, se pierde todo. Sus características de esta memoria son: </p>
<ul>
<li><b>Capacidad</b>: La cantidad de memoria RAM disponible en una computadora se mide en gigabytes (GB).</li>
<li><b>Velocidad</b>: La velocidad de la memoria RAM se mide en MHz o GHz y se refiere a la frecuencia con la que puede accederse a los datos almacenados en la memoria. </li>
<li><b>Latencia</b>: La latencia se refiere al tiempo que tarda la memoria RAM en responder a una solicitud de datos.</li>
<li><b>Configuración</b>: La memoria RAM se puede configurar en módulos o barras individuales, que se insertan en los ranurados de memoria en la placa base de la computadora.</li>
</ul>
<img src="https://academy.avast.com/hubfs/New_Avast_Academy/How%20to%20check%20your%20RAM%20memory/How_to_Check_How_Much_RAM_You_Have-Hero.jpg">

### Tipos de memorias RAM
<ul>
<li>SRAM</li>
<ul><p>No requieres ser refrescada para mantener los datos almacenados haciendola más rápida que otras formas de memoria RAM. Esta es más costosa y consume más energía que la DRAM.</p></ul>
<li>DRAM</li>
<ul><p>Requiere ser refrescada constantemente para mantener los datos almacenados. Esta es más barata y consume menos energía que la SRAM pero es más lenta.</p></ul>
<li>SDRAM</li>
<ul><p>Esta sincroniza su reloj con el reloj de la placa base, lo que permite una mayor velocidad de transmisión de datos.</p></ul>
<li>DDR</li>
<ul><p>Es una versión más rápida de la SDRAM, permite una tasa de transmisión de datos doble en comparación con la SDRAM convencional.</p></ul>
<li>DDR2 SDRAM</li>
<ul><p>Es una versión mejorada de la DDR SDRAM, permite una tasa de transmisión de datos aún más rápida y una mayor eficiencia en el uso de energía.</p></ul>
<li>DDR3 SDRAM</li>
<ul><p>Es una versión mejorada de la DDR2 SDRAM, aumenta la tasa de transmision de datos y tiene mayor eficiencia en el uso de energia.</p></ul>
<li>DDR4</li>
<ul><p>Es una versión mejorada de la DDR3 SDRAM, aumenta la tasa de transmision de datos y tiene mayor eficiencia en el uso de energia.</p></ul>
</ul>

# 1.4 El concepto de interrupciones
<p>Una interrupción es una señal enviada al procesador por un periférico o por el propio sistema operativo para indicar que se ha producido un evento que requiere atención. El procesador detiene su tarea actual y transfiere el control a una rutina de manejo de interrupciones que está diseñada para atender al evento específico. Una vez que se ha completado la tarea, el control vuelve al programa interrumpido y continúa su ejecución normal.</p>

<p>Hay diferentes tipos de interrupciones: </p>
<ul>
<li></li>
<li></li>
<li></li>
</ul>