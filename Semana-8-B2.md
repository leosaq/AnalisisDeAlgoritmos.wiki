# Algoritmos Voraces

Esta parte del curso se enfoca en los **algoritmos voraces**, una técnica común para resolver problemas de optimización. A continuación se resumen sus características principales y cómo se aplican a grafos no dirigidos.

---

## 4.1 Características de los Algoritmos Voraces

- Son algoritmos **rápidos y fáciles de programar**.
- Se utilizan para resolver problemas donde se busca **optimizar** (por ejemplo: minimizar costos, maximizar beneficios, usar menos recursos).
- Funcionan tomando **decisiones locales óptimas** en cada paso, con la esperanza de llegar a una **solución global buena o aceptable**.
- No siempre garantizan la mejor solución posible (óptima global), pero suelen funcionar bien en muchos casos prácticos.
- Un ejemplo típico es el problema de **dar cambio con el menor número de monedas** disponibles.

### Ventajas

- Son simples de entender e implementar.
- Dan soluciones rápidas y, en muchos casos, muy cercanas a la óptima.
- Son eficientes incluso con entradas grandes.

### Desventajas

- No todos los problemas pueden resolverse correctamente con esta técnica.
- Buscar una solución "buena en el momento" no asegura encontrar la mejor al final.
- Requiere definir bien la **función de selección**, que decide qué opción elegir en cada paso.

---

## 4.2 Grafos No Dirigidos y Árboles de Recubrimiento Mínimo

Los algoritmos voraces se aplican comúnmente a problemas con **grafos no dirigidos con pesos**, especialmente para construir **árboles de recubrimiento mínimo (MST)**.

### ¿Qué es un Árbol de Recubrimiento Mínimo?

- Es una subestructura que conecta **todos los nodos** de un grafo sin formar ciclos.
- Tiene el **costo total más bajo posible**, considerando los pesos de las aristas.
- Se usa en situaciones reales como el diseño de **redes eléctricas**, **redes de computadoras** o **sistemas de distribución**.

### Algoritmos aplicados

- **Kruskal**: selecciona las aristas de menor peso una por una, evitando ciclos, hasta conectar todos los nodos.
- **Prim**: comienza desde un nodo y va agregando las aristas más baratas que conectan con nuevos nodos.

Ambos algoritmos son **voraces**, ya que toman decisiones locales buscando siempre la conexión de menor costo.

---
# Taller Demostración Algoritmo de Kruskal Implementación en Java

##  Pasos del algoritmo

1. Ordenar todas las **aristas** del grafo según su peso (de menor a mayor).
2. Crear una estructura de **conjuntos disjuntos** (Union-Find) para controlar qué vértices están conectados.
3. Recorrer las aristas ordenadas:
   - Si los vértices conectados **no están en el mismo conjunto**, se añade la arista al árbol y se unen los conjuntos.
   - Si **ya están conectados**, se descarta para evitar ciclos.
4. Repetir hasta tener **(V – 1)** aristas en el MST.

## Implementación en Java

```java
import java.util.*;

class Kruskal {

    static class Arista implements Comparable<Arista> {
        int origen, destino, peso;

        public Arista(int o, int d, int p) {
            this.origen = o;
            this.destino = d;
            this.peso = p;
        }

        public int compareTo(Arista a) {
            return this.peso - a.peso;
        }
    }

    static class Grafo {
        int V;
        List<Arista> aristas;

        public Grafo(int vertices) {
            this.V = vertices;
            aristas = new ArrayList<>();
        }

        public void agregarArista(int origen, int destino, int peso) {
            aristas.add(new Arista(origen, destino, peso));
        }

        public void kruskal() {
            Collections.sort(aristas);

            int[] padre = new int[V];
            int[] rango = new int[V];

            for (int i = 0; i < V; i++) {
                padre[i] = i;
                rango[i] = 0;
            }

            List<Arista> mst = new ArrayList<>();
            int pesoTotal = 0;

            for (Arista arista : aristas) {
                int uRaiz = encontrar(padre, arista.origen);
                int vRaiz = encontrar(padre, arista.destino);

                if (uRaiz != vRaiz) {
                    mst.add(arista);
                    pesoTotal += arista.peso;
                    unir(padre, rango, uRaiz, vRaiz);
                }
            }

            System.out.println("Aristas del Árbol de Expansión Mínima:");
            for (Arista a : mst) {
                System.out.println(a.origen + " -- " + a.destino + " == " + a.peso);
            }
            System.out.println("Peso total del MST: " + pesoTotal);
        }

        private int encontrar(int[] padre, int i) {
            if (padre[i] != i)
                padre[i] = encontrar(padre, padre[i]);
            return padre[i];
        }

        private void unir(int[] padre, int[] rango, int x, int y) {
            int xRaiz = encontrar(padre, x);
            int yRaiz = encontrar(padre, y);

            if (rango[xRaiz] < rango[yRaiz]) {
                padre[xRaiz] = yRaiz;
            } else if (rango[xRaiz] > rango[yRaiz]) {
                padre[yRaiz] = xRaiz;
            } else {
                padre[yRaiz] = xRaiz;
                rango[xRaiz]++;
            }
        }
    }

    public static void main(String[] args) {
        Grafo g = new Grafo(6);

        g.agregarArista(0, 1, 4);
        g.agregarArista(0, 2, 4);
        g.agregarArista(1, 2, 2);
        g.agregarArista(1, 3, 5);
        g.agregarArista(2, 3, 5);
        g.agregarArista(2, 4, 11);
        g.agregarArista(3, 4, 2);
        g.agregarArista(3, 5, 6);
        g.agregarArista(4, 5, 1);

        g.kruskal();
    }
}
```

## Evidencia en JAVA

<img width="872" height="898" alt="image" src="https://github.com/user-attachments/assets/002372a8-4ee9-41c4-8df5-e4985b8477bc" />

## ¿Qué hace el algoritmo de Kruskal?

El algoritmo de **Kruskal** se usa para encontrar el **árbol de expansión mínima (MST)** en un **grafo no dirigido y con pesos**. Su objetivo es **conectar todos los vértices** del grafo con el **menor costo total posible**, evitando ciclos.
---
# Dado el siguiente grafo, obtenga el árbol de recubrimiento mínimo aplicando el algoritmo de Prim.
![Imagen de WhatsApp 2025-07-14 a las 23 54 26_9a51d2b9](https://github.com/user-attachments/assets/3bbaa9a5-b665-40f6-bfc1-4a698b441c43)
