# Resumen: conceptos teóricos de los algoritmos genéticos

**Autor:** Alejandro del Jesus Diaz Lopez · Matrícula 191087 *(agrega aquí a los demás integrantes del equipo)*
**Materia:** Programación avanzada (IA) · FCI UNACAR · Profesor: Jesús Alejandro Flores Hernández

## ¿Qué es un algoritmo genético?

Un algoritmo genético (AG) es un método de búsqueda y optimización inspirado en la evolución biológica. En lugar de calcular la solución con una fórmula, mantiene un grupo de soluciones posibles, las evalúa, deja que las mejores se "reproduzcan" y genera una nueva generación un poco mejor. Se repite hasta que la solución es suficientemente buena o se acaban las generaciones.

El ciclo es:

1. Crear una población inicial al azar.
2. Evaluar el fitness de cada individuo.
3. Seleccionar a los mejores como padres.
4. Cruzar a los padres para obtener hijos (herencia).
5. Mutar algunos genes de los hijos (variación).
6. Formar la nueva generación y volver al paso 2.

## Los 9 conceptos

| # | Concepto | Definición | En el ejemplo del Colab |
| - | -------- | ---------- | ----------------------- |
| 1 | **Población** | Conjunto de soluciones candidatas que coexisten en una generación. | 10 individuos (`sol_per_pop=10`). |
| 2 | **Individuo / cromosoma** | Una solución candidata completa. | Un vector de 6 pesos, por ejemplo `[0.62, 4.66, 3.12, 2.19, -0.91, -0.91]`. |
| 3 | **Gen** | Cada variable dentro del individuo. | Cada peso `w1 … w6` (`num_genes=6`). |
| 4 | **Alelo** | El valor concreto que toma un gen. | Por ejemplo `w2 = 4.66`. |
| 5 | **Generación** | Una iteración completa del ciclo evolutivo: evaluar, seleccionar, cruzar y mutar. | 100 generaciones (`num_generations=100`). |
| 6 | **Fitness / aptitud** | Medida numérica de qué tan buena es una solución. | `1 / (|salida − 44| + 0.000001)`: entre menor el error, mayor el fitness. |
| 7 | **Selección natural** | Los individuos con mayor fitness tienen más probabilidad de reproducirse. | `parent_selection_type="sss"` y `num_parents_mating=4`: se eligen los 4 mejores como padres. |
| 8 | **Herencia** | Los hijos reciben características de los padres. | Cruce de un punto (`single_point`): el hijo toma los genes de un padre antes del corte y los del otro después. |
| 9 | **Variación** | El cruce y la mutación introducen diversidad. | Mutación aleatoria (`mutation_type="random"`, `mutation_percent_genes=15`): cambia al azar algunos genes de los hijos. |

### Cómo se relacionan

- **Selección** empuja la población hacia soluciones mejores: sin ella la búsqueda sería al azar.
- **Herencia** conserva lo bueno de los padres: combina partes de soluciones buenas.
- **Variación** evita que todos los individuos se vuelvan iguales: sin mutación el algoritmo se puede estancar.
- El **fitness** es el único puente entre el problema y el algoritmo: define qué significa "mejor".

## Parámetros importantes de PyGAD

| Parámetro | Qué controla | Valor en el Colab |
| --------- | ------------ | ----------------- |
| `num_generations` | Cuántas generaciones se ejecutan | 100 |
| `num_parents_mating` | Cuántos padres se eligen para reproducirse | 4 |
| `sol_per_pop` | Tamaño de la población | 10 |
| `num_genes` | Longitud del cromosoma | 6 |
| `init_range_low` / `init_range_high` | Rango de los valores iniciales de los genes | −2 a 5 |
| `parent_selection_type` | Método de selección: `sss` (los mejores), `rws` (ruleta), `tournament` (torneo), `rank` (ranking), `random` | `sss` |
| `keep_parents` | Padres que pasan sin cambios a la siguiente generación | 1 |
| `crossover_type` | Método de cruce: `single_point`, `two_points`, `uniform`, `scattered` | `single_point` |
| `mutation_type` | Tipo de mutación | `random` |
| `mutation_percent_genes` | Porcentaje de genes que se mutan | 15 |

## El problema del Colab

Se buscan 6 pesos `w1 … w6` tales que:

`w1·4 + w2·(−2) + w3·3.5 + w4·5 + w5·(−11) + w6·(−4.7) = 44`

Los valores `x = (4, −2, 3.5, 5, −11, −4.7)` y la meta `44` son datos fijos. Hay muchísimas soluciones (6 incógnitas, 1 ecuación), así que el AG solo necesita encontrar una que se acerque a 44.

## Resultado de la ejecución

| Generación | Mejor fitness | Salida de la ecuación |
| ---------- | ------------- | --------------------- |
| 1 (población inicial) | 0.068 | 29.32 |
| 10 | 7.795 | 44.1283 |
| 20 | 112.230 | 44.0089 |
| 60 | 297.018 | 44.0034 |
| 100 | 297.018 | 44.0034 |

Mejores pesos: `[0.6218, 5.6157, 2.8344, 2.3084, −2.3928, −1.0562]` → salida 44.0034, error absoluto 0.003366.

La gráfica de fitness sube en saltos: cada salto aparece cuando un hijo mejora al mejor individuo, y entre saltos la mejor solución se conserva sin cambios.

## Conclusiones

- Un AG resuelve el problema sin una fórmula directa: solo necesita una función de fitness que mida qué tan bueno es cada candidato.
- Con 10 individuos y 100 generaciones, el error bajó de unos 14.7 a menos de 0.004.
- El resultado depende del azar: `random_seed=42` hace que el experimento se pueda repetir con los mismos números.
- Los parámetros (población, selección, cruce, mutación) cambian la velocidad y la calidad de la búsqueda; por eso conviene probar distintos valores.
