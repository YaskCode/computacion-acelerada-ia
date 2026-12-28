# Laboratorio 3B · Serving y Autoescalado sobre TPU Trillium en GKE

**Tema 3:** Escalabilidad e Infraestructura para Aplicaciones Modernas de IA  
**Tipo:** caso de estudio de serving, observabilidad y escalabilidad · preparación directa para el [Sprint 3](../sprints/03-escalar.md)

## Recursos oficiales

- [Serve an LLM using TPU Trillium on GKE with vLLM — Google Cloud](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/serve-vllm-tpu)
- [Best practices for autoscaling LLM inference workloads with TPUs — Google Cloud](https://docs.cloud.google.com/kubernetes-engine/docs/best-practices/machine-learning/inference/autoscaling-tpu)

## Propósito y descripción

Después de comprender la infraestructura de GKE en el Laboratorio 3A, estudiaremos cómo convertir un componente de IA en un servicio de inferencia que recibe solicitudes, ofrece respuestas y puede incrementar o reducir su capacidad según la demanda.

El tutorial principal utiliza Llama 3.1 70B, vLLM y TPU Trillium en GKE. Su configuración de referencia emplea una máquina `ct6e-standard-8t`, mayor que la configuración de un chip utilizada en los experimentos de los equipos TPU de Wellness 2.0. Se estudia como patrón arquitectónico, no como un despliegue completo obligatorio.

**Flujo de una solicitud:** usuario/aplicación → endpoint → Service → Pod → servidor de inferencia → TPU → respuesta.

El endpoint y el Service encaminan las solicitudes; la TPU ejecuta las operaciones del modelo. El Deployment administra los Pods y el HPA ajusta el número deseado de réplicas a partir de métricas.

## Objetivo

Analizar una arquitectura de serving sobre TPU Trillium y comprender cómo exponer un componente de IA mediante un endpoint de inferencia, observar su rendimiento y diseñar una política de autoescalado acorde con la demanda y el presupuesto.

## ¿Qué aprenderá?

- Diferenciar una ejecución experimental del modelo y un servicio de inferencia.
- Comprender el papel de vLLM como servidor de LLM, así como Deployment, Pod, réplica, Service, LoadBalancer y endpoint.
- Identificar cómo se vincula una réplica con la infraestructura TPU disponible.
- Seguir el recorrido de una solicitud y de su respuesta.
- Relacionar solicitudes, colas, latencia, throughput, utilización, memoria y errores.
- Comprender el papel de Cloud Monitoring y las métricas del servidor.
- Explicar el funcionamiento de HPA (Horizontal Pod Autoscaler), sus objetivos, mínimo y máximo de réplicas y tiempo de reacción.
- Distinguir el escalado de Pods del escalado de nodos, y reconocer su impacto en la capacidad, disponibilidad y costo.

## Actividades

1. Abra ambos recursos; utilice la variante Standard del tutorial principal para dar continuidad al Laboratorio 3A.
2. Identifique modelo, framework de serving, tipo de TPU, topología, cluster, configuración del node pool y requisitos de memoria.
3. Localice el Deployment del servidor y registre el número inicial de réplicas, aceleradores solicitados por réplica, imagen del contenedor y configuración de carga del modelo.
4. Localice el Service, el LoadBalancer y el endpoint de inferencia. Explique cómo se encamina una solicitud al Pod disponible y cómo se devuelve el resultado.
5. Distinga el control de acceso, la salud del servicio y las condiciones de disponibilidad que debe tener una arquitectura de producción. No exponga públicamente endpoints con datos sensibles o sin controles adecuados.
6. Localice las métricas del servidor vLLM y la configuración de HPA del tutorial. Identifique el indicador de solicitudes en espera, el valor objetivo, los límites de réplicas y el Deployment administrado.
7. Revise la guía complementaria de autoescalado: estudia específicamente JetStream en TPU (por ejemplo, backlog de prefill y ocupación de slots). Compare el significado de estas señales con las de vLLM; no copie sus nombres de métricas como si fueran intercambiables.
8. Analice el siguiente escenario de demanda y explique cuándo se requieren nodos adicionales, la espera de disponibilidad y carga del modelo antes de que una nueva réplica atienda tráfico.
9. Identifique cómo usar Cloud Monitoring, logs y métricas para comparar demanda, latencia, throughput, errores, utilización, réplicas y costo.
10. Traslade el patrón al componente de IA de su equipo. Proponga un contrato de inferencia, señal de escalado, límites de réplicas y validación de rendimiento, calidad y costo.
11. Distinga en sus conclusiones qué se ha analizado, qué se ha implementado y qué se ha medido efectivamente.

### Flujo conceptual de serving

```mermaid
flowchart LR
    U[Usuario o aplicación] --> E[Endpoint]
    E --> S[Service]
    S --> P[Pod disponible]
    P --> I[Servidor de inferencia]
    I --> T[TPU]
    T --> I
    I --> R[Respuesta al cliente]
```

El LoadBalancer, cuando se utiliza, proporciona acceso al Service según la arquitectura; el servidor de inferencia se ejecuta dentro del Pod. La respuesta retorna al cliente a través de la ruta del servicio.

### Flujo conceptual de autoescalado

```mermaid
flowchart TD
    A[Aumenta la demanda] --> B[Aumenta la cola o utilización]
    B --> C[HPA evalúa la métrica configurada]
    C --> D[Aumenta el número deseado de réplicas]
    D --> E[Planificación y arranque de Pods]
    E --> F[Réplicas listas con capacidad disponible]
    F --> G[Aumenta la capacidad del servicio]
```

El HPA no crea chips directamente ni garantiza un incremento inmediato de capacidad: si no existen recursos disponibles, los Pods pueden quedar pendientes hasta que haya nodos compatibles y cuota/capacidad suficientes. La reducción de demanda puede permitir disminuir réplicas según la política configurada.

## Resultado esperado

Explicar ambos flujos y reconocer que el despliegue de una aplicación de IA exige considerar conjuntamente infraestructura, serving, endpoint, escalabilidad, observabilidad, rendimiento, disponibilidad y costos.

El estudiante deberá justificar qué se adapta al proyecto, qué señal usaría para escalar, cómo comprobaría el comportamiento bajo carga y qué implicaciones tendría agregar réplicas.

## Evidencias sugeridas

Diagrama de serving y autoescalado, identificación de los componentes del tutorial, ficha de recursos y señales de escalado, análisis de una condición de demanda y su respuesta esperada, propuesta adaptada al componente real de Wellness 2.0 y distinción entre resultados medidos y diseño pendiente.

Si se realiza una prueba autorizada, adjunte evidencia del endpoint, carga, métricas y estado de las réplicas. No presente como observado un autoescalado que solo se haya diseñado.

## Uso de recursos y créditos

No es obligatorio desplegar Llama 3.1 70B, utilizar vLLM ni reproducir su infraestructura TPU de ocho chips o el HPA en Google Cloud. El laboratorio es principalmente un caso de estudio de arquitectura. Para una prueba práctica, utilice solamente recursos autorizados por la docente, establezca presupuesto, tiempo máximo y límites de escalado, y elimine al finalizar los recursos temporales creados: workloads, node pools o cluster, servicios externos, almacenamiento y otros recursos asociados cuando corresponda. Compruebe el consumo; no elimine recursos compartidos.

## ¿Cómo apoya al Sprint 3?

Es una referencia directa para convertir el componente optimizado en un servicio integrado con Wellness 2.0, diseñar su escalabilidad y evaluar su comportamiento bajo carga. Adapte el servidor de inferencia, el modelo, el acelerador, el contrato, la observabilidad y el presupuesto a su carga real. El equipo GPU aplica el patrón con tecnología compatible. Si no dispone de acceso cloud, implemente y compruebe el servicio en el entorno permitido según el issue del equipo, y documente el diseño y validación cloud pendientes.

[Volver a los laboratorios del Tema 3](03-serving.md) · [Laboratorio 3A](03a-tpu-gke.md) · [Sprint 3](../sprints/03-escalar.md)
