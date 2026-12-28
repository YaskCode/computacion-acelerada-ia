# Laboratorios Tema 1 · Primer contacto con TPU usando JAX y TorchTPU

Antes de utilizar la infraestructura específica del Sprint 1, realizaremos dos experiencias introductorias con recursos oficiales: identificación de dispositivos, operaciones tensoriales y dos rutas de programación para TPU.

| Laboratorio | Recurso oficial | Enfoque |
|---|---|---|
| [1A · TPUs in Colab — JAX](01a-jax-colab.md) | [Abrir Colab](https://colab.research.google.com/notebooks/tpu.ipynb) | Backend, `jax.Array`, mesh, sharding y `jax.jit` |
| [1B · Introducción a TorchTPU desde PyTorch](01b-torchtpu.md) | [Abrir Colab](https://colab.research.google.com/github/google-pytorch/torch_tpu/blob/0.2.0-docs/docs/notebooks/intro_to_torchtpu.ipynb) · [Guía](https://github.com/google-pytorch/torch_tpu/blob/main/docs/intro_to_torchtpu.md) | `torch.device("tpu")`, tensores, multiplicación matricial y transferencia a CPU |

## Uso de recursos y créditos

Utilice preferentemente los runtimes TPU administrados de Google Colab. El nivel gratuito no consume por sí mismo créditos del proyecto Google Cloud, pero la disponibilidad de TPU, el hardware y los límites no están garantizados ([FAQ de Colab](https://research.google.com/colaboratory/faq.html)). Si no dispone de un runtime compatible, documente la limitación y consulte a la docente antes de aprovisionar infraestructura facturable.

Reserve los créditos del proyecto para las ejecuciones controladas de los sprints. Colab es un entorno didáctico, no una sustitución de la infraestructura asignada a cada equipo.

## Relación con el Sprint 1

Los laboratorios enseñan a reconocer el acelerador y verificar la ejecución. En el [Sprint 1](../sprints/01-ejecutar.md), cada equipo debe trasladar esos conocimientos a su componente real de Wellness 2.0, usando CPU como referencia y el acelerador asignado, con un script reproducible, configuración, comando, commit, evidencia y métricas de calidad y rendimiento. Los notebooks introductorios no sustituyen el script ni las evidencias del sprint.

## Práctica complementaria · Ejecución y selección de infraestructura

Material de consulta, no constituye un tercer laboratorio obligatorio. El ejemplo docente utiliza JAX; traslade el método de medición y control de calidad al framework y backend asignados, por ejemplo PyTorch + TorchTPU o PyTorch + CUDA, sin obligación de migrar el componente a JAX.

**Objetivo.** Detectar el backend, medir una carga tensorial y decidir cómo trasladar el procedimiento a un componente Wellness.

1. En un entorno Python aislado instala JAX según la [guía oficial](https://docs.jax.dev/en/latest/installation.html). Para una línea base CPU usa `python -m pip install jax` y `JAX_PLATFORMS=cpu python bench.py` en una shell POSIX. Conserva las versiones con `python -m pip freeze`. En GPU o TPU utiliza la instalación compatible del entorno y verifica el dispositivo impreso antes de registrar la ejecución.
2. Guarda este ejemplo docente como `bench.py`. El tiempo de la primera llamada incluye compilación cuando corresponda. La medición posterior excluye la preparación y transferencia inicial del tensor.

```python
from statistics import median
from time import perf_counter

import jax
import numpy as np

def multiply(matrix):
    return matrix @ matrix.T

def measure(operation, matrix):
    start = perf_counter()
    result = operation(matrix).block_until_ready()
    return (perf_counter() - start) * 1000, result

host_matrix = np.random.default_rng(0).random((512, 512), dtype=np.float32)
matrix = jax.device_put(host_matrix, jax.devices()[0]).block_until_ready()
print(jax.__version__, jax.default_backend(), jax.devices(), matrix.shape, matrix.dtype)
reference = host_matrix @ host_matrix.T

for label, operation in (("sin jit explícito", multiply), ("jit", jax.jit(multiply))):
    first_ms, result = measure(operation, matrix)
    for _ in range(3):
        measure(operation, matrix)
    samples = [measure(operation, matrix)[0] for _ in range(30)]
    np.testing.assert_allclose(np.asarray(result), reference, rtol=1e-4, atol=1e-4)
    print(label, "primera llamada ms:", first_ms, "mediana ms:", median(samples))
    print("muestras ms:", samples)
```

3. Repite en los dispositivos disponibles con el [protocolo](protocolo.md). En el equipo, sustituye el ejemplo por una carga delimitada de Wellness, como embeddings locales o una operación de inferencia, y define su prueba de equivalencia.

**Resultado esperado.** Backend identificado, verificación numérica y muestras por ejecución. **Evidencia.** Comando, entorno, salida cruda, tabla, diagrama de ejecución y limitaciones. El ejemplo sintético valida el instrumento. La evidencia del componente corresponde al [Sprint 1](../sprints/01-ejecutar.md).
