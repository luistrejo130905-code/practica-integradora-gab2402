

# Práctica Integradora GAB-2402

## Requisitos generales
Instalar todas las dependencias del proyecto (Entregables 1 a 3):
```bash
pip install pandas numpy jupyter matplotlib seaborn plotly scipy nbformat scikit-learn joblib
```

---

## Entregable 1 — Limpieza de datos y base SQLite

### Cómo regenerar la base de datos limpia
1. Ejecutar el notebook `notebooks/01_limpieza_y_bd.ipynb` de principio a fin (*Restart & Run All*).
2. Esto generará automáticamente:
   - `sql/schema.sql` (esquema relacional, restricciones `CHECK` e índices)
   - `data/empleados.db` (base SQLite limpia con 600 registros y 0 valores nulos)

### Documentación
- Diccionario de datos: `docs/diccionario_datos.md`
- Bitácora de limpieza: `docs/bitacora_limpieza.md`

---

## Entregable 2 — Análisis exploratorio visual y estadístico (EDA)

### Cómo reproducir el análisis
1. Asegurarse de haber generado `data/empleados.db` en el Entregable 1.
2. Ejecutar el notebook `notebooks/02_eda_visual_estadistica.ipynb` de principio a fin (*Restart & Run All*).
3. Esto generará automáticamente en `docs/figuras/`:
   - `01_distribucion_salario.png` (histograma + KDE de salario mensual)
   - `02_boxplot_departamento.png` (distribución salarial por departamento)
   - `03_heatmap_correlacion.png` (matriz de correlación numérica)
   - `04_barras_educacion.png` (salario promedio por nivel educativo con IC 95%)
   - `05_interactivo_exp_salario.html` (dispersión interactiva en Plotly)

### Documentación
- Hallazgos y respuestas de negocio: `docs/hallazgos.md`

---

## Entregable 3 — Modelado supervisado (Regresión)

### Cómo entrenar y serializar el modelo
1. Asegurarse de contar con `data/empleados.db`.
2. Ejecutar el notebook `notebooks/03_modelado.ipynb` de principio a fin (*Restart & Run All*).
3. Esto evaluará 5 modelos con validación cruzada (5-Fold) y generará automáticamente:
   - `models/modelo_salario_ridge.joblib` (`Pipeline` con preprocesador + `Ridge(alpha=1.0)`)
   - `docs/figuras/06_diagnostico_ridge.png` (salario real vs. predicho y peso de variables)

### Resumen del modelo seleccionado
- **Modelo:** `Ridge (alpha=1.0)`
- **Validación cruzada (5-Fold en train):** R² = `0.9192 ± 0.0158` | MAE = `$2,383.97 ± $77.39 MXN`
- **Evaluación en test:** R² = `0.8554` | MAE = `$2,588.05 MXN` | RMSE = `$3,907.78 MXN`