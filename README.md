# Análisis de factores de riesgo cardiovascular

Análisis exploratorio de datos sobre enfermedad cardiovascular usando un dataset de ~70.000 pacientes con información clínica y de hábitos de vida.

## Qué contiene

- `analysis.ipynb` — Notebook con el análisis completo: limpieza, exploración, visualizaciones y conclusiones
- `requirements.txt` — Dependencias de Python
- `cardio_train.csv` — Dataset (debe descargarse aparte)

## Dataset

**Cardiovascular Disease Dataset** de Kaggle:
https://www.kaggle.com/datasets/sulianova/cardiovascular-disease-dataset

Descarga el archivo `cardio_train.csv` y colócalo en la raíz del proyecto.

**Variables incluidas:** edad, sexo, altura, peso, presión arterial (sistólica/diastólica), colesterol, glucosa, hábitos (fumador, alcohol, actividad física) y diagnóstico de enfermedad cardiovascular.

## Cómo ejecutar

```bash
pip install -r requirements.txt
jupyter notebook analysis.ipynb
```

## Preguntas investigadas

- ¿Qué factores clínicos tienen mayor asociación con la enfermedad cardiovascular?
- ¿Cómo interactúan los factores de riesgo entre sí?
- ¿Hay diferencias relevantes entre hombres y mujeres?
- ¿Qué define a un paciente de alto riesgo?

## Herramientas

Python, pandas, numpy, matplotlib, seaborn
