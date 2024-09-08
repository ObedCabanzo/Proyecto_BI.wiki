# Informe de Trabajo en Equipo

## Roles y Tareas

### Líder de Proyecto:
- **Nombre:** Obed Cabanzo
- **Tareas realizadas:**
  - Realizar distribución de tareas y planeación de horarios de entrega
- **Horas dedicadas:** Menor 1 hora
- **Retos enfrentados:**
  - Planeación de horarios para completar consecutivamente: contexto del negocio, preparación del ambiente de ejecución, entendimiento y limpieza de datos, modelado y evalución, resultados y persistencia del modelo. Teniendo en cuenta que algunas etapas eran dependientes entre ellas.
- **Soluciones planteadas:**
  - Se establecieron limites en plazos de entrega para asegurar la completitud de una etapa y continuar con la siguiente. 

### Líder de Negocio y analítica:
- **Nombre:** Santiago tapias
- **Tareas realizadas:**
  - Algoritmo SVM
  - Revisión de redacción y análisis de lo realizados
  - Participation en la preparación de los datos 
  - Generación y edición de la presentación
- **Horas dedicadas:** 18
- **Retos enfrentados:**
  - Hiper-parametros del SVM para que no se demorara más de 10 minutos
- **Soluciones planteadas:**
  - Se acotaron los parametros y se itero varias veces hasta obtener un valor optimo en los resultados 
  - Utilizar GridSearchCV para ajustar el hiperparámetro al valor de f1 score, esto con el fin de que la maquina encontrara el valor y no se tuviera que iterar buscando estos parametros.

### Líder de Datos:
- **Nombre:** Juan Felipe Lancheros
- **Tareas realizadas:**
  - Algoritmo Árbol de decisión
  - Preparación de los datos: perfilamiento y calidad 
  - Garantía de entrega en el repositorio
- **Horas dedicadas:** 9
- **Retos enfrentados:**
  - Manejo del pipeline 
- **Soluciones planteadas:**
  - Generación de procesos espejo frente a lo desarrollado

### Líderes de Analítica:

- **Nombre:** Obed Cabanzo
- **Tareas realizadas:**
  - Implementación de TfidfVectorizer.
  - Ajuste de hiperparámetros mediante GridSearchCV para optimizar el modelo del algoritmo número 1.
  - Revisar las palabras más relevantes obtenidas mediante TfidfVectorizer para cada ODS (3, 4, 5) y relacionar estas palabras con las opiniones ciudadanas y los objetivos de cada ODS.
   - Evaluar qué tan bien estas palabras reflejan las preocupaciones o temas principales de las opiniones.
   - Utilizar los resultados del análisis para sugerir estrategias que la organización pueda implementar en relación con los ODS y enfocar las estrategias en acciones concretas que aborden los problemas identificados en las opiniones.
   - Explicar cómo el análisis de las palabras clave y la clasificación de las opiniones pueden ayudar a la organización a tomar decisiones informadas.  

- **Horas dedicadas:** 12
- **Retos enfrentados:**
  - Seleccionar el número óptimo de características que representen mejor los textos sin introducir ruido.
  - Pulir el preprocesamiento de los datos para realizar una análisis adecuado de las palabras.
  - Evaluar de manera objetiva si las palabras identificadas reflejan adecuadamente los temas principales de las opiniones ciudadanas.
  - Traducir los resultados del análisis de datos en recomendaciones accionables para la organización, asegurando que las estrategias propuestas sean viables, alineadas con los ODS y efectivas para abordar los problemas detectados.
  
- **Soluciones planteadas:**
  - Utilizar GridSearchCV con validación cruzada (cv=10) para ajustar el hiperparámetro `max_features` y maximizar el F1-score ponderado, equilibrando la precisión y el recall entre clases multiclase.
  - Refinar el preprocesamiento de los datos mejorando la lista de stop words con librerias en español y listas personalizadas y aplicando técnicas adicionales para manejar ruido en los textos, asegurando una representación más precisa de las palabras clave.
  - Implementar herramientas de visualización de datos para evaluar de forma más clara la correspondencia entre palabras clave y temas principales, facilitando la toma de decisiones.
  - Traducir los resultados de las palabras clave en estrategias accionables asegurando que estas estén alineadas con los ODS y enfocadas en los problemas detectados.


- **Nombre:** Juan Felipe Lancheros
- **Tareas realizadas:**
  - Definición del mejor modelo según las métricas calculadas
  - Pruebas de configuraciones según los valores de los hiperparámetros en el árbol de decisión
- **Horas dedicadas:** 10
- **Retos enfrentados:**
  - Variación de resultados entre ejecuciones
- **Soluciones planteadas:**
  - Establecimiento de guideline según las celdas de código de todo el cuaderno 

## Algoritmo Trabajado
- **Descripción del algoritmo:**  El algoritmo SVM (Máquinas de Vectores de Soporte) es un modelo de clasificación que busca un hiperplano que maximiza el margen entre clases. Usa núcleos como 'linear' y 'rbf' para manejar datos lineal y no linealmente separables.
- **Retos enfrentados:** 
  - Los retos enfrentados fueron la selección adecuada de los hiperparámetros (C, gamma) y la complejidad en la separación de clases no lineales con el kernel rbf.
- **Soluciones planteadas:**
  - Se plantearon las siguientes soluciones: la optimización de los hiperparámetros mediante validación cruzada y el ajuste del kernel rbf para mejorar la separación de las clases en espacios no lineales.

## Distribución de Puntos
- Reflexión sobre la distribución de 100 puntos entre los integrantes:
  - **Santiago Tapias:** 33
  - **Juan Felipe Lancheros** 33
  - **Obed Cabanzo** 33
  
## Puntos a Mejorar
- **Mejoras para la siguiente entrega:** 
  - Alternativas de solución para el cumplimiento en tiempos entrega deben ser reevaluados. Cuando un integrante no entrega a tiempo una etapa que resulta crucial para la continuación del proyecto se deben extender los plazos de entrega por lo que se debe llegar a un acuerdo con respecto a una solución que permita garantizar que la etapa quede resuelta, eficientemente y con respuestas precisas en el tiempo establecido.
