# Laboratorios Tema 2 · Optimización del entrenamiento e inferencia

Después de establecer la línea base reproducible del Sprint 1, realizaremos dos experiencias complementarias: distribución y ajuste eficiente de un modelo, y optimización experimental basada en profiling, compilación y benchmarking.

**Proceso común del Sprint 2:** baseline → profiling → cuello de botella → optimización → nueva medición → comparación.

| Laboratorio | Recurso oficial | Enfoque |
|---|---|---|
| [2A · Gemma Distributed Fine-tuning on TPU](02a-gemma-lora.md) | [Abrir Colab](https://colab.research.google.com/github/googlecolab/colabtools/blob/main/notebooks/Gemma_Distributed_Fine_tuning_on_TPU.ipynb) | Keras, JAX, DeviceMesh, sharding, paralelismo de modelo y LoRA |
| [2B · Optimización de una carga PyTorch sobre TPU con TorchTPU](02b-torchtpu-flux.md) | [Abrir Colab](https://colab.research.google.com/github/google-pytorch/torch_tpu/blob/0.2.0-docs/docs/notebooks/case_studies_flux.ipynb) · [Guía](https://github.com/google-pytorch/torch_tpu/blob/0.2.0-docs/docs/case_studies_flux.md) | FLUX, eager, XProf, HBM, compilación XLA y comparación antes/después |

## Uso de recursos y créditos

Utilice los runtimes de Google Colab cuando sean compatibles y estén disponibles. En 2A, analice la configuración multidispositivo y ejecute las secciones viables; el ejemplo exige acceso a los pesos de Gemma y una malla de ocho dispositivos. En 2B, distinga los ejemplos cortos del notebook y los resultados publicados del benchmark completo. La disponibilidad y capacidad de Colab no están garantizadas ([FAQ de Colab](https://research.google.com/colaboratory/faq.html)). No se requiere aprovisionar hardware facturable para reproducir por completo ambos casos. Consulte a la docente antes de usar créditos del proyecto.

## Relación con el Sprint 2

El [Sprint 2](../sprints/02-optimizar.md) reutiliza el componente real, acelerador asignado y línea base reproducible del [Sprint 1](../sprints/01-ejecutar.md). Los laboratorios proporcionan fundamentos de distribución, PEFT y metodología de optimización; el proyecto no debe migrar a Gemma o FLUX ni realizar entrenamiento distribuido como obligación general. Registre un cambio controlado, la evidencia de profiling, los resultados antes/después y la prueba de calidad. Los notebooks no sustituyen los scripts reproducibles ni las métricas del sprint.

## Práctica complementaria · Profiling y optimización

Material de consulta para trasladar el método al proyecto con el framework y acelerador asignados. No constituye un tercer laboratorio obligatorio. Se conserva el ejercicio docente existente.

**Objetivo.** Explicar el efecto de una optimización con un experimento controlado.

1. Usa el comando y commit del Sprint 1 como línea base. Fija entradas, calidad, tamaño de lote, dispositivo y alcance. Usa un conjunto representativo de solicitudes para inferencia o una secuencia fija de pasos para entrenamiento.
2. Captura un perfil en estado estable con el profiler del framework. En JAX, ejecuta las iteraciones dentro de `with jax.profiler.trace("traces/baseline"):` y sincroniza la última salida dentro del bloque. Si la traza no está disponible, instrumenta preparación, inferencia y serialización con temporizadores y registra la limitación.
3. Selecciona un cuello de botella. Introduce un solo cambio medible, por ejemplo JIT, vectorización o precisión mixta. Si aplicas paralelismo, registra la estrategia, el lote global y los dispositivos.
4. Repite con el [protocolo](protocolo.md), conserva trazas por configuración y valida la calidad. Explica el efecto por métrica, incluyendo regresiones y variabilidad.

**Resultado esperado.** Comparación reproducible y decisión sustentada sobre mantener, ajustar o revertir el cambio. **Evidencia.** Commit, trazas o medición por etapas, datos crudos, métricas antes/después y prueba de calidad. Alimenta el [Sprint 2](../sprints/02-optimizar.md).
