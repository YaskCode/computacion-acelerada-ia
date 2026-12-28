# Laboratorio 2B · Optimización de una carga PyTorch sobre TPU con TorchTPU

**Tema 2:** Optimización del entrenamiento e inferencia de modelos de IA  
**Tipo:** caso de estudio de profiling, compilación y benchmarking · preparación directa para el [Sprint 2](../sprints/02-optimizar.md)

## Recursos oficiales

- [Abrir FLUX Optimization — TorchTPU en Colab](https://colab.research.google.com/github/google-pytorch/torch_tpu/blob/0.2.0-docs/docs/notebooks/case_studies_flux.ipynb)
- [Guía oficial: FLUX optimization](https://github.com/google-pytorch/torch_tpu/blob/0.2.0-docs/docs/case_studies_flux.md)
- [Tutorial completo (código, benchmarks y trazas XProf)](https://github.com/google-pytorch/torch_tpu/blob/0.2.0-docs/examples/FLUX_optimization/README.md)

## Propósito y descripción

Este laboratorio estudia un caso de optimización de un bloque de un modelo de difusión FLUX (`DoubleStreamBlock`) en Cloud TPU con TorchTPU. A diferencia del Laboratorio 2A, el foco no es distribuir o ajustar un modelo completo, sino aprender una metodología experimental que permita justificar una mejora de rendimiento con evidencia.

**Flujo de trabajo:** PyTorch → TorchTPU → ejecución eager → baseline → profiling → identificación del cuello de botella → optimización → `torch.compile` → XLA → nueva medición → comparación antes/después.

El caso analiza copias de datos entre buffers HBM, vistas de tensores, codificación posicional RoPE, fusión de operaciones y kernels especializados. El benchmark completo mide un paso de entrenamiento; las celdas pequeñas de Colab ilustran transformaciones y verifican equivalencia, pero no reproducen automáticamente ese benchmark.

## Objetivo

Analizar y, cuando los recursos lo permitan, ejecutar un proceso reproducible de optimización de una carga PyTorch sobre TPU con TorchTPU, profiling, compilación y benchmarking. Comparar cuantitativamente configuraciones equivalentes y justificar las decisiones de optimización.

## ¿Qué aprenderá?

- Establecer una baseline de rendimiento y distinguir ejecución eager y compilada.
- Identificar cuellos de botella con profiling y trazas XProf.
- Relacionar los movimientos de datos en HBM, las operaciones costosas y la utilización del acelerador.
- Comprender `torch.compile` con backend TPU, la compilación mediante XLA y la fusión de operaciones.
- Reconocer vistas sin copia, RoPE algebraico fusionado, kernels Pallas SplashAttention y el uso de `bfloat16` en el caso de estudio.
- Distinguir warm-up, compilación inicial, sincronización y medición estable.
- Comparar tiempos, calcular speedup y reducción porcentual, y validar la corrección de resultados.

## Actividades

1. Abra el notebook oficial y consulte la guía y el tutorial completo. Seleccione y prepare un runtime compatible con TorchTPU, siguiendo las instrucciones oficiales.
2. Compruebe que PyTorch puede crear tensores en `torch.device("tpu")`; registre hardware, software y versiones o cualquier limitación.
3. Localice la implementación de referencia eager y la métrica usada como baseline. Identifique qué incluye un paso de entrenamiento.
4. Revise el calentamiento, la sincronización del acelerador y las repeticiones del benchmark. Distinga mediciones con profiler activo de mediciones de rendimiento sin profiler.
5. Analice las trazas XProf del tutorial completo e identifique al menos un cuello de botella (por ejemplo, copias en HBM, atención o despacho de operaciones).
6. Compare las secciones BEFORE y AFTER del notebook. Identifique la razón del cambio y las comprobaciones de equivalencia. Ejecute las celdas viables de vistas sin copia, RoPE y compilación.
7. Localice `torch.compile(..., backend="tpu")` y explique cómo el backend de TorchTPU utiliza XLA.
8. Compare eager con ejecución compilada y examine el uso de `bfloat16` y los kernels especializados. La sección de Pallas contiene fragmentos ilustrativos; su ejecución completa requiere el código y entorno del tutorial.
9. Registre los tiempos antes/después, speedup, reducción porcentual, configuración, cantidad de pasos de warm-up y pasos medidos cuando estén disponibles. No mezcle datos de diferentes tablas o entornos.
10. Verifique la equivalencia de resultados con las pruebas del notebook o del tutorial. Distinga las pruebas de corrección de los resultados de rendimiento.
11. Identifique una estrategia trasladable al componente del equipo del Sprint 1 y justifique qué mediría, qué cambiaría y cómo comprobaría su calidad.

## Ejemplo de análisis de los resultados publicados

La tabla de la guía oficial FLUX optimization reporta el tiempo medio por paso de entrenamiento sobre un chip TPU v6e, con secuencia total de 32.768, parámetros y entradas en bfloat16, tres pasos de calentamiento y diez pasos cronometrados. En esa tabla:

| Configuración | Tiempo por paso | Speedup aproximado |
|---|---:|---:|
| Baseline eager | 178,61 ms | 1,00× |
| Solo compilación | 159,33 ms | 1,12× |
| Optimizaciones combinadas + compilación | 122,51 ms | 1,46× |

- Speedup = tiempo base / tiempo optimizado.
- Reducción de latencia (%) = 100 × (tiempo base − tiempo optimizado) / tiempo base.
- En la última fila, la reducción es aproximadamente 31,4 %.

Estos valores son **resultados publicados en la tabla de la guía**, no mediciones del estudiante ni resultados garantizados para Wellness 2.0. El tutorial completo presenta otra tabla de resultados (176,05 ms y 119,35 ms para sus configuraciones de referencia y optimizada); debe analizarse por separado, sin combinarla con la anterior. No es necesario reproducir el benchmark completo para estudiar el caso.

## Resultado esperado

Explicar el proceso baseline → profiling → cuello de botella → optimización → nueva medición → comparación, y el papel de PyTorch, TorchTPU, `torch.compile`, XLA y TPU en la ruta compilada.

Justificar qué se midió, qué problema se identificó, qué cambio se realizó, por qué se realizó, qué métrica mejoró (o empeoró), cuánto cambió y si se conservó la corrección.

## Evidencias sugeridas

Registro de configuración y versiones, identificación del cuello de botella y de la traza correspondiente, tabla antes/después con fuente y estado de cada dato (publicado, medido o no ejecutado), cálculo de speedup y mejora porcentual, prueba de equivalencia y una conclusión breve. Consulte el [protocolo de benchmarking](protocolo.md).

## ¿Cómo apoya al Sprint 2?

Es la referencia metodológica directa para optimizar el componente real de Wellness 2.0 a partir de su línea base del Sprint 1. Se trasladará la metodología de profiling, selección de cambios, medición comparable y validación de calidad, no necesariamente el modelo FLUX, sus kernels o sus tamaños de entrada. Use las herramientas compatibles con el acelerador asignado; el equipo GPU aplicará el mismo método con su backend y profiler correspondientes.

[Volver a los laboratorios del Tema 2](02-optimizar.md) · [Laboratorio 2A](02a-gemma-lora.md) · [Sprint 2](../sprints/02-optimizar.md)
