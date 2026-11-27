# Datos de la EP3

Coloca aquí el dataset oficial cuando el grupo lo tenga (CSV recomendado).

El archivo **no se versiona** (está en `.gitignore`) para no subir datos que todavía no son públicos o que podrían incluir identificadores.

Pasos:

1. Copia el CSV a esta carpeta, por ejemplo `data/dataset_ep3.csv`.
2. Abre `notebooks/EP3_no_supervisado.ipynb` y edita **solo** la celda `CONFIG`:
   - `DATA_PATH` → ruta del archivo
   - `COLUMNAS_ID` → identificadores que no deben entrar al modelo
   - `COLUMNA_ETIQUETA_OPCIONAL` → si viniera una etiqueta de referencia, no se usa para ajustar
   - `COLUMNAS_CATEGORICAS` → columnas a codificar (one-hot)
3. Corre el notebook de punta a punta.

Hasta que llegue ese archivo, el notebook carga un **EJEMPLO** (`Wine` de scikit-learn) para que el flujo ya quede armado y revisado.
