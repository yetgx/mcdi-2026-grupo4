# MCDI501 · Grupo 4

Estadística Computacional para la Toma de Decisiones (UNAB, 2026-83).

**Integrantes:** Daniela Baeza, Juan Pablo González, Elías Manríquez y Yestxander Rada Gutiérrez.

## Sumativa 1: análisis exploratorio e inferencial

- **Dataset:** [Predict Students' Dropout and Academic Success (UCI)](https://doi.org/10.24432/C5MC89). La copia del grupo está en [`data/raw/data.csv`](data/raw/data.csv), un CSV separado por punto y coma.
- **Objetivo:** explorar qué características académicas, demográficas y financieras se asocian con la deserción estudiantil. Para la comparación principal, el objetivo es distinguir `Dropout` (desertó) de `Graduate` (se graduó); `Enrolled` (aún matriculado) no integra esa comparación. Las asociaciones no implican causalidad.
- **Entrega:** [`S1/sumativa1.ipynb`](S1/sumativa1.ipynb) (ejecutado con Python 3.13, semilla 42) e [`S1/informe-sumativa1.pdf`](S1/informe-sumativa1.pdf) (7 págs.; fuente editable en `.docx`). Parte del [notebook de la Formativa 1](F1/F1_Analisis_Descriptivo_Inferencial_Estudiantes.ipynb), con próximos pasos y referencias APA 7 añadidos.

| Carpeta | Evaluación | Entregables (nombres que esperan las pruebas) |
| --- | --- | --- |
| `F1/` | Formativa 1 — EDA e inferencia | `formativa1.ipynb`, `informe-formativa1.pdf` (o `.tex`/`.docx` mientras se escribe) |
| `S1/` | Sumativa 1 — Análisis exploratorio e inferencial (20 %) | `sumativa1.ipynb`, `informe-sumativa1.pdf` (máx. 8 págs.) |
| `F2/` | Formativa 2 — Modelamiento predictivo | `formativa2.ipynb` (síntesis final en Markdown) |
| `S2/` | Sumativa 2 — Validación, simulación y remuestreo (20 %) | `sumativa2.ipynb`, `informe-sumativa2.pdf` (máx. 7 págs.), `resultados_validados.{md,csv,json}` |
| `S3/` | Sumativa 3 — Modelamiento predictivo integrado (60 %) | `notebook_maestro.ipynb`, `informe-sumativa3.pdf` (máx. 10 págs.), `presentacion.{md,pdf,pptx}` |

## Cómo reproducir el análisis

Desde la raíz del repositorio, entra en `mcdi501/`. Usa Python 3.13 y un entorno separado del de MCDI500. Las versiones de `requirements.txt` se comprobaron con el notebook de la Formativa 1 en Linux (Python 3.13.5); el de la Sumativa 1 se ejecutó además con Python 3.13.13 en Windows, con las mismas salidas.

**Windows (PowerShell):**

```powershell
cd mcdi501
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m jupyterlab
```

**macOS/Linux:**

```bash
cd mcdi501
python3.13 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m jupyterlab
```

1. Abre `S1/sumativa1.ipynb`. Si Jupyter pide un kernel antiguo, selecciona el **Python 3 (ipykernel)** del entorno `.venv` que abrió JupyterLab. Ejecuta **Restart Kernel and Run All Cells**.
2. Comprueba que no haya errores y que las cifras del informe coincidan con las salidas del notebook. Si solo estás verificando la base actual, abre el notebook enlazado en `F1/`.
3. Con el entorno virtual de la ejecución final activado, ejecuta `python -m pip freeze > requirements.txt` desde `mcdi501/` y revisa el diff. No uses el entorno global ni el de MCDI500.
4. Adjunta en Canvas la copia final del `.ipynb` con las celdas ejecutadas, además del informe. El enlace a GitHub no reemplaza el adjunto.
