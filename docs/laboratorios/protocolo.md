# Protocolo de benchmarking y evidencias · CPU, GPU y TPU

1. Registra hipótesis, commit, modelo y revisión, datos sintéticos o versión de datos, semilla, framework, runtime, backend, hardware, número de dispositivos, forma, lote y precisión.
2. Fija la misma carga y semántica para comparar CPU/GPU/TPU. Reporta por separado los experimentos con lotes, versiones o precisión diferentes. Valida calidad con referencia y tolerancia o métrica pertinente.
3. Distingue preparación y transferencia, primera llamada con compilación cuando corresponda, estado estable y tiempo extremo a extremo. Calienta cada configuración, sincroniza antes de cerrar el cronómetro y conserva muestras crudas. Usa las mismas repeticiones en cada comparación.
4. Registra mediana, p95, throughput y memoria/utilización cuando estén disponibles. Indica tamaño de muestra, unidad, método de percentil y alcance. Speedup = latencia de referencia / latencia candidata. Reducción de latencia (%) = 100 × (referencia − candidata) / referencia.
5. Marca cada backend como medido, no disponible, incompatible o no probado, con motivo. La ejecución CPU constituye la referencia de comparación; si la referencia o el acelerador no se pueden medir, documenta la excepción y acuerda su validación con la docente. Una ejecución CPU por sí sola no acredita ejecución en el acelerador. El informe debe distinguir cobertura de la prueba, diseño propuesto y resultados medidos.

## Continuidad de las métricas

| Indicador | Sprint 1 | Sprint 2 | Sprint 3 |
|---|---|---|---|
| Latencia p50/p95 y alcance de medición | Referencia CPU y acelerador | Antes/después en configuración comparable | Latencia del servicio bajo carga; separada del encoder |
| Throughput | Textos o unidades procesadas por segundo | Mismo alcance para contrastar | Solicitudes exitosas por segundo; unidades explícitas |
| Calidad | Métrica del componente y casos de prueba | Repetir la métrica y controlar equivalencia o calidad | Validar contrato y resultado integrado |
| Primera ejecución | Carga del modelo y primera ejecución | Compilación inicial y estado estable | Arranque en frío y servicio caliente cuando aplique |
| Utilización/memoria | Cuando exista instrumentación | Perfil y cuello de botella | Telemetría del servicio y recursos |
| Costos | Estimación previa y uso observado | Costo de la variante y comparación equivalente | Costo por solicitud exitosa |
| Escalado | No aplica como requisito | Si la estrategia lo requiere | Réplicas, capacidad y reacción; diseño o medición |

En un RAG con encoder local, separa tokenizer, encoder, pooling/normalización, recuperación, generación remota y respuesta extremo a extremo según el alcance medido. Mantén el mismo corpus, consultas, revisión de modelo y configuración cuando la comparación lo requiera. No mezcles vectores de encoders incompatibles ni resultados medidos con llamadas remotas o fallbacks. Si una optimización cambia precisión, lote, modelo o datos, registra la diferencia y evalúa la calidad; no la atribuyas automáticamente al hardware.

Para ejecución asíncrona, usa sincronización compatible con el backend (por ejemplo, `block_until_ready()` en JAX, `torch.accelerator.synchronize()` cuando corresponda con TorchTPU o `torch.cuda.synchronize()` en CUDA). Separa medición con profiler de benchmarking sin instrumentación que distorsione el resultado.

**Clasificación de evidencia:** medido/reproducido, publicado por una fuente externa, estimado, diseñado, no disponible o pendiente. Identifica para cada resultado su entorno, alcance y procedencia.

## Registro de evidencia

Una fila por configuración. Guarda archivo de muestras y enlace de commit en el repositorio del equipo.

| Backend y dispositivo | Configuración y alcance | Estado | Muestras | p50/p95 | Throughput | Calidad | Evidencia y limitaciones |
|---|---|---|---|---|---|---|---|
| CPU, GPU o TPU | Modelo, forma, precisión, lote y versiones | Por completar | — | — | — | — | — |

Para una posible reutilización en Google TPU Builders conserva un README reproducible, dependencias fijadas, generación de datos, comandos, modelo y topología TPU reales, perfiles exportables, muestras, controles numéricos y hallazgos con limitaciones. Antes de compartir, retira datos personales, credenciales e identificadores de infraestructura privada.
