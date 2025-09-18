# 1. INTRODUCCIÓN
## 1.1. Componentes de un PLC
- Unidad Central de Procesamiento (CPU): Ejecuta las instrucciones del programa almacenado en la memoria. Procesa la lógica de control, las operaciones matemáticas y las interacciones con las entradas y salidas.
- Memoria: tiene 2 tipos.
   - Memoria de Programa: Almacena las instrucciones de control escritas por el programador.
   - Memoria de Datos: Almacena valores temporales, estados y resultados intermedios.
- Módulos de Entrada y Salida: Permiten que el PLC interactúe con el mundo exterior.
- Interfaces de Comunicación: Permiten la communicación del PLC con otros sistemas.

<img width="894" height="532" alt="image" src="https://github.com/user-attachments/assets/01bfc705-69fa-4563-86ba-fa6c1d890c15" />

## 1.2. Lenguajes de Programación de un PLC
- Diagrama de Contactos (Ladder Logic): Utiliza símbolos que simulan contactos o bobinas para modelar la lógica de control.
- Lista de Instrucciones: Conjunto de instrucciones de bajo nivel en el que cada instrucción se ejecuta secuencialmente.
- Bloques de Funciones: Permiten la creación de funciones reutilizables para operaciones específicas.


# 2. PROGRAMACIÓN DE LOS PLCs
## 2.1. Ciclo de Programa de un PLC
- Escaneo de Entradas: El PLC lee el estado actual de las entradas.
- Ejecución del Programa: Se ejecutan las instrucciones lógicas, aritméticas y de control que dicen como se tiene que operar según las entradas.
- Evaluación de la Lógica y Ejecución de Acciones y Salidas: Se procesan las instrucciones lógicas programadas y se determina que salida deben activarse según los datos de las entradas.
- Acutalización de Memoria de Datos: Con el resultado de las operaciones realizadas (valores temporales, contadores o variables utilizadas).
- Ciclo de Retraso (Delay): Se inculyen para controlar la duración de varias acciones.
- Escaneo de Nuevas Entradas: Volvemos al principio del bucle.

<img width="885" height="381" alt="image" src="https://github.com/user-attachments/assets/fb3fd8a6-70ae-4178-bd6a-6bf6e7604e48" />

# 3. OPERACIONES BÁSICAS DE LOS PLCs
## 3.1. Operaciones Lógicas
- AND (Y): Da "true" cuando todas las entradas están en "true"

<img width="405" height="179" alt="image" src="https://github.com/user-attachments/assets/5ede8d6e-9004-46db-a693-544029fdecd4" />

- OR (O): Da "true" cuando una o más entradas están a "true"

<img width="405" height="179" alt="image" src="https://github.com/user-attachments/assets/d3fa5270-aa25-45ba-8031-d6e1223cf26a" />

- NOT (NO): Invierte la entrada

<img width="325" height="127" alt="image" src="https://github.com/user-attachments/assets/a80935f9-7d42-48cc-9fd5-f33cc328ab99" />

- Diagramas

<img width="873" height="611" alt="image" src="https://github.com/user-attachments/assets/7768a399-698a-4609-997e-60c193b4ef3f" />


## 3.2. Operaciones de Comparación
- Igual (=): Da "true" cuando dos valores son iguales.
- Mayor que (>) y Menor que (<): Da "true" cuando un valor es mayor o menor que otro.

## 3.3. Operaciones Aritméticas
- Suma (+): Devuelve la suma de dos valores numéricos.
- Resta (-): Devuelve la resta de dos valores numéricos.
- Multiplicación (*): Devuelve el producto de dos valores numéricos.
- División (/): Devuelve el cociente de dos valores numéricos.

## 3.4. Temporizadores y Contadores
- Temporizador: Retrasa una acción.
- Contador: Sigue el número de veces que se cumple una condición.

## 3.5. Saltos y Etiquetas
- Salto Condicional: Salta a una instrucción diferente (bifurcaciones).
- Etiquetas: Identifica ubicaciones específicas. Facilitan las referencias a distintas partes del código.

# 4. NORMA IEC 61131
# 4.1. Lenguaje de Escalera o Ladder Diagram (LD)
- Explicación: Similar a los diagramas eléctricos tradicionales. Utilizado para programar secuencias lógicas discretas y útil para los sistemas de control simples.

<img width="845" height="383" alt="image" src="https://github.com/user-attachments/assets/786d3695-87e1-464f-a6ae-a20466ab838a" />

- Elementos: Símbolos, Bobinas y Relés.

- Características
   - Representación Visual Intuitiva
   - Transición desde Diagramas Eléctricos
   - Fácil Representación de Lógica Discreta
   - Fácil Depuración y Mantenimiento
   - Rápido Diseño de Lógica Secuencial
   - Amplia Disponibilidad de Recursos
   - Cambio Fácil de Estado
   - Interfaz con Electricístas
   - Simulación y Verificación

# 4.2. Diagrama de Bloques Funcionales (FBD)
- Explicación: Representación gráfica de un proceso a través de bloques y diagramas. Es útil para operaciones complejas.

<img width="1012" height="544" alt="image" src="https://github.com/user-attachments/assets/42148dc9-6bce-455f-ba17-89c808eb93ed" />

- Características
   - Representación Visual Modular
   - Facilita la Modularidad
   - Representación Clara de Relaciones Lógicas
   - Mayor Flexibilidad en el Diseño
   - Facilita la Solución de Problemas
   - Enfoque Visual y Gráfico
   - Adaptabilidad a Procesos Complejos
   - Enfoque Basado en Bloques Reutilizables
   - Facilita la Documentación
   - Visualización Clara y Organizada

## 4.3. Texto Estructurado (ST)
- Explicación: Lenguaje de alto nivel. Bueno para lógica compleja y calculos matemáticos detallados.

<img width="637" height="406" alt="image" src="https://github.com/user-attachments/assets/32b26d5b-8dea-4901-a74c-a1e0dda92f5a" />

- Características
   - Flexibilidad en la Expresión Lógica
   - Programación más Estructurada
   - Manipulación de Datos y Cálculos
   - Facilita el Uso de Variables
   - Programación Orientada a Objetos
   - Interfaz con Otros Lenguajes
   - Mayor Control sobre la Lógica
   - Análisis y Depuración Precisos
   - Conexión con Operaciones Matemáticas
   - Transferencia de Habilidades

## 4.4. Diagrama de Funciones Secuenciales (SFC)
- Explicacion: No es tan utilizado. Modela sistemas de control basados en estados y describe secuencias de operaciones y comportamientos.

<img width="885" height="523" alt="image" src="https://github.com/user-attachments/assets/80567205-c7f5-4b7b-b423-112f1987395a" />

- Características
   - Representación Gráfica de Secuencias
   - Modelado de Estados y Transiciones
   - Enfoque en la Temporalidad
   - Fácil Identificación de Estados y Transiciones
   - Programación de Máquinas Secuenciales
   - Fácil Depuración
   - Eficiencia en el Diseño
   - Modelado de Procesos Basados en Eventos
   - Fácil de Entender por Personas No Técnicas
   - Seguimiento de Progresión
