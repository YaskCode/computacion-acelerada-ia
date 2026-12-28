# Laboratorio 1A · TPUs in Colab — JAX

**Tema 1:** Fundamentos de la Computación Acelerada para IA  
**Tipo:** laboratorio introductorio principal · preparación para el [Sprint 1](../sprints/01-ejecutar.md)

## Recurso oficial

- [Abrir TPUs in Colab — JAX](https://colab.research.google.com/notebooks/tpu.ipynb)
- [JAX: arrays distribuidos y paralelización automática](https://docs.jax.dev/en/latest/notebooks/Distributed_arrays_and_automatic_parallelization.html)

## Propósito y descripción

Primer contacto con un acelerador TPU desde Google Colab. Se identifican los dispositivos disponibles, se ejecutan operaciones tensoriales y se estudia cómo los datos de un `jax.Array` pueden colocarse o distribuirse entre dispositivos mediante una malla (*mesh*) y una estrategia de distribución (*sharding*).

**Flujo:** Google Colab → JAX → `jax.Array` → mesh y sharding → ejecución en TPU.

## Objetivo

Ejecutar operaciones tensoriales en TPU con JAX y comprender cómo se pueden distribuir datos y operaciones en varios dispositivos.

## ¿Qué aprenderá?

- Habilitar el runtime TPU y reconocer el backend y los dispositivos detectados por JAX.
- Identificar un `jax.Array` y la ubicación de sus datos.
- Distinguir un dispositivo, una malla y una estrategia de sharding.
- Utilizar `jax.jit` para compilar una función y relacionar JAX, compilación y ejecución.
- Diferenciar la operación tensorial de la distribución física de los datos.

## Actividades

1. Abra el notebook oficial y seleccione un runtime TPU disponible.
2. Ejecute la comprobación de dispositivos. Registre la versión de JAX, el backend y la cantidad de dispositivos observados.
3. Ejecute las primeras operaciones propuestas y observe la representación de un `jax.Array`.
4. Ejecute el ejemplo de malla y sharding; identifique qué fragmentos se ubican en cada dispositivo. El notebook utiliza ocho dispositivos y una malla de ejemplo 4 × 2; si el runtime no ofrece ocho dispositivos, documente la limitación y no presente el ejemplo original como ejecutado.
5. Ejecute al menos una operación con `jax.jit` y observe el resultado. Si mide tiempos, espere a que termine el cálculo (por ejemplo, con `block_until_ready()`).
6. Explique qué datos se distribuyen y entre cuántos dispositivos.

## Resultado esperado

Una operación ejecutada correctamente en TPU y una explicación del flujo Python → JAX → compilación → TPU, incluyendo la diferencia entre colocar un array en un único dispositivo y distribuirlo.

## Evidencias sugeridas

Salida de la detección de dispositivos, resultado tensorial, visualización o descripción del sharding, resultado de la operación compilada y breve explicación de las limitaciones del entorno. Si una parte no se pudo ejecutar, registre el motivo.

## ¿Cómo apoya al Sprint 1?

Permite reconocer el hardware real, el backend y la relación entre datos, operaciones y dispositivos antes de medir un componente de Wellness 2.0. El ejemplo multidispositivo de Colab **no equivale** a la infraestructura de un chip Trillium asignada a los equipos TPU ni constituye la línea base del proyecto. No es necesario trasladar el sharding del notebook al Sprint 1.

[Volver a los laboratorios del Tema 1](01-ejecucion.md) · [Continuar con el Laboratorio 1B](01b-torchtpu.md) · [Sprint 1](../sprints/01-ejecutar.md)
