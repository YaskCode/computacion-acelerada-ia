# Herramientas, infraestructura y costos

| Escenario | Entorno | Comprobación previa |
|---|---|---|
| Desarrollo y línea base | Python local, Codespaces o Colab | Versiones, memoria, acceso al repositorio y backend CPU |
| Ejecución TPU | PyTorch + TorchTPU, JAX, TensorFlow o PyTorch/XLA según compatibilidad | Backend real, tipo de TPU, memoria, topología, runtime, región y cuota cuando aplique |
| Ejecución GPU | PyTorch + CUDA para NVIDIA compatible, o framework/backend compatible | Dispositivo real, driver, versión CUDA, memoria, soporte de operaciones y cuota cuando aplique |
| Serving e integración | Contenedor local o servicio cloud, por ejemplo Cloud Run, Kubernetes o Vertex AI según arquitectura | Contrato, acceso, región, cuotas, observabilidad y configuración de escalado aplicable |

## Selección de framework y herramientas

- **CPU:** mismo modelo, datos y semántica de la carga de referencia, con versiones fijadas.
- **TPU:** TorchTPU es una ruta nativa de PyTorch en TPU; no debe confundirse con PyTorch/XLA clásico. Selecciona un entorno compatible con el backend y comprueba el dispositivo desde el framework. JAX es otra ruta de programación, no una dependencia obligatoria del proyecto.
- **GPU NVIDIA:** PyTorch con CUDA cuando sea compatible; registra hardware, driver y versión del entorno. No es obligatorio usar OpenXLA para una carga CUDA.
- **Profiling y serving:** usa herramientas del framework (por ejemplo, XProf/TorchTPU, JAX profiler o profiler PyTorch/CUDA según disponibilidad), y un servidor de inferencia compatible con la carga. GKE es una referencia de orquestación; un servicio local u otro entorno autorizado puede servir para validar integración.

Los aceleradores, modelos, límites y zonas asignados por periodo se consultan en [ediciones académicas](../ediciones/README.md). Verifica compatibilidad, precios, cuotas, capacidad y cobertura de créditos antes de crear recursos; una cuota aprobada no garantiza disponibilidad.

GitHub conserva decisiones, entregas y evidencias. Mermaid facilita diagramas, Docker facilita empaquetado y Hugging Face puede proveer modelos o datasets con licencias compatibles. El equipo fija dependencias, versiones del modelo y origen de datos.

Antes de usar recursos facturables, confirma permisos, SKU, región, unidad de cobro y límites del proyecto. Estima cada partida como cantidad × tarifa de la unidad correspondiente. Suma cómputo, almacenamiento, tráfico, administración del cluster, balanceadores y observabilidad aplicables. Separa costo bruto estimado, consumo real y cobertura de créditos. Para costo por mil solicitudes exitosas, divide el costo del escenario entre las solicitudes exitosas del mismo periodo y multiplica por mil. Registra moneda, fecha, fuente, supuestos y distinción entre estimación y factura. Define tiempo máximo de uso y verifica la eliminación de recursos temporales.

- [Precios de Cloud TPU](https://cloud.google.com/tpu/pricing)
- [Precios de Vertex AI](https://cloud.google.com/vertex-ai/pricing)
- [Calculadora de Google Cloud](https://cloud.google.com/products/calculator)
