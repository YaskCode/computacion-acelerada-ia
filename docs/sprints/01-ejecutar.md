# Sprint técnico 1 · Preparación de la infraestructura y ejecución acelerada del proyecto

**Entrega:** 10/11/2026 · **Peso:** 15 %.

Prepara un entorno reproducible para ejecutar un componente de IA de Wellness 2.0. Caracteriza entradas, modelo, operaciones, dependencias remotas, dimensiones y recursos. Evalúa CPU, GPU y TPU según compatibilidad, disponibilidad y perfil de la carga. Selecciona el framework y backend compatible con la carga y el acelerador asignado (por ejemplo, TorchTPU para PyTorch en TPU), y justifica el entorno y la estrategia de compilación cuando corresponda.

- **Diseño.** Diagrama del flujo de datos y cómputo, descripción de la carga y decisión de infraestructura.
- **Implementación.** Commit, dependencias, comandos y evidencia de ejecución del componente. Identifica dónde se aplica XLA, cuando corresponda.
- **Evaluación inicial.** Tiempo, recursos, comparación cuando sea viable y limitaciones por dispositivo. Documenta la ruta CPU y los pasos de validación pendientes cuando falte acelerador.

## Preparación: laboratorios del Tema 1

- [1A · TPUs in Colab — JAX](../laboratorios/01a-jax-colab.md): detección de dispositivos, operaciones y distribución de arrays.
- [1B · Introducción a TorchTPU desde PyTorch](../laboratorios/01b-torchtpu.md): selección del dispositivo, operaciones y verificación de ejecución.

Estos laboratorios son preparatorios. Utiliza el acelerador asignado a tu equipo, conserva la línea base CPU y entrega el script reproducible y las métricas del componente real. El notebook de Colab no reemplaza la evidencia del sprint. Consulta las instrucciones específicas del issue del equipo.

[Guía de laboratorios y práctica complementaria](../laboratorios/01-ejecucion.md) · [Rúbricas](../rubricas/README.md)
