# 🫁 Análisis Predictivo de Enfermedades Respiratorias en México

## Dashboard Interactivo con Machine Learning

---

## 📋 Descripción

Sistema de análisis predictivo para identificar regiones con mayor riesgo de enfermedades respiratorias en México, integrando datos de:

- **Calidad del aire**: PM2.5, PM10, O₃, NO₂, SO₂, CO (fuente: SINAICA/INECC)
- **Clima**: Temperatura, precipitación, humedad (fuente: CONAGUA/SMN)
- **Salud pública**: Casos de IRA, neumonía, influenza (fuente: Secretaría de Salud)
- **Población**: Datos demográficos por estado (fuente: INEGI, Censo 2020)

El proyecto incluye un **dashboard interactivo en Streamlit** y modelos de machine learning para clasificar el riesgo respiratorio por estado.

---

## 🎯 Objetivo

Construir un modelo de clasificación que permita estimar el riesgo de enfermedades respiratorias por estado, y presentar los resultados mediante un dashboard interactivo.

---

## 🛠️ Tecnologías

| Categoría | Herramientas |
|---|---|
| Lenguaje | Python 3.10+ |
| Datos | pandas, numpy |
| Visualización | matplotlib, seaborn, plotly |
| Machine Learning | scikit-learn, xgboost |
| Dashboard | Streamlit |
| Serialización | joblib |

---

## 📁 Estructura del Proyecto

```
respiratory-risk-mx/
├── README.md                       # Este archivo
├── requirements.txt                # Dependencias
├── data/
│   ├── raw/                        # Datos crudos (4 datasets)
│   └── processed/                  # Dataset integrado
├── notebooks/
│   └── analysis.py                 # Script principal del pipeline
├── src/
│   ├── data_generation.py          # Generación de datos sintéticos
│   ├── data_integration.py         # Integración y limpieza
│   ├── eda.py                      # Análisis exploratorio
│   ├── feature_engineering.py      # Ingeniería de características
│   ├── modeling.py                 # Entrenamiento de modelos
│   └── evaluation.py              # Evaluación y comparación
├── dashboard/
│   ├── app.py                      # Dashboard principal
│   └── pages/                      # Páginas del dashboard
│       ├── 01_mapa_riesgo.py       # Mapa interactivo
│       ├── 02_tendencias.py        # Tendencias temporales
│       ├── 03_contaminantes.py     # Comparación de contaminantes
│       └── 04_modelo.py           # Desempeño del modelo
├── outputs/
│   ├── figures/                    # Gráficas generadas
│   └── models/                     # Modelos serializados
└── report/                         # Reporte PDF
```

---

## 🚀 Instalación y Ejecución

### 1. Clonar el repositorio

```bash
git clone https://github.com/TU_USUARIO/respiratory-risk-mx.git
cd respiratory-risk-mx
```

### 2. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3. Ejecutar el pipeline de análisis

```bash
python notebooks/analysis.py
```

Esto ejecuta automáticamente:
1. ✅ Generación de datos
2. ✅ Integración y limpieza
3. ✅ Análisis exploratorio (genera figuras)
4. ✅ Ingeniería de características
5. ✅ Entrenamiento de 4 modelos
6. ✅ Evaluación y comparación

### 4. Lanzar el dashboard

```bash
streamlit run dashboard/app.py
```

El dashboard se abrirá en `http://localhost:8501`

---

## 📊 Modelos Implementados

| # | Modelo | Biblioteca |
|---|---|---|
| 1 | Regresión Logística | scikit-learn |
| 2 | Random Forest | scikit-learn |
| 3 | XGBoost | xgboost |
| 4 | Red Neuronal (MLP) | scikit-learn |

Todos los modelos incluyen:
- Split estratificado 80/20
- Validación cruzada (5-fold)
- Búsqueda de hiperparámetros (GridSearchCV)

---

## 📈 Dashboard

El dashboard incluye 5 vistas:

1. **Inicio**: KPIs principales, tendencia nacional, resumen de modelos
2. **Mapa de Riesgo**: Mapa interactivo de México con nivel de riesgo por estado
3. **Tendencias**: Series temporales de casos, contaminantes y clima
4. **Contaminantes**: Comparación de contaminantes por estado con límites OMS
5. **Modelo**: Métricas de evaluación, matrices de confusión, feature importance

---

## 📝 Datasets

### Calidad del Aire (`air_quality.csv`)
- PM2.5, PM10, O₃, NO₂, SO₂, CO
- Por estado y mes (2019-2023)
- Basado en rangos del SINAICA/INECC

### Clima (`climate.csv`)
- Temperatura media, precipitación, humedad relativa
- Patrones estacionales por región
- Basado en datos del SMN/CONAGUA

### Salud Pública (`health.csv`)
- Casos de IRA, neumonía, influenza
- Estacionalidad invernal, efecto COVID 2020-2021
- Basado en reportes de la Secretaría de Salud

### Población (`population.csv`)
- Población total, densidad, grupos vulnerables
- Datos del Censo 2020 del INEGI

---

## 📌 Variable Objetivo

```
Riesgo = 1 → Riesgo alto (tasa respiratoria ≥ percentil 75)
Riesgo = 0 → Riesgo bajo/moderado
```

---

## 👥 Alumna

PEREZ BLANCARTE ARIADNA
---
## 🎥 Video Demostrativo

[Enlace al video] — Duración: 5-7 minutos

---

## 📚 Referencias

1. Sistema Nacional de Información de la Calidad del Aire (SINAICA) — INECC
2. Servicio Meteorológico Nacional (SMN) — CONAGUA
3. Secretaría de Salud — datos.gob.mx
4. Instituto Nacional de Estadística y Geografía (INEGI) — Censo 2020
5. Organización Mundial de la Salud (OMS) — Guías de Calidad del Aire 2021

