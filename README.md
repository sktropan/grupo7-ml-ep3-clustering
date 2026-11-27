# EP3 — Modelo de Machine Learning no supervisado

**Asignatura:** Machine Learning (MLY0100), DuocUC 2026-2, sección 008V
**Docente:** Matías Ignacio Rojas Tejo
**Evaluación:** Parcial 3 — Desarrollo de un modelo de ML no supervisado (30 %)
**Entrega:** 4 de diciembre de 2026, 23:59 (hora de Chile, UTC−3)
**Modalidad:** grupal (Grupo 7) · 1 intento · SafeAssign habilitado

## Objetivo

Construir, en un Jupyter Notebook con Python, un modelo de **segmentación no supervisada** (K-Means, clustering jerárquico y DBSCAN), con preparación de datos, PCA, elección de *K* por codo y silueta, métricas internas e interpretación de los grupos en un contexto de negocio. El trabajo sigue las fases de **CRISP-DM** y cubre los 8 criterios de la rúbrica (detalle en la introducción del notebook).

> El enunciado y el dataset oficial aún no están en este repo. El notebook corre hoy con un dataset de **EJEMPLO** (Wine de scikit-learn, enmarcado como segmentación de líneas de producto de una viña). Cuando llegue el oficial, se deja en `data/` y se edita la celda `CONFIG`.

## Integrantes (Grupo 7)

- Skarlett Victoria Tropan Herrera
- Juan Pablo Rivera González
- Nicolás Gabriel Barra Barra

## Requisitos

- Python **3.10** o superior
- Jupyter Notebook (Google Colaboratory o Anaconda / entorno local)

## Cómo correr

### Anaconda o entorno local

```bash
python -m venv .venv
source .venv/bin/activate   # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/EP3_no_supervisado.ipynb
```

Corre todas las celdas de arriba hacia abajo. Las figuras de evidencia se guardan en `evidencias/`.

### Google Colab

1. Sube el notebook (y, cuando exista, el CSV).
2. En una celda: `!pip install numpy pandas scikit-learn matplotlib seaborn scipy`
3. En `CONFIG`, apunta `DATA_PATH` al archivo subido (por ejemplo `/content/dataset_ep3.csv`).
4. Corre todo el notebook.

## Estructura

```
ml-ep3-no-supervisado/
├── README.md
├── requirements.txt
├── .gitignore
├── data/                  # aquí va el dataset oficial (no se sube a git)
│   └── README.md
├── notebooks/
│   └── EP3_no_supervisado.ipynb
└── evidencias/            # capturas de gráficos para el informe
```

## Flujo de ramas

Trabajamos desde `main` con una rama por integrante y un Pull Request hacia `main`:

| Integrante | Rama |
|---|---|
| Skarlett Tropan | `feature/skarlett-ep3` |
| Juan Pablo Rivera | `feature/juanpablo-ep3` |
| Nicolás Barra | `feature/nicolas-ep3` |

```bash
git checkout main
git pull
git checkout -b feature/<nombre>-ep3
# ... cambios, commits ...
# abrir PR hacia main
```

No se entrega el trabajo a nombre del grupo ni se sube a Blackboard sin acuerdo del equipo.

## Qué falta cuando llegue el dataset oficial

1. Guardar el CSV en `data/` y completar `CONFIG`.
2. Revisar nulos, outliers y variables categóricas (la estrategia puede cambiar según el enunciado).
3. Confirmar *K*, ε y `min_samples` mirando los gráficos (no solo el valor automático).
4. Completar la interpretación de negocio y las conclusiones (criterio 7).
5. Guardar capturas actualizadas en `evidencias/` y correr el notebook de punta a punta antes de entregar.
