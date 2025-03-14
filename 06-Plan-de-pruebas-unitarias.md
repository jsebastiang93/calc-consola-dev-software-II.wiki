## 1. Introducción

Este documento describe el plan de pruebas unitarias para la aplicación de calculadora en Python, que consta de dos módulos:

- **calculadora.py**: Gestiona la interfaz de usuario y la lógica de entrada/salida.
- **operaciones.py**: Implementa las operaciones matemáticas básicas (suma, resta, multiplicación y división).

El objetivo de estas pruebas es verificar que las funciones matemáticas funcionan correctamente y manejar adecuadamente los errores.

---

## 2. Alcance

Las pruebas unitarias cubrirán:

- Operaciones matemáticas: Validar el correcto funcionamiento de `sumar()`, `restar()`, `multiplicar()` y `dividir()`.
- Casos límite: Manejo de valores negativos, ceros y valores extremos.
- Manejo de errores: Captura de excepciones (por ejemplo, división por cero).

> No se incluyen pruebas de interacción con el usuario (`input/output` en `calculadora.py`), ya que estas se probarían con pruebas funcionales o de integración.

---

## 3. Herramientas y Tecnologías

- **Lenguaje**: Python 3.x
- **Framework de pruebas**: `unittest` (estándar en Python) o `pytest` (opcional para mayor flexibilidad).

---

## 4. Casos de Prueba

| ID   | Función        | Entrada    | Salida Esperada | Descripción                              |
|------|----------------|------------|-----------------|------------------------------------------|
| TC1  | `sumar()`      | 2, 3       | 5               | Suma de dos números positivos            |
| TC2  | `sumar()`      | -5, 3      | -2              | Suma con número negativo                 |
| TC3  | `restar()`     | 7, 4       | 3               | Resta de dos números positivos           |
| TC4  | `restar()`     | -3, -6     | 3               | Resta con números negativos              |
| TC5  | `multiplicar()`| 4, 3       | 12              | Multiplicación de números positivos      |
| TC6  | `multiplicar()`| -4, 3      | -12             | Multiplicación con número negativo       |
| TC7  | `multiplicar()`| 0, 7       | 0               | Multiplicación por cero                  |
| TC8  | `dividir()`    | 10, 2      | 5               | División exacta                          |
| TC9  | `dividir()`    | 7, 2       | 3               | División entera en Python                |
| TC10 | `dividir()`    | 10, 0      | `ValueError`    | Manejo de error por división entre cero  |

---

## 5. Ejecución de Pruebas

1. Crear el archivo de pruebas: `test_operaciones.py`.
2. Escribir pruebas unitarias con `unittest` o `pytest`.
3. Ejecutar las pruebas con el comando:
   - Para `unittest`:  
     ```bash
     python -m unittest test_operaciones.py
     ```
   - Para `pytest`:  
     ```bash
     pytest test_operaciones.py
     ```
4. Revisar los resultados y corregir errores si es necesario.

---

## 6. Criterios de Aceptación

- Todas las pruebas deben ejecutarse correctamente sin fallos.
- Las funciones deben devolver los resultados esperados para cada caso de prueba.
- Se debe manejar correctamente la división por cero lanzando una excepción.