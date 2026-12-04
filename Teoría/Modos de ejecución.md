bit o flag dentro del procesador (CPU) que indica a quien pertenecen las instrucciones que se están ejecutando.
	*Las instrucciones privilegiadas deben ejecutarse en modo **supervisor o kernel .*

- **[[Modo supervisor]]**: Necesitan acceder a estructuras del kernel, o ejecutar código que no es del proceso. 
	 *Ejemplo: el kernel del SO de ejecuta en este modo*.	
- En **[[Modo Usuario]]**, el proceso puede acceder sólo a su espacio de direcciones, es decir, a las direcciones "propias".
	 *Ejemplo: el resto del SO y los programas de usuario se ejecutan en este modo.*

Cuando se arranque el sistema, **arranca** con el **bit** en **modo supervisor**. 
Cada vez que comienza a ejecutarse un **proceso de usuario**, este bit se **DEBE PONER** en **modo usuario** (mediante una Instrucción especial). 
Cuando hay un trap o una [[Interrupción]], el bit de modo se pone en modo Kernel. 
Es la **única forma de pasar a Modo Kernel**
*No es el proceso de usuario quien hace el cambio explicitamente.*

Cuando el proceso de usuario intenta por sí mismo ejecutar instrucciones que pueden causar problemas (las llamadas instrucciones privilegiadas), el HW lo detecta como una operación ilegal y produce un trap al SO.
##### Ejemplo
En WIN2000 el modo núcleo ejecuta los servicios ejecutivos. El modo usuario ejecuta los procesos de usuario. 
- Cuando un programa se bloquea en modo usuario, a lo sumo se escribe un suceso en el registro de sucesos. 
- Si el bloqueo se produce estando en modo supervisor se genera la BSOD (pantalla azul de la muerte)