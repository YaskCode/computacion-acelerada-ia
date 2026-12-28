# Escalabilidad e Infraestructura para Aplicaciones Modernas de Inteligencia Artificial

El servicio de inferencia establece un contrato de entrada, salida, error y versión. En Wellness, el orquestador consume ese contrato y el servicio carga una versión identificable del modelo. Un contenedor portable, un endpoint administrado o una plataforma de orquestación ofrecen distintos niveles de control sobre hardware y operación. AI Hypercomputer sirve de referencia para evaluar el conjunto de aceleradores, redes, software y servicios administrados.

Define un objetivo de servicio para latencia y errores, y mide con demanda estable, ráfagas y recuperación. Observa solicitudes, p50/p95, errores, concurrencia, colas, réplicas y utilización cuando exista telemetría. Compara arranque en frío y servicio caliente. Describe señal de autoescalado, mínimo y máximo de réplicas, tiempo de reacción y capacidad ante saturación.

Para decidir entre configuraciones usa costo por solicitud exitosa junto con latencia y tasa de éxito. Registra las dependencias remotas y sus límites. Valida salud, timeouts, control de acceso y reversión antes de proponer la puesta en producción.

GKE Standard ilustra la separación entre infraestructura (cluster, node pool, nodo y acelerador) y ejecución del workload (Pod y contenedor). Para serving, el Service permite alcanzar los Pods del Deployment; el HPA ajusta las réplicas según métricas configuradas. El aumento de réplicas requiere capacidad disponible y tiempo de arranque, y puede aumentar los costos. La estrategia de escalado de nodos es distinta del HPA.

## Laboratorios del Tema 3

- [3A · Infraestructura TPU en GKE Standard](../laboratorios/03a-tpu-gke.md)
- [3B · Serving y Autoescalado sobre TPU Trillium en GKE](../laboratorios/03b-serving-autoescalado.md)
- [Guía de laboratorios y práctica complementaria de serving y pruebas de carga](../laboratorios/03-serving.md)

[Sprint 3](../sprints/03-escalar.md)
