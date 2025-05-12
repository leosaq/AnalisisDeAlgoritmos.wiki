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


---

# Algoritmo de Fusión (Merge)

```cpp
MERGE(A, p, q, r)
    n_L = q - p + 1         // cantidad de elementos en la primera mitad (izquierda)
    n_R = r - q             // cantidad de elementos en la segunda mitad (derecha)

    let L[0..n_L - 1] y R[0..n_R - 1]  // crear dos arreglos temporales: L para izquierda, R para derecha

    // Copiar los elementos de la primera mitad (A[p a q]) en el arreglo L
    for i = 0 to n_L - 1
        L[i] = A[p + i]

    // Copiar los elementos de la segunda mitad (A[q+1 a r]) en el arreglo R
    for j = 0 to n_R - 1
        R[j] = A[q + 1 + j]

    i = 0      // posición actual en L
    j = 0      // posición actual en R
    k = p      // posición actual en el arreglo original A para sobrescribir

    // Mientras haya elementos sin comparar en L y R
    while i < n_L and j < n_R
        if L[i] <= R[j]       // si el elemento en L es menor o igual al de R
            A[k] = L[i]       // colocar el elemento de L en A
            i = i + 1         // avanzar en L
        else
            A[k] = R[j]       // colocar el elemento de R en A
            j = j + 1         // avanzar en R
        k = k + 1             // avanzar en el arreglo original A

    // Copiar los elementos restantes de L, si quedaron sin usar
    while i < n_L
        A[k] = L[i]
        i = i + 1
        k = k + 1

    // Copiar los elementos restantes de R, si quedaron sin usar
    while j < n_R
        A[k] = R[j]
        j = j + 1
        k = k + 1
```

## ¿Qué hace este algoritmo?

Este algoritmo llamado "MERGE" se usa para juntar dos partes de un arreglo que ya están ordenadas. Lo que hace es comparar los elementos de cada parte y los va acomodando en orden en el arreglo original. Básicamente, va eligiendo el número más pequeño entre los dos lados y lo coloca en su lugar.

Es una parte clave del método de ordenamiento Merge Sort, que primero divide todo en partes más pequeñas y luego las va uniendo con este algoritmo para que queden bien ordenadas.

Se usa en situaciones como:

- Cuando ya tienes dos listas ordenadas y necesitas unirlas en una sola sin perder el orden.
- Como parte del proceso de Merge Sort, que funciona dividiendo y luego uniendo.
- Cuando quieres ordenar datos de forma eficiente y predecible, sin depender de la suerte.




