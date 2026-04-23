# Datos

Los archivos CSV **no están incluidos en el repositorio** por su tamaño. Sigue las instrucciones a continuación para obtenerlos.

---

## Archivos necesarios

| Archivo | Tamaño | Descripción |
|---|---|---|
| `saber11.csv` | ~166 MB | Dataset completo - 4 períodos de evaluación, 78 variables |
| `saber11_f.csv` | ~47 MB | Dataset procesado - generado automáticamente por `01_exploracion.ipynb` |

> `saber11_f.csv` se genera al ejecutar `notebooks/01_exploracion.ipynb`. Solo necesitas descargar `saber11.csv`.

---

## Cómo obtener `saber11.csv`

### Opción A - API del ICFES (datos.gov.co)

La función `llamar_api()` en `notebooks/01_exploracion.ipynb` descarga los datos directamente desde la API pública del ICFES en [datos.gov.co](https://www.datos.gov.co).

Los datasets utilizados son:

| Período | ID en datos.gov.co |
|---|---|
| 2020 - Semestre 1 | `a8xr-en99` |
| 2020 - Semestre 2 | `rnvb-vnyh` |

> **Nota:** los períodos de 2018 y 2019 fueron removidos del portal oficial. El archivo `saber11.csv` local incluye esos 4 períodos para reproducibilidad completa del análisis.

### Opción B - Descarga manual

Puedes buscar los datasets de resultados Saber 11 directamente en:
- [datos.gov.co - búsqueda: "Saber 11"](https://www.datos.gov.co/browse?q=Saber+11&sortBy=relevance)

Descarga los archivos de los períodos de interés y concaténalos con la misma estructura de columnas.

---

## Descripción del dataset

Las 78 columnas están agrupadas por prefijo:

| Prefijo | Descripción |
|---|---|
| `cole_*` | Características del colegio (jornada, área, género, carácter) |
| `estu_*` | Características del estudiante (género, horas de trabajo, dedicación a internet) |
| `fami_*` | Características de la familia (estrato, educación de padres, acceso a internet y computador) |
| `punt_*` | Puntajes por área y puntaje global |
| `desemp_*` | Desempeño por área (no utilizado en este análisis) |
| `percentil_*` | Percentiles por área (no utilizado en este análisis) |

### Variable objetivo

`punt_global`: puntaje global del estudiante en la prueba Saber 11.
- Escala aproximada: 0 – 500 puntos
- Media observada: ~250 puntos
- Desviación estándar: ~53 puntos
