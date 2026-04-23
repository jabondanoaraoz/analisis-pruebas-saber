# Factores Socioeconómicos y Desempeño Académico en Colombia
## Análisis de las Pruebas Saber 11 - ICFES

![Python](https://img.shields.io/badge/Python-3.9+-blue) ![Licencia](https://img.shields.io/badge/Licencia-MIT-green) ![Estado](https://img.shields.io/badge/Estado-Completo-brightgreen)

---

## Contexto y pregunta de análisis

Colombia enfrenta retos significativos en materia de equidad educativa. Las pruebas Saber 11, administradas por el ICFES, evalúan a todos los estudiantes al finalizar su educación secundaria y generan un registro masivo de datos que incluye tanto los resultados académicos como las características sociodemográficas de cada estudiante.

Este proyecto analiza ese registro para responder una pregunta central:

> **¿Cómo influyen las características sociodemográficas de los estudiantes -nivel socioeconómico, acceso a tecnología, tipo de colegio y carga laboral- en su desempeño en las pruebas Saber 11?**

---

## Datos

| Campo | Detalle |
|---|---|
| Fuente | [ICFES - datos.gov.co](https://www.datos.gov.co) (API pública) |
| Registros | ~206,000 estudiantes |
| Variables | 78 columnas (características del colegio, estudiante y familia) |
| Períodos | 4 semestres de evaluación (2018–2020) |
| Variable objetivo | `punt_global` (puntaje global en escala ~0–500) |

Ver instrucciones de descarga en [`data/README.md`](data/README.md).

---

## Metodología

El análisis sigue cuatro fases:

| Fase | Notebook | Descripción |
|---|---|---|
| 1 | `01_exploracion.ipynb` | Inspección del dataset, selección de variables, limpieza y análisis descriptivo (univariado, bivariado, correlaciones) |
| 2 | `01_exploracion.ipynb` | Análisis bivariado y de correlación entre variables |
| 3 | `02_modelado.ipynb` | Regresión lineal simple, múltiple y modelo predictivo con scikit-learn |
| 4 | `03_herramienta.ipynb` | Herramienta interactiva de estimación de puntaje |

---

## Hallazgos principales

- **Jornada escolar:** los estudiantes de colegios con jornada completa obtienen los puntajes más altos. Es el factor con mayor R² ajustado individual (0.184).
- **Brecha urbano-rural:** los estudiantes de colegios urbanos tienen una distribución de puntajes consistentemente más alta que los de zonas rurales.
- **Acceso a internet:** tener internet en el hogar está asociado con ~36 puntos adicionales en el puntaje global.
- **Estrato socioeconómico:** existe una progresión clara por estrato; los estratos 1, 2 y 3 se comportan de manera similar entre sí, con un salto notorio a partir del estrato 4.
- **Equidad de género:** no se observan diferencias significativas en el puntaje global entre estudiantes hombres y mujeres.
- **Educación de los padres:** a mayor nivel educativo parental, mayor puntaje del estudiante.
- **Modelo predictivo final:** R² = 0.295, RMSE ≈ 45 puntos (desviación estándar de la población: 53 puntos), usando 6 predictores seleccionados por relevancia analítica y baja multicolinealidad.

---

## Estructura del repositorio

```
analisis-pruebas-saber/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   ├── 01_exploracion.ipynb    ← EDA + preparación de datos
│   ├── 02_modelado.ipynb       ← Modelos de regresión y evaluación
│   └── 03_herramienta.ipynb    ← Herramienta interactiva (panel + plotly)
├── data/
│   └── README.md               ← Instrucciones para obtener los datos
└── reports/
    └── figures/                ← Visualizaciones exportadas
```

---

## Cómo reproducir el análisis

### 1. Clonar el repositorio

```bash
git clone https://github.com/<tu-usuario>/analisis-pruebas-saber.git
cd analisis-pruebas-saber
```

### 2. Instalar dependencias

```bash
pip install -r requirements.txt
```

### 3. Obtener los datos

Sigue las instrucciones en [`data/README.md`](data/README.md).

### 4. Ejecutar los notebooks en orden

```
notebooks/01_exploracion.ipynb   →  genera data/saber11_f.csv
notebooks/02_modelado.ipynb      →  construye y evalúa el modelo
notebooks/03_herramienta.ipynb   →  lanza la herramienta interactiva
```

> La herramienta del notebook 03 requiere ejecutar la celda en un entorno Jupyter activo (no en modo estático).

---

## Limitaciones

- El modelo explica el 29.5% de la varianza del puntaje; el resto corresponde a factores no capturados por las variables disponibles.
- Las relaciones identificadas son asociaciones estadísticas, no relaciones causales.
- Los datos corresponden a períodos 2018–2020; cambios posteriores en la política educativa pueden afectar la vigencia del modelo.

---

## Contexto académico

Este proyecto fue desarrollado como parte del programa de **Maestría en Inteligencia Analítica de Datos (MIAD)** de la Universidad de los Andes, Colombia. Los datos son de acceso público y provienen del ICFES a través del portal datos.gov.co.

---

## Autor

**Joaquín Abondano Araoz** - Data Analytics · AI & Automation · Strategic Planning

[Website](https://joaquinabondano.com) · [LinkedIn](https://linkedin.com/in/joaquin-abondano) · [GitHub](https://github.com/jabondanoaraoz)
