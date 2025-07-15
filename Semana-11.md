# Ordenación (Sorting)

La **ordenación** es un proceso fundamental en algoritmos, que consiste en **reorganizar una lista de elementos en un orden específico**, ya sea ascendente o descendente. Esta operación es clave para mejorar la eficiencia en otras tareas como búsqueda, comparación y análisis de datos.

---

## ¿Por qué es importante ordenar?

- Permite aplicar búsquedas más rápidas como la **búsqueda binaria**.
- Facilita el análisis y visualización de datos.
- Es base para algoritmos más complejos como la búsqueda de la mediana o estructuras balanceadas.

---

## Algoritmos de ordenación presentados

### Ordenación por fusión (Merge Sort)

Un algoritmo que sigue el enfoque de **divide y vencerás**:

1. Divide la lista en **dos mitades**.
2. Ordena **cada mitad recursivamente** usando el mismo algoritmo.
3. Finalmente, **fusiona** las dos mitades ordenadas en una sola lista ordenada.

#### Ejemplo:

Lista:
```plaintext
54, 26, 93, 17, 77, 31, 44, 55, 20
```

División y fusión:
```plaintext
→ [54, 26, 93, 17] y [77, 31, 44, 55, 20]
→ Cada una se divide de nuevo y se ordena
→ Luego se fusionan progresivamente
→ Resultado final: lista ordenada
```

### Ordenación rápida (Quick Sort)

Otro algoritmo basado en **divide y vencerás**, pero con enfoque diferente:

1. Selecciona un **pivote** (un elemento de referencia).
2. Se reorganiza la lista dejando:
   - A la **izquierda**, los elementos menores al pivote.
   - A la **derecha**, los mayores.
3. Se aplica Quick Sort **recursivamente** a las sublistas.

#### Observaciones:

- Los nodos "caso base" son sublistas vacías o de un solo elemento.
- El pivote puede ser cualquier elemento (inicio, final o aleatorio).

---

# Taller ordenar por el Algoritmo de Merge-Sort y Merge
![Imagen de WhatsApp 2025-07-15 a las 00 19 02_6a2e99f4](https://github.com/user-attachments/assets/edc4859e-0986-47b0-8d03-a05468621f3e)

![Imagen de WhatsApp 2025-07-15 a las 00 19 03_7da6de30](https://github.com/user-attachments/assets/d638ee20-bbe9-4be7-918f-68e14ba1be3b)

![Imagen de WhatsApp 2025-07-15 a las 00 19 03_f12f2021](https://github.com/user-attachments/assets/d0395a2c-78ca-4898-b0f5-f066380f1e7a)
---

# Taller ordenar por QuickSort
![Imagen de WhatsApp 2025-07-15 a las 00 24 15_eff3aeb9](https://github.com/user-attachments/assets/c95e3edb-d030-4130-818e-275cdc3e1f9b)

![Imagen de WhatsApp 2025-07-15 a las 00 24 15_b841b0ca](https://github.com/user-attachments/assets/299ed21a-286a-4243-bda7-b088f103662f)
