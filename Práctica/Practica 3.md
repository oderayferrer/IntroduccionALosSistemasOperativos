Ejercicio 0

Repase el objetivo y parámetros principales de los siguientes comandos vistos en el Trabajo Práctico N° 1 y que serán necesarios para resolución de los siguientes ejercicios:
echo, pwd, mkdir, chmod, ls, who, mv, rm, touch, grep, wc
	**`echo`**
		- **Objetivo:** Imprime texto o el valor de variables en la salida estándar (pantalla)
		**Parámetros/Uso:**
		- `echo "Hola mundo"` imprime la cadena 
		- `echo "$var"` imprime el contenido de la variable 
		- Opción `-n`: no agrega el salto de línea al final (útil si después querés leer un dato en la misma línea con `read`).
	 **`pwd` _(Print Working Directory)_**
		- **Objetivo:** Muestra la ruta absoluta del directorio donde estás parado actualmente en la terminal 
		- **Uso:** `pwd` 
	 **`mkdir` _(Make Directory)_**
		- **Objetivo:** Crea uno o más directorios nuevos
		- **Parámetros clave:**
	    - `mkdir nombre_carpeta` 
	    - `-p`: Crea toda la ruta jerárquica de directorios padres si no existen (evita que tire error si la carpeta padre no está creada) 
	**`chmod` _(Change Mode)_**
		- **Objetivo:** Modifica los permisos de acceso de un archivo o directorio (lectura `r=4`, escritura `w=2`, ejecución `x=1` para usuario `u`, grupo `g` y otros `o`) 
		- **Parámetros clave:**
		    - Modo octal: `chmod 755 script.sh` (dueño `rwx`, grupo `r-x`, otros `r-x`) 
		    - Modo simbólico: `chmod +x script.sh` (agrega permiso de ejecución para poder correrlo como `./script.sh`) 
	**`ls` _(List)_**
		- **Objetivo:** Lista los archivos y subdirectorios contenidos en un directorio 
		- **Parámetros clave:**
		    - `-l`: Formato largo (muestra permisos, cantidad de enlaces, dueño, grupo, tamaño en bytes y fecha)
		    - `-a`: Muestra todos los archivos, incluidos los ocultos (los que arrancan con punto `.`) 
		    - `-d`: Muestra el directorio en sí en lugar de listar su contenido adentro.
	**`who`**
		- **Objetivo:** Muestra qué usuarios tienen una sesión activa abierta en el sistema en este momento (con su terminal y hora de conexión) 
		- **Uso:** `who` 
	**`mv` _(Move)_**
		- **Objetivo:** Mueve archivos o directorios de un lugar a otro y/o les cambia el nombre 
		- **Uso:** `mv origen destino` (ej. `mv archivo.txt nuevo_nombre.txt` o `mv archivo.txt /tmp/`)
	**`rm` _(Remove)_**
		- **Objetivo:** Elimina archivos o directorios del sistema de archivos 
		- **Parámetros clave:**
		    - `rm archivo`: Elimina un archivo regular 
		    - `-r` (o `-R`): Recursivo, necesario para borrar directorios con todo su contenido 
		    - `-f`: Forzar borrado (no pide confirmación ni falla si no existe).
	 **`touch`**
		- **Objetivo:** Si el archivo no existe, lo crea completamente vacío (0 bytes); si ya existe, actualiza su fecha y hora de último acceso y modificación sin alterar su contenido 
		- **Uso:** `touch archivo.txt` 
	**`grep`**
		- **Objetivo:** Busca patrones de texto o expresiones regulares dentro de archivos o en la entrada estándar e imprime las líneas coincidentes 
		- **Parámetros clave:**
		    - `-i`: Ignora diferencias entre mayúsculas y minúsculas (_case-insensitive_).
		    - `-v`: Invierte la búsqueda (muestra las líneas que **no** coinciden con el patrón).
		    - `-c`: Cuenta la cantidad de líneas coincidentes en lugar de mostrarlas.
		    - Uso común con pipes: `cat /etc/passwd | grep "/bin/bash"` 
	 **`wc` _(Word Count)_**
		- **Objetivo:** Cuenta líneas, palabras y bytes de un archivo o del texto que le llega por tubería (_pipe_) 
		- **Parámetros clave:**
		    - `-l`: Cuenta la cantidad de líneas (fundamental en scripts para saber cuántos elementos hay: `ls | wc -l`) 
		    - `-w`: Cuenta palabras
		    - `-c`: Cuenta caracteres o tamaño en bytes 

1. ¿Qué es el Shell Scripting? ¿A qué tipos de tareas están orientados los script? ¿Los scripts deben compilarse? ¿Por qué?
	Es la programación de **archivos de texto plano (scripts) que contienen una secuencia de comandos e instrucciones para ser ejecutados por el intérprete de comandos (** **Shell** **)**
	Están orientados principalmente a:
	- **Automatización de tareas administrativas y rutinarias** del sistema operativo (por ejemplo, backups periódicos, rotación y limpieza de logs, creación o modificación masiva de usuarios y permisos) 
	- **Gestión y manipulación de archivos y directorios** (búsqueda, renombrado masivo, filtrado de texto y procesamiento por lotes) 
	- **Control y coordinación de procesos**, encadenando herramientas del sistema y manipulando sus entradas y salidas estándar mediante _pipes_ y redirecciones 
	- **Aplicaciones interactivas por consola** (como menús amigables para usuarios) e incluso interfaces gráficas simples con utilidades como `zenity`
	**NO, los scripts no deben compilarse.**
	- **Razón:** El Shell Scripting es un **lenguaje interpretado**, no compilado
	- A diferencia de los lenguajes compilados (como C), donde el código fuente debe pasar por un compilador (como GCC) para traducirse por completo a código de máquina binario ejecutable, en un script de shell **el intérprete (por ejemplo,** **/bin/bash** **) lee, analiza y ejecuta cada instrucción línea por línea en tiempo de ejecución** 
	- Por este motivo, para correr un script solo se necesita un editor de texto, especificar el intérprete con la línea del _shebang_ (`#!/bin/bash`) y otorgarle permiso de ejecución con `chmod +x` 
	
2. Investigar la funcionalidad de los comandos echo y read.
	a. ¿Cómo se indican los comentarios dentro de un script?
	b. ¿Cómo se declaran y se hace referencia a variables dentro de un script?
	**echo** **:**
		- **Objetivo:** Imprime en la salida estándar (_stdout_, normalmente la pantalla o consola) el texto, cadenas de caracteres o el valor de las variables que se le pasen como argumentos 
		- **Parámetros/opciones útiles:**
		    - `-n`: Suprime el salto de línea automático al final de la impresión (permite que la siguiente salida o lectura quede en el mismo renglón).
		    - `-e`: Habilita la interpretación de secuencias de escape con contrabarra (como `\n` para salto de línea o `\t` para tabulación).
	**read** **:**
		- **Objetivo:** Lee una línea completa desde la entrada estándar (_stdin_, normalmente el teclado o una redirección/pipe) y asigna las palabras ingresadas a una o más variables especificadas
		- **Comportamiento:** Si se le pasa una sola variable (por ejemplo, `read nombre`), almacena todo lo ingresado en esa variable . Si se indican múltiples variables (como `read nombre apellido`), asigna la primera palabra a `nombre` y el resto a `apellido`
		- **Parámetros/opciones útiles:**
		    - `-p "Mensaje:"`: Muestra un mensaje o _prompt_ previo sin necesidad de hacer un `echo` antes.
		    - `-s`: Modo silencioso (no muestra en pantalla los caracteres que el usuario tipea, ideal para contraseñas).

1. Crear dentro del directorio personal del usuario logueado un directorio llamado
practica-shell-script y dentro de él un archivo llamado mostrar.sh cuyo contenido sea el siguiente:

```
#!/bin/bash
# Comentarios acerca de lo que hace el script
# Siempre comento mis scripts, si no lo hago hoy,
# mañana ya no me acuerdo de lo que quise hacer

echo "Introduzca su nombre y apellido:"
read nombre apellido
echo "Fecha y hora actual:"
date
echo "Su apellido y nombre es:"
echo "$apellido $nombre"
echo "Su usuario es: `whoami`"
echo "Su directorio actual es:"
```
a. Asignar al archivo creado los permisos necesarios de manera que pueda ejecutarlo
	`chmod +x mostrar.sh`
b. Ejecutar el archivo creado de la siguiente manera: ./mostrar
c. ¿Qué resultado visualiza?
	![[Pasted image 20261124125249.png]]
d. Las backquotes (` `` `)
entre el comando whoami ilustran el uso de la sustitución de comandos. ¿Qué significa esto?
- En Bash, las comillas invertidas (_backticks_ ` `` `) se usan para la **sustitución de comandos** 
- Le ordenan a la shell: _"ejecutá lo que está acá adentro (_ _whoami_ _), capturá su texto de salida e insertalo exactamente en ese lugar"_
e. Realizar modificaciones al script anteriormente creado de manera de poder mostrar distintos resultados (cuál es su directorio personal, el contenido de un directorio en particular, el espacio libre en disco, etc.). Pida que se introduzcan por teclado (entrada estándar) otros datos.

4. Parametrización: ¿Cómo se acceden a los parámetros enviados al script al momento de su invocación? ¿Qué información contienen las variables $#, $*, $? y $HOME dentro de un script?
	Se accede a través de las llamadas **variables posicionales** o parámetros posicionales 
	- **$0**: Contiene la forma en que fue invocado el script (su nombre o ruta relativa/absoluta, por ejemplo `./mi_script.sh`)
	- **$1** **,** **$2** **,** **$3** **, ...** **$9**: Representan el primer, segundo, tercer argumento, etc., pasados en la línea de comandos 
	- **${10}** **,** **${11}** **, ...**: Si se envían 10 o más argumentos, a partir del décimo es obligatorio encerrar el número entre llaves para que la shell no lo confunda con `$1` seguido del carácter `0`
	_Ejemplo de invocación en terminal:_
	```
	./mi_script.sh reporte.txt /tmp
	
	```
	
	- `$0` vale `./mi_script.sh`
	- `$1` vale `reporte.txt`
	- `$2` vale `/tmp` 
	**¿Qué información contienen las variables especiales?**
	- **$#**:
	    - **Contenido:** Almacena la **cantidad total de argumentos/parámetros** que se le enviaron al script 
	    - **Uso típico en parciales:** Es la variable reina para validar entradas al inicio del código. Por ejemplo, si el ejercicio pide exactamente dos parámetros:
	````
	if [ $# -ne 2 ]; then
	    echo "Error: se requieren 2 parámetros."
	    exit 1
	fi
	``` 
	
	
	````
	- **$***:
	    - **Contenido:** Contiene la **lista completa de todos los argumentos** recibidos en una sola cadena de caracteres (separados por el primer carácter de la variable `IFS`, que por defecto es un espacio en blanco) 
	    - **Uso típico:** Recorrer rápidamente todos los parámetros enviados mediante un bucle `for arg in $*` o imprimirlos en pantalla en un solo mensaje
	- **$?**:
	    - **Contenido:** Almacena el **valor de retorno o código de terminación (** **exit status** **) del último comando, función o script ejecutado**
	    - **Interpretación en Linux:**
	        - **0**: Indica que el comando o script finalizó con **éxito** (sin errores)
	        - **Distinto de** **0** **(1 a 255)**: Indica que se produjo un **código de error** o fallo 
	    - **Uso típico:** Comprobar si una operación previa (como crear un directorio, compilar o ejecutar un comando del sistema) funcionó correctamente antes de continuar
	- **$HOME**:
	    - **Contenido:** Es una **variable de entorno predefinida por el sistema** que contiene la **ruta absoluta del directorio personal del usuario** que está ejecutando el script (por ejemplo, `/home/alumno`) 
	    - **Uso típico:** Referenciar archivos o crear carpetas dentro de la carpeta personal del usuario sin depender del usuario que ejecute el script (ejemplo: `cd "$HOME"` o `mkdir "$HOME/bin"`)

5. ¿Cual es la funcionalidad de comando exit? ¿Qué valores recibe como parámetro y cuál es su significado?
	**Causa la terminación inmediata** de la ejecución del script o programa en curso
	Al ejecutarse, finaliza el proceso actual y **retorna el control al sistema operativo** (o al proceso padre que lo invocó)
	El comando `exit` recibe como parámetro opcional un **número entero (código de salida o** **exit status** **) comprendido entre** **0** **y** **255**
	$$\text{Sintaxis: } \texttt{exit [N]}$$
- **Valor** **0** **:**
	- **Significado:** Indica que el script finalizó de forma **exitosa** y correcta, sin errores 
- **Valores distintos de** **0** **(** **1** **a** **255** **):**
	- **Significado:** Indican que el script terminó debido a un **código de error**, fallo o condición anormal 
	- En los ejercicios de la materia, se suelen usar valores específicos para distinguir qué falló (por ejemplo: `exit 1` para cantidad incorrecta de argumentos, `exit 2` si un archivo no existe, `exit 4` si no es un directorio) 
- **Si se omite el parámetro (se invoca simplemente** **exit** **):**
	- El script termina devolviendo como código de salida el valor de retorno que haya dejado el **último comando ejecutado** antes de salir
#### **¿Cómo se consulta el valor devuelto?**

El proceso que ejecutó el script (por ejemplo, la terminal u otro script) puede consultar en todo momento el valor devuelto imprimiendo la variable especial **$?**

````
./mi_script.sh
echo $?    # Imprime el número devuelto por el exit del script

````

6. El comando expr permite la evaluación de expresiones. Su sintaxis es:
expr arg1 op arg2, donde arg1 y arg2 representan argumentos y op la operación de la expresión. Investigar que tipo de operaciones se pueden utilizar.
	Tipos de Operaciones que soporta **`expr`**
	`expr` puede clasificar sus operaciones en cuatro grandes categorías:
	A. **Operaciones Aritméticas (sobre números enteros)**
		Permite resolver las cuatro operaciones básicas y el cálculo de resto/módulo:
		- **Suma (****+****):** `expr 5 + 3` $\rightarrow$ imprime `8`
		- **Resta (****-****):** `expr 10 - 4` $\rightarrow$ imprime `6`
		- **Multiplicación (****\*****):** `expr 5 \* 3` $\rightarrow$ imprime `15` _(Nota fundamental: el asterisco_ _*_ _debe escaparse con_ _\*_ _o escribirse entre comillas_ _"*"_ _porque en la consola el carácter_ _*_ _es un comodín comodín que expande los nombres de archivos de la carpeta actual)_.
		- **División entera (****/****):** `expr 20 / 4` $\rightarrow$ imprime `5` (trunca la parte decimal).
		- **Resto o Módulo (****%****):** `expr 10 % 3` $\rightarrow$ imprime `1`
	B. **Operaciones de Comparación o Relacionales**
		Compara dos argumentos (sean enteros o cadenas) y retorna:
		- **1** si la condición es verdadera (_true_).
		- **0** si la condición es falsa (_false_).
		- Operadores:
		    - Igualdad: `=` (ej. `expr 5 = 5` devuelve `1`)
		    - Desigualdad: `!=` (ej. `expr 5 != 3` devuelve `1`)
		    - Menor: `\&lt;` (debe escaparse)
		    - Menor o igual: `\&lt;=`
		    - Mayor: `\&gt;` (debe escaparse)
		    - Mayor o igual: `\&gt;=`
	C. **Operaciones Lógicas / Booleanas**
		- **expr arg1 \| arg2** **(OR):** Retorna `arg1` si no es nulo ni `0`; en caso contrario, retorna `arg2`.
		- **expr arg1 \& arg2** **(AND):** Retorna `arg1` si ambos argumentos no son nulos ni `0`; en caso contrario, retorna `0`.
	D. **Operaciones sobre Cadenas de Caracteres (_Strings_)**
		Permite manipular texto y expresiones regulares:
		- **expr length cadena** **:** Retorna la longitud en caracteres de la cadena (ej. `expr length "hola"` devuelve `4`).
		- **expr substr cadena posicion longitud** **:** Extrae una subcadena a partir de una posición inicial (1-indexed).
		- **expr index cadena caracteres** **:** Devuelve la primera posición donde aparece cualquiera de los caracteres buscados.
		- **expr cadena : patron** **:** Evalúa si la cadena coincide con una expresión regular dada por el patrón.
 **Las 3 Reglas de Oro de `expr` para Exámenes y Scripts**
	1. **Espacios obligatorios entre tokens:** `expr` recibe cada elemento como un argumento separado en la línea de órdenes 
	- `expr 5 + 3` ✅ (Correcto: son 3 argumentos).
	- `expr 5+3` ❌ (Error: lo toma como una sola cadena de texto e imprime literalmente `5+3`).
	1. **Escapar caracteres especiales de la Shell:** Caracteres como `*`, `&lt;`, `&gt;`, `&amp;` y `|` tienen un significado propio para Bash. Siempre deben ir escapados con barra invertida (`\*`, `\&lt;`, `\&gt;`) o entre comillas dobles (`"*"`, `"&lt;"`).
	2. **Uso moderno en scripts de Bash:** Si bien la cátedra enseña `expr`, para operaciones aritméticas dentro de un script de Bash se suele preferir la sintaxis más limpia **$(( num1 + num2 ))**, que no requiere escapar el asterisco y evita crear un proceso externo.


7. El comando test expresion permite evaluar expresiones y generar un valor de retorno, true o false. Este comando puede ser reemplazado por el uso de corchetes de la siguiente manera [ expresión ]. Investigar qué tipo de expresiones pueden ser usadas con el comando test. Tenga en cuenta operaciones para: evaluación de archivos, evaluación de cadenas de caracteres y evaluaciones numéricas.

El comando **`test`** (o su equivalente sintáctico mediante corchetes **`[ expresión ]`**) evalúa una condición lógica y genera un código de retorno (_exit status_, accesible vía `$?`):

- Devuelve **`0` (True)** si la condición se cumple.
- Devuelve **`1` (False)** si la condición no se cumple.

> **Regla de oro de sintaxis:** El corchete de apertura `[` es en realidad un comando/built-in de la shell y `]` es su argumento de cierre. Por eso, **siempre debe existir un espacio en blanco** separando los corchetes del contenido:  
> `[ $edad -gt 18 ]` ✅  
> `[$edad -gt 18]` ❌ _(Error: comando no encontrado)_

---

##### 1. Evaluación de Archivos y Directorios

Permite comprobar la existencia, el tipo de objeto en el FileSystem y los permisos de acceso del usuario que ejecuta el script:

|Operador|Significado / Condición Verdadera|
|:--|:--|
|**`-e archivo`**|El archivo o directorio **existe** (independientemente de qué sea).|
|**`-f archivo`**|Existe y es un **archivo regular** (no es un directorio, socket o dispositivo).|
|**`-d archivo`**|Existe y es un **directorio**.|
|**`-s archivo`**|Existe y su tamaño es **mayor a cero bytes** (no está vacío).|
|**`-r archivo`**|Existe y tiene permisos de **lectura** (_read_).|
|**`-w archivo`**|Existe y tiene permisos de **escritura** (_write_).|
|**`-x archivo`**|Existe y tiene permisos de **ejecución** (_execute_).|
|**`-L archivo`** (o `-h`)|Existe y es un **enlace simbólico** (_soft link_).|

_Ejemplo clásico de parcial:_

```
if [ -d "$1" ]; then
    echo "Es una carpeta válida."
elif [ -f "$1" ] && [ -r "$1" ]; then
    echo "Es un archivo regular con permiso de lectura."
fi
```

---

##### 2. Evaluación de Cadenas de Caracteres (_Strings_)

Permite comparar textos y verificar si las variables están inicializadas o vacías:

| Operador                 | Significado / Condición Verdadera                                    |
| :----------------------- | :------------------------------------------------------------------- |
| **`cadena1 = cadena2`**  | Ambas cadenas son **iguales** (también se admite `==` en Bash).      |
| **`cadena1 != cadena2`** | Ambas cadenas son **distintas**.                                     |
| **`-z cadena`**          | La longitud de la cadena es **cero** (está vacía o no inicializada). |
| **`-n cadena`**          | La longitud de la cadena es **mayor a cero** (no está vacía).        |

_Ejemplo:_

```
# Siempre usar comillas dobles en variables para evitar errores con espacios o nulos
if [ "$nombre" = "root" ]; then
    echo "Acceso concedido al administrador."
fi

if [ -z "$1" ]; then
    echo "El parámetro está vacío."
fi
```

---

##### 3. Evaluaciones Numéricas (Enteros)

Bash no utiliza `>`, `<`, `=` para comparar números dentro de `test` o `[ ... ]` (ya que esos símbolos son para cadenas o redirecciones). Utiliza **mnemónicos**:

| Operador  | Mnemónico en inglés | Significado        |
| :-------- | :------------------ | :----------------- |
| **`-eq`** | _Equal_             | Igual a            |
| **`-ne`** | _Not Equal_         | Distinto de        |
| **`-gt`** | _Greater Than_      | Mayor que          |
| **`-ge`** | _Greater or Equal_  | Mayor o igual que  |
| **`-lt`** | _Less Than_         | Menor que          |
| **`-le`** | _Less or Equal_     | Menor o igual que  |

_Ejemplo de validación de cantidad de parámetros:_

```
if [ $# -lt 2 ]; then
    echo "Error: se requieren al menos 2 argumentos."
    exit 1
fi
```

---

##### 4. Operadores Lógicos (Combinación de condiciones)

- **Negación (`!`):** Invierte el resultado lógico (`[ ! -f "$archivo" ]` es verdadero si el archivo **no** existe o no es regular).
- **AND lógico:**
    - Con corchetes separados (recomendado): `[ $a -gt 0 ] && [ $a -lt 10 ]`
    - Dentro de `test` tradicional: `test $a -gt 0 -a $a -lt 10`
- **OR lógico:**
    - Con corchetes separados (recomendado): `[ "$op" = "si" ] || [ "$op" = "SI" ]` 
    - Dentro de `test` tradicional: `test "$op" = "si" -o "$op" = "SI"`

---
8. Estructuras de control. Investigue la sintaxis de las siguientes estructuras de control incluidas en shell scripting:
➢ if
➢ case
➢ while
➢ for
➢ select

Las estructuras de control permiten alterar el flujo secuencial de ejecución de un script en Bash mediante decisiones, selecciones múltiples, iteraciones y menús interactivos

---

##### **1. `if` (Bifurcación Condicional) **

Permite ejecutar un bloque de comandos u otro dependiendo de si una condición (o comando) devuelve éxito (`0`) o fallo 
#### **Sintaxis general:**

```
if [ condicion1 ]; then
    # Bloque si condicion1 es verdadera (exit status 0)
elif [ condicion2 ]; then
    # Bloque alternativo si condicion2 es verdadera
else
    # Bloque por defecto si ninguna condición previa se cumplió
fi

```

#### **Ejemplo práctico:**

```
if [ "$USER" == "root" ]; then
    echo "Superusuario conectado"
else
    echo "Usuario común: $USER"
fi

```

---

##### **2. `case` (Selección Múltiple) 

Evalúa el valor de una variable contra distintos patrones o cadenas literales. Es ideal para procesar opciones de menú o selectores de operaciones sin encadenar muchos `if/elif`.

#### **Sintaxis general:**

```
case $variable in
    "patron1")
        # Bloque para patron1
        ;;
    "patron2" | "patron3")
        # Bloque si coincide con patron2 o patron3
        ;;
    *)
        # Bloque por defecto si no coincide con ningún patrón anterior
        ;;
esac

```

_(Nota obligatoria: cada bloque de opciones debe finalizar con doble punto y coma_ _;;_ _, y la estructura se cierra invirtiendo la palabra:_ _esac_ _)_ 

#### **Ejemplo práctico:**

```
case $opcion in
    "Nuevo")
        echo "Seleccionado: Nuevo"
        ;;
    "Salir")
        exit 0
        ;;
    *)
        echo "Opción no reconocida"
        ;;
esac

```

---

##### **3. `while` (Bucle Condicional)

Repite la ejecución de un bloque de comandos **mientras la condición evaluada sea verdadera** (código de retorno `0`) .

#### **Sintaxis general :**

```
while [ condicion ]; do
    # Bloque de comandos que se repite mientras la condición sea verdadera
done

```

#### **Ejemplo práctico:**

```
n=0
while [ $n -lt 5 ]; do
    echo "Iteración: $n"
    let n++
done

```

_(Existe también la variante_ **until [ condicion ]** _, que funciona a la inversa: repite el bloque_ **mientras la condición sea FALSA** _y se detiene apenas pasa a ser verdadera)_.

---

##### **4. `for` (Bucle de Iteración) **

Bash ofrece dos modalidades principales para los bucles `for`

#### **A. Por lista de valores / colecciones (`foreach`) :**

Itera sobre una secuencia explícita de elementos, archivos o salidas de comandos

```
for variable in valor1 valor2 valor3 ... valorN; do
    # Bloque de instrucciones donde se usa $variable
done

```

_Ejemplo clásico de parcial (iterar sobre archivos o parámetros):_ 

```
for archivo in $(ls); do
    echo "Archivo encontrado: $archivo"
done

```

#### **B. Estilo C (_C-style_ / contador numérico) :**

Utiliza doble paréntesis para manejar un índice, condición de corte e incremento aritmético

```
for (( i=0; i &lt; 10; i++ )); do
    echo "Valor de i: $i"
done

```

---

##### **5. `select` (Generador de Menús de Opciones) **

Es una estructura propia de Bash diseñada específicamente para crear **menús interactivos en consola** de forma automática . Imprime en pantalla una lista numerada con los valores pasados, muestra un prompt (por defecto `#?`), lee el número ingresado por el usuario y asigna la opción elegida a la variable indicada

#### **Sintaxis general:**

```
select variable in opcion1 opcion2 opcion3 ...; do
    # En $variable queda almacenado el texto de la opción elegida
    # Comúnmente se combina con un 'case $variable' adentro
done

```

#### **Ejemplo canónico:**

```
select accion in "Crear archivo" "Listar directorio" "Salir"; do
    case "$accion" in
        "Crear archivo")
            touch nuevo.txt
            ;;
        "Listar directorio")
            ls -l
            ;;
        "Salir")
            echo "Saliendo del programa..."
            break
            ;;
        *)
            echo "Opción inválida"
            ;;
    esac
done
```

9. ¿Qué acciones realizan las sentencias break y continue dentro de un bucle? ¿Qué parámetros reciben?

En Shell Scripting, las sentencias **break** y **continue** se utilizan dentro de los bucles de iteración (`for`, `while`, `until` o `select`) para alterar el flujo normal de repetición 

---

1. ¿Qué acción realiza la sentencia `break`?

- **Acción:** **Interrumpe y corta inmediatamente la ejecución del bucle**, transfiriendo el control del programa a la primera instrucción que se encuentre después del cierre del ciclo (`done`) 
- **Uso típico:** Detener una búsqueda tan pronto como se encuentra el elemento deseado 

---

2. ¿Qué acción realiza la sentencia `continue`?

- **Acción:** **Omite el resto de las instrucciones de la iteración actual y salta directamente a la siguiente iteración del ciclo**, volviendo a evaluar la condición de control (en `while`/`until`) o tomando el siguiente elemento de la lista (en `for`) 
- **Uso típico:** Saltar elementos que no cumplen una condición (por ejemplo, si no es un archivo regular o no tiene permisos de lectura) sin cortar el bucle por completo.

---

3. ¿Qué parámetros reciben?

Ambas sentencias aceptan de forma opcional un **parámetro numérico entero** **n** **(con** $n \ge 1$**)**: $$\texttt{break [n]} \qquad\qquad \texttt{continue [n]}$$

- **Si se omite el parámetro (o se pasa** **1****):**
    - Afecta únicamente al **bucle actual e inmediato** que contiene la sentencia 
- **Si se especifica un valor** $n > 1$**:**
    - **break n**: Corta y sale de $n$ **niveles de bucles anidados** hacia afuera 
    - **continue n**: Salta al inicio de la siguiente iteración del **enésimo bucle contenedor** 

---

💻 Ejemplo Canónico de la Cátedra (Slide de Teoría)

````
#!/bin/bash
i=0
while true; do
    let i++
    if [ $i -eq 6 ]; then
        break       # Corta el bucle por completo cuando i llega a 6
    elif [ $i -eq 3 ]; then
        continue    # Salta la iteración cuando i es 3 (no imprime el 3)
    fi
    echo $i
done
``` 
**Salida de este script:**
Imprime: `1`, `2`, `4`, `5` (el `3` lo saltea por el `continue`, y al llegar a `6` se termina el programa por el `break`) 

---
````


10. ¿Qué tipo de variables existen? ¿Es shell script fuertemente tipado? ¿Se pueden definir arreglos? ¿Cómo?
En Shell Scripting las variables se clasifican principalmente en tres categorías según su origen y alcance:
- **Variables de Usuario (o locales):** Son aquellas creadas y manipuladas por el propio programador dentro del script o sesión actual (por ejemplo: `nombre="Juan"`, `contador=0`). Su alcance está limitado al proceso del script donde fueron declaradas, a menos que se exporten.
- **Variables de Entorno (o del Sistema):** Son variables predefinidas por el sistema operativo que configuran el entorno de trabajo y son heredadas por los procesos hijos creados a partir de la shell. Suelen escribirse en mayúsculas (por ejemplo: `$HOME`, `$USER`, `$PATH`, `$PWD`, `$SHELL`).
- **Variables Especiales (o automáticas del Shell):** Variables de solo lectura mantenidas por el intérprete que reflejan el estado de ejecución y los argumentos pasados (por ejemplo: `$#` cantidad de parámetros, `$*` o `$@` lista de parámetros, `$?` código de retorno del último comando, `$$` PID del proceso actual, `$0` nombre de invocación del script).

**NO, Shell Script NO es fuertemente tipado.**
- Posee un **tipado dinámico y débil** (o carencia de tipos de datos formales).
- Para Bash, **todo valor asignado a una variable se trata internamente como una cadena de caracteres (** **string** **)**.
- El intérprete solo trata a una variable como un número entero cuando se la utiliza dentro de un contexto aritmético explícito (por ejemplo, con `expr`, `$(( ... ))` o `let`) o en operadores de comparación numérica (`-gt`, `-eq`, etc.).
**SÍ, Bash permite definir arreglos unidimensionales (vectores).**
No es necesario declarar su tamaño previamente. Se pueden definir y manipular de las siguientes formas:
##### **A. Inicialización explícita con paréntesis:**
Se escriben los elementos separados por espacios:

```
nombres=("Carlos" "Ana" "Pedro" "Maria")
numeros=(10 20 30 40 50)

```

##### **B. Asignación directa por índice:**

Los índices son enteros y comienzan en `0`:

```
mi_arreglo[0]="Primer elemento"
mi_arreglo[1]="Segundo elemento"
mi_arreglo[5]="Sexto elemento"

```
##### **C. Operaciones fundamentales con arreglos (¡clave de parcial!):**

- **Acceder a un elemento puntual:** `${mi_arreglo[indice]}` _(Siempre entre llaves; por ejemplo,_ _echo ${nombres[0]}_ _imprime_ _Carlos_ _)._
- **Acceder a TODOS los elementos:** `${mi_arreglo[*]}` o `${mi_arreglo[@]}` _(Por ejemplo:_ _echo ${nombres[*]}_ _)._
- **Obtener la CANTIDAD total de elementos (longitud del arreglo):** `${#mi_arreglo[*]}` o `${#mi_arreglo[@]}` _(Lleva un_ _#_ _adelante del nombre; por ejemplo,_ _echo ${#nombres[*]}_ _devuelve_ _4_ _)._
- **Obtener la longitud en caracteres de un elemento específico:** `${#mi_arreglo[indice]}` _(Por ejemplo,_ _${#nombres[0]}_ _devuelve_ _6_ _, que son las letras de "Carlos")._
- **Eliminar un elemento o todo el arreglo:** `unset mi_arreglo[1]` _(borra el elemento en la posición 1)_ `unset mi_arreglo` _(elimina el arreglo completo)_.

11. ¿Pueden definirse funciones dentro de un script? ¿Cómo? ¿Cómo se maneja el pasaje de parámetros de una función a la otra?
**SÍ,  se pueden definir funciones en Shell Scripting**  Su objetivo principal es **modularizar el código** , evitar la repetición de instrucciones y estructurar scripts complejos en bloques lógicos reutilizables

En Bash existen **dos formas válidas** para declarar una función:
1. **Forma clásica (estilo C / POSIX):**

````
nombre_funcion() {
    # Bloque de comandos
}


````

1. **Utilizando la palabra reservada** **function** **:**

````
function nombre_funcion {
    # Bloque de comandos
}



````

> **Regla de oro de ejecución:** En Bash, **la función siempre debe declararse antes de ser invocada en el flujo del archivo**. Cuando se la llama, se escribe simplemente su nombre (sin paréntesis) seguido de sus argumentos si los tuviera: `nombre_funcion arg1 arg2`

El pasaje de parámetros en las funciones de Bash tiene un comportamiento particular y muy evaluado en los parcialesL

- **Parámetros posicionales locales:** Al invocar una función pasándole valores (ejemplo: `mi_funcion "hola" 42`), la función **recibe esos argumentos en sus propias variables posicionales** **$1** **,** **$2** **,** **$3** **, ...**
- **Enmascaramiento de los parámetros del script:** Dentro del cuerpo de la función, `$1` y `$2` representan **los parámetros pasados a la función**, no los parámetros globales con los que se ejecutó el script original desde la terminal.
- **Otras variables de argumentos dentro de la función:**
    - `$#`: Cantidad de parámetros pasados a esa función en particular.
    - `$*` y `$@`: Todos los parámetros pasados a la función
#### Valores de retorno y alcance (_Scope_) de variables (Claves de Parcial)
- **Sentencia** **return** **:**
- Se utiliza dentro de las funciones para devolver un **código de estado numérico entre** **0** **y** **255** 
- El llamador puede consultar este valor inmediatamente después de invocar la función leyendo la variable **$?** 
- _(No se usa_ _return_ _para devolver texto o estructuras; si una función necesita devolver un texto o una lista, suele imprimirlo con_ _echo_ _para que el llamador lo capture mediante sustitución de comandos:_ _res=$(mi_funcion)_ _)._
- **Alcance de las variables:**
- Por defecto en Bash, **todas las variables creadas dentro de una función son GLOBALES** y visibles en el resto del script
- Para que una variable sea estrictamente privada/local a la función y no sobreescriba variables externas con el mismo nombre, se debe declarar explícitamente con la palabra reservada **local** (ejemplo: `local contador=0`)
#### Ejemplo Integrador de la Cátedra (Slide Teórica)
````
#!/bin/bash

# Definición de la función
mayor() {
    echo "Se van a comparar los valores: $*"
    if [ $1 -gt $2 ]; then
        echo "$1 es el mayor"
        return 1
    fi
    echo "$2 es el mayor"
    return 0
}

# Invocación pasando parámetros
mayor 5 6

# Consulta del valor de retorno retornado por la función
echo "Exit status de la función: $?"

````

12. Evaluación de expresiones.
a. Realizar un script que le solicite al usuario 2 números, los lea de la entrada Standard e imprima la multiplicación, suma, resta y cual es el mayor de los números leídos.
b. Modificar el script creado en el inciso anterior para que los números sean recibidos como parámetros. El script debe controlar que los dos parámetros sean enviados.
c. Realizar una calculadora que ejecute las 4 operaciones básicas: +, - ,*, %. Esta calculadora debe funcionar recibiendo la operación y los números como parámetros

15- El comando cut nos permite procesar las líneas de la entrada que reciba (archivo,
entrada estándar, resultado de otro comando, etc) y cortar columnas o campos,
siendo posible indicar cuál es el delimitador de las mismas. Investigue los
parámetros que puede recibir este comando y cite ejemplos de uso.

Es un comando de filtrado que procesa texto linea por linea. Su objetivo es extraer columnas, campos o secciones de caracteres de cada linea de un archivo o del flujo que le llega por entrada estandar a traves de un pipe |

#### ** Parámetros y opciones principales de `cut`**

| Parámetro        | Significado               | Función / Comportamiento                                                                                                                                         |
| ---------------- | ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **-d 'DELIM'**   | _Delimiter_ (Delimitador) | Especifica el carácter que separa los campos (por defecto es el carácter tabulador `\t`) [cite: 4, 11].                                                          |
| **-f LISTA**     | _Fields_ (Campos)         | Selecciona los números de campo/columna que queremos mostrar [cite: 4, 11]. Se pueden pedir varios separados por coma (ej. `-f 1,3`) o por rango (ej. `-f 1-3`). |
| **-c LISTA**     | _Characters_ (Caracteres) | Corta por **posición fija de caracteres** en vez de por delimitador (ej. `-c 1-10` corta del 1° al 10° carácter) [cite: 13].                                     |
| **-s**           | _Only delimited_          | Si una línea **no contiene** el delimitador especificado con `-d`, no la imprime (la suprime).                                                                   |
| **--complement** | Complemento               | Invierte la selección: muestra todo **excepto** los campos o caracteres especificados.                                                                           |

---

#### **Ejemplo A: Extraer la primera columna de un archivo delimitado por `:`**
En GNU/Linux, el archivo `/etc/passwd` almacena la lista de usuarios separando sus atributos con dos puntos (`:`)
`cut -d: -f1 /etc/passwd`
Corta cada línea usando `:` como separador y muestra únicamente el **campo 1** (el nombre de usuario)

#### **Ejemplo B: Seleccionar múltiples campos no consecutivos [cite: 11]**

Si queremos ver el nombre de usuario (campo 1) y su directorio personal (_home_, campo 6):

```
cut -d: -f1,6 /etc/passwd

```

- **Resultado:** Imprime líneas con el formato `usuario:/home/usuario`.

#### **Ejemplo C: Usar `cut` encadenado con un _pipe_ (`|`)**
En la teoría y autoevaluaciones aparece seguido este patrón para procesar la salida de otros comandos
```
cat /etc/passwd | grep "/bin/bash" | cut -d: -f1

```

- **Qué hace:** Filtra solo los usuarios que tienen la shell `/bin/bash` y luego con `cut` se queda únicamente con el nombre de usuario

#### **Ejemplo D: Cortar por rango de caracteres fijos (`-c`) **

Si querés ver solo los permisos de los archivos que lista `ls -l`:
```
ls -l | cut -c 1-10

```

- **Qué hace:** Se queda estrictamente con los primeros 10 caracteres de cada línea (que corresponden al tipo de archivo y los permisos `rwx`)


#### **Ejemplo E: Delimitador con espacio en blanco (`-d ' '`) [cite: 13, 14]**

Cuando procesamos la salida de comandos como `wc -c archivo` (que devuelve tamanio nombre separados por un espacio)

```
wc -c archivo.txt | cut -d' ' -f1

```

- **Qué hace:** Divide por espacios y toma la columna 1, quedándose solo con el número de bytes 

17. Escribir un script que al ejecutarse imprima en pantalla los nombre de los archivos que se encuentran en el directorio actual, intercambiando minúsculas por mayúsculas, además de eliminar la letra a (mayúscula o minúscula). Por ejemplo, si en el directorio actual están los siguientes archivos:

➢ IsO

➢ pepE

➢ Maria

y ejecutó: ./ejercicio17 , se obtendrá como resultado:

➢ iSo

➢ PEPe

➢ mRI

Ayuda: Investigar el comando tr

El comando tr (translate) traduce, elimina o comprime caracteres leídos de la entrada estándar y escribe el resultado en la salida estándar. No recibe archivos como parámetro, por lo que se usa con redirección (tr ... < archivo) o con pipes (comando | tr ...).

Sintaxis: tr [opciones] conjunto1 [conjunto2]

Sin opciones, reemplaza cada carácter de conjunto1 por el carácter correspondiente de conjunto2. Ejemplo: echo "hola" | tr 'a-z' 'A-Z' → HOLA.

-d: elimina los caracteres del conjunto. Ejemplo: echo "banana" | tr -d 'a' → bnn.

-s: comprime repeticiones consecutivas de un carácter en una sola. Ejemplo: echo "aaabbb" | tr -s 'ab' → ab.

-c: usa el complemento del conjunto (todo lo que no está en él). Ejemplo: echo "abc123" | tr -cd '0-9' → 123.

  

Los conjuntos aceptan rangos (a-z) y clases como [:lower:], [:upper:] y [:digit:].


### **Resumen para tener en mente:**

| Sintaxis                    | Nombre               | ¿Para qué sirve?                                                        | Ejemplo práctico                  |
| --------------------------- | -------------------- | ----------------------------------------------------------------------- | --------------------------------- |
| **" $var "** [cite: 33]     | Comillas dobles      | Lee el valor de la variable y protege los espacios [cite: 33].          | `[ -f "$archivo" ]` [cite: 9, 33] |
| **' $var '** [cite: 33]     | Comillas simples     | Texto 100% literal (no expande la variable) [cite: 33].                 | `grep '^[a-z]'` [cite: 33]        |
| **$(( a + b ))** [cite: 45] | Doble paréntesis     | Resuelve operaciones aritméticas (suma, resta, mult, resto) [cite: 45]. | `i=$((i + 1))` [cite: 45]         |
| **$( comando )** [cite: 34] | Reemplazo de comando | Ejecuta un comando y captura lo que imprime [cite: 34].                 | `res=$(ls -l)` [cite: 34]         |

### **La regla de oro del numeral `#`:**

- **Con** **#** **(** **${#num[@]}** **):** Se usa **SOLO** cuando querés saber cuántos elementos hay (por ejemplo para el tamaño o longitud).
- **Sin** **#** **(** **"${num[@]}"** **):** Se usa para **recorrer los números** de adentro (`10, 3, 5, 7...`).

Si en el script tenés: `vector1=(10 20 30 40 50)`

|Sintaxis|Significado|Resultado con ese ejemplo|¿Para qué se usa?|
|---|---|---|---|
|**${vector1}** [cite: 29]|Elemento en el índice 0 [cite: 29]|`10` [cite: 29]|Leer una posición fija [cite: 29].|
|**${vector1[i]}** [cite: 29]|Elemento en la posición `i`|`vector1[i]`|Recorrer con un índice numérico.|
|**${vector1[@]}** [cite: 29]|**Todos los elementos** [cite: 29]|`10 20 30 40 50` [cite: 29]|En bucles `for n in "${vector1[@]}"`.|
|**${#vector1[@]}** [cite: 29, 47]|**Cantidad total de elementos** [cite: 29, 47]|**5** [cite: 29, 47]|Para saber el tamaño o validar si está vacío (`[ ${#vector1[@]} -eq 0 ]`) [cite: 29].|
|**${#vector1}**|Cantidad de caracteres del elemento 0|`2` _(porque "10" tiene 2 letras)_|Medir el largo de una cadena en particular.|

---

En resumen:

- **${vector1[@]}** $\rightarrow$ _"Dame_ **todos los valores** _que hay adentro del vector1"_ [cite: 29].
- **${#vector1[@]}** $\rightarrow$ _"Contame_ **cuántos elementos** _hay en total en el vector1"_ [cite: 29, 47].


1. ¿Qué es `-d`? $\rightarrow$ El **D**elimitador (_Delimiter_)

Es el caracter que separa una columna de la siguiente [cite: 117].

- Por defecto, `cut` asume que el separador es un tabulador.
- Si tu archivo separa las cosas con dos puntos (`:`), con comas (`,`) o con espacios (`" "`), usás `-d` para indicárselo [cite: 27, 51]:
    - **-d:** $\rightarrow$ El separador de columnas son los dos puntos `:` [cite: 23, 27].
    - **-d,** $\rightarrow$ El separador es la coma `,` [cite: 27].
    - **-d" "** $\rightarrow$ El separador es un espacio en blanco [cite: 49, 51].

---

2. ¿Qué es `-f`? $\rightarrow$ El campo o columna (_Field_)

Viene de la palabra en inglés **Field** (campo o columna) [cite: 117]. Le indica a `cut` **con qué columna te querés quedar** [cite: 23, 117]:

- **-f1**: Se queda únicamente con la **Columna 1** [cite: 23].
- **-f2**: Se queda únicamente con la **Columna 2** [cite: 51].
- **-f4**: Se queda únicamente con la **Columna 4** [cite: 51].
- **-f1,6**: Se queda con las **Columnas 1 y 6** al mismo tiempo [cite: 104].

---

3. Ejemplo visual con `/etc/passwd`

En Linux, cada línea de `/etc/passwd` guarda la información de un usuario separada por `:` [cite: 47, 98]:

```
oderay:x:1000:1000:Usuario Alumno:/home/oderay:/bin/bash
```

Si le aplicamos `cut -d: ...`:

| Campo         | Opción   | Valor que extrae | Significado                             |
| ------------- | -------- | ---------------- | --------------------------------------- |
| **Columna 1** | **-f1**  | `oderay`         | Nombre de usuario                       |
| **Columna 2** | **-f2**  | `x`              | Clave cifrada (o marca de shadow)       |
| **Columna 3** | **-f3**  | `1000`           | UID (Identificador de usuario).         |
| **Columna 4** | **-f4**  | `1000`           | GID (Identificador de grupo principal). |
| **Columna 5** | **-f5**  | `Usuario Alumno` | Comentario / Nombre real.               |
| **Columna 6** | **-f6**  | `/home/oderay`   | Directorio personal (_home_)            |
| **Columna 7** | **-f7**  | `/bin/bash`      | Shell predeterminado del usuario        |

---

¿Cómo se lee en la práctica?

1. **cut -d: -f1 /etc/passwd** 👉 _"Cortá el archivo usando los dos puntos_ _:_ _como delimitador y mostrame solo la_ **columna 1** _(los nombres de usuario)"_ 
2. **cut -d: -f1,6 /etc/passwd** 👉 _"Cortá por los_ _:_ _y mostrame la_ **columna 1 y la 6** _(el usuario y su carpeta personal /home)"_
3. En el Ejercicio 24 que vimos recién: `grep '^users:' /etc/group | cut -d: -f4` En `/etc/group`, la línea del grupo es `users:x:100:maria,pepe,juan`. Al hacer **-d:** y pedir **-f4**, extrae directamente la 4ta columna: `maria,pepe,juan`.

 
 `-lt` $\rightarrow$ Menor que (_Less Than_)

Es el operador relacional de comparación numérica de Bash. Viene del inglés **L**_ess_ **T**_han_
- **-lt** $\rightarrow$ Menor que (`<`) 
- _(Otros relacionados:_ _-gt_ _para mayor que,_ _-le_ _para menor o igual,_ _-ge_ _para mayor o igual,_ _-eq_ _para igual,_ _-ne_ _para distinto)_ 