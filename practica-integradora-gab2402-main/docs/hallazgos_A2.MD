# Hallazgos del Análisis Exploratorio y Estadístico (Fase 2)

**Fuente de datos:** `data/empleados.db` (600 registros limpios)

## 1. Distribución salarial simétrica y concentrada
* **Evidencia:** Figura `01_distribucion_salario.png` y estadísticas descriptivas.
* **Hallazgo:** Tras el tratamiento del valor atípico en Fase 1, `salario_mensual` presenta una distribución prácticamente simétrica (sesgo = `0.067`), con media de **$42,721.40 MXN**, mediana de **$42,480.52 MXN** y desviación estándar de **$11,459.22 MXN**. El 50% central de los empleados gana entre **$33,492.87** y **$51,738.89**.

## 2. Existen diferencias salariales estadísticamente significativas entre departamentos
* **Evidencia:** Figura `02_boxplot_departamento.png`, ANOVA ($F = 4.31, p = 0.0007$) y prueba *t* de Welch ($t = 4.33, p < 0.0001$).
* **Hallazgo:** **IT** lidera el promedio salarial (**$45,549.70**), mientras que **Ventas** registra el promedio más bajo (**$39,208.39**), una brecha de **$6,341.31 MXN** mensuales.
* **Qué implica y qué no implica:** Implica que la brecha entre IT y Ventas es real y no producto del azar muestral ($\alpha = 0.05$). Sin embargo, **no implica** por sí sola una injusticia salarial ni que el departamento sea la única causa; parte de la diferencia podría deberse a la antigüedad o al nivel educativo promedio de cada área.

## 3. Las diferencias aparentes entre ciudades NO son estadísticamente significativas
* **Evidencia:** Resumen por ciudad y prueba ANOVA ($F = 1.30, p = 0.2683$).
* **Hallazgo:** Aunque **MTY** ($43,585.72) y **CDMX** ($43,527.34) muestran promedios ligeramente superiores a **QRO** ($40,729.98), el valor $p = 0.2683 > 0.05$ indica que no hay evidencia suficiente para afirmar que la sede determine el salario.
* **Qué implica:** Políticas de ajuste salarial basadas únicamente en la ciudad no están respaldadas por estos datos.

## 4. La trayectoria laboral es el principal motor del salario
* **Evidencia:** Figura `03_heatmap_correlacion.png` y gráfico interactivo `05_interactivo_exp_salario.html`.
* **Hallazgo:** `salario_mensual` tiene una correlación lineal positiva muy fuerte con `experiencia_anios` ($r = 0.913$), `antiguedad_empresa` ($r = 0.908$) y `edad` ($r = 0.906$). Estas tres variables también están altamente correlacionadas entre sí (multicolinealidad a considerar en modelos predictivos futuros).

## 5. El nivel educativo aporta una prima moderada, pero horas extra y satisfacción no se relacionan con el salario
* **Evidencia:** Figura `04_barras_educacion.png` y matriz de correlación.
* **Hallazgo:** El salario promedio crece de forma escalonada según el nivel educativo: de **$40,381.09** (nivel 1) a **$45,505.14** (nivel 4), con una correlación positiva moderada-baja ($r = 0.176$). Por el contrario, `horas_extra_mes` ($r = -0.013$) y `satisfaccion_laboral` ($r = -0.010$) no muestran relación lineal con el salario: ganar más no se traduce automáticamente en mayor satisfacción ni en trabajar más horas extra.

