# Laboratorio 1B · Introducción a TorchTPU desde PyTorch

**Tema 1:** Fundamentos de la Computación Acelerada para IA  
**Tipo:** laboratorio introductorio complementario · preparación para el [Sprint 1](../sprints/01-ejecutar.md)

## Recursos oficiales

- [Abrir Introduction to TorchTPU — Colab](https://colab.research.google.com/github/google-pytorch/torch_tpu/blob/0.2.0-docs/docs/notebooks/intro_to_torchtpu.ipynb)
- [Guía oficial: Introduction to TorchTPU](https://github.com/google-pytorch/torch_tpu/blob/main/docs/intro_to_torchtpu.md)

## Propósito y descripción

TorchTPU es un backend nativo de código abierto que permite ejecutar operaciones PyTorch en TPU utilizando la semántica habitual de PyTorch. En lugar de seleccionar `torch.device("cpu")`, se selecciona `torch.device("tpu")` en un entorno compatible con TorchTPU.

**Flujo:** Google Colab → PyTorch → TorchTPU → dispositivo TPU → operación → resultado → CPU (cuando sea necesario inspeccionarlo).

Todavía no se pretende ejecutar el encoder completo de Wellness 2.0 ni optimizarlo.

## Objetivo

Ejecutar una operación PyTorch sobre TPU con TorchTPU y comprobar explícitamente que los tensores se encuentran en el acelerador.

## ¿Qué aprenderá?

- Reconocer el papel de PyTorch, TorchTPU y el hardware TPU.
- Seleccionar el dispositivo y crear tensores directamente en el acelerador.
- Ejecutar una multiplicación matricial y comprobar el dispositivo del tensor.
- Transferir un resultado desde TPU a CPU para inspeccionarlo.
- Distinguir esta ruta de ejecución de la estudiada con JAX en el Laboratorio 1A.

## Actividades

1. Abra el notebook y la guía oficial. Habilite un runtime TPU compatible y siga las instrucciones de configuración del entorno.
2. Importe PyTorch y compruebe que el backend TorchTPU está disponible. Si no reconoce el dispositivo TPU, registre el error y verifique las dependencias y el runtime; no sustituya silenciosamente TPU por CPU.
3. Seleccione `torch.device("tpu")`.
4. Cree dos tensores directamente en el dispositivo y ejecute su multiplicación matricial.
5. Imprima el dispositivo de los tensores y del resultado antes de transferirlo.
6. Transfiera el resultado a CPU e inspeccione su valor y dimensiones.
7. Registre la salida y explique el recorrido de los datos.

### Ejemplo docente

Después de preparar el entorno siguiendo el notebook oficial, puede utilizar este ejemplo de comprobación:

```python
import torch

device = torch.device("tpu")
a = torch.ones((2, 3), device=device)
b = torch.ones((3, 2), device=device)
c = a @ b

print("Entrada:", a.device)
print("Resultado:", c.device)
print("Resultado en CPU:", c.cpu())
```

El resultado numérico esperado es una matriz 2 × 2 con todas sus entradas iguales a 3. El resultado en el acelerador debe identificarse como TPU antes de llamar a `.cpu()`. Este mecanismo de TorchTPU no es el mismo que la selección del dispositivo en PyTorch/XLA clásico.

## Resultado esperado

Una operación PyTorch ejecutada en TPU, evidencia explícita de su dispositivo y comprensión del traslado del resultado al host.

## Evidencias sugeridas

Configuración y versiones del entorno, dispositivo de entrada y resultado antes de la transferencia, salida numérica obtenida en CPU y una breve comparación conceptual con JAX. Registre cualquier incompatibilidad o falta de TPU.

## ¿Cómo apoya al Sprint 1?

Prepara a los equipos para comprobar el backend y la ejecución real de una operación antes de ejecutar su componente de IA en el acelerador asignado. La prueba matricial es introductoria, no reemplaza la línea base reproducible de inferencia ni sus métricas. La optimización y la compilación avanzada pertenecen a etapas posteriores.

[Volver a los laboratorios del Tema 1](01-ejecucion.md) · [Laboratorio 1A](01a-jax-colab.md) · [Sprint 1](../sprints/01-ejecutar.md)
