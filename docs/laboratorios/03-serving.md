# Laboratorios Tema 3 · Escalabilidad e infraestructura para aplicaciones de IA

Después de ejecutar y optimizar el componente de IA en los Sprints 1 y 2, estudiaremos cómo incorporarlo a una infraestructura administrada y convertirlo en un servicio de inferencia observable y escalable.

| Laboratorio | Recurso oficial | Enfoque |
|---|---|---|
| [3A · Infraestructura TPU en GKE Standard](03a-tpu-gke.md) | [Deploy TPU workloads in GKE Standard](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/tpus) | Cluster, node pool, nodo, Pod, TPU, cuotas y monitoreo |
| [3B · Serving y Autoescalado sobre TPU Trillium en GKE](03b-serving-autoescalado.md) | [Serving con vLLM](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/serve-vllm-tpu) · [Autoescalado de inferencia TPU](https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/machine-learning/inference/autoscaling-tpu) | Deployment, Service, endpoint, HPA, réplicas y métricas |

## Uso de recursos y créditos

Ambos laboratorios son actividades guiadas de análisis de documentación, configuración y arquitectura. No es obligatorio aprovisionar TPUs, desplegar el LLM de referencia ni mantener un cluster activo. Un despliegue real en GKE puede generar cargos por cómputo, administración del cluster, red, almacenamiento y observabilidad. Antes de cualquier prueba facturable, confirme con la docente los recursos autorizados, costo, cuota, disponibilidad, tiempo máximo y límites de escalado. Elimine los recursos temporales creados al finalizar, sin afectar los recursos compartidos, y verifique el consumo. Reserve los créditos del proyecto para las ejecuciones controladas de los sprints.

## Relación con el Sprint 3

El [Sprint 3](../sprints/03-escalar.md) reutiliza el componente ejecutado en el [Sprint 1](../sprints/01-ejecutar.md) y optimizado en el [Sprint 2](../sprints/02-optimizar.md). Los laboratorios muestran patrones de infraestructura, serving y autoescalado que deben adaptarse al modelo y acelerador asignados a cada equipo. No se exige migrar a vLLM, Llama 3.1 70B o una infraestructura multidispositivo. El proyecto debe comprobar el endpoint, la integración y el rendimiento bajo carga en el entorno autorizado, y distinguir el escalado observado del diseño propuesto.

## Práctica complementaria · Serving y pruebas de carga

Material de consulta para implementar y evaluar el servicio real de Wellness 2.0; no constituye un tercer laboratorio obligatorio. Se conserva el ejercicio docente existente.

**Objetivo.** Verificar un contrato de inferencia e identificar el comportamiento del servicio bajo carga.

1. Empaqueta el componente optimizado, fija versiones y expón `GET /health` y `POST /predict` o sus equivalentes. Documenta URL, ejemplo JSON sintético, respuesta esperada, manejo de errores, timeout y comando de arranque. Prueba el endpoint desde Wellness y desde un cliente HTTP.
2. Verifica con `curl -fsS --max-time 10 "$BASE_URL/health"` y `curl -fsS --max-time 10 -H 'Content-Type: application/json' --data @request.json "$BASE_URL/predict"`. Para una entrada inválida registra código HTTP y cuerpo. Usa autenticación cuando el entorno la requiera.
3. Con un generador de carga como k6, repite la misma mezcla de solicitudes durante 60 segundos con 1, 4 y 8 clientes virtuales, ajustando si el entorno lo requiere. Usa un timeout fijo, mide desde el cliente, guarda el resumen de cada prueba y registra condiciones iniciales y de calentamiento.
4. Registra p50/p95, solicitudes exitosas por segundo, errores, CPU/memoria y réplicas disponibles. Correlaciona la carga con logs y métricas. Si solo hay entorno local, mide allí y deja el autoescalado cloud como diseño con prueba pendiente.
5. Calcula el costo de un escenario según la [guía de infraestructura](../recursos/infraestructura.md). Tras una prueba cloud autorizada, elimina los recursos temporales y revisa consumo.

**Resultado esperado.** Endpoint funcional en el entorno declarado, integración comprobada y límites de operación documentados. **Evidencia.** Solicitudes y respuestas anonimizadas, configuración, reporte de carga, telemetría y estimación trazable. Alimenta el [Sprint 3](../sprints/03-escalar.md).
