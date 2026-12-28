# Sprint técnico 2 · Optimización del entrenamiento y la inferencia

**Entrega:** 17/11/2026 · **Peso:** 15 %.

Optimiza el entrenamiento y/o la inferencia del componente seleccionado, retomando la línea base reproducible del Sprint 1. Usa profiling para formular una hipótesis y selecciona una estrategia compatible con el acelerador asignado, por ejemplo compilación (XLA con TorchTPU cuando proceda), procesamiento paralelo, precisión mixta o distribución según la carga.

- **Línea base.** Identificación de la versión, entorno, métricas y cuello de botella.
- **Optimización.** Cambio de código o configuración, estrategia, acelerador si está disponible y evidencia de profiling.
- **Benchmark.** Comparación controlada, latencia de inferencia, throughput, utilización y tiempo de entrenamiento cuando corresponda. Reporta variación porcentual, validación de calidad y limitaciones. Para métricas inaplicables registra el motivo.

## Selección de estrategia y criterios comunes

| Señal del diagnóstico | Intervención candidata |
|---|---|
| Muchas operaciones pequeñas o sobrecarga de despacho | Compilación y fusión, si el backend lo admite |
| Baja utilización | Batching o vectorización, controlando latencia |
| Presión de memoria | Precisión mixta o ajuste de lote, controlando calidad |
| Transferencias costosas | Reducir movimientos y copias innecesarios |
| Operaciones incompatibles | Adaptar código o backend sin alterar silenciosamente la semántica |
| Necesidad de ajuste autorizada y justificada | SFT, LoRA u otra técnica PEFT compatible |

- Recupera la referencia del Sprint 1, su SHA y configuración; identifica el cuello de botella mediante profiling o mediciones por etapas.
- Cambia una variable de manera controlada o documenta los efectos combinados. Repite el protocolo comparable, incluyendo latencia, throughput, calidad, recursos y costo cuando aplique.
- Presenta la evidencia y la decisión de mantener, ajustar o revertir el cambio. Una mejora nula o negativa es válida si el experimento es reproducible y está justificado.
- Identifica la variante seleccionada, su SHA y configuración para el [Sprint 3](03-escalar.md). Si el Sprint 1 no ha podido completarse, acuerda con la docente el alcance de validación pendiente antes de afirmar una mejora.
- No generalices el ajuste de modelos a todos los equipos; la estrategia depende de la carga y del alcance aprobado.

[Protocolo de benchmarking](../laboratorios/protocolo.md) · [Matriz de trazabilidad](../programa/matriz-trazabilidad.md)

## Preparación: laboratorios del Tema 2

- [2A · Gemma Distributed Fine-tuning on TPU](../laboratorios/02a-gemma-lora.md): distribución y PEFT; aplicar al proyecto solo si el equipo tiene un alcance de ajuste o entrenamiento pertinente.
- [2B · Optimización de una carga PyTorch sobre TPU con TorchTPU](../laboratorios/02b-torchtpu-flux.md): baseline, profiling, cuello de botella, optimización y comparación.

Mantén el componente de IA, la referencia CPU y el acelerador asignado de acuerdo con el issue del equipo. Documenta versiones, comandos, SHA, muestras antes/después, calidad y limitaciones; conserva el script reproducible. No presentes resultados publicados de Gemma o FLUX como mediciones del proyecto. Consulta las instrucciones específicas del issue del equipo.

[Guía de laboratorios y práctica complementaria](../laboratorios/02-optimizar.md) · [Rúbricas](../rubricas/README.md)
