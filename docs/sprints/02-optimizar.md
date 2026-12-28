# Sprint técnico 2 · Optimización del entrenamiento y la inferencia

**Entrega:** 17/11/2026 · **Peso:** 15 %.

Optimiza el entrenamiento y/o la inferencia del componente seleccionado, retomando la línea base reproducible del Sprint 1. Usa profiling para formular una hipótesis y selecciona una estrategia compatible con el acelerador asignado, por ejemplo compilación (XLA con TorchTPU cuando proceda), procesamiento paralelo, precisión mixta o distribución según la carga.

- **Línea base.** Identificación de la versión, entorno, métricas y cuello de botella.
- **Optimización.** Cambio de código o configuración, estrategia, acelerador si está disponible y evidencia de profiling.
- **Benchmark.** Comparación controlada, latencia de inferencia, throughput, utilización y tiempo de entrenamiento cuando corresponda. Reporta variación porcentual, validación de calidad y limitaciones. Para métricas inaplicables registra el motivo.

## Preparación: laboratorios del Tema 2

- [2A · Gemma Distributed Fine-tuning on TPU](../laboratorios/02a-gemma-lora.md): distribución y PEFT; aplicar al proyecto solo si el equipo tiene un alcance de ajuste o entrenamiento pertinente.
- [2B · Optimización de una carga PyTorch sobre TPU con TorchTPU](../laboratorios/02b-torchtpu-flux.md): baseline, profiling, cuello de botella, optimización y comparación.

Mantén el componente de IA, la referencia CPU y el acelerador asignado de acuerdo con el issue del equipo. Documenta versiones, comandos, SHA, muestras antes/después, calidad y limitaciones; conserva el script reproducible. No presentes resultados publicados de Gemma o FLUX como mediciones del proyecto. Consulta las instrucciones específicas del issue del equipo.

[Guía de laboratorios y práctica complementaria](../laboratorios/02-optimizar.md) · [Rúbricas](../rubricas/README.md)
