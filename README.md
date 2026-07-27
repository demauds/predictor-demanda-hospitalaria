# Data Science

Repositorio de proyecto desarrollado en equipo para el ramo Data Science, UDP. 

## Integrantes

- Renato Yañez
- Maximiliano Juarez
- Rafael Encina
- Benjamin Polanco
- Camilo Rios.
- Bejamin Tejo

---

## Descripción del Proyecto

Sistema de **predicción de demanda de urgencias hospitalarias** en Chile, basado en un pipeline de forecasting **SARIMAX** con validación temporal walk-forward. El modelo pronostica la cantidad semanal de atenciones de urgencia (`NumTotal`) a nivel **regional** y por **hospital**, incorporando variables meteorológicas exógenas y estacionalidad mediante términos de Fourier.

### Fuente de datos

[Atenciones de urgencia — causas respiratorias (datos.gob.cl)](https://datos.gob.cl/dataset/atenciones-de-urgencia-causas-respiratorias)

---

## Estructura del Proyecto

```
predictor-demanda-hospitalaria/
├── README.md                   # Este archivo
├── .gitignore
└── app/
    ├── forecasting/            # Paquete Python del pipeline
    │   ├── __init__.py
    │   ├── config.py           # Configuración centralizada (PipelineConfig)
    │   ├── data.py             # Carga y preparación de datos
    │   ├── features.py         # Fourier + estandarización de meteo
    │   ├── validation.py       # Walk-forward expansivo
    │   ├── models.py           # Baselines, selección ARIMA, SARIMAX
    │   ├── metrics.py          # MAE, RMSE, MAPE, sMAPE, WAPE, MASE
    │   ├── diagnostics.py      # Ljung-Box, Jarque-Bera, sesgo
    │   ├── plots.py            # Gráficos de forecast y residuos
    │   ├── pipeline.py         # Orquestación end-to-end por serie
    │   ├── runner.py           # CLI: ejecución paralela + resumen
    │   └── build_web.py        # Generador del sitio web de resultados
    ├── web/                    # Sitio web estático de resultados
    ├── datasets_regionales/    # Datos por región (no versionados)
    ├── datasets_hospitales/    # Datos por hospital (no versionados)
    ├── resultados/             # Salidas del pipeline
    ├── Division_dataset.ipynb  # Notebook para dividir datasets por serie
    ├── requirements.txt        # Dependencias Python
    ├── setup_env.sh            # Script de creación del entorno virtual
    ├── run_regions.sh          # Script de ejecución por regiones
    ├── Dockerfile              # Build multi-etapa (pipeline + nginx)
    ├── docker-compose.yml      # Levantar el sitio web con un comando
    └── README_forecasting.md   # Documentación técnica detallada del pipeline
```

---

## Requisitos Previos

- **Python** 3.12+
- **pip**
- **Git**
- **Docker** y **Docker Compose** (opcional, solo para desplegar el sitio web)

---

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/demauds/predictor-demanda-hospitalaria.git
cd predictor-demanda-hospitalaria/app
```

### 2. Crear el entorno virtual e instalar dependencias

**Linux / macOS / WSL:**

```bash
bash setup_env.sh
source .venv/bin/activate
```

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install --upgrade pip wheel setuptools
pip install -r requirements.txt
```

---

## Uso

### 1. Preparar los datasets

Si aún no existen los archivos individuales por serie, ejecutar el notebook de división:

```bash
jupyter nbconvert --to notebook --execute Division_dataset.ipynb
```

O abrirlo manualmente en Jupyter y ejecutarlo.

### 2. Ejecutar el pipeline de forecasting

```bash
# Por regiones
python -m forecasting.runner --input-dir datasets_regionales --level region --jobs 4

# Por hospitales
python -m forecasting.runner --input-dir datasets_hospitales --level hospital --jobs 4
```

**Parámetros opcionales del CLI:**

| Parámetro        | Default       | Descripción                                |
|------------------|---------------|--------------------------------------------|
| `--out-dir`      | `resultados`  | Carpeta de salida                          |
| `--jobs`         | `1`           | Procesos paralelos (`-1` = todos los cores)|
| `--horizon`      | `4`           | Semanas a pronosticar                      |
| `--test-weeks`   | `52`          | Semanas del período de test                |
| `--no-plots`     | `false`       | Omitir generación de gráficos              |

### 3. Ver resultados

Los resultados se guardan en `resultados/` con la siguiente estructura por serie:

```
resultados/<nivel>/<id_serie>/
├── predicciones.csv            # Backtest: fecha, fold, valores reales vs predichos
├── prediccion_futura.csv       # Pronóstico próximo mes con intervalos de confianza
├── metricas.json               # Métricas por modelo + diagnóstico de residuos
├── residuos.csv                # Residuos del modelo SARIMAX
├── modelo.pkl                  # Modelo SARIMAX serializado
└── graficos/
    ├── forecast_vs_real.png    # Histórico + backtest + pronóstico con IC
    └── residuos_diagnostico.png
```

---

## Sitio Web de Resultados

Página estática interactiva para explorar métricas y gráficos con filtro por región y hospital, incluyendo planificación de capacidad.

### Opción A: Abrir directamente

```bash
# Generar los datos del sitio
python -m forecasting.build_web --results resultados --out web

# Abrir web/index.html en el navegador (no necesita servidor)
```

### Opción B: Servir localmente

```bash
python -m http.server 8123 --directory web
# Abrir http://localhost:8123
```

### Opción C: Docker

```bash
cd app
docker compose up --build
# Abrir http://localhost:8080
```

---

## Documentación Técnica

Para detalles sobre las decisiones de diseño, selección de modelos, métricas, validación walk-forward y diagnóstico de residuos, consultar [`README_forecasting.md`](app/README_forecasting.md).
