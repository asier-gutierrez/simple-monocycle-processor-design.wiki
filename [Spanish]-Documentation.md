# Diseño y realización de un procesador avanzado

## Arquitectura de computadores

**Iván Martín y Asier Gutiérrez**

## Índice de Contenidos
<ol>
<li>Definición de las instrucciones</li>
<li>Distribución de las instrucciones</li>
<li>Diseño de la ALU</li>
<li>Diseño de la Unidad de Control</li>
<li>Diseño de la Unidad de Proceso</li>
<li>Bibliografía</li>
<ol>

## Definición de las instrucciones

La tarea de un procesador es la de procesar instrucciones y dar resultados, así pues, el diseño de un procesador varía en cuanto a las instrucciones que tenga que poder ejecutar.

Esta tabla muestra las instrucciones que el procesador debe poder ejecutar además de su descripción y los campos los cuales actúan en ellas.

<table>
  <tr>
    <td>Número de instrucción</td>
    <td>Instrucción</td>
    <td>Campos</td>
    <td>Descripción</td>
  </tr>
  <tr>
    <td>1</td>
    <td>MOVSS</td>
    <td>rs, rds</td>
    <td>rs → rds</td>
  </tr>
  <tr>
    <td>2</td>
    <td>MOVIS</td>
    <td>dato, rds</td>
    <td>dato → rds</td>
  </tr>
  <tr>
    <td>3</td>
    <td>MOVIT</td>
    <td>dato, rdt</td>
    <td>dato → rdt</td>
  </tr>
  <tr>
    <td>4</td>
    <td>JRZ</td>
    <td>dir</td>
    <td>saltar a dir si Z=1</td>
  </tr>
  <tr>
    <td>5</td>
    <td>ADDS</td>
    <td>rs, rt, rds</td>
    <td>rs + rt → rds [Carry]</td>
  </tr>
  <tr>
    <td>6</td>
    <td>CMP</td>
    <td>rs</td>
    <td>rs - rd ⇒ Flag Z</td>
  </tr>
  <tr>
    <td>7</td>
    <td>ROL</td>
    <td>rs</td>
    <td>Rota una posición a la izquierda y deposita en rds</td>
  </tr>
  <tr>
    <td>8</td>
    <td>NOP</td>
    <td>-</td>
    <td>Depositar en rds el mismo valor de rs</td>
  </tr>
</table>


## Distribución de las instrucciones

Una vez se conocen las instrucciones y lo que necesitan para que se puedan ejecutar, es momento de organizarlas en memoria. Esta organización determina cómo se almacenarán las instrucciones y como se cargarán de dicha memoria.

La clave de esta organización es reducir el número de multiplexores necesarios. Así pues, es por eso que el código de operación se posiciona en el mismo lugar en todas las instrucciones.

Este es el mapa de distribución de instrucciones que hemos elaborado. Los números que aparecen aquí están reflejados en bits.

![Set de instrucciones y su distribución](https://raw.githubusercontent.com/asier-gutierrez/simple-monocycle-processor-design/master/documentation/img/image_0.png)

## Diseño de la ALU

La ALU es el componente el cual procesa todas las operaciones lógico-aritméticas. Al igual que el procesador, la ALU también varía en función a las operaciones derivadas de las instrucciones que debe ejecutar.

Las operaciones de ALU serán las siguientes: suma, resta y rotación. Esto es debido a que la instrucción ADDS necesita de una suma, la instrucción CMP necesita de una resta y la operación ROL necesita de una rotación.

La ALU, de manera externa, se simbolizará de la siguiente manera:

![Visualización externa de la ALU](https://raw.githubusercontent.com/asier-gutierrez/simple-monocycle-processor-design/master/documentation/img/image_1.png)

Para la suma se utilizará un sumador, para la resta se utilizará el mismo sumador con un ajuste para hacerlo complemento a dos y para la rotación se seguirá un esquema de cableado que se muestra a continuación puesto que se ha desestimado el uso de un componente.

La idea del sumador y restador complemento a dos es igual que este solo que contiene más entradas y salidas (dos entradas de ocho bits y una salida de ocho bits) y solo una señal (no llega a entrar en el sumador):

![Sumador complemento a 2](https://raw.githubusercontent.com/asier-gutierrez/simple-monocycle-processor-design/master/documentation/img/image_2.png)

El siguiente esquema de cableado muestra la implementación de la instrucción que supone una rotación:

![Instrucción ROL](https://raw.githubusercontent.com/asier-gutierrez/simple-monocycle-processor-design/master/documentation/img/image_3.png)

La implementación de estas operaciones es la siguiente:

![Diseño interno de la ALU](https://raw.githubusercontent.com/asier-gutierrez/simple-monocycle-processor-design/master/documentation/img/image_4.png)

## Diseño de la Unidad de Control

Cuando varios datos deben entrar a los registros u a otro componente, se debe multiplexar. El código de operación es en la gran mayoría de veces quién dictamina qué dato debería entrar a dicho componente. Por ello, la unidad de control es la encargada de generar las señales dado un determinado código de operación.


Las señales de control, dependen del conjunto global de las instrucciones, pues hay instrucciones, por ejemplo cuyo dato entra de un distinto sitio a un mismo registro. Se deben por tanto hallar dichas señales.

No obstante, hay señales que también surgen de un componente. Es el ejemplo de los registros, depende de si se quiere leer o escribir se necesitará un cero o un uno.

Estas son las señales de control necesarias en este caso:

<table>
  <tr>
    <td>INST</td>
    <td>CO</td>
    <td>BRANCH</td>
    <td>REG_WRITE</td>
    <td>ALU_OP</td>
    <td>RDS/RDT</td>
    <td>MEM_REG_DIR</td>
    <td>MEM_REG_DATO</td>
    <td>FLIP_FLOP</td>
  </tr>
  <tr>
    <td>MOVIS</td>
    <td>0000</td>
    <td>0</td>
    <td>1</td>
    <td>XX</td>
    <td>0</td>
    <td>11</td>
    <td>00</td>
    <td>0</td>
  </tr>
  <tr>
    <td>MOVIT</td>
    <td>0001</td>
    <td>0</td>
    <td>1</td>
    <td>XX</td>
    <td>1</td>
    <td>11</td>
    <td>00</td>
    <td>0</td>
  </tr>
  <tr>
    <td>MOVSS</td>
    <td>0010</td>
    <td>0</td>
    <td>1</td>
    <td>XX</td>
    <td>0</td>
    <td>01</td>
    <td>11</td>
    <td>0</td>
  </tr>
  <tr>
    <td>JRZ</td>
    <td>0011</td>
    <td>1</td>
    <td>0</td>
    <td>XX</td>
    <td>X</td>
    <td>XX</td>
    <td>XX</td>
    <td>0</td>
  </tr>
  <tr>
    <td>ADDS</td>
    <td>0100</td>
    <td>0</td>
    <td>1</td>
    <td>00</td>
    <td>0</td>
    <td>11</td>
    <td>01</td>
    <td>0</td>
  </tr>
  <tr>
    <td>CMP</td>
    <td>0101</td>
    <td>0</td>
    <td>0</td>
    <td>01</td>
    <td>X</td>
    <td>XX</td>
    <td>XX</td>
    <td>1</td>
  </tr>
  <tr>
    <td>ROL</td>
    <td>0110</td>
    <td>0</td>
    <td>1</td>
    <td>10</td>
    <td>0</td>
    <td>00</td>
    <td>01</td>
    <td>0</td>
  </tr>
  <tr>
    <td>NOP</td>
    <td>0111</td>
    <td>0</td>
    <td>X</td>
    <td>XX</td>
    <td>0</td>
    <td>00</td>
    <td>10</td>
    <td>0</td>
  </tr>
</table>


La implementación de esta tabla es un circuito combinacional sencillo. Este es el circuito resultante:

![Implementación de la unidad de control](https://raw.githubusercontent.com/asier-gutierrez/simple-monocycle-processor-design/master/documentation/img/image_5.png)

## Diseño de la Unidad de Proceso

La unidad de proceso es la conjunción de todo lo diseñado previamente junto con unos componentes que por defecto se deben añadir, como son el contador de programa, la suma al contador del programa y la memoria de instrucciones. Los registros, también se da por hecho que se deben añadir debido al set de instrucciones.

Diseño del procesador:

![Diseño final del procesador](https://raw.githubusercontent.com/asier-gutierrez/simple-monocycle-processor-design/master/documentation/img/image_6.png)

## Bibliografía

* Fundamentos y Estructura de Computadores (2003) - José María Angulo Usategui, Javier García Zubia e Ignacio Angulo Martinez.

* [http://www.esi.uclm.es/www/isanchez/teco0910/sr.pdf](http://www.esi.uclm.es/www/isanchez/teco0910/sr.pdf) Sumador restador complemento a dos.

