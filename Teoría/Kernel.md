# Kernel (Núcleo)
Componente del SO que:
- Se encuentra **siempre en memoria principal**.
- Se encarga de la **administración de los recursos del hardware**.

Implementa servicios esenciales:
- Manejo de memoria
- Manejo de la CPU 
- Administración de procesos 
- Comunicación y Concurrencia 
- Gestión de la E/S

Es el único que puede tocar el [[vector de interrupciones]] (en modo kernel).

¿Qué pasa si sucede una [[Excepción]] o [[Interrupción]] en el kernel?
	Pantallazo azul.

