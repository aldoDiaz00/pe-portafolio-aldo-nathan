# Sesión 10: 

**Modularización y declaración de funciones tradicionales y flecha**

## Ejercicio 1. Cálculo del área de un espacio
function calcularAreaRectangulo(largo: number, ancho: number): number {
  return largo * ancho;
}

// Pruebas con dos espacios diferentes
const areaSala = calcularAreaRectangulo(6, 4.5);
const areaPatio = calcularAreaRectangulo(8, 5);

console.log(`El área de la sala para piso cerámico es de ${areaSala} m².`);
console.log(`El área del patio para piso cerámico es de ${areaPatio} m².`);

## Ejercicio 2. Verificación de números pares
const esNumeroPar = (numero: number): boolean => {
  return numero % 2 === 0;
};

// Pruebas con diferentes números de lista
const numerosPrueba: number[] = [1, 4, 7, 12, 19];

for (const num of numerosPrueba) {
  const esPar = esNumeroPar(num);
  const equipo = esPar ? "par (Equipo Par)" : "impar (Equipo Impar)";
  console.log(`El número de lista ${num} es ${equipo}.`);
}

## Ejercicio 3. Eliminación de código repetido
function mostrarBienvenidaParticipante(nombre: string): void {
  console.log("=== BIENVENIDOS AL EVENTO UNIVERSITARIO ===");
  console.log(`Participante: ${nombre}`);
  console.log("¡Gracias por asistir y acompañarnos hoy!\n");
}

// Llamadas a la función con tres nombres diferentes
mostrarBienvenidaParticipante("Sofía Mejía");
mostrarBienvenidaParticipante("Carlos Hernández");
mostrarBienvenidaParticipante("Valeria Castro");

##4
function crearSaludoPersonalizado(nombre: string): string {
  return `Hola ${nombre}, te damos la más cordial bienvenida a la Universidad de Oriente.`;
}

// Pruebas guardando el retorno en variables
const saludo1: string = crearSaludoPersonalizado("Andrés Flores");
const saludo2: string = crearSaludoPersonalizado("Mariana López");

console.log(saludo1);
console.log(saludo2);

## Ejercicio 5. Función sin valor de retorno
function mostrarInstrucciones(): void {
  console.log("=== AVISO IMPORTANTE: REGISTRO DE DATOS ===");
  console.log("1. Verifique que todos los campos obligatorios estén completos.");
  console.log("2. Ingrese valores numéricos válidos en cantidades y montos.");
  console.log("3. Revise la información antes de confirmar el registro.\n");
}

// Se llama antes de mostrar cualquier otro contenido del programa
mostrarInstrucciones();

console.log("Iniciando módulo de registro...");

## Ejercicio 6. Refactorización del registro de ventas
Retome el programa de registro de ventas desarrollado en la sesión anterior. Organice el
código mediante funciones para reducir su extensión y facilitar su lectura.
El programa deberá conservar su comportamiento original y utilizar funciones separadas
para realizar, como mínimo, las siguientes tareas:
• Mostrar el encabezado del sistema.
• Validar o convertir el precio ingresado.
• Clasificar el tipo de cliente.
• Calcular el total de la venta.
• Mostrar el resumen final.
Analice qué información debe recibir cada función, qué tipo de dato debe retornar y cuáles
funciones solamente mostrarán información
