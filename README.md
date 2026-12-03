# Análisis de incidentes viales reportados al C5 de la CDMX
**Introducción a la Ciencia de Datos para Economía**

- *A01595260 - Miguel Ángel López Ramírez*
- *A01377310 - Jesús Iván Negrete Vázquez*

## Objetivo del proyecto
**Objetivo general:** Explorar y entender la base de incidentes viales reportados al C5 de la CDMX, llamada *db_falsas_alarmas* y disponible en [Incidentes viales reportados por C5](https://datos.cdmx.gob.mx/dataset/incidentes-viales-c5), y aplicar sobre ella modelos de aprendizaje supervisado y no supervisado para identificar patrones de predicción de falsas alarmas y elementos de agrupación geográfica.

### Objetivos particulares

1. Entender la base de datos del C5, qué registra y qué significa cada fila.
2. Revisar la calidad de la base, identificando tipos de datos, valores faltantes y registros duplicados.
3. Perfilar las variables de la base conforme a las necesidades del análisis.
4. Formular un análisis exploratorio de las variables y sus cruces, agregando elementos gráficos.
5. Aplicar modelos de aprendizaje supervisado para encontrar patrones que puedan predecir si un reporte tiene alta probabilidad de ser una falsa alarma.
6. Utilizar métricas de evaluación para decidir cuál es el modelo más apto para la predicción.
7. Encontrar agrupaciones geográficas mediante aprendizaje no supervisado.
8. Identificar y transparentar las limitaciones de los modelos aplicados.

## Estructura y orden de ejecución
El proyecto se compone de 4 notebooks, ubicados en la carpeta `notebooks/`, que se ejecutan en el siguiente orden:

| Notebook | Contenido |
|---|---|
|`nb01_estructura_perfilado.ipynb` | Establece el contexto, explica la información de la base, evalúa su calidad y presenta los hallazgos iniciales. |
|`nb02_preguntas_visualizaciones.ipynb` | Retoma los hallazgos para formular preguntas, profundiza el análisis con gráficas y presenta conclusiones. |
|`nb03_supervisado_c5.ipynb` | Aplica aprendizaje supervisado y desarrolla modelos predictivos. |
|`nb04_no_supervisado_c5.ipynb` | Aplica aprendizaje no supervisado para encontrar agrupaciones geográficas. |

## Funcionamiento de uv

Agregar un paquete:
```
uv add paquete
```

Agregar un paquete a un grupo:
```
uv add --group nombre_del_grupo paquete
```

Sincronizar el entorno incluyendo un grupo:
```
uv sync --group nombre_del_grupo
```

Sincronizar el entorno incluyendo todos los grupos:
```
uv sync --all-groups
```
