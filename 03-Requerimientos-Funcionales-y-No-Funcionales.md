## *REQUERIMIENTOS FUNCIONALES*
* El sistema debe permitir al usuario seleccionar una operación matemática (suma, resta, multiplicación, división). Mostrando el siguiente mensaje: “Seleccione la operación a realizar (suma, resta, multiplicación, división)”.
* El usuario debe poder ingresar los operandos a través de la línea de comandos (stdin). Mostrando mensajes por cada número como: “Ingrese el primer número”. “Ingrese el segundo número”.
* El usuario debe poder ingresar dos números por separado para posteriormente ser procesados.
* El sistema debe validar las entradas, permitiendo solo números enteros y decimales, rechazando caracteres no numéricos (caracteres alfabéticos o símbolos).
* El software debe procesar la operación seleccionada sin utilizar operadores aritméticos (+, -, *, /) sino algoritmos alternativos.
* El resultado de la operación debe mostrarse en la salida estándar (stdout) mostrando el mensaje: “El resultado es: [valor]”.
* El software debe tener la capacidad de prever errores por operaciones aritméticas que no tienen solución. Por ejemplo la división por cero (0).
* El software debe permitir la ejecución continua sin necesidad de reiniciar.
* El software debe incluir una opción para que el usuario pueda finalizar su ejecución de manera controlada.
* El software no debe permitir operaciones con números negativos. En caso contrario debe mostrar el mensaje: "Solo se permiten números positivos".
---

## *REQUERIMIENTOS NO FUNCIONALES*
* El software debe diseñarse con la flexibilidad suficiente para permitir la adición de nuevas operaciones.
* El software debe ser fácil de usar siendo muy descriptivo al momento de solicitar la información y de mostrar los resultados al usuario.
* Los algoritmos implementados deben ser eficientes en términos de tiempo y espacio, evitando bucles infinitos o cálculos redundantes.
* El software debe ser compatible con diferentes sistemas operativos (Windows, Linux, macOS) sin requerir modificaciones significativas.
* El programa debe responder en un tiempo razonable, incluso con números grandes o operaciones complejas.
