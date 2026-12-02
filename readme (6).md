# Algoritmos genéticos

## Datos de los integrantes

- **Integrante(s):** Alejandro del Jesus Diaz Lopez *(agrega aquí a los demás integrantes del equipo)*
- **Matrícula:** 191087
- **Materia:** Programación avanzada (IA)
- **Profesor:** Jesús Alejandro Flores Hernández
- **Facultad:** Facultad de Ciencias de la Información, UNACAR

## Descripción

Resumen de los conceptos teóricos de los algoritmos genéticos y ejemplo con PyGAD: encontrar 6 pesos que cumplan `w1·4 + w2·(−2) + w3·3.5 + w4·5 + w5·(−11) + w6·(−4.7) = 44`.

## Archivos

| Archivo | Contenido |
| ------- | --------- |
| [`01-resumen-algoritmos-geneticos.md`](01-resumen-algoritmos-geneticos.md) | Resumen completo de los 9 conceptos teóricos, parámetros y resultados |
| [`02-presentacion-algoritmos-geneticos.pptx`](02-presentacion-algoritmos-geneticos.pptx) | Presentación: teoría, problema, explicación del código y resultados (13 diapositivas) |
| [`alg_gene_1_ejecutado.ipynb`](alg_gene_1_ejecutado.ipynb) | Notebook del profesor, ejecutado, con salidas y gráfica |
| [`alg_gene_1.ipynb`](alg_gene_1.ipynb) | Notebook original |

## Resultado de la ejecución

Mejores pesos `[0.6218, 5.6157, 2.8344, 2.3084, −2.3928, −1.0562]` → salida 44.0034 (objetivo 44), error absoluto 0.003366, fitness 297.02.

Para repetirlo en Colab: abrir el notebook, ejecutar la primera celda (`!pip install pygad`) y después **Entorno de ejecución → Ejecutar todo**.
