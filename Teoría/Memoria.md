- La organización y administración de la “memoria principal” es uno de los factores
más importantes en el diseño de los S. O.
- Los programas y datos deben estar en el almacenamiento principal para:
- Poderlos ejecutar.
- Referenciarlos directamente.

- El SO debe:
	-Llevar un registro de las partes de memoriaque se están utilizando y de aquellas que no.
	-Asignar espacio en memoria principal a los procesos cuando estos la necesitan.
	-Libera espacio de memoria asignada a procesos que han terminado.
- Se espera de un S.O. un uso eficiente de la memoria con el fin de alojar el mayor número de procesos

==El Kernel es el responsable de subir los procesos a la RAM y de sacarlos==

- El S.O. debe:
	-Lograr que el programador se abstraiga de la alocación de los programas
	-Brindar seguridad entre los procesos para que unos no accedan a secciones privadas de otros
	-Brindar la posibilidad de acceso compartido a determinadas secciones de la memoria (librerías, código en común, etc.)
	-Garantizar la performance del sistema

## Administración de Memoria

- División Lógica de la Memoria Física para alojar múltiples procesos
	– Garantizando protección
	– Depende del mecanismo provisto por el HW
- Asignación eficiente
	– Contener el mayor numero de procesos para garantizar el mayor uso de la CPU por los mismos

## Requisitos
- Reubicación
	El programador no debe ocuparse de conocer donde será colocado en la Memoria RAM
	Mientras un proceso se ejecuta, puede ser sacado y traído a la memoria (swap) y, posiblemente, colocarse en diferentes direcciones.
	Las referencias a la memoria se deben “traducir” según ubicación actual del proceso.
- Protección
	Los procesos NO deben referenciar – acceder a direcciones de memoria de otros procesos
		• Salvo que tengan permiso
	El chequeo se debe realizar durante la ejecución:
		NO es posible anticipar todas las referencias a
		memoria que un proceso puede realizar.
- Compartición
	Permitir que varios procesos accedan a la misma porción de memoria.
	Ej: Rutinas comunes, librerías, espacios explícitamente compartidos, etc.
	Permite un mejor uso – aprovechamiento - de la memoria RAM, evitando copias innecesarias (repetidas) de instrucciones
## Abstracción - Espacio de Direcciones
- Rango de direcciones (a memoria) posibles que un proceso puede utilizar para direccionar sus instrucciones y datos.
- El tamaño depende de la Arquitectura del Procesador
	32 bits: 0 .. 2<sup>32</sup> - 1
	64 bits: 0 .. 2<sup>64</sup>– 1
- Es independiente de la ubicación “real” del proceso en la Memoria RAM

![[Pasted image 20260918114531.png]]
## Direcciones

- Lógicas
	Referencia a una localidad de memoria independiente de la asignación actual de los datos en la memoria.
	Representa una dirección en el “Espacio de Direcciones del Proceso”

- Físicas
	Referencia una localidad en la Memoria Física (RAM)
		• Dirección absoluta
	*En caso de usar direcciones Lógicas, es necesaria algún tipo de conversión a direcciones Físicas.*

### Conversión de Direcciones

Una forma simple de hacer esto es utilizando registros auxiliares
- Registro Base
	Dirección de comienzo del Espacio de Direcciones del proceso en la RAM
- Registro Limite
	Dirección final del proceso o medida del proceso – Tamaño de su Espacio de Direcciones
- Ambos valores se fijan cuando el espacio de direcciones del proceso es cargado a memoria.
- Varían entre procesos (Context Switch)

![[Pasted image 20260915094008.png]]

### Dir. Lógicas vs. Físicas
- Si la CPU trabaja con direcciones lógicas, para acceder a memoria principal, se deben transformar en direcciones físicas.
	– Resolución de direcciones (address-binding): transformar la dirección lógica en la dirección física correspondiente

- Resolución en momento de compilación (Archivos .com de DOS) y en tiempo de carga
	Direcciones Lógicas y Físicas son idénticas
	Para reubicar un proceso es necesario recompilarlo o recargarlo.
- Resolución en tiempo de ejecución
	Direcciones Lógicas y Físicas son diferentes
	Direcciones Lógicas son llamadas “Direcciones Virtuales”
	La reubicación se puede realizar fácilmente
	El mapeo entre “Virtuales” y “Físicas” es realizado por hardware
		• Memory Management Unit (MMU)

### Memory Management Unit (MMU)
- Dispositivo de Hardware que mapea direcciones virtuales a físicas
	Es parte del Procesador
	Re-programar el MMU es una operación privilegiada
		• solo puede ser realizada en Kernel Mode
- El valor en el “registro de realocación” es sumado a cada dirección generada por el proceso de usuario al momento de acceder a la memoria.
	Los procesos nunca usan direcciones físicas
![[Pasted image 20260915094721.png]]
## Mecanismos de asignación de memoria
- Particiones Fijas: El primer esquema implementado
	 La memoria se divide en particiones o regiones de tamaño Fijo (pueden ser todas del mismo tamaño o no)
	Alojan un proceso cada una
	Cada proceso se coloca de acuerdo a algún criterio (First Fit, Best Fit, Worst Fit, Next Fit) en alguna partición
(Dinamica utiliza la de worst fit)
- Particiones dinámicas: La evolución del esquema anterior
	Las particiones varían en tamaño y en número
	Alojan un proceso cada una
	Cada partición se genera en forma dinámica del tamaño justo que necesita el proceso

¿Qué problemas se generan en cada caso?

### Fragmentación
La fragmentación se produce cuando una localidad de
memoria no puede ser utilizada por no encontrarse en forma
contigua
- Fragmentación Interna:
	- Se produce en el esquema de particiones Fijas
	- Es la porción de la partición que queda sin utilizar
- Fragmentación Externa:
	- Se produce en el esquema de particiones dinámicas
	- Son huecos que van quedando en la memoria a medida que los procesos finalizan
	- Al no encontrarse en forma contigua puede darse el caso de que tengamos memoria libre para alocar un proceso, pero que no la podamos utilizar
	- Para solucionar el problema se puede acudir a la compactación, pero es muy costosa

### Problemas del esquema
- El esquema de Registro Base + Limite presenta problemas:
	– Necesidad de almacenar el Espacio de Direcciones de forma continua en la Memoria Física
	– Los primeros SO definían particiones fijas de memoria, luego evolucionaron a particiones dinámicas
	– Fragmentación
	– Mantener “partes” del proceso que no son necesarias
	– Los esquemas de particiones fijas y dinámicas no se usan hoy en día
- Solución:
	– Segmentación
	– Paginación

## Segmentación
- Esquema que se asemeja a la “visión del usuario”. El programa se divide en partes/secciones
- Un programa es una colección de segmentos. Un segmento es una unidad lógica como:
	Programa Principal, Procedimientos y Funciones, variables locales y globales, stack, etc.
- Puede causar Fragmentación

![[Pasted image 20260918114609.png]]
![[Pasted image 20260918114618.png]]

==Un segmento es una división lógica dentro del espacio de dir logico del proceso, que agrupa cosas que son de igual naturaleza (datos, stack modo kernel, libreria, etc)==
==colección de segmentos, la informacion que le tengo que dar a la MMU ya no es desde hasta, hay un monton de desde hastas (ya no tengo una base y un limite), aparece una tabla de proceso.==
==el kernel sube a la ram la unidad segmento.==
==el kernel va a tener que decir la direccion base de cada segmento y tamaño de donde lo cargo a la ram== 
==las direcciones de memoria que venimos usando encubren un dato adicional que es el segmento, una parte de la direccion representa el segmento y otra el desplazamiento==
==los registros cs ss ds agilizan el uso de la tabla==
==La tabla permite la dinamicidad de los procesos==
==(agrando la tabla y meto segmento para nuevos datos)==
==La unica unidad que se sube a la ram es ese nuevo segmento==
==La tabla es una estructura de datos protegida en ram (es del kernel administra el kernel, se la da a la mmu para que traduzca y reside en ram)==
==controla limite por segmento y segmento valido==

🡺 Todos los segmentos de un programa pueden no tener el mismo tamaño (código, datos, rutinas). 
🡺 Las direcciones Lógicas consisten en 2 partes: 
✔ Selector de Segmento 
✔ Desplazamiento dentro del segmento

 🡺 Tabla de Segmentos 
 ✔ Permite mapear la dirección lógica en física. Cada entrada contiene: 
	 ⬥ Base: Dirección física de comienzo del segmento 
	 ⬥ Limit: Longitud del Segmento 
	 
🡺 Segment-table base register (STBR): apunta a la ubicación de la tabla de segmentos. 

🡺 Segment-table length register (STLR) : cantidad de segmentos de un programa

![[Pasted image 20260918115613.png]]

![[Pasted image 20260918115822.png]]

Rompo la continuidad del proceso
Genera problema de fragmentación externa
Quedan huecos que no permiten cargar lo que se necesita cargar
Si mantengo el segmento de codigo para un proceso que ya estaba y llega uno nuevo el nuevo segmento apunta a algo que ya esta cargado, no se duplica el codigo.

## Paginación 

🡺 Memoria Física es dividida lógicamente en pequeños trozos de igual tamaño 🡺 Marcos 

🡺 Memoria Lógica (espacio de direcciones) es dividido en trozos de igual tamaño que los marcos 🡺 Paginas 

🡺 El SO debe mantener una tabla de paginas por cada proceso, donde cada entrada contiene (entre otras) el Marco en la que se coloca cada pagina. 

🡺 La dirección lógica se interpreta como: 
	– un numero de pagina y un desplazamiento dentro de la misma.

![[Pasted image 20260918120037.png]]
Se mira como pagina que son todos del mismo tamaño (espacio lógico del proceso -> conjunto de paginas)
se sube a la ram de a paginas (en divisiones logicas llamadas marcos o frames, el tamaño de un frame es igual al de una pagina).
Fragmentacion interna en la ultima pagina 
Uso de *tabla de paginas*. Guarda para cada pagina la dir del marco donde el kernel la coloco


| pagina           | marco                                |
| ---------------- | ------------------------------------ |
| *nro. de pagina* | *Marco en el que el kernel lo cargo* |
| ...              | ...                                  |

Paginacion - Direcciones Logicas
![[Pasted image 20260918121804.png]]
La direccion fisica en la ram son los birts del marco que saco de la tabla a partir del numero de pagina + los bits de desplazamiento

La dirección lógica tiene bits de numero de pagina + bits de desplazamiento.

>Paginacion tiene fragmentacion interna pero esto es una ventaja contra la fragmentacion externa que genera la Segmentacion

Paginacion no puedo compartir una sola entrada como en Segmentacion es una desventaja porque no se comparte el segmento de codigo se comparte las N paginas (mas complejo pero se puede)


## Segmentación Paginada
🡺 La paginación 
	✔ Transparente al programador 
	✔ Elimina Fragmentación externa. 

🡺 Segmentación 
	✔ Es visible al programador 
	✔ Facilita modularidad, estructuras de datos grandes y da mejor soporte a la compartición y protección 
	
🡺 Segmentación Paginada: Cada segmento es dividido en paginas de tamaño fijo.


Una dirección lógica va a tener el dato de un segmento el dato de una pagina dentro de ese segmento y el desplazamiento

Lo que se sube a RAM es pagina no segmento

Ventaja : 
	Paginación no genera fragmentación externa (al subir las unidades a la RAM), paginación para subir a la ram (solo fragmentación interna en la ultima de cada segmento) 
	Segmentación: en vez de llevar diez entradas que van al mismo lugar comparto un segmento (entre procesos comparto segmento no las 50 paginas del código), segmentación para compartir


---
*Hasta acá primer parcial de promoción multiple choice v o f*
que hace el hw que hace el kernel
