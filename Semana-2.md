# Semana 2: Demostración por Inducción Matemática

## ¿Qué es la inducción matemática?

La inducción matemática es una técnica que se usa para demostrar que una afirmación es cierta para todos los números naturales. Es como una cadena: si sabemos que se cumple para el primer número, y que si se cumple para uno también se cumple para el siguiente, entonces se cumplirá para todos.

Este método es comúnmente usado en programación o matemáticas para probar fórmulas, analizar el comportamiento de algoritmos o verificar patrones.

---

## Ejemplo: suma de los primeros n números naturales

Queremos probar que la suma:

1 + 2 + 3 + ... + n

es igual a:

n * (n + 1) / 2

---

## Paso 1: Caso base

SSi n es 1, entonces la suma es simplemente:

1

Y usando la fórmula:

1 * (1 + 1) / 2 = 2 / 2 = 1

Por lo tanto, la fórmula funciona para n = 1.
---

## Paso 2: Hipótesis inductiva

Ahora vamos a suponer que la fórmula es válida para algún número k, es decir:

1 + 2 + 3 + ... + k = k * (k + 1) / 2

Esto se llama hipótesis inductiva.
---

## Paso 3: Paso inductivo

Ahora debemos probar que, si la fórmula funciona para k, también funciona para k + 1. Es decir:

1 + 2 + 3 + ... + k + (k + 1)

Según la hipótesis, la parte hasta k ya sabemos que vale:

k * (k + 1) / 2

Entonces sumamos el siguiente número:

k * (k + 1) / 2 + (k + 1)

Sacamos factor común:

(k + 1) * (k / 2 + 1)

Simplificando:

(k + 1) * (k + 2) / 2

Que es justamente la fórmula original, pero reemplazando n por k + 1.

---

## Conclusión

La inducción matemática es una forma ordenada y efectiva de demostrar fórmulas. Funciona mostrando que si la regla se cumple al inicio, y también se mantiene paso a paso, entonces se mantendrá siempre.
