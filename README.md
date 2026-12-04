
## Entorno de desarrollo y reproducibilidad

- Python 3.13.17
- Visual Studio Code
- Jupyter Notebook
- Git y GitHub

### Instalación de dependencias

```bash
python -m pip install -r requirements.txt
```

Las versiones de las bibliotecas se encuentran especificadas
en requirements.txt para facilitar la reproducción del análisis.

### Ejecución del proyecto

1. Clonar el repositorio.
2. Instalar las dependencias.
3. Abrir el notebook de la fase (F1/F1_Sumativa_EDA_Titanic.ipynb, F2/F2_Preparacion_Datos_Titanic.ipynb o S2/mcdi503_f23_sumativo_grupo2.ipynb).
4. Seleccionar el kernel de Python.
5. Ejecutar Restart Kernel and Run All.
6. Verificar los resultados y guardar el notebook.

El dataset original se encuentra en datos/titanic.csv
y se conserva sin modificaciones.

## Validación de reproducibilidad

El notebook de la Fase 1 fue ejecutado exitosamente en un
entorno virtual independiente con Python 3.13.17.

- Instalación de dependencias desde requirements.txt: exitosa.
- Verificación de compatibilidad mediante pip check: sin conflictos.
- Ejecución completa mediante Jupyter nbconvert: exitosa.
- Kernel independiente: titanic-validacion.
- Dataset original y notebook fuente conservados sin modificaciones.
- Repositorio sincronizado con GitHub.

La prueba permite respaldar la reproducibilidad técnica
del análisis exploratorio desarrollado.
