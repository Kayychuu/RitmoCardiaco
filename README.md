# TSMixer para Predicción de Señales Fisiológicas

Este proyecto implementa un modelo **TSMixer** en PyTorch para la predicción de series temporales, en particular señales fisiológicas (dataset MIT-BIH), como alternativa a métodos tradicionales como AutoARIMA.

## Descripción

El enfoque TSMixer mezcla información temporal y de características a través de bloques de normalización, capas lineales y activaciones no lineales, permitiendo capturar patrones complejos en datos secuenciales.

## Características

- Implementación desde cero del bloque **MLPBlock** y del modelo **TSMixer**.
- Preprocesamiento para convertir las filas en secuencias temporales.
- Entrenamiento con **PyTorch** usando `MSELoss` y optimizador **Adam**.
- Visualización de predicciones vs valores reales.
- Compatible con GPU (`cuda`) y CPU.

## Estructura del código

1. **Carga de librerías y configuración de entorno**
2. **Exploración de datos (EDA)**: visualización de la primera señal del dataset.
3. **Definición del bloque MLP** y del modelo **TSMixer**.
4. **Preprocesamiento de datos**: creación de secuencias (`create_sequences`).
5. **Configuración de entrenamiento**: optimizador, función de pérdida, device.
6. **Bucle de entrenamiento**.
7. **Evaluación y visualización de resultados**.

## Nota este código está hecho en google colab por lo que deje tanto el .py y el .ipybn
