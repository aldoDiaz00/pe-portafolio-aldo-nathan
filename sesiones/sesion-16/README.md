# Sesión 16
**Paso de parámetros por valor y por referencia**

## Ejercicio 1. ¿Cambió realmente el precio?
function duplicarPrecio(precio: number): void {
  precio = precio * 2;
  console.log(`Valor dentro de la función: ${precio}`);
}

let precioOriginal: number = 15;

console.log(`Antes de llamar a la función: ${precioOriginal}`);
duplicarPrecio(precioOriginal);
console.log(`Después de llamar a la función: ${precioOriginal}`);

## Ejercicio 2. Lista de estudiantes presentes
const presentes: string[] = ["Ana", "Carlos", "Mario"];

function agregarEstudiante(lista: string[], nuevoEstudiante: string): void {
  lista.push(nuevoEstudiante);
}

console.log(`Cantidad antes (${presentes.length}): ${presentes.join(", ")}`);
agregarEstudiante(presentes, "Lucía");
console.log(`Cantidad después (${presentes.length}): ${presentes.join(", ")}`);

## Ejercicio 3- 4- 6
No se realizaran

## Ejercicio 5. Función segura vs. función con efecto secundario

function aumentarPreciosEnSitio(precios: number[], aumento: number = 0.25): void {
  for (let i = 0; i < precios.length; i++) {
    precios[i] = precios[i] + aumento;
  }
}


function obtenerPreciosAumentados(precios: number[], aumento: number = 0.25): number[] {
  return [...precios].map((precio) => precio + aumento);
}

const preciosBase: number[] = [10, 20.5, 35];

const preciosNuevos = obtenerPreciosAumentados(preciosBase);
console.log(`Original tras Alternativa B: ${preciosBase.join(", ")}`);
console.log(`Nuevo arreglo tras Alternativa B: ${preciosNuevos.join(", ")}`);




