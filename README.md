# Proyecto 7: La curva de Keeling — Tendencia y ciclo estacional del CO_2 atmosférico

Proyecto final de Física Computacional basado en una arquitectura híbrida de los lenguajes vistos en clase **Fortran 90 + Python (`f2py`)** para modelar la tendencia secular, el ciclo estacional y la tasa de crecimiento del dióxido de carbono CO_2 atmosférico registrado en el Observatorio de Mauna Loa (NOAA).

---

## Descripción de los archivos del proyecto

| Archivo | Lenguaje / Formato | Función principal |
| :--- | :---: | :--- |
| **`keeling_mod.f90`** | Fortran 90 | Núcleo numérico en doble precisión (`real(8)` / `complex(8)`). Implementa:<br>• `eval_polinomio`: evaluación de polinomios de grado m.<br>• `ajuste_polinomio_mc`: ajuste por mínimos cuadrados mediante ecuaciones normales y la eliminación gaussiana con un pivoteo parcial.<br>• `fft_radix2`: Transformada Rápida de Fourier (FFT).<br>• `filtrar_estacional_fft`: supresión en frecuencia del ciclo anual ciclo/año y sus armónicos.<br>• `derivada_central`: cálculo de tasas de cambio dC/dt por diferencias finitas centradas. |
| **`TRABAJO FINAL_Cristian_Castro_2518873_Manuel_Correa_2417815_3146.ipynb`** | Jupyter Notebook (Python) | Orquestador del proyecto: compila el módulo Fortran y python vía `f2py`, carga y depura los datos de NOAA, invoca las subrutinas numéricas, ejecuta las pruebas de verificación (`PASS/FAIL`) y genera las gráficas de diagnóstico. |
| **`co2_mm_mlo.csv`** | CSV (NOAA GML) | Serie mensual histórica de CO_2 en Mauna Loa (`decimal date` y `average` usados en el análisis; `deseasonalized` usado solo en la validación final). |
| **`co2_gr_mlo.csv`** | CSV (NOAA GML) | Tasas de crecimiento anuales oficiales publicadas por la NOAA (`year`, `ann inc`), empleadas exclusivamente en la prueba de verificación de derivadas. |
| **`keeling_resumen.png`** | Imagen PNG | Figura generada con la curva de Keeling original, la serie desestacionalizada, la tendencia polinomial de grado 2 y el espectro de frecuencias de los residuos. |
| **`README.md`** | Markdown | Documentación técnica del repositorio, guía de compilación/ejecución y resumen de resultados. |

---

## Requisitos previos

* **Compilador de Fortran:** `gfortran` (GCC)
* **Python:** versión $\ge 3.10$
* **Librerías de Python:** `numpy`, `pandas`, `matplotlib`, `meson`, `ninja`

---

## Cómo compilar y ejecutar el código

### Opción 1: Ejecución en Google Colab 
1. Abre el archivo `TRABAJO FINAL_Cristian_Castro_2518873_Manuel_Correa_2417815_3146.ipynb` en Google Colab.
2. En el panel lateral izquierdo (**Archivos** $\rightarrow$ `/content/`), sube los archivos de datos **`co2_mm_mlo.csv`** y **`co2_gr_mlo.csv`**.
3. Ejecuta las celdas en orden secuencial:
   - La primera celda genera el código fuente `keeling_mod.f90` mediante `%%writefile`.
   - La segunda celda instala `meson` y `ninja` y compila el módulo compartido `keeling_py.*.so` con `f2py`.
   - La tercera celda ejecuta las Actividades 1 a 4, corre las pruebas `PASS/FAIL` y exporta `keeling_resumen.png`.

### Opción 2: Ejecución en terminal local (Linux / macOS / WSL)
1. Clona el repositorio y entra en la carpeta del proyecto:
   ```bash
   git clone [https://github.com/manuelcorrea212/Fisica-Computacional.git](https://github.com/manuelcorrea212/Fisica-Computacional.git)
   cd Fisica-Computacional/Trabajo_Final_Keeling
