# Informe de Trabajo en Equipo

## Roles y Tareas

### Líder de Proyecto:
- **Nombre:** Santiago tapias
- **Tareas realizadas:**
  - Tarea 1 
- **Horas dedicadas:** 999
- **Retos enfrentados:**
  - Reto 1
- **Soluciones planteadas:**
  - Solución 1 

### Líder de Negocio:
- **Nombre:** Obed Cabanzo
- **Tareas realizadas:**
  - Implementación de TfidfVectorizer.
  - Ajuste de hiperparámetros mediante GridSearchCV para optimizar el modelo del algoritmo número 1.
  - Revisar las palabras más relevantes obtenidas mediante TfidfVectorizer para cada ODS (3, 4, 5) y relacionar estas palabras con las opiniones ciudadanas y los objetivos de cada ODS.
   - Evaluar qué tan bien estas palabras reflejan las preocupaciones o temas principales de las opiniones.
   - Utilizar los resultados del análisis para sugerir estrategias que la organización pueda implementar en relación con los ODS y enfocar las estrategias en acciones concretas que aborden los problemas identificados en las opiniones.
   - Explicar cómo el análisis de las palabras clave y la clasificación de las opiniones pueden ayudar a la organización a tomar decisiones informadas.  

- **Horas dedicadas:** 999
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




### Líder de Datos:
- **Nombre:** Juan Felipe Lancheros
- **Tareas realizadas:**
  - Tarea 1 
- **Horas dedicadas:** 999
- **Retos enfrentados:**
  - Reto 1
- **Soluciones planteadas:**
  - Solución 1 

### Líder de Analítica:
- **Nombre:** Santiago tapias
- **Tareas realizadas:**
  - Tarea 1 
- **Horas dedicadas:** 999
- **Retos enfrentados:**
  - Reto 1
- **Soluciones planteadas:**
  - Solución 1 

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
  - Se debe mejorar
