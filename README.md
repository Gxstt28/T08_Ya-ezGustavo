# Test 1 U4 — Diagnóstico de Fuga de Información y Referencia Física

**Asignatura:** Herramientas Computacionales para Ingeniería II · Unidad 4

**Carrera:** Ingeniería Civil en Obras Civiles · Universidad de Santiago de Chile (USACH)

**Estudiante:** Yanez, Gustavo

**Repositorio:** https://github.com/Gxstt28/T08_Ya-ezGustavo

**Commit:** 88b7b826cbafdd8c1036e5867debfd12500c221c

## 1. Descripción y Origen de los Datos

Este repositorio contiene la auditoría y corrección del procedimiento de aprendizaje automático para la predicción de deflexión máxima ($\delta$) en vigas en voladizo sometidas a múltiples casos de carga:

* **Dataset (`datos_vigas_test08.csv`):** 60 registros correspondientes a 12 estructuras distintas (`V000` a `V011`), cada una evaluada bajo 5 casos de carga (`C01` a `C05`).

* **Aclaración de origen:** Los datos son **estrictamente sintéticos**, generados mediante una formulación analítica que incluye deformación por cortante (`sintetico_analitico_con_cortante`). **No corresponden a ensayos experimentales ni a simulaciones de elementos finitos en ANSYS/MAPDL.**

## 2. Resumen del Diagnóstico y Correcciones Implementadas

Al auditar el archivo original `pipeline_para_auditar.py`, se corrigieron las siguientes fuentes de fuga de información (*data leakage*):

1. **Unidad de partición por grupos (`beam_id`):** Se reemplazó la división aleatoria por filas (`train_test_split`) por `GroupShuffleSplit` agrupando por `beam_id` (9 vigas en entrenamiento / 3 vigas en prueba). Esto evita que una misma viga aparezca simultáneamente en *train* y *test*, simulando la evaluación real sobre **estructuras nuevas**.

2. **Escalamiento sin contaminación estadística:** Se movió el ajuste de `StandardScaler` para ejecutarse **después** de la partición, aplicando `.fit_transform()` únicamente sobre `X_train` y `.transform()` sobre `X_test`.

3. **Control ejecutable y referencia física:** Se incorporó una verificación automática mediante `assert` que comprueba que la intersección de `beam_id` entre entrenamiento y prueba es vacía ($\text{Train} \cap \text{Test} = \emptyset$), junto con un *baseline* analítico de Euler-Bernoulli ($\delta = \frac{PL^3}{3EI}$) independiente de las etiquetas objetivo.

## 3. Estructura del Paquete de Entrega

* `pipeline_corregido.py`: Script principal corregido con partición por grupos, escalamiento limpio, prueba automática de integridad y cálculo del *baseline* físico (utiliza rutas relativas para ejecución local directa).

* `datos_vigas_test08.csv`: Conjunto de datos de entrada original (60 observaciones).

* `salida_control.txt`: Registro reproducible de la ejecución en consola que verifica la ausencia de solapamiento de grupos y el MAE del *baseline* (`0.0148 mm`).

* `T08_ApellidoNombre.pdf`: Informe técnico compilado (1–2 páginas) con la tabla riesgo–causa–efecto–corrección, fundamentación física y declaración de uso de IA.

* `fuentes_latex/`: Archivos fuente (`.tex` y `.bib`) utilizados para compilar el informe.

* `README.md`: Documentación de reproducibilidad y trazabilidad.

## 4. Requisitos, Entorno e Instrucciones de Ejecución

El desarrollo y las pruebas reproducibles se ejecutaron en **Google Colab** con las siguientes especificaciones exactas de entorno y librerías:

* **Entorno de ejecución:** Google Colab (con ruta relativa `./datos_vigas_test08.csv` compatible con ejecución local)

* **Python:** `3.13.18`

* **Librerías:** `pandas` (`2.2.3`), `numpy` (`2.4.6`), `scikit-learn` (`1.6.1`)

### Pasos para reproducir los resultados

1. Asegúrese de que `pipeline_corregido.py` y `datos_vigas_test08.csv` se encuentren en el mismo directorio de trabajo.

2. Ejecute el script desde la terminal (o celda de notebook):

   ```
   python pipeline_corregido.py
   
   ```

3. Para regenerar el archivo de verificación de salida:

   ```
   python pipeline_corregido.py > salida_control.txt
   
   ```

## 5. Declaración de Uso Responsable de IA y Referencias

* **Uso de IA:** Se empleó asistencia de inteligencia artificial generativa como apoyo para estructurar la auditoría del código, redactar las pruebas automáticas de integridad y dar formato a la documentación. Todos los cálculos analíticos, unidades físicas y salidas numéricas fueron verificados manualmente.

* **Referencias técnicas:**

  * Scikit-learn Developers. *Common pitfalls and recommended practices* (Data leakage & Group-based splitting).

  * Gere, J. M., & Goodno, B. J. *Mecánica de Materiales* (Teoría de vigas de Euler-Bernoulli en voladizo).