# Búsqueda de la Mediana

La **mediana** es el elemento central en una colección de datos **ordenados**. Si la cantidad de elementos es impar, es el valor en la posición media. Si es par, puede definirse como el promedio de los dos valores centrales (según el caso).

---

## ¿Cómo encontrar la mediana?

- Primero se ordena la lista.
- Luego, se identifica la posición central:
  - Si `n` es impar → mediana = elemento en la posición `(n + 1)/2`
  - Si `n` es par → se toma algún criterio para elegir entre los dos valores del centro (a veces se promedia, a veces se escoge uno).

---

## Uso en algoritmos

Buscar la mediana se convierte en un problema importante para:
- Dividir conjuntos
- Encontrar el valor de referencia en problemas de ordenamiento y partición
- Mejorar el rendimiento de algoritmos como Quickselect o Quicksort (usando la mediana como pivote)

---

## Estrategia divide y vencerás

En algunos casos, se puede encontrar la mediana **sin ordenar completamente** el arreglo, utilizando algoritmos basados en dividir el conjunto en partes, compararlas y reducir el problema. Esto permite mejorar el rendimiento.

---

# Multiplicación de Matrices

La multiplicación de matrices es una operación común en computación, álgebra y algoritmos. Consiste en combinar dos matrices `A` y `B` para obtener una nueva matriz `C`.

---

## Fórmula clásica

Para dos matrices:

- `A` de tamaño `m x n`
- `B` de tamaño `n x p`
- La matriz resultante `C` será de tamaño `m x p`

Cada elemento `C[i][j]` se calcula así:

```math
C[i][j] = ∑ A[i][k] × B[k][j]   (para k = 1 hasta n)
```

---


## 📦 Ejemplo 

Sea:

```
A = [ [a11, a12],
      [a21, a22] ]

B = [ [b11, b12],
      [b21, b22] ]
```

Entonces:

```
C[1][1] = a11 * b11 + a12 * b21
C[1][2] = a11 * b12 + a12 * b22
C[2][1] = a21 * b11 + a22 * b21
C[2][2] = a21 * b12 + a22 * b22
```

---

# Ejercicio: Multiplicar las siguientes matrices mediante el algoritmo de Strassen
<img width="564" height="129" alt="image" src="https://github.com/user-attachments/assets/700d4115-29ff-4571-9d56-6497b0a8e576" />

![Imagen de WhatsApp 2025-07-15 a las 00 34 40_ee91b382](https://github.com/user-attachments/assets/976d96f1-0c3f-4a02-b735-f3bf59b8116c)

---

# Ejercicio: ¿Cuáles serían los pasos para multiplicar estas matrices?

<img width="412" height="176" alt="image" src="https://github.com/user-attachments/assets/71e9423c-2383-42e3-9589-f189010dd0d3" />

![Imagen de WhatsApp 2025-07-15 a las 00 38 20_983ae87e](https://github.com/user-attachments/assets/454f7824-98a6-4cf7-9430-b0aca95f1c81)

![Imagen de WhatsApp 2025-07-15 a las 00 38 24_dbb47647](https://github.com/user-attachments/assets/07f0f500-1134-42c9-b63e-b02b263bb025)

![Imagen de WhatsApp 2025-07-15 a las 00 38 24_7e777bcf](https://github.com/user-attachments/assets/aaddb4cf-b2c0-485c-93b8-9fcfd062ac6a)
