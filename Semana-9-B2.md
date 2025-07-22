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

---
# Taller Aplicación para determinar el camino mínimo a partir de un grafo dirigido con el mismo grafo hecho en clase 
 ```java
import java.util.Arrays;

public class DijkstraGrafoDirigido {

    static final int INF = Integer.MAX_VALUE;
    static final int N = 5; // Número de nodos

    public static void dijkstra(int[][] grafo, int origen, int destino) {
        int[] dist = new int[N];              // distancias mínimas
        boolean[] visitado = new boolean[N];  // nodos visitados
        int[] anterior = new int[N];          // para reconstruir el camino

        Arrays.fill(dist, INF);
        Arrays.fill(anterior, -1);
        dist[origen] = 0;

        System.out.println("Proceso paso a paso (Prueba de escritorio):");

        for (int i = 0; i < N - 1; i++) {
            int u = nodoMinDist(dist, visitado);
            if (u == -1) break;
            visitado[u] = true;

            System.out.println("Nodo actual: " + (u + 1));

            for (int v = 0; v < N; v++) {
                if (!visitado[v] && grafo[u][v] != 0 && dist[u] != INF &&
                        dist[u] + grafo[u][v] < dist[v]) {
                    dist[v] = dist[u] + grafo[u][v];
                    anterior[v] = u;
                    System.out.println("Actualizando distancia al nodo " + (v + 1) + " a " + dist[v]);
                }
            }
        }

        // Mostrar resultado
        System.out.println("\nResultado final:");
        for (int i = 0; i < N; i++) {
            System.out.println("Distancia desde nodo " + (origen + 1) + " a nodo " + (i + 1) + ": " +
                    (dist[i] == INF ? "INF" : dist[i]));
        }

        // Mostrar camino al destino y su peso
        if (dist[destino] == INF) {
            System.out.println("\nNo hay camino desde el nodo " + (origen + 1) + " al nodo " + (destino + 1));
        } else {
            System.out.print("\nCamino mas corto de " + (origen + 1) + " a " + (destino + 1) + ": ");
            imprimirCamino(destino, anterior);
            System.out.println("\nPeso total del camino: " + dist[destino]);
        }
    }

    public static int nodoMinDist(int[] dist, boolean[] visitado) {
        int min = INF, min_index = -1;
        for (int v = 0; v < N; v++) {
            if (!visitado[v] && dist[v] <= min) {
                min = dist[v];
                min_index = v;
            }
        }
        return min_index;
    }

    public static void imprimirCamino(int destino, int[] anterior) {
        if (anterior[destino] != -1) {
            imprimirCamino(anterior[destino], anterior);
        }
        System.out.print((destino + 1) + " ");
    }

    public static void main(String[] args) {
        int[][] grafo = new int[N][N];

        // Aristas dirigidas y pesos exactos del grafo que enviaste:
        grafo[0][1] = 10;   // 1 → 2
        grafo[0][3] = 30;   // 1 → 4
        grafo[0][4] = 100;  // 1 → 5
        grafo[1][2] = 50;   // 2 → 3
        grafo[2][4] = 10;   // 3 → 5
        grafo[3][2] = 20;   // 4 → 3
        grafo[3][4] = 60;   // 4 → 5

        int origen = 0;    // Nodo 1
        int destino = 4;   // Nodo 5

        dijkstra(grafo, origen, destino);
    }
}

 ```
## Resultado obtenido en Java
<img width="347" height="446" alt="image" src="https://github.com/user-attachments/assets/3a01cdb4-9c14-4c8c-b3bf-e7aea56a97b0" />
