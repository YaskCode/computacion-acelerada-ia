# Sprint técnico 3 · Escalabilidad y despliegue para producción

**Entrega:** 24/11/2026 · **Peso:** 15 %.

Diseña e implementa el despliegue del servicio de inferencia del componente ejecutado y optimizado en los Sprints 1 y 2, y su integración con Wellness 2.0. Define contrato, infraestructura, señal y límites de escalado, telemetría y costo esperado.

- **Arquitectura de producción.** Diagrama, estrategia de serving, escalabilidad y flujo de integración.
- **Implementación.** Servicio desplegado en el entorno declarado, endpoint funcional, integración y configuración reproducible. Automatiza el despliegue cuando sea pertinente. Si el acceso cloud está bloqueado, registra la ejecución local y las verificaciones cloud pendientes.
- **Evaluación.** Prueba integral y de carga, latencia, throughput, utilización, observabilidad, evidencia de escalabilidad cuando se mida, estimación trazable de costos y limitaciones.

## Niveles de validación y criterios comunes

| Nivel | Evidencia |
|---|---|
| Diseño | Arquitectura, ficha de infraestructura, contrato, política de escalado, acceso y observabilidad |
| Implementación | Versión seleccionada del Sprint 2, script/comando de arranque, SHA, endpoint funcional e integración |
| Evaluación | Pruebas de carga reproducibles, latencia p50/p95, throughput, errores, calidad, telemetría, costo y evidencia de escalado si se mide |

- Registra el entorno real y la versión del modelo y servicio. Usa solicitudes sintéticas o autorizadas. Comprueba errores, timeout, salud y control de acceso.
- Separa latencia de inferencia del tiempo extremo a extremo; registra muestras, concurrencia, alcance y condiciones de calentamiento.
- Distingue escalado de Pods de escalado de nodos. Si no se ejecuta el autoescalado cloud, documenta diseño y prueba pendiente, no resultados simulados como reales.
- Estima el costo por solicitud exitosa, verifica límites y elimina únicamente recursos temporales propios creados con autorización.
- Consolida arquitectura, las evidencias de los tres sprints y decisiones experimentales en el [proyecto final](../proyecto-final/README.md).

[Protocolo de benchmarking](../laboratorios/protocolo.md) · [Matriz de trazabilidad](../programa/matriz-trazabilidad.md)

## Preparación: laboratorios del Tema 3

- [3A · Infraestructura TPU en GKE Standard](../laboratorios/03a-tpu-gke.md): planificación de recursos, workloads, nodos, Pods, cuotas y monitoreo.
- [3B · Serving y Autoescalado sobre TPU Trillium en GKE](../laboratorios/03b-serving-autoescalado.md): contrato, endpoint, Deployment, Service, métricas, HPA y réplicas.

Adapta los patrones al modelo, el acelerador y el presupuesto de tu equipo; los despliegues oficiales de referencia no son obligatorios. Conserva la configuración y versión del componente optimizado, el comando de arranque o despliegue y el SHA del commit. Comprueba el endpoint y la integración en el entorno autorizado, con pruebas reproducibles de carga, calidad, métricas y estimación de costos. Si el escalado cloud no se ha ejecutado, identifícalo como diseño pendiente de validación y no como resultado medido. Consulta las instrucciones específicas del issue del equipo y la docente antes de crear recursos facturables.

[Guía de laboratorios y práctica complementaria](../laboratorios/03-serving.md) · [Rúbricas](../rubricas/README.md)
