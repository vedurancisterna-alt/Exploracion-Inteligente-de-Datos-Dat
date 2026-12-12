Sumativa 3 (Fase 4, 30 %). Entrega: domingo 13-12-2026, 23:59 (hora de Chile), en Canvas.
Archivos a entregar: `mcdi503_f4_sumativo_grupo2.ipynb` (ejecutado) + `mcdi503_f4_sumativo_grupo2.pdf` (máx. 5 páginas) + enlace al video (~20 min, acceso sin permisos). Por indicación del profesor (rúbrica de la Sumativa 2), no se entregan CSV ni otros archivos.
El notebook carga el dataset original con `seaborn.load_dataset("titanic")`, divide primero en entrenamiento y prueba (RANDOM_STATE = 42) y genera `datos/procesados/titanic_fase4_preparado.csv`.
Versiones probadas: las de `requirements.txt` en la raíz del repositorio (incluye scikit-learn y scipy); el notebook las imprime al inicio.
Feedback de la Formativa 3 aplicado: codificación de `pclass` (ordinal vs. one-hot), mediana de respaldo para la imputación, regla explícita de `es_menor_12` y contraste entre edades observadas e imputadas (sección V.1), y declaración de entrada y columnas recalculadas en la primera celda.
