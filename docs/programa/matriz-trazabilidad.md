# Matriz de trazabilidad académica

La asignatura sigue un proceso incremental: **ejecutar → optimizar → desplegar y escalar**. La matriz es reutilizable entre ediciones; los casos, equipos, modelos y aceleradores específicos se documentan en [ediciones académicas](../ediciones/README.md).

| Tema y objetivo del programa | Laboratorio | Aprendizaje verificable | Aplicación al proyecto | Sprint y evidencia |
|---|---|---|---|---|
| [Tema 1](../temas/01-fundamentos.md): comprender arquitecturas, frameworks y compiladores | [1A · JAX](../laboratorios/01a-jax-colab.md) | Identificar dispositivos, arrays, mesh, sharding y JIT | Reconocer backend y distribución; no exige ejecución multidispositivo en el proyecto | [Sprint 1](../sprints/01-ejecutar.md): registro de hardware, entorno y operación |
| Tema 1 | [1B · TorchTPU](../laboratorios/01b-torchtpu.md) | Seleccionar TPU, ejecutar tensores y verificar dispositivo | Comprobar ejecución real del componente con backend asignado | Sprint 1: script, evidencia de dispositivo y línea base CPU/acelerador |
| [Tema 2](../temas/02-optimizacion.md): optimizar entrenamiento e inferencia | [2A · Gemma + LoRA](../laboratorios/02a-gemma-lora.md) | Diferenciar distribución, paralelismo y PEFT | Valorar memoria y ajuste eficiente únicamente si aplica al alcance | [Sprint 2](../sprints/02-optimizar.md): estrategia justificada; no exige fine-tuning |
| Tema 2 | [2B · TorchTPU + FLUX](../laboratorios/02b-torchtpu-flux.md) | Analizar perfil, cuello de botella, compilación y comparación | Optimizar el componente real con un cambio controlado | Sprint 2: traza o medición por etapas, antes/después y calidad |
| [Tema 3](../temas/03-escalabilidad.md): diseñar despliegue, escalabilidad y evaluación | [3A · TPU en GKE](../laboratorios/03a-tpu-gke.md) | Identificar cluster, node pool, Pod, recursos, cuotas y métricas | Diseñar infraestructura compatible con la carga asignada | [Sprint 3](../sprints/03-escalar.md): arquitectura y ficha de recursos |
| Tema 3 | [3B · Serving y autoescalado](../laboratorios/03b-serving-autoescalado.md) | Explicar endpoint, servicio, métricas, HPA y réplicas | Implementar integración en entorno autorizado y diseñar escalado | Sprint 3: endpoint, pruebas de carga, métricas y costos |

## Prácticas complementarias y transferencia

| Material de consulta | Resultado que apoya | Insumo para la etapa siguiente |
|---|---|---|
| [Ejecución y benchmarking](../laboratorios/01-ejecucion.md) | Línea base reproducible | Configuración y resultados de referencia |
| [Profiling y optimización](../laboratorios/02-optimizar.md) | Comparación controlada de un cambio | Variante seleccionada con evidencia de calidad |
| [Serving y pruebas de carga](../laboratorios/03-serving.md) | Integración y evaluación del servicio | Arquitectura final, telemetría, costo y limitaciones |

## Continuidad y decisiones de avance

- **Antes de optimizar:** disponer de una línea base identificable (modelo, datos, entorno, comando, SHA y métricas), o registrar explícitamente una limitación y acordar el alcance de validación con la docente.
- **Antes de desplegar:** identificar la variante seleccionada del Sprint 2, sus resultados de calidad y rendimiento, y la decisión de mantener, ajustar o revertir el cambio. No se exige que toda optimización produzca speedup.
- **Para la entrega final:** integrar evidencias de los tres sprints, contrato de inferencia y prueba del servicio en el entorno declarado; separar escalado diseñado de escalado medido.

Los laboratorios proporcionan evidencias formativas y las prácticas complementarias son material de apoyo, no terceros laboratorios obligatorios. Los notebooks y ejemplos no sustituyen los scripts reproducibles del proyecto. Se conservan los pesos de evaluación del [programa](syllabus.md) y las [rúbricas](../rubricas/README.md).

[Protocolo de benchmarking](../laboratorios/protocolo.md) · [Proyecto final](../proyecto-final/README.md)
