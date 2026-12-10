# Sesión 13

**Funciones de orden superior y callbacks tipados**

Revisa el material teorico de está sesion, lee, analiza y luego responde ¿Por qué conviene utilizar callbacks en lugar de repetir una función completa para cada operación? 
Conviene utilizar callbacks en lugar de repetir funciones completas porque evitan la duplicación de código al mantener la estructura general en una sola función principal y delegar únicamente la operación específica como argumento; esto facilita el mantenimiento (ya que cualquier ajuste en el flujo base se hace en un solo lugar), aumenta la flexibilidad y reutilización al permitir cambiar reglas o cálculos sin modificar la función principal, y conserva la seguridad de tipos en TypeScript al validar que cada función recibida cumpla con los parámetros y el retorno esperados.
