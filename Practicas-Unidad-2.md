# Practica 1 Unidad 2

<p>Para esta practica se tuvo que hacer un medio sumador en Minecraft. A continuación esta un link que dirige a un video donde se explica el funcionamiento del circuito.</p>

[Medio Sumador en Minecraft](https://youtu.be/ryA1UorTevM)

# Practica 2 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de instalar la paquetería de ensamblador para ser usada en el sistema operativo Linux. Para probar que sí funcionó creamos un hola mundo en el lenguaje ensamblador.</p>

## OBJETIVO
<p>Instalar lo necesario para poder realizar las prácticas requeridas en un futuro para esta materia.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de instalar la paquetería. Para ello entramos como usuario root con sudo su. Ya que eso esté listo escribimos <code>apt install nasm</code>. NASM es un ensamblador de plataformas, es decir un programa que convierte el código fuente en lenguaje ensamblador en código objeto.</p>

![1](https://user-images.githubusercontent.com/111895405/218649849-77aaa79e-425d-40ed-80b1-df3d001749c9.png)

<p>El segundo paso es crear un archivo asm con el siguiente código, en mi caso lo genere en la ruta que aparece en la imagen. No es necesario escribir del ; hacia adelante ya que estos son comentarios.</p>

![Captura de pantalla (73)](https://user-images.githubusercontent.com/111895405/220153310-d93a49c1-bf3a-4b6d-8454-4fd181f82775.png)
<p>Para explicar un poco más el código anterior tenemos lo siguiente:</p>
<ul>
<li>mov: Es una abreviatura para “move” y sirve para mover un valor.</li>
<li>eax: Almacena valores numéricos, estos números generan salidas.</li>
<li>ebx: Es parecido a “eax” con diferencia en que este almacena el valor en el registro “ecx”.</li>
<li>edx: Después de mover un valor a un registro, “edx” se usa para indicar la longitud de los datos que se quieren escribir o leer.</li>
<li>int: Indica al procesador que se quiere realizar una interrupción del sistema.</li>
<li>0x80: Es un numero hexadecimal que indica que se quiere realizar una llamada al sistema.</li>
<li>xor: Este se ocupa para establecer un registro en cero de manera rápida y eficiente. En este caso podemos decir que “xor” cambio el valor de “ebx” a cero.</li>
</ul>

<p>Ya que el archivo este creado, volvemos a la terminal y nos dirigimos a la ruta donde esta nuestro archivo asm.</p>

![3](https://user-images.githubusercontent.com/111895405/218649986-f0d913c1-553c-4c47-8890-9afb86577dcb.png)

<p>Una vez que estamos dentro de la ruta ahora si podemos seguir a ingresar el primer código que es <code>nasm -f elf64 hola.asm</code> y damos enter. La instrucción “-f” especifica el formato del archivo objeto que se generara. El “elf64” solo dice que el formato será un archivo para sistemas de 64 bits. Después de este código solo le asignamos el nombre que le pondremos a nuestro código fuente en lenguaje ensamblador.</p>

<p>Luego escribimos <code>ld -o hola hola.o</code> y damos enter una vez más. Cuando escribimos “ld”, estamos utilizando un enlazador que enlaza objetos y bibliotecas para crear un archivo ejecutable. Con esta línea por ejemplo, tenemos que “ld” enlazara el archivo objeto “hola.o” y creara un archivo ejecutable llamado hola. Este nombre se da con la opción “-o”.</p>

![4](https://user-images.githubusercontent.com/111895405/218650011-5712f86d-86d3-489c-a764-efeaae0fc4af.png)

<p>Ya lo último que queda por hacer es escribir <code>./hola</code> para que nos ejecute nuestro archivo llamado "<b>hola</b>" que nos creó.</p>

![5](https://user-images.githubusercontent.com/111895405/218650061-a069b7b6-6803-4953-bf6b-16497170cc6a.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver nuestro “Hola Mundo!” creado en ensamblador. </p>

![6](https://user-images.githubusercontent.com/111895405/218650084-16cf73a6-641e-4ba9-a8c5-3bd19d3a22de.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Algunas trabas que su puedan llegar a presentar podrían estar relacionadas con algunos comandos en Linux, por suerte existen varios sitios en internet que explican más a detalle que es y cómo se utilizan cada uno de estos.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo es que el programador puede tener más control de todo.</p>

## REFERENCIAS
<p>Hola Mundo en ensamblador x86 para GNU/Linux. (2015, 31 agosto). El Pistolero Solitario. https://elpistolerosolitario.wordpress.com/2015/08/31/hola-mundo-en-ensamblador-x86-para-gnulinux/</p>
<p>¿Qué significa “int 0x80” en el código ensamblador? (2021, 9 abril). ajaxhispano.com. https://ajaxhispano.com/ask/que-significa-int-0x80-en-el-codigo-ensamblador-27074/</p>
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

## DOCUMENTO DE LA PRACTICA 2 CON CAPTURAS DEL PROCESO
[Drive PDF Practica 2 Unidad 2](https://drive.google.com/file/d/1CySncZO2uksX_Bte293lI1EIGMQqLd_h/view?usp=sharing)

# Practica 3 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que sumara 2 números en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que sume 2 números.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![Captura de pantalla (83)](https://user-images.githubusercontent.com/111895405/221331777-455e148e-fbdf-4488-a2b6-f4c89366e91e.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![Captura de pantalla (84)](https://user-images.githubusercontent.com/111895405/221331931-ca758cc3-4fe5-4df9-b792-bde9dc6f6bd2.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![Captura de pantalla (85)](https://user-images.githubusercontent.com/111895405/221332022-b4350aaa-d51d-4765-a3cd-4ec0f2d9cc53.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![Captura de pantalla (86)](https://user-images.githubusercontent.com/111895405/221332073-c401451e-e475-4322-929d-3846866611c4.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![Captura de pantalla (87)](https://user-images.githubusercontent.com/111895405/221332113-8dc1087b-c6ff-490b-8b3e-ab7d3c6c02c1.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos sumar en ensamblador. En este caso se sumo 4+1 y si dio 5.</p>

![Captura de pantalla (87)](https://user-images.githubusercontent.com/111895405/221332113-8dc1087b-c6ff-490b-8b3e-ab7d3c6c02c1.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado..</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo es que se pueden hacer sumas en ensamblador.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 4 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que restara 2 números en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que restara 2 números.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![Captura de pantalla (88)](https://user-images.githubusercontent.com/111895405/221333067-fe370ad8-a4ab-4544-a265-f8c85605a0ee.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![Captura de pantalla (89)](https://user-images.githubusercontent.com/111895405/221333098-331a6548-e917-4500-b69a-e87b313af857.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![Captura de pantalla (90)](https://user-images.githubusercontent.com/111895405/221333121-12e7a804-7e2c-4d47-95bc-dafdd0dbab2f.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![Captura de pantalla (91)](https://user-images.githubusercontent.com/111895405/221333155-9c04ae0f-a905-488f-8205-4757b1113929.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![Captura de pantalla (92)](https://user-images.githubusercontent.com/111895405/221333223-5ec0054f-9377-482c-92d3-19dd4c43aa54.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos restar en ensamblador. En este caso se resto 8-1 y si dio 7 como resultado.</p>

![Captura de pantalla (92)](https://user-images.githubusercontent.com/111895405/221333223-5ec0054f-9377-482c-92d3-19dd4c43aa54.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo es que se pueden hacer restas en ensamblador.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 5 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que multiplique 2 números en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que multiplique 2 números.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![Captura de pantalla (93)](https://user-images.githubusercontent.com/111895405/221333671-93e920b4-46ce-4f86-acb9-e71243bb0570.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![Captura de pantalla (94)](https://user-images.githubusercontent.com/111895405/221333714-26bac12c-6c54-48c6-97e4-00aa5e967c66.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![Captura de pantalla (95)](https://user-images.githubusercontent.com/111895405/221333754-e37ee4c7-5f81-4562-afc4-0a821f280be7.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![Captura de pantalla (96) - copia](https://user-images.githubusercontent.com/111895405/221333798-a6537119-fc22-4c3d-ac1b-b8b28210b0aa.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![Captura de pantalla (96)](https://user-images.githubusercontent.com/111895405/221333829-331e9ac7-2c74-44d6-aa8c-4852e56e5ea8.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos multiplicar en ensamblador. En este caso se multiplico 3*2 y si dio 6 como resultado.</p>

![Captura de pantalla (96)](https://user-images.githubusercontent.com/111895405/221333829-331e9ac7-2c74-44d6-aa8c-4852e56e5ea8.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo es que se pueden hacer multiplicaciones en ensamblador.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 6 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que divida 2 números en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que divida 2 números.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![Captura de pantalla (97)](https://user-images.githubusercontent.com/111895405/221334118-b8b0a538-1df1-493b-895e-c375ebfa51b9.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![Captura de pantalla (102)](https://user-images.githubusercontent.com/111895405/221334334-56e7d0a7-b27c-4edc-a07d-aa33fb796633.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![Captura de pantalla (99) - copia](https://user-images.githubusercontent.com/111895405/221334141-c4caf1e5-0cc2-400f-9d9c-eb2f0682cf26.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![Captura de pantalla (100)](https://user-images.githubusercontent.com/111895405/221334185-cde283e6-8b78-4da7-8528-3cd568d75b16.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![Captura de pantalla (101)](https://user-images.githubusercontent.com/111895405/221334235-cf4e1d74-be61-4a3f-9b31-ab4f7c95b2af.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos multiplicar en ensamblador. En este caso se dividió 8/2 y si dio 4 como resultado.</p>

![Captura de pantalla (101)](https://user-images.githubusercontent.com/111895405/221334235-cf4e1d74-be61-4a3f-9b31-ab4f7c95b2af.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo es que se pueden hacer divisiones en ensamblador.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 7 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que desplace a la izquierda en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que desplace bits a la izquierda.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![1](https://user-images.githubusercontent.com/111895405/222868178-db92f5cb-9b04-48e9-83b3-7fb0184053af.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![2](https://user-images.githubusercontent.com/111895405/222868205-fe0dc471-3d3f-48e2-9c53-b3b6a4c0728c.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![3](https://user-images.githubusercontent.com/111895405/222868225-7e84848c-4247-4b90-a0ec-5b553df67bcc.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![4](https://user-images.githubusercontent.com/111895405/222868233-df61ca71-4558-482e-9b4c-daf908390013.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![5](https://user-images.githubusercontent.com/111895405/222868246-e791f089-236a-4b30-914b-d8a1eee6c745.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos multiplicar en ensamblador. En este desplazaron los bits a la izquierda de manera correcta.</p>

![5](https://user-images.githubusercontent.com/111895405/222868298-5b56e27b-1c98-49e9-850a-eb575fca9f2c.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo es que se pueden desplazar los bits a la izquierda en ensamblador.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 8 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que desplace a la derecha en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que desplace bits a la derecha.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![1](https://user-images.githubusercontent.com/111895405/222868659-73e6ac65-fc00-46f8-9998-1680e0e75d2e.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![2](https://user-images.githubusercontent.com/111895405/222868665-2428ef71-a2fa-4f16-97fa-7b49a4235a00.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![3](https://user-images.githubusercontent.com/111895405/222868680-dddb34ee-0744-4c99-bf97-a45a5834b996.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![4](https://user-images.githubusercontent.com/111895405/222868688-f9901959-92ef-4d63-bba6-481d07acdaaa.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![5](https://user-images.githubusercontent.com/111895405/222868711-c8830024-664f-43d4-8195-dc31588339c1.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos multiplicar en ensamblador. En este desplazaron los bits a la derecha de manera correcta.</p>

![5](https://user-images.githubusercontent.com/111895405/222868733-e88d2786-5794-46fd-a54d-1ca78092ba65.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo es que se pueden desplazar los bits a la derecha en ensamblador.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 9 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que rote a la izquierda en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que rote bits a la izquierda.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![1](https://user-images.githubusercontent.com/111895405/222868860-7abf46fa-3b8a-4245-b935-684dc07abd95.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![2](https://user-images.githubusercontent.com/111895405/222868871-84bd4064-04a3-49b7-ae29-9aa4edad4827.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![3](https://user-images.githubusercontent.com/111895405/222868899-42f20629-433f-4905-a7cc-3b21cc7f64d2.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![4](https://user-images.githubusercontent.com/111895405/222868927-17b05232-3fc4-4777-88d2-58849142dac6.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![5](https://user-images.githubusercontent.com/111895405/222868935-1f1c3c6a-8ae9-49c8-98cc-54f92da05f27.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos multiplicar en ensamblador. En este rotaron los bits a la izquierda de manera correcta.</p>

![5](https://user-images.githubusercontent.com/111895405/222868935-1f1c3c6a-8ae9-49c8-98cc-54f92da05f27.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo es que se pueden rotar los bits a la izquierda en ensamblador.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 10 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que rote a la derecha en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que rote bits a la derecha.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![1](https://user-images.githubusercontent.com/111895405/222869071-e1d697d6-b834-4c18-9d7c-f15f3e464b44.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![2](https://user-images.githubusercontent.com/111895405/222869082-368219d8-4ac3-44cf-a756-b28234f3eea2.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![3](https://user-images.githubusercontent.com/111895405/222869092-8f9e396d-8bff-4eec-85f8-d70827ed4a2d.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![4](https://user-images.githubusercontent.com/111895405/222869101-02e6a9f3-b4f9-4055-a5a9-d55626f5cc47.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![5](https://user-images.githubusercontent.com/111895405/222869107-7860926e-15af-43a7-bf4d-8d1214edaf0f.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos multiplicar en ensamblador. En este rotaron los bits a la derecha de manera correcta.</p>

![5](https://user-images.githubusercontent.com/111895405/222869107-7860926e-15af-43a7-bf4d-8d1214edaf0f.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo es que se pueden rotar los bits a la derecha en ensamblador.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 11 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que devuelva lo escrito en la consola con ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que devuelva lo escrito en la consola.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![1](https://user-images.githubusercontent.com/111895405/224462219-adca7053-cc97-4630-912b-05e5fe6d2870.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![2](https://user-images.githubusercontent.com/111895405/224462224-22319f16-61a0-4c22-a799-5cb9bcc9ec5f.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![3](https://user-images.githubusercontent.com/111895405/224462228-edd14efd-dbf1-42e7-82e1-c88245d198ba.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![4](https://user-images.githubusercontent.com/111895405/224462233-be5f6411-a938-416d-a3bd-df677511da82.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![5](https://user-images.githubusercontent.com/111895405/224462235-0867585e-4808-4b82-bdf3-119d79f83e59.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos retornar valores escritos en la terminal con ensamblador. Nosotros ingresamos 4 y esto mismo nos devolvió.</p>

![5](https://user-images.githubusercontent.com/111895405/224462244-73a1bfd0-d302-4971-9a65-2d88f3b5688e.png)


## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo podemos ver lo que pone el usuario en la consola con ensamblador.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 12 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que permita ver como funcionan los saltos y etiquetas en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que realice saltos.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![Captura de pantalla 2023-03-18 001929](https://user-images.githubusercontent.com/111895405/226088697-314de63d-facc-4b59-9416-5fc694c3509d.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![Captura de pantalla 2023-03-18 002005](https://user-images.githubusercontent.com/111895405/226088732-59fb20ff-c47f-495b-8881-df2a05c1f870.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![Captura de pantalla 2023-03-18 002050](https://user-images.githubusercontent.com/111895405/226089150-8e07ffa4-796b-4a26-87df-b1ff7b4257c1.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![Captura de pantalla 2023-03-18 002057](https://user-images.githubusercontent.com/111895405/226088949-58be2ad9-2be8-4ae4-8dca-2be597cbb760.png)


<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![Captura de pantalla 2023-03-18 002329](https://user-images.githubusercontent.com/111895405/226089216-1ae1073e-f123-4729-9ec9-2a436015f2c6.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos hacer saltos en ensamblador. En el ejemplo obtuvimos lo siguiente y en si no se ve el salto en si.</p>

![Captura de pantalla 2023-03-18 002329](https://user-images.githubusercontent.com/111895405/226089216-1ae1073e-f123-4729-9ec9-2a436015f2c6.png)

<p>La cosa cambia cuando a el comando de jmp le asignamos la etiqueta 2. Con esto podemos ver que si se salta la primera etiqueta y sale de la ejecución.</p>

![Captura de pantalla 2023-03-18 002633](https://user-images.githubusercontent.com/111895405/226089325-9bebb0cb-63fb-4e1c-9ba7-f8d3aa2aaf8a.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo podemos jugar con los saltos y etiquetas en ensamblador para empezar a usar estos conocimientos y poder hacer comparaciones.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>

# Practica 13 Unidad 2

## RESUMEN
<p>En esta práctica se vio la manera de ensamblar un código que use saltos con comparaciones en ensamblador.</p>

## OBJETIVO
<p>Ensamblar un código que haga saltos usando comparaciones.</p>

## INTRODUCCIÓN
<p>El lenguaje ensamblador es un tipo de lenguaje de programación de bajo nivel que se utiliza para escribir programas que se ejecutan directamente en la unidad central de procesamiento (CPU) de una computadora. Aunque el lenguaje ensamblador es más difícil de aprender que otros lenguajes de programación de nivel más alto es una herramienta poderosa para los programadores que necesitan un control preciso del hardware de la computadora. En esta práctica tendremos nuestro primer contacto con el lenguaje ensamblador y veremos su importancia en la programación de sistemas.</p>

## METODOLOGIA
<p>Como primer paso debemos de escribir el siguiente código en un archivo .asm</p>

![Captura de pantalla 2023-03-18 003316](https://user-images.githubusercontent.com/111895405/226089682-78ecd917-c7d4-43f1-8dfe-e009faa97d27.png)

<p>El segundo paso es cambiar a la ruta de donde este nuestro archivo .asm</p>

![Captura de pantalla 2023-03-18 003719](https://user-images.githubusercontent.com/111895405/226089703-556fde40-e9ab-405a-af9a-0bd304bee7cf.png)

<p>Lo siguiente es escribir el siguiente comando.</p>

![Captura de pantalla 2023-03-18 003723](https://user-images.githubusercontent.com/111895405/226089711-5075cfeb-edb2-46c2-9a64-1ac242b211dc.png)

<p>Ahora ya solo escribimos la siguiente linea en la terminal.</p>

![Captura de pantalla 2023-03-18 003726](https://user-images.githubusercontent.com/111895405/226089716-bca2ff2d-56c5-4fd0-9f14-db3b8bb55bb9.png)

<p>Por ultimo, solo mandamos ejecutar y listo.</p>

![Captura de pantalla 2023-03-18 003731](https://user-images.githubusercontent.com/111895405/226089722-4ec778be-892d-493e-9a45-0f42738f33bb.png)

## RESULTADOS
<p>Al realizar todos los pasos anteriores como fueron especificados podemos llegar a un resultado exitoso donde pudimos ver que podemos hacer comparaciones a nuestras convenencias. Aqui nuestro divisor era un cero y no iba a poder dividir nuestro numero, por ello se compara 
y se hizo un salto hasta nuestro mensaje.</p>

![Captura de pantalla 2023-03-18 003731](https://user-images.githubusercontent.com/111895405/226089780-e8cf2665-eade-4800-a8a3-fa896aad4f45.png)

## ANALISIS
<p>La practica fue bastante simple y muy fácil de realizar. Si todo nuestro código esta bien escrito, no deberíamos de presentar errores a la hora del ensamblado.</p>

## CONCLUSIONES
<p>Para dar por terminado esta práctica, puedo decir que el lenguaje de ensamblador es demasiado rustico. Para poder trabajar con este lenguaje se necesita estar constantemente practicando para poder llegar a escribir con este lenguaje de manera más fluida. Con este poco de código que hicimos puedo ver cómo podemos ver lo que es hacer comparaciones para ver darle soluciones diferentes a los casos diferentes que se pueden presentar en alguna situacion.</p>

## REFERENCIAS
<p>Assembly - Registers. (s. f.). https://www.tutorialspoint.com/assembly_programming/assembly_registers.htm</p>
<p>nasmtutorial. (s. f.). https://cs.lmu.edu/%7Eray/notes/nasmtutorial/</p>