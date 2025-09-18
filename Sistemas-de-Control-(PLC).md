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

# 4. PROGRAMACIÓN LADDER