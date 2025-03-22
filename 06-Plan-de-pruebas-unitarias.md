# *Plan de Pruebas Unitarias*

## 1. Objetivo  
Verificar el correcto funcionamiento de las funciones matemáticas (⁠ sumar ⁠, ⁠ restar ⁠, ⁠ multiplicar ⁠, ⁠ dividir ⁠), asegurando que:  
•⁠  ⁠Solo acepten números positivos.  
•⁠  ⁠Devuelvan los resultados correctos para casos válidos.  
•⁠  ⁠Generen mensajes de advertencia cuando los valores ingresados no sean válidos.

## 2. Alcance  
Las pruebas abarcan las siguientes funciones:  
•⁠  ⁠⁠ sumar(a, b) ⁠  
•⁠  ⁠⁠ restar(a, b) ⁠  
•⁠  ⁠⁠ multiplicar(a, b) ⁠  
•⁠  ⁠⁠ dividir(a, b) ⁠  

Cada función se probará con valores normales, casos límite y entradas inválidas. 

## 3. Casos de Prueba  

### 3.1. Pruebas para ⁠ sumar(a, b) ⁠  
| Caso | Entrada (a, b) | Salida Esperada |
|----------|-------------------|----------------------|
| Suma normal | (2, 3) | ⁠ 5 ⁠ |
| Suma con cero | (0, 5) | ⁠ 5 ⁠ |
| Suma con valores negativos | (-5, 3) | ⁠ "Advertencia: Solo se permiten números positivos." ⁠ |
| Ambos números negativos | (-2, -3) | ⁠ "Advertencia: Solo se permiten números positivos." ⁠ |

### 3.2. Pruebas para ⁠ restar(a, b) ⁠  
| Caso | Entrada (a, b) | Salida Esperada |
|----------|-------------------|----------------------|
| Resta normal | (7, 4) | ⁠ 3 ⁠ |
| Resta de dos números iguales | (5, 5) | ⁠ 0 ⁠ |
| Primer número menor al segundo | (3, 7) | ⁠ "Advertencia: La resta no es posible ya que el primer número es menor al segundo número." ⁠ |
| Resta con número negativo | (-3, -6) | ⁠ "Advertencia: Solo se permiten números positivos." ⁠ |

### 3.3. Pruebas para ⁠ multiplicar(a, b) ⁠  
| Caso | Entrada (a, b) | Salida Esperada |
|----------|-------------------|----------------------|
| Multiplicación normal | (4, 3) | ⁠ 12 ⁠ |
| Multiplicación por cero | (0, 7) | ⁠ 0 ⁠ |
| Multiplicación con número negativo | (-4, 3) | ⁠ "Advertencia: Solo se permiten números positivos." ⁠ |
| Ambos números negativos | (-2, -3) | ⁠ "Advertencia: Solo se permiten números positivos." ⁠ |

### 3.4. Pruebas para ⁠ dividir(a, b) ⁠  
| Caso | Entrada (a, b) | Salida Esperada |
|----------|-------------------|----------------------|
| División normal | (10, 2) | ⁠ 5 ⁠ |
| División con residuo | (7, 2) | ⁠ 3 ⁠ (división entera) |
| División por cero | (10, 0) | ⁠ "Advertencia: No es posible dividir por cero (0)." ⁠ |
| División con número negativo | (-10, 2) | ⁠ "Advertencia: Solo se permiten números positivos." ⁠ |

## 4. Criterios de Aprobación  
•⁠  ⁠⁠ Todas las pruebas deben ejecutarse sin errores.  
•⁠  ⁠⁠ Los resultados deben coincidir exactamente con los valores esperados.  
•⁠  ⁠⁠ Los mensajes de advertencia deben activarse correctamente para entradas no válidas.  

## 5. Ejecución de Pruebas  
Para ejecutar las pruebas, usar el siguiente comando en la terminal:  
⁠ sh
python -m unittest test_operaciones.py
 ⁠
Si todas las pruebas pasan correctamente, la salida debe ser similar a:  

Ran 4 tests in X.XXXs
OK

Si alguna prueba falla, se mostrará un mensaje indicando cuál fue el error.  

## 6. Observaciones Finales  
•⁠  ⁠⁠ Se debe revisar el código si alguna prueba falla y corregir errores antes de continuar.  
•⁠  ⁠⁠ Si se agregan nuevas funciones, este plan de pruebas debe actualizarse para incluirlas.  