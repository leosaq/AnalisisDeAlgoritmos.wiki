# Grafos Dirigidos

Un **grafo dirigido** es una estructura formada por:

- Un conjunto de **vértices** (también llamados nodos o puntos)
- Un conjunto de **arcos dirigidos** (o líneas dirigidas), que conectan pares de vértices con una **dirección específica**

Un arco se representa como un par ordenado **(v, w)**, donde:
- `v` es la **cola del arco** (nodo de origen)
- `w` es la **cabeza del arco** (nodo de destino)

Esto significa que la conexión va **de `v` hacia `w`**, pero **no al revés** (a diferencia de los grafos no dirigidos).

---

## Representación visual

```
(v) ➝ (w)
```

Este tipo de grafos es útil para representar relaciones **unidireccionales**, como:

- Tráfico entre ciudades
- Flujo de datos en redes
- Precedencias entre tareas

---

## Algoritmo de Dijkstra

El **algoritmo de Dijkstra** se utiliza para encontrar el **camino más corto desde un nodo inicial a todos los demás** en un grafo dirigido con pesos positivos.

### Pasos básicos:

1. Inicializar la matriz de distancias `D` usando la matriz de pesos `L`.
2. Crear el conjunto `C` con los nodos que aún no han sido procesados.
3. Para cada nodo `v` aún no procesado:
   - Elegir el nodo con menor distancia (`D[v]`).
   - Para cada vecino `w` de `v`, actualizar:
     ```
     D[w] = min(D[w], D[v] + L[v, w])
     ```

### Resultado:
Al finalizar, `D[i]` contiene la distancia mínima desde el nodo inicial hasta el nodo `i`.

---

## Algoritmo de Floyd

El **algoritmo de Floyd** (o Floyd-Warshall) permite encontrar **los caminos más cortos entre todos los pares de nodos** en un grafo dirigido con pesos.

1. Copiar la matriz de costos `C` a una matriz `A`.
2. Asignar ceros en la diagonal (costo de ir del nodo a sí mismo).
3. Usar tres bucles anidados para evaluar todas las combinaciones de nodos intermedios:
   ```pascal
   if (A[i,k] + A[k,j]) < A[i,j] then
       A[i,j] := A[i,k] + A[k,j]
   ```

### Resultado:
La matriz `A[i][j]` contiene el **costo mínimo** de ir del nodo `i` al nodo `j`.

---
# Taller hecho en clase
![Imagen de WhatsApp 2025-07-15 a las 00 01 55_717f83d5](https://github.com/user-attachments/assets/336eed83-56b5-4eb1-bdb8-5074ba85d1bc)

