# Lab 7 · Detección de casi-duplicados con SimHash y LSH

Notebook: `07duplicate_detection.ipynb`
Autores: Maria Caldart y Daniel Lagos

## Objetivo
Implementar **SimHash** junto con **LSH** (*m* tablas con *k* bits cada una) para encontrar resúmenes casi duplicados en un corpus de ~56 000 abstracts de arXiv, y estudiar el compromiso entre falsos positivos y tiempo.

## Contenido
1. **Ejercicio 1**: cálculo a mano de un simhash de 4 bits (resultado `1001`).
2. **Hash de términos**: `_termhash` toma los primeros *b* bits del MD5 del término (*b* = k·m ≤ 128).
3. **Corpus**: `07corpus.pkl` (se descarga con `curl` si no existe), con el texto y los pesos tf-idf de cada documento.
4. **Ejercicio 2, `_simhash`**: suma ponderada por tf-idf de los hashes ±1 de los términos y conversión a bits por signo.
5. **Ejercicio 3, LSH**:
   - dividir cada simhash en *m* trozos de *k* bits,
   - crear las tablas de buckets,
   - obtener pares candidatos (comparten bucket en al menos una tabla),
   - calcular el coseno real y marcar como verdadero positivo (TP) si es ≥ 0.8, o falso positivo (FP) si no.
6. **Experimento** `experimento(m, k)` para varias combinaciones, midiendo candidatos, TP, FP, FP/TP y tiempo.

## Resultados
| m | k | Candidatos | TP | FP | FP/TP | Tiempo (s) |
|---|---|---|---|---|---|---|
| 2 | 20 | 20258 | 15654 | 4604 | 0.294 | 21.2 |
| 3 | 20 | 23669 | 16600 | 7069 | 0.426 | 28.9 |
| 4 | 20 | 26370 | 17154 | 9216 | 0.537 | 36.2 |
| 5 | 20 | 29439 | 17605 | 11834 | 0.672 | 43.3 |
| 6 | 20 | 31796 | 17925 | 13871 | 0.774 | 50.7 |
| 2 | 40 | 13946 | 13946 | 0 | 0 | 35.9 |
| 3 | 40 | 14486 | 14485 | 1 | 0.00007 | 50.1 |
| 4 | 16 | 150428 | 18057 | 132371 | 7.33 | 32.7 |
| 6 | 16 | 216065 | 18813 | 197252 | 10.48 | 45.1 |

**Conclusiones del notebook:** aumentar *k* reduce los falsos positivos (hashes más largos coinciden menos por azar); aumentar *m* encuentra más pares verdaderos pero también más falsos. La mejor combinación en precisión es **m = 2, k = 40**. Con *k* mayor también se encuentran menos pares verdaderos en total.

## Requisitos
```bash
pip install numpy pandas seaborn scipy matplotlib tqdm
```
Necesita conexión para descargar `07corpus.pkl` la primera vez.
