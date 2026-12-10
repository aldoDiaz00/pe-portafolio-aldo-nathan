# Sesión 12

**Parámetros rest tipados**

## Ejercicio 1. Total de calificaciones acumuladas
function sumarCalificaciones(...calificaciones: number[]): number {
  let total: number = 0;
  for (const nota of calificaciones) {
    total += nota;
  }
  return total;
}

console.log(`Suma con 3 notas: ${sumarCalificaciones(7.5, 8.0, 9.2)}`);
console.log(`Suma con 5 notas: ${sumarCalificaciones(6, 7, 8, 9, 10)}`);
console.log(`Suma sin notas: ${sumarCalificaciones()}`);

## Ejercicio 2. Promedio de notas
function calcularPromedio(...notas: number[]): number {
  if (notas.length === 0) {
    return 0;
  }

  let suma: number = 0;
  for (const nota of notas) {
    suma += nota;
  }

  return suma / notas.length;
}

console.log(`Promedio con 4 notas: ${calcularPromedio(8, 9, 7.5, 8.5).toFixed(2)}`);
console.log(`Promedio con 2 notas: ${calcularPromedio(10, 6).toFixed(2)}`);
console.log(`Promedio sin notas: ${calcularPromedio().toFixed(2)}`);

## Ejercicio 3. Registro de números telefónicos
function registrarTelefonos(nombre: string, ...telefonos: string[]): void {
  console.log(`Estudiante: ${nombre}`);
  if (telefonos.length === 0) {
    console.log("Sin números telefónicos registrados.");
    return;
  }

  for (let i = 0; i < telefonos.length; i++) {
    console.log(`  ${i + 1}. ${telefonos[i]}`);
  }
}

registrarTelefonos("Elena Ramírez", "7123-4567");
registrarTelefonos("Óscar Mendoza", "7234-5678", "6345-6789");
registrarTelefonos("Paola Guzmán", "7345-1122", "6455-3344", "2660-7788");

## Ejercicio 4. Mayor valor registrado
function obtenerMayorVenta(...ventas: number[]): number | undefined {
  if (ventas.length === 0) {
    return undefined;
  }

  let mayor: number = ventas[0];
  for (let i = 1; i < ventas.length; i++) {
    if (ventas[i] > mayor) {
      mayor = ventas[i];
    }
  }

  return mayor;
}

const mayorConVentas = obtenerMayorVenta(45.5, 120, 89.25, 120.5, 30);
console.log(
  mayorConVentas !== undefined
    ? `Mayor venta registrada: ${mayorConVentas.toFixed(2)}`
    : "No se proporcionaron valores de venta para evaluar."
);

const mayorSinVentas = obtenerMayorVenta();
console.log(
  mayorSinVentas !== undefined
    ? `Mayor venta registrada: ${mayorSinVentas.toFixed(2)}`
    : "No se proporcionaron valores de venta para evaluar."
);

## Ejercicio 5. Construcción de un mensaje
function construirMensaje(...fragmentos: string[]): string {
  return fragmentos.join(" ");
}

const mensajeTramite1 = construirMensaje(
  "Su",
  "solicitud",
  "de",
  "constancia",
  "ha",
  "sido",
  "recibida."
);

const mensajeTramite2 = construirMensaje(
  "Recuerde",
  "presentar",
  "su",
  "DUI",
  "en",
  "ventanilla."
);

console.log(mensajeTramite1);
console.log(mensajeTramite2);

## Ejercicio 6. Arreglo directo frente a parámetros rest
Cree dos funciones que sumen números. La primera deberá recibir un arreglo como único
argumento; la segunda deberá recibir los números mediante un parámetro rest. Ejecute
ambas con los mismos valores y compare la forma en que se invocan. Explique, mediante
comentarios en el código, por qué una función se llama con corchetes y la otra con
argumentos separados. Después, investigue cómo el operador de propagación permite
enviar un arreglo existente a la función que utiliza rest
