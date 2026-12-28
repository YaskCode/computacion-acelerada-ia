# Laboratorio 2A · Gemma Distributed Fine-tuning on TPU

**Tema 2:** Optimización del entrenamiento e inferencia de modelos de IA  
**Tipo:** laboratorio de entrenamiento distribuido y ajuste eficiente · preparación para el [Sprint 2](../sprints/02-optimizar.md)

## Recursos oficiales

- [Abrir Gemma Distributed Fine-tuning on TPU — Colab](https://colab.research.google.com/github/googlecolab/colabtools/blob/main/notebooks/Gemma_Distributed_Fine_tuning_on_TPU.ipynb)
- [Notebook original en GitHub](https://github.com/googlecolab/colabtools/blob/main/notebooks/Gemma_Distributed_Fine_tuning_on_TPU.ipynb)
- [Keras: distribución de modelos](https://keras.io/api/distribution/)

## Propósito y descripción

Después de establecer la línea base reproducible del Sprint 1, estudiaremos cómo distribuir los parámetros y operaciones de un modelo entre aceleradores y cómo reducir el número de parámetros entrenables mediante LoRA (Low-Rank Adaptation), una técnica de ajuste eficiente de parámetros (PEFT).

El notebook utiliza Gemma 7B con Keras y backend JAX como caso de estudio. No pretende adoptar Gemma o Keras como plataforma tecnológica de Wellness 2.0.

**Flujo:** Gemma → Keras → JAX → TPU → DeviceMesh → sharding → LoRA → entrenamiento distribuido.

## Objetivo

Comprender, mediante la exploración y ejecución de las secciones viables del notebook, el entrenamiento distribuido sobre TPU, el paralelismo de modelo, el sharding y el ajuste eficiente de parámetros.

## ¿Qué aprenderá?

- Qué significa fine-tuning y cómo se diferencia el ajuste completo de LoRA.
- Qué problema resuelve el entrenamiento distribuido y por qué la memoria disponible condiciona la estrategia.
- Qué son `DeviceMesh`, `LayoutMap` y `ModelParallel` en Keras.
- Cómo JAX identifica los dispositivos disponibles y cómo se distribuyen o replican los tensores y parámetros.
- Cómo el paralelismo de modelo permite repartir el almacenamiento y el cómputo entre dispositivos.
- Cómo LoRA congela los pesos base y ajusta un conjunto reducido de parámetros adicionales.
- Por qué distribución y PEFT son técnicas distintas que pueden combinarse.

## Actividades

1. Abra el notebook oficial y revise sus requisitos. Seleccione un runtime TPU si está disponible; si no, analice las celdas y registre la limitación.
2. Revise la identificación de dispositivos mediante `jax.devices()` y registre hardware, cantidad de dispositivos y versiones de software.
3. Identifique la configuración de Keras con `KERAS_BACKEND="jax"` y la selección de precisión.
4. Localice la creación de `DeviceMesh`, sus ejes `batch` y `model` y la malla de ejemplo 1 × 8.
5. Analice `LayoutMap`, las reglas para distribuir pesos de embeddings y capas de atención, y cuáles tensores se replican.
6. Identifique cómo `ModelParallel` aplica la distribución antes de cargar el modelo.
7. Localice la activación de LoRA mediante `enable_lora(rank=4)`. Compare conceptualmente los parámetros entrenables del ajuste completo y el ajuste eficiente.
8. Identifique la preparación del dataset, la configuración de entrenamiento y la operación de ajuste. Ejecute las secciones posibles según los recursos disponibles.
9. Registre las observaciones, explique el papel de cada componente e indique qué se ejecutó y qué se estudió sin ejecutar.

**Requisitos y precauciones:** el ejemplo original utiliza ocho dispositivos disponibles para la malla 1 × 8 y requiere acceso a los pesos de Gemma en Kaggle, además de dependencias específicas del notebook. Verifique las condiciones de acceso, acepte los términos cuando corresponda y gestione las credenciales con los secretos de Colab; no publique tokens ni archivos de credenciales. Si el runtime tiene menos dispositivos, no ejecute sin adaptar la configuración de distribución y verificar capacidad y compatibilidad. No es obligatorio ejecutar todo el entrenamiento si faltan recursos o acceso.

## Resultado esperado

Explicar el flujo modelo → DeviceMesh → sharding → dispositivos TPU → entrenamiento distribuido y distinguir:

| Ajuste completo | Ajuste eficiente con LoRA |
|---|---|
| Se actualizan los pesos del modelo base. | Se mantienen congelados los pesos base y se entrenan parámetros adicionales de bajo rango. |
| Puede requerir mayor memoria de entrenamiento. | Reduce los parámetros entrenables, pero no elimina los pesos base ni garantiza que todo el modelo quepa en un único dispositivo. |

## Evidencias sugeridas

Registro de hardware y versiones, descripción de la malla y del sharding, comparación conceptual entre fine-tuning completo y LoRA, salida de las celdas ejecutadas cuando sea viable y explicación de las limitaciones.

## ¿Cómo apoya al Sprint 2?

Permite comprender cuándo una carga de entrenamiento puede beneficiarse de técnicas de distribución o PEFT y qué restricciones deben evaluarse antes de aplicarlas. Los equipos de Wellness 2.0 no deben adoptar Gemma, replicar la malla multidispositivo ni realizar entrenamiento completo como requisito general. El ajuste de modelos solo se aplicará cuando esté previsto y justificado en el alcance del equipo. Los equipos dedicados a inferencia trasladarán los conceptos pertinentes de uso de memoria, precisión y selección de estrategia a su componente real.

[Volver a los laboratorios del Tema 2](02-optimizar.md) · [Continuar con el Laboratorio 2B](02b-torchtpu-flux.md) · [Sprint 2](../sprints/02-optimizar.md)
