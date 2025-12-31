# Proyecto de Machine Learning – Predicción de Recuperación de Oro (Zyfra)
##1. Descripción del problema

Zyfra, empresa dedicada a desarrollar soluciones de eficiencia para la industria pesada, busca optimizar el proceso de extracción de oro. El objetivo de este proyecto es construir un modelo de Machine Learning capaz de predecir la recuperación de oro a partir de datos de las etapas de extracción y purificación, permitiendo mejorar la producción y reducir parámetros no rentables.

##2.Datos utilizados
Se utilizaron tres conjuntos de datos proporcionados por Zyfra:
- gold_recovery_train.csv: conjunto de entrenamiento con variables objetivo.
- gold_recovery_test.csv: conjunto de prueba sin variables objetivo.
- gold_recovery_full.csv: dataset completo con todas las características.

Los datos están indexados por fecha y hora (date) e incluyen variables relacionadas con:
Concentraciones de metales (Au, Ag, Pb)
Tamaño de partículas
Parámetros de procesos en distintas etapas (materia prima, rougher y concentrado final)

##3.Preprocesamiento y análisis

Verificación del cálculo de la recuperación (rougher.output.recovery) mediante la fórmula proporcionada y cálculo del Error Absoluto Medio (MAE).
- Identificación de características no disponibles en el conjunto de prueba.
- Tratamiento de valores faltantes.
- Análisis exploratorio de datos (EDA):
- Evolución de concentraciones de metales en cada etapa.
- Comparación de distribuciones del tamaño de partículas entre train y test.
- Detección y eliminación de valores anómalos en concentraciones totales.
  
##4.Modelos aplicados

Se entrenaron y evaluaron distintos modelos de Machine Learning utilizando validación cruzada, entre ellos:
- Regresión Lineal
- Random Forest Regressor
- Gradient Boosting Regressor
El modelo final fue seleccionado en función de su desempeño promedio en validación cruzada.

##5.Métricas principales

La métrica utilizada para evaluar el modelo fue sMAPE (Symmetric Mean Absolute Percentage Error), de acuerdo con los requerimientos del proyecto.
Se implementó una función personalizada para el cálculo de sMAPE final.
El modelo seleccionado fue evaluado sobre el conjunto de prueba para obtener el desempeño final.

##6.Conclusión

El modelo desarrollado permite predecir de manera efectiva la recuperación de oro en las distintas etapas del proceso de purificación. Los resultados obtenidos demuestran que el uso de técnicas de Machine Learning puede apoyar la toma de decisiones industriales, optimizando la producción y reduciendo ineficiencias operativas. Este proyecto refleja un flujo completo de ciencia de datos: preparación, análisis, modelado y evaluación.
