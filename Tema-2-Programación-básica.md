# 2.1  Ensamblador (y ligador) a utilizar

![download](https://user-images.githubusercontent.com/111895405/221335338-d43c9660-7185-45d3-a607-74164ccd1a20.jpg)

<p>Un ensamblador es un programa que traduce el código fuente escrito en lenguaje ensamblador a código objeto (también conocido como código binario o de máquina) que la computadora puede ejecutar. El ensamblador es un lenguaje de bajo nivel que se utiliza para programar a nivel de hardware y es muy útil para trabajar directamente con la memoria, los registros y las instrucciones de la CPU.</p>

<p>El ligador es un programa que se utiliza para combinar varios módulos del código objeto y producir un archivo ejecutable que se puede cargar y ejecutar en un sistema informático.</p>

<p>El ensamblador y ligador que se usan dependen del sistema operativo y arquitectura de la CPU en que se desarrolla el programa. Es importante elegir herramientas de desarrollo adecuadas para el trabajo que se este realizando.</p>

# 2.2 Ciclos numéricos

![images](https://user-images.githubusercontent.com/111895405/221336839-32acf5f1-a8a5-4fc1-9cf3-280f86aea1ef.jpg)

<p>Los ciclos numéricos son un tipo de bucle que sirven para repetir una serie de instrucciones un numero determinado de veces. Llegan a ser útiles para procesar matrices y otros conjuntos de datos numéricos.</p>

<p>Existen varias instrucciones en ensamblador como por ejemplo:</p>

<ul>
<li><b>jmp</b>: Salta a una dirección de memoria especifica lo cual permite controlar el flujo del programa.</li>
<li><b>cmp</b>: Compara 2 valores y establece la bandera correspondiente según el resultado de la comparación.</li>
<li><b>loop</b>: Repite un bloque de instrucciones un numero determinado de veces.</li>
</ul>

# 2.3 Captura básica de cadenas
<p>La captura de cadenas es un proceso importante en la programación, ya que permite al programa interactuar con el usuario y procesar datos de entrada.</p>

<p>En ensamblador, la captura básica de cadenas se puede realizar utilizando la función de interrupción 21h del BIOS. Esta función proporciona una amplia variedad de servicios de entrada y salida, incluyendo la lectura de cadenas de caracteres desde el teclado.</p>

<p>Para capturar una cadena de caracteres en ensamblador, el programa primero debe reservar un búfer de memoria donde se almacenará la cadena capturada. El tamaño de este búfer debe ser lo suficientemente grande como para contener la cadena más larga que se espera capturar.</p>

<p>Una vez que se ha reservado el búfer de memoria, el programa puede utilizar la función de interrupción 21h del BIOS para leer una cadena de caracteres desde el teclado y almacenarla en el búfer. La función de interrupción 21h proporciona una variedad de opciones de entrada y salida, incluyendo la opción de leer una cadena de caracteres del teclado y almacenarla en un búfer de memoria.</p>

<p>El lenguaje ensamblador cuenta con instrucciones que por su naturaleza sirven para el manejo de cadenas, estas son:</p>

<ul>
<li><b>movb</b>: Mueve un byte desde una localidad de memoria hasta otra.</li>
<li><b>movsw</b>: Mueve una palabra desde una localidad de memoria hasta otra.</li>
<li><b>lodsb</b>: Carga en la parte baja del registro acumulador (AL) el valor de la localidad de memoria determinada por DS:SI.</li>
<li><b>lodsw</b>: Carga en el registro acumulador (AX) el valor de la localidad de memoria determinada por DS:SI.</li>
</ul>

# 2.4 Comparación y prueba
<p>La comparación y prueba son operaciones importantes en la programación que se utilizan para comparar valores y tomar decisiones en función de los resultados.</p>

<p>En ensamblador, la comparación y prueba se realizan utilizando las instrucciones de comparación y prueba, respectivamente. Las instrucciones de comparación se utilizan para comparar dos valores y establecer las banderas del procesador en función del resultado, mientras que las instrucciones de prueba se utilizan para realizar una prueba lógica entre un valor y un conjunto de bits especificado.</p>

<p>La comparación y prueba son instrucciones especiales con las que cuenta el microprocesador, estas son CMP y TEST respectivamente.</p>
<ul>
<li><b>Comparación(CMP)<b/>: Esta instrucción compara los dos valores que se le den como parámetros y modifica las banderas de signo (SF), de cero (ZF) y de acarreo (CF) según sea necesario.</li>
<li><b>Prueba(TEST)<b/>: Verifica que los valores que se le introduzcan como parámetros sean iguales relizando la operación lógica AND, no almacena ningún resultado pero modifica banderas según sea necesario.</li>
</ul>

# 2.5 Saltos
<p>Los saltos son instrucciones que permiten al programador cambiar el orden de ejecución del programa según sea necesario, dentro de ensamblador existen dos tipos de salto principales: condicionales e incondicionales.</p>

<p>Existen 2 tipos de saltos.</p>
<p>Los saltos condicionales se utilizan para realizar una comprobación y, si se cumple, saltar a una etiqueta específica en el programa. Por ejemplo, la instrucción "je" se utiliza para saltar a una etiqueta si la bandera de cero (ZF) está establecida, mientras que la instrucción "jne" se utiliza para saltar a una etiqueta si la bandera de cero (ZF) no está establecida. Otras instrucciones de salto condicional comunes incluyen "jg" (saltar si mayor), "jl" (saltar si menor), "jge" (saltar si mayor o igual), "jle" (saltar si menor o igual), "jo" (saltar si se produce desbordamiento), y "jno" (saltar si no se produce desbordamiento).</p>

<p>Algunos saltos condicionales son: </p>
<ul>
<li><b>JA<b/>: Salta cuando el valor es superior, su condición es equivalente al salto JNBE (Jump if Not Below or Equal).</li>
<li><b>JAE<b/>: Salta cuando el valor es superior o igual, su condición es equivalente al salto JNB (Jump if Not Below).</li>
<li><b>JB<b/>: Salta cuando el valor es menor, su condición es equivalente al salto JNAE (Jump if Not Above or Equal).</li>
<li><b>JBE<b/>: Salta cuando el valor es menor o igual, su condición es equivalente al salto JNA (Jump if Not Above).</li>
</ul>

<p>Las instrucciones de salto incondicional, por otro lado, simplemente saltan a una etiqueta específica en el programa sin realizar ninguna comprobación. La instrucción "jmp" se utiliza para saltar a una etiqueta específica en el programa, sin importar el estado de las banderas del procesador. La instrucción "call" se utiliza para saltar a una subrutina, guardando la dirección de retorno en la pila, mientras que la instrucción "ret" se utiliza para volver de una subrutina, obteniendo la dirección de retorno de la pila.</p>

<p>Es importante tener en cuenta que los saltos en ensamblador pueden tener un impacto significativo en el rendimiento del programa. Los saltos incondicionales, en particular, pueden causar problemas de rendimiento y dificultar la lectura y mantenimiento del código. Es por eso que se recomienda evitar los saltos incondicionales siempre que sea posible y utilizar una estructura de control más natural y fácil de seguir.</p>

# 2.6 Ciclos condicionales
<p>Es posible anidar tantos ciclos como sean necesarios. Esto es muy semejante a lo que ocurra cuando definamos una instrucción que usaba otra instrucción definida antes.</p>

<p>Un ciclo, conocido también como iteración, es la repetición de un proceso un cierto número de veces hasta que alguna condición se cumpla. En estos ciclos se utilizan los brincos "condicionales" basados en el estado de las banderas.</p>

<p><b>LOOP:</b> Tiene un tamaño de 8 bits y abarca de 00 hasta FF y tiene signo.</p>

<p>Ejecutar un BUCLE consiste en repetir “n” veces una serie de instrucciones de una sección del programa.</p>

<p>Esta instrucción, en el momento que se ejecuta, realiza lo siguientes: </p>
<ul>
<li>1.- Decrementa a cx en un uno. (CX=CX-1)</li>
<li>2.- Revisa el valor de cx y si es diferente a 0 realiza el salto correspondiente de acuerdo al valor del desplazamiento, si cx es igual a 0 continua con la siguiente instrucción debajo de ella.</li>
</ul>

![Captura de pantalla 2023-03-03 201503](https://user-images.githubusercontent.com/111895405/222870901-9372322d-f826-4e5b-9e2a-a1374b420c9d.png)

# 2.7 Incremento y decremento
<p>El incremento y decremento son dos técnicas utilizadas en el diseño de interfaces de usuario para aumentar o disminuir la cantidad de información que se presenta al usuario en un momento determinado. Estas técnicas se utilizan comúnmente en interfaces que contienen listas, tablas o gráficos que contienen grandes cantidades de datos.</p>

<p>El incremento se puede lograr de varias maneras, incluyendo la adición de nuevos elementos a una lista, la expansión de una tabla para mostrar más columnas o la adición de más detalles a una vista de gráfico. El objetivo es proporcionar al usuario más información para que puedan tomar decisiones más informadas. </p>

<p>El decremento se puede lograr eliminando elementos de una lista, ocultando columnas en una tabla o reduciendo la cantidad de detalles en una vista de gráfico. El objetivo es simplificar la información que se presenta al usuario para que puedan centrarse en los detalles más relevantes.</p>

<p>En ensamblador existen dos instrucciones que cumplen con el propósito de aumentar o reducir el valor contenido dentro de un registro.</p>

<p><b>INC:</b> Incrementa en uno el valor contenido dentro del registro que se le dé como parámetro.</p>

<p><b>INC al:</b> Aumenta en 1 el valor del registro al.</p>

<p><b>DEC:</b> Reduce en uno el valor contenido dentro del registro que se le dé como parámetro.</p>

<p><b>DEC al:</b> Reduce en 1 el valor del registro al.</p>

# 2.8 Captura de cadenas con formato

<p>La captura de cadenas con formato es una técnica útil en el diseño de interfaces de usuario para asegurarse de que la información ingresada sea coherente y precisa. Esto se logra mediante el uso de expresiones regulares, máscaras de entrada y otras herramientas que permiten al usuario ingresar información en un formato específico. Sin embargo, es importante equilibrar la necesidad de coherencia y precisión con la facilidad de uso y la accesibilidad para el usuario.</p>

<p>El capturar cadenas con formato permite el movimiento, comparación o búsqueda rápida entre bloques de datos, las instrucciones son las siguientes:</p>

<p><b>MOVC:</b> Transfiere un carácter de una cadena.</p>

<p><b>MOVW:</b> Transfiere una palabra de una cadena.</p>

<p><b>CMPC:</b> Compara un carácter de una cadena.</p>

<p><b>CMPW</b> Compara una palabra de una cadena.</p>

<p><b>SCAC:</b> Busca un carácter de una cadena.</p>

<p><b>SCAW:</b> Busca una palabra de una cadena.</p>

<p><b>LODC:</b> Carga un carácter de una cadena.</p>

<p><b>LODW:</b> Carga una palabra de una cadena.</p>

<p><b>STOC:</b> Guarda un carácter de una cadena.</p>

<p><b>STOW:</b> Guarda una palabra de una cadena.</p>

# 2.9 Instrucciones aritméticas

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSf4JGJHyePOKzq0UwJ75ttEVf9-7NkPCY8gA&usqp=CAU)

<p>Las instrucciones aritméticas con formato son una técnica importante en el diseño de interfaces de usuario para presentar información numérica de una manera clara y fácil de entender. Esto se logra mediante el uso de separadores de miles y decimales, gráficos y colores, mensajes de ayuda y guías para el usuario. Al asegurarse de que la información numérica se presente de una manera clara y precisa, se puede mejorar la usabilidad y la eficacia de la aplicación.</p>

<p><b>Suma ADD:</b> Suma los operandos que se le dan y guarda el resultado en el primer operando</p>

<p><b>Resta SUB:</b> Resta el primer operando al segundo y almacena el resultado en el primero.</p>

<p><b>Multiplicacion MUL:</b> Multiplica el valor de un registro acumulador(AX por ejemplo) por otro (DX por ejemplo).</p>

<p><b>Division DIV:</b> Divide un numero contenido en el acumulador entre el operando fuente, el cociente se guarda en AL o AX y el resto en AH o DX según el operando sea byte o palabra respectivamente.</p>

# 2.10 Manipulación de pila
<p>La manipulación de pila es una técnica importante en el diseño de interfaces de usuario para organizar y acceder fácilmente a la información más reciente o relevante. Esto se logra mediante el uso de una pila, que permite a los usuarios deshacer y rehacer acciones en orden inverso o navegar por el historial de navegación en un navegador web. Al asegurarse de que la manipulación de pila sea fácil de entender y no sea demasiado restrictiva, se puede mejorar la usabilidad y la eficacia de la aplicación.</p>

<p>La pila es un grupo de localidades de memoria que se reservan para contar con un espacio de almacenamiento temporal cuando el programa se está ejecutando. La pila es una estructura de datos del tipo LIFO (Last In First Out). Para usar las pilas hay 2 instrucciones: </p>

<p><b>Push:</b> Esta instrucción permite almacenar el contenido del operando dentro de la última posición de la pila.</p>

<p><b>Pop:</b> Esta instrucción toma el último dato almacenado en la pila y lo carga al operando.</p>

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRl5PWGX5sexpZFvcyYiBEtbZASikaqUZfrCbbN0i0FpE0odAXZJqT1M-uPb8bXFzbEqJ8&usqp=CAU)

# 2.11 Obtención de cadena con representación decimal

<p>La obtención de una cadena con representación decimal en ensamblador es un proceso importante en la programación de sistemas y aplicaciones de bajo nivel que requieren el procesamiento y la manipulación de números. En ensamblador, la representación decimal de un número se obtiene mediante una combinación de operaciones aritméticas y de manipulación de caracteres.</p>

<p> En las computadoras el formato natural para la aritmética es el binario. La representación del número decimal 1; 527 en los tres formatos decimales: </p>

<ul>
<li><b>ASCII 31 35 32 37 </b>(cuatro bytes)</li>
<li><b>BCD</b> desempaquetado 01 05 02 07 (cuatro bytes)</li>
<li><b>BCD</b> empaquetado 15 27 (dos bytes)</li>
</ul>

<p>El procesador realiza aritmética en valores ASCII y BCD un dígito a la vez. Ya que los datos son ingresados desde un teclado significan que están en formato ASCII, la representación en memoria de un número decimal ingresado tal como 1234 es 31323334H. Pero realizar aritmética sobre tal número implica un tratamiento especial. Las instrucciones AAA y AAS realizan aritmética de manera directa sobre números ASCCI</p>

# 2.12 Instrucciones lógicas

<p>Se cuenta con un grupo de instrucciones lógicas que operan a nivel de bit, estas instrucciones son: AND, OR, XOR y NOT.</p>

<p>Las instrucciones que se enlistan antes requieren dos operandos, a excepción de la operación NOT que sólo requiere uno. La operación OR establece el resultado a 1 si cualquiera de los dos operandos es 1, de lo contrario el resultado será 0. La instrucción XOR coloca en 0 el resultado si los operandos son iguales, de lo contrario establece 1. Finalmente, la instrucción NOT cambia de estado todos los bits del operando, los unos por ceros y los ceros por unos.</p>

<p>La principal aplicación de estas instrucciones es el enmascaramiento de información. La operación AND nos permite poner a cero cualquier bit de un dato; la operación OR nos permite poner a uno cualquier bit de un dato y la operación XOR permite borrar el contenido de algún registro o localidad de memoria, así como para negar algún bit.</p>

![instrucciones](https://user-images.githubusercontent.com/111895405/224460074-2db1071f-a459-425f-8d02-d0300756fcd1.jpg)

# 2.13 Desplazamiento y rotación

<p>Es importante tener en cuenta que tanto el desplazamiento como la rotación son operaciones muy utilizadas en la programación de sistemas y aplicaciones de bajo nivel, y permiten la manipulación eficiente de bits. Sin embargo, es importante tener cuidado al realizar estas operaciones ya que pueden producir resultados inesperados si se utilizan incorrectamente.</p>

<p>Las instrucciones de desplazamiento son cuatro: shl, shr, sar y sal; y su objetivo es desplazar los bits de un operando un determinado número de posiciones a la izquierda o a la derecha. La estructura de los operandos manejados por estas instrucciones y su significado es idéntico para las cuatro instrucciones.</p>

<p>La rotación se realiza mediante las instrucciones de rotación. En la rotación, los bits se desplazan circularmente, es decir, el bit más significativo se mueve al bit menos significativo y viceversa. Una de las instrucciones de rotación más comunes es la instrucción ROL que rota el registro hacia la izquierda y la instrucción ROR que rota el registro hacia la derecha.</p>

# 2.14 Obtención de una cadena con la representación hexadecimal

<p>La obtención de una cadena con la representación hexadecimal es una operación común en ensamblador que se utiliza para mostrar los valores de registros o variables en formato hexadecimal. Esta operación es útil para la depuración de programas y para la visualización de datos en hexadecimal, que es un formato comúnmente utilizado en sistemas embebidos y de bajo nivel.</p>

![Captura de pantalla (121)](https://user-images.githubusercontent.com/111895405/224460668-b17b670d-7526-43b6-aac2-083e2bdad905.png)

<p>La conversión entre numeración binaria y hexadecimal es sencilla. Lo primero que se hace para una conversión de un número binario a hexadecimal es dividirlo en grupos de 4 bits, empezando de derecha a izquierda. En caso de que el último grupo (el que quede más a la izquierda) sea menor de 4 bits se rellenan los faltantes con ceros. </p>

# 2.15 Captura y almacenamiento de datos numéricos

<p>Las variables numéricas son de gran utilidad ya que permiten al programador hacer operaciones aritméticas con datos que se desconocen al momento de la compilación. Esta representación esta basada en la notación científica, esto es, representar un número en dos partes: su mantisa y su exponente. </p>

<p>La utilización de datos numéricos es similar a la de cadenas, con la diferencia de que en vez de declarar las variables como db, se declaran como dw, lo cual significa que son variables numéricas. </p>

![Captura de pantalla (122)](https://user-images.githubusercontent.com/111895405/224460912-43d84b8d-873e-46c9-b19e-65d59bb26ebf.png)

# 2.16 Operaciones básicas sobre archivos de disco

<p>Las operaciones básicas sobre archivos de disco en programación de bajo nivel y ensamblador incluyen la apertura, lectura, escritura y cierre de archivos en el sistema de archivos del sistema operativo.</p>

<p>Estas operaciones se realizan mediante interrupciones del sistema operativo que permiten acceder a las funciones de la biblioteca de archivos. Estas funciones se encargan de manejar la comunicación con el sistema de archivos y realizar las operaciones requeridas en el archivo especificado. Algunas funciones son:</p>

<ul>
<li><b>Función 00h: </b> Lee un carácter. Esta función maneja las teclas del teclado de 83 teclas, pero no acepta entrada de las teclas adicionales en el teclado ampliado de 101 teclas. Retorna en al el carácter, ah el código de rastreo si al=0 es una tecla de función extendida. </li>
<li><b>Función 01h: </b>Determina si un carácter esta presente. </li>
<li><b>Función 02h: </b>Regresa el estado actual de las teclas shift.</li>
<li><b>Función 10h: </b>Lectura de un carácter del teclado. </li>
<li><b>Función 11h: </b>Determina si esta presente un carácter. </li>
<li><b>MOVS: </b>Mueve un byte, palabra o palabra doble desde una localidad en memoria direccionada por SI a otra localidad direccionada por DI. </li>
<li><b>LODS: </b>Carga desde una localidad de memoria direccionada por SI un byte en AL, una palabra en AX o una palabra doble en EAX. </li>
<li><b>STOS: </b>Almacena el contenido de los registros AL, AX, o EAX en la memoria direccionada por SI. </li>
<li><b>CMPS: </b>Compara localidades de memoria de un byte, palabra o palabra doble direccionadas por SI, DI. </li>
<li><b>SCAS: </b>Compara el contenido de AL, AX o EAX con el contenido de una localidad de memoria direccionada por SI.</li>
</ul>
