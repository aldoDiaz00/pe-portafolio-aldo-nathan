# Sesión 11

**Parámetros opcionales y valores por defecto en funciones de TypeScript**

## Ejercicio 1. Saludo para estudiantes
function saludarEstudiante(nombre: string, apellido?: string): string {
  const nombreCompleto = apellido ? `${nombre} ${apellido}` : nombre;
  return `¡Hola, ${nombreCompleto}! Bienvenido a la plataforma académica.`;
}

// Prueba con apellido conocido
const saludoConApellido = saludarEstudiante("Diego", "Pineda");
// Prueba solamente con el nombre
const saludoSoloNombre = saludarEstudiante("Lucía");

console.log(saludoConApellido);
console.log(saludoSoloNombre);

## Ejercicio 2. Descuento predeterminado
function calcularPrecioConDescuento(
  precioCompra: number,
  porcentajeDescuento: number = 10
): number {
  const descuento = precioCompra * (porcentajeDescuento / 100);
  return precioCompra - descuento;
}

// Prueba con el descuento predeterminado (10%)
const totalPredeterminado = calcularPrecioConDescuento(40);
console.log(`Total con descuento predeterminado (10%): $${totalPredeterminado.toFixed(2)}`);

// Prueba con un porcentaje distinto (25%)
const totalPromocion = calcularPrecioConDescuento(40, 25);
console.log(`Total con descuento especial (25%): $${totalPromocion.toFixed(2)}`);

## Ejercicio 3. Registro de estudiante
function registrarEstudiante(
  nombre: string,
  carrera: string = "Ingeniería en Desarrollo de Software"
): string {
  return `Estudiante registrado: ${nombre} | Carrera: ${carrera}.`;
}

// Prueba usando la carrera por defecto
console.log(registrarEstudiante("Mateo Rivas"));

// Prueba indicando otra carrera
console.log(registrarEstudiante("Camila Ventura", "Licenciatura en Administración de Empresas"));

## Ejercicio 4. Precio final con impuesto opcional
function calcularPrecioFinal(precioBase: number, porcentajeImpuesto?: number): string {
  const precioFinal =
    porcentajeImpuesto !== undefined
      ? precioBase + precioBase * (porcentajeImpuesto / 100)
      : precioBase;

  return `$${precioFinal.toFixed(2)}`;
}

// Prueba omitiendo el impuesto
console.log(`Precio final sin impuesto adicional: ${calcularPrecioFinal(25)}`);

// Prueba con impuesto (por ejemplo, 13%)
console.log(`Precio final con 13% de impuesto: ${calcularPrecioFinal(25, 13)}`);

## Ejercicio 5. Configuración de una búsqueda
Una aplicación de consulta de cursos muestra normalmente cinco resultados por búsqueda.
Cree una función que reciba el texto que desea buscar y un número máximo de resultados
cuyo valor por defecto sea 5.
La función deberá mostrar un mensaje que indique qué se está buscando y cuántos
resultados pueden presentarse. Compruebe su comportamiento utilizando el límite
predeterminado y proporcionando un límite diferente.

