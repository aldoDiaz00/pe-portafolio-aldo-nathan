# Sesión 19

**Finalizacion de la unidad 2** 

Responde individualmente, sin consultar tus apuntes. Para cada situación, escribe qué concepto usarías y explica brevemente tu elección.

Saludar a un estudiante que pueda dar o no su apellido: Usar parámetros opcionales (apellido?: string), porque si no me pasan el apellido no pasa nada y puedo validar si viene o solo usar el nombre.

Librería con descuento del 10 % por defecto: Usar parámetros con valor por defecto (descuento: number = 10), así si no me indican porcentaje ya toma 10 directo y no tengo que estar validando si viene vacío.

Sumar notas donde la cantidad cambia en cada llamada: Usar parámetros rest (...notas: number[]), porque me deja mandar cero, una o varias notas sueltas y adentro ya me llegan agrupadas como un arreglo.

Función que reciba la operación a realizar sobre un número: Usar callbacks (pasar una función como parámetro), así puedo cambiar la operación que hago con el número sin tener que reescribir toda la función principal.

Función que devuelva el dato conservando su tipo: Usar genéricos (<T>), porque así el tipo de lo que entra se mantiene en lo que sale y TypeScript me avisa si me equivoco, a diferencia de usar any donde se pierde ese control.

Función que cambia una propiedad de un objeto recibido: Sí se ve el cambio afuera, porque los objetos se pasan por referencia (apuntan al mismo espacio en memoria), entonces si modifico una propiedad adentro, el objeto original también cambia.

Sumar los primeros N números llamándose a sí misma: Usar recursividad, poniendo un caso base (como cuando n <= 0 para cortar y devolver 0) y haciendo que en cada llamada n vaya bajando (n - 1) para que no se quede en bucle infinito.
