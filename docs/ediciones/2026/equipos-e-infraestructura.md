# Equipos e infraestructura · Edición 2026

**Proyecto:** Plataforma Inteligente Wellness 2.0.  
**Fuente:** issues de Computación Acelerada del Sprint 1 de cada equipo, consultados durante la revisión documental. Esta ficha consolida las asignaciones, no certifica que se hayan ejecutado los experimentos ni cambia los issues.

| Equipo | Proyecto | Acelerador asignado | Encoder experimental | Calidad | Issue Sprint 1 |
|---|---|---|---|---|---|
| [1](https://github.com/YaskCode-laboratory/wellness-platform-team1) | RunCoach AI | Trillium v6e | MiniLM multilingüe | Recall@5 por documento | [#41](https://github.com/YaskCode-laboratory/wellness-platform-team1/issues/41) |
| [2](https://github.com/YaskCode-laboratory/wellness-platform-team2) | Sistema Nutricional Inteligente B2B2C | Trillium v6e | MiniLM multilingüe | Hit@3 por fragmento | [#50](https://github.com/YaskCode-laboratory/wellness-platform-team2/issues/50) |
| [3](https://github.com/YaskCode-laboratory/wellness-platform-team3) | QuickBurn AI | Trillium v6e | MiniLM multilingüe | Recall@5 por consulta | [#35](https://github.com/YaskCode-laboratory/wellness-platform-team3/issues/35) |
| [4](https://github.com/YaskCode-laboratory/wellness-platform-team4) | VitalSync | Trillium v6e | MiniLM multilingüe | Recall@5 por documento | [#47](https://github.com/YaskCode-laboratory/wellness-platform-team4/issues/47) |
| [5](https://github.com/YaskCode-laboratory/wellness-platform-team5) | SeniorVital 2.0 | NVIDIA GPU compatible con CUDA | MiniLM L6 | Recall@5 por categoría | [#34](https://github.com/YaskCode-laboratory/wellness-platform-team5/issues/34) |
| [6](https://github.com/YaskCode-laboratory/wellness-platform-team6) | Wellness Lift | Trillium v6e | MiniLM multilingüe | Recall@5 por categoría | [#62](https://github.com/YaskCode-laboratory/wellness-platform-team6/issues/62) |

**Identificadores de encoder:**

- Equipos 1, 2, 3, 4 y 6: `sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2`.
- Equipo 5: `sentence-transformers/all-MiniLM-L6-v2`.

Los corpus, conjuntos de evaluación, identificadores de referencia y tratamientos de casos especiales se especifican en cada issue. No compare directamente Hit@3 con Recall@5 ni agregue métricas de conjuntos de prueba distintos como si fueran equivalentes.

## Configuraciones de referencia del Sprint 1

| Parámetro | Equipos TPU (1, 2, 3, 4 y 6) | Equipo GPU (5) |
|---|---|---|
| Infraestructura | Compute Engine, `ct6e-standard-1t` | GPU NVIDIA compatible con CUDA disponible; referencia cloud `g2-standard-4` con NVIDIA L4 de 24 GB |
| Chips/dispositivos | Un chip Trillium v6e, topología 1×1, un host | Una GPU en la configuración de referencia |
| Región/zona recomendada en los issues | `us-east1-d` (alternativa `us-east5-a`) | `us-central1-b` si utiliza la referencia cloud |
| Software | Python, PyTorch + TorchTPU, Transformers, libtpu compatible | Python, PyTorch + CUDA, Sentence Transformers y driver compatible |
| Línea base | CPU y TPU en condiciones comparables | CPU y GPU en condiciones comparables |
| Límite definido en los issues | Hasta cuatro horas de uso del acelerador en Sprint 1 | Hasta cuatro horas de uso del acelerador en Sprint 1 |

Las recomendaciones de zona y máquina se transcriben de los issues; no equivalen a capacidad, cuota, acceso, tarifa vigente o cobertura de créditos verificados. Confirme todos estos aspectos antes de aprovisionar y registre el hardware real. El límite de cuatro horas de los issues solo corresponde al Sprint 1; no se extrapola automáticamente a los demás sprints.

## Continuidad de los experimentos

- **Sprint 1:** ensayo reproducible del encoder local, con revisión de pesos y tokenizer, pooling, normalización, lote, precisión y corpus fijos. Si cambia el encoder, genere embeddings coherentes de consultas y corpus en un índice experimental separado; no mezcle vectores incompatibles.
- **Sprint 2:** seleccionar la intervención a partir de la evidencia del Sprint 1. El ajuste de modelos solo se aplicará en un alcance autorizado y justificado; no es requisito general para todos los equipos.
- **Sprint 3:** convertir la variante seleccionada en servicio e integrarla con Wellness, dentro del entorno y presupuesto autorizados.

## Estado de las instrucciones

En la revisión, los seis issues de Sprint 1 estaban abiertos. La guía docente establece CPU como referencia, mientras que los issues todavía contienen la condición «Si se incluye CPU». La unificación textual de los issues queda pendiente de una decisión posterior de la docente. Esta ficha no modifica instrucciones individuales, fechas, criterios publicados en esos issues ni acredita cumplimiento.

[Protocolo de evidencias](../../laboratorios/protocolo.md) · [Guía de infraestructura y costos](../../recursos/infraestructura.md) · [Volver a la edición](README.md)
