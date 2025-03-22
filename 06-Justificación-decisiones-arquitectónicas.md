#### **1. Razones para Priorizar "Eficiencia" y "Rendimiento"**
La priorización de los atributos de **Eficiencia** y **Rendimiento** en el diseño arquitectónico se basa en las características específicas del sistema y los requerimientos funcionales y no funcionales definidos:

- **Operaciones Matemáticas Intensivas**:  
  - El sistema está diseñado para realizar operaciones matemáticas (suma, resta, multiplicación, división) sin usar operadores aritméticos (`+`, `-`, `*`, `/`). Estas operaciones alternativas suelen ser más costosas en términos de tiempo y recursos computacionales. Por ejemplo:  
    - Una suma mediante operaciones bitwise puede ser más lenta que una suma directa si no se optimiza adecuadamente.  
    - Multiplicaciones con números grandes usando shifts y sumas repetidas pueden consumir ciclos de CPU significativos.  
  - Garantizar **eficiencia** asegura que estas operaciones alternativas sean viables incluso para entradas grandes o complejas.

- **Interacción en Tiempo Real (CLI)**:  
  - El sistema se ejecuta en una consola/terminal, donde el usuario espera respuestas inmediatas después de ingresar datos. Un retraso notable en el procesamiento de operaciones podría afectar negativamente la experiencia del usuario.  
  - Por ejemplo, si un usuario ingresa dos números grandes para multiplicar y el sistema tarda varios segundos en devolver el resultado, esto podría percibirse como un fallo en la usabilidad del sistema.

- **Escalabilidad Futura**:  
  - Aunque el sistema actualmente maneja operaciones básicas, se menciona que en una segunda fase podrían añadirse operaciones más complejas (ej: factorial, raíz cuadrada, potencias). Estas operaciones tienden a ser aún más intensivas en términos de tiempo y memoria.  
  - Priorizar **rendimiento** desde el inicio garantiza que el sistema pueda escalar sin degradación significativa en futuras iteraciones.

- **Compatibilidad Multiplataforma**:  
  - El sistema debe funcionar en diferentes sistemas operativos (Windows, Linux, macOS). En algunos entornos (ej: máquinas virtuales o dispositivos con recursos limitados), la eficiencia y el rendimiento son críticos para asegurar que el software funcione correctamente.  

---

#### **2. Razones para asignar baja prioridad a otros atributos**

##### **Usabilidad (Prioridad Baja)**  
- **Razón**: La interacción del usuario es mínima y se limita a una interfaz de línea de comandos (CLI).  
  - La CLI no requiere interfaces gráficas complejas ni flujos de usuario elaborados. Los mensajes descriptivos y simples son suficientes para guiar al usuario.  
  - Además, el enfoque principal del sistema es realizar cálculos matemáticos, no proporcionar una experiencia visual o interactiva avanzada.  

##### **Portabilidad/Compatibilidad (Prioridad Baja)**  
- **Razón**: Python, el lenguaje seleccionado, es inherentemente portátil y funciona en múltiples sistemas operativos sin modificaciones significativas.  
  - Como Python utiliza un intérprete común (ej: CPython) en todas las plataformas, no es necesario invertir esfuerzos adicionales para garantizar compatibilidad.  
  - Esto reduce la necesidad de priorizar este atributo en comparación con otros más críticos como **eficiencia**.

##### **Mantenibilidad (Prioridad Media/Baja)**  
- **Razón**: Aunque la mantenibilidad es importante, el diseño modular propuesto (patrón Strategy) ya garantiza que el sistema sea fácil de extender y modificar.  
  - Las operaciones matemáticas están encapsuladas en clases independientes, lo que facilita añadir nuevas funcionalidades sin afectar el código existente.  
  - Dado que el sistema es relativamente simple (operaciones básicas), no hay una necesidad crítica de enfocarse excesivamente en la mantenibilidad.

##### **Seguridad (Prioridad Baja)**  
- **Razón**: El sistema no maneja datos sensibles (ej: información personal, transacciones financieras) ni se conecta a redes externas.  
  - La única posible vulnerabilidad sería la validación de entradas, pero esta se puede mitigar fácilmente con validaciones básicas en la capa de presentación.  
  - Por lo tanto, la seguridad no es una preocupación crítica en este contexto.