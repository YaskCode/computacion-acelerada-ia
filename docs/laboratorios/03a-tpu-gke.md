# Laboratorio 3A · Infraestructura TPU en GKE Standard

**Tema 3:** Escalabilidad e Infraestructura para Aplicaciones Modernas de IA  
**Tipo:** laboratorio guiado principal de análisis de infraestructura · preparación para el [Sprint 3](../sprints/03-escalar.md)

## Recurso oficial

- [Deploy TPU workloads in GKE Standard — Google Cloud](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/tpus)

## Propósito y descripción

Después de ejecutar un componente de IA en el Sprint 1 y optimizarlo en el Sprint 2, cambiaremos el nivel de abstracción: de la ejecución experimental sobre CPU, GPU o TPU a la infraestructura administrada que orquesta cargas de IA.

Google Kubernetes Engine (GKE) permite gestionar workloads de Kubernetes sobre infraestructura acelerada. La guía oficial se utiliza para estudiar los clusters, nodos y node pools, Pods, solicitudes de recursos, topologías TPU, cuotas, disponibilidad y monitoreo. No se pretende formar administradores de Kubernetes ni reproducir obligatoriamente todos los ejemplos.

**Flujo conceptual:** modelo/componente → workload → Pod → infraestructura GKE (nodo y TPU) → métricas.

## Objetivo

Comprender cómo una carga de IA puede desplegarse sobre TPU administrada mediante GKE Standard, identificando los componentes entre el código del modelo y los recursos físicos de ejecución.

## ¿Qué aprenderá?

- Qué función cumple Kubernetes y qué aporta GKE como plataforma administrada.
- Diferenciar cluster, node pool, nodo, Pod y workload (por ejemplo, Job o Deployment).
- Reconocer un TPU node pool, la topología de una TPU y la relación entre chips, nodos y Pods.
- Identificar cómo un workload solicita aceleradores y cómo las restricciones de planificación orientan al scheduler.
- Distinguir cuota, disponibilidad regional o zonal y compatibilidad de hardware y software.
- Reconocer cómo verificar el estado del workload y su acceso efectivo al acelerador.
- Identificar métricas de utilización, memoria y salud de los recursos, según la configuración de monitoreo.
- Relacionar infraestructura, escalabilidad, disponibilidad y costo.

## Actividades

1. Abra y revise la guía oficial. Identifique los elementos de la arquitectura: cluster GKE Standard, node pool, nodo, TPU, Pod y workload.
2. Revise las generaciones de TPU y los tipos de máquina presentados. Identifique región o zona, topología, cantidad de chips y modalidad de aprovisionamiento.
3. Localice cómo se comprueban las cuotas requeridas y la capacidad disponible. Distinga la cuota de Compute Engine usada para los node pools de GKE de la cuota de la API Cloud TPU usada al crear TPUs directamente; una cuota concedida no garantiza capacidad.
4. Localice la configuración de un TPU node pool y analice uno de los manifiestos oficiales.
5. Identifique los selectores de acelerador y topología y la solicitud de chips mediante el recurso extendido `google.com/tpu`. Relacione estos campos con los nodos compatibles.
6. Identifique cómo verificar el cluster, nodos, Pods y workloads. En una prueba autorizada, consulte sus estados con herramientas como `kubectl get nodes`, `kubectl get pods`, `kubectl describe pod` y los logs de la carga; compruebe también el dispositivo desde el framework.
7. Revise las métricas de TPU y salud de los nodos y node pools que aparecen en la guía. Identifique las condiciones de exportación y dónde se consultarían en Cloud Monitoring.
8. Elabore un diagrama de la arquitectura y ubique el componente de Wellness 2.0, su imagen o script, el modelo, los recursos de cómputo y las métricas.
9. Registre qué elementos de esta arquitectura requiere su equipo y cuáles estudiará exclusivamente como propuesta.

### Guía de lectura del manifiesto

| Campo o componente | Qué identificar |
|---|---|
| Node pool y tipo de máquina | Disponibilidad y hardware compatible |
| `cloud.google.com/gke-tpu-accelerator` | Tipo de acelerador del nodo |
| `cloud.google.com/gke-tpu-topology` | Topología de los chips en la configuración |
| `resources.requests/limits` → `google.com/tpu` | Cantidad de chips requerida por el contenedor |
| Imagen, comando, puertos | Entorno y ejecución de la carga |
| Estado, eventos y logs | Planificación, arranque y ejecución real |

Los valores concretos deben verificarse para la generación, región, tipo de máquina y versión de GKE elegidos. No copie configuraciones de otra topología como si fueran compatibles con su proyecto.

## Resultado esperado

Explicar cómo Kubernetes incorpora una capa de orquestación entre la aplicación y la infraestructura física, y cómo el workload se ejecuta en Pods ubicados en nodos compatibles que disponen del acelerador.

El diagrama debe distinguir la relación de administración (cluster → node pool → nodo) de la relación de ejecución (workload → Pod/contenedor → TPU). Las métricas permiten observar estos componentes; no forman parte del recorrido de cómputo.

## Evidencias sugeridas

Diagrama de infraestructura, ficha de hardware y recursos propuestos, fragmento identificado del manifiesto con explicación de los campos, comprobaciones y métricas que usaría. Si realiza una prueba autorizada, adjunte estados, logs y evidencia del dispositivo; si no, indique explícitamente que se trata de análisis de documentación y diseño.

## Uso de recursos y créditos

El laboratorio es principalmente de análisis guiado. No es obligatorio crear una TPU o mantener un cluster GKE activo. Una VM TPU utilizada en los sprints no se convierte automáticamente en un node pool GKE. Antes de cualquier ejecución facturable, consulte a la docente y verifique cuota, capacidad, costo total, límite temporal y permisos. Elimine los recursos temporales que haya creado con autorización y compruebe el consumo posterior.

## ¿Cómo apoya al Sprint 3?

Permite diseñar una infraestructura administrada para el componente optimizado de Wellness 2.0. Use el acelerador y el alcance asignados: el equipo GPU adapta el mismo patrón a los recursos y node pools compatibles con GPU. GKE/TPU es una arquitectura de referencia, no una exigencia de aprovisionamiento para todos los equipos.

[Volver a los laboratorios del Tema 3](03-serving.md) · [Continuar con el Laboratorio 3B](03b-serving-autoescalado.md) · [Sprint 3](../sprints/03-escalar.md)
