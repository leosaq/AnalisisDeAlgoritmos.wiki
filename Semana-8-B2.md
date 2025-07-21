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
---
# Taller: Aplicación encontrar el árbol de recubrimiennto mínimo a partir de un grafo no dirigido

```java
import java.util.Random;
import java.util.Scanner;

public class ArbolMinimoKruskalAleatorio {

    static int[][] grafo;
    static int[] padre;

    public static int encontrarPadre(int nodo) {
        if (padre[nodo] == nodo)
            return nodo;
        else
            return padre[nodo] = encontrarPadre(padre[nodo]);
    }

    public static void unir(int u, int v) {
        int padreU = encontrarPadre(u);
        int padreV = encontrarPadre(v);
        padre[padreV] = padreU;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Random rand = new Random();

        System.out.println("ARBOL DE RECUBRIMIENTO MINIMO (KRUSKAL - GRAFO ALEATORIO)");

        System.out.print("Ingrese numero de nodos: ");
        int nodos = sc.nextInt();

        // Máximo de aristas posibles en grafo no dirigido simple: n*(n-1)/2
        int maxAristas = nodos * (nodos - 1) / 2;
        System.out.print("Cuantas aristas aleatorias generar? (max " + maxAristas + "): ");
        int aristas = sc.nextInt();
        while (aristas > maxAristas || aristas < nodos - 1) {
            System.out.print("Debe estar entre " + (nodos - 1) + " y " + maxAristas + ": ");
            aristas = sc.nextInt();
        }

        grafo = new int[aristas][3];
        padre = new int[nodos];

        // Inicializar padres
        for (int i = 0; i < nodos; i++) {
            padre[i] = i;
        }

        // Generar aristas aleatorias únicas
        boolean[][] existe = new boolean[nodos][nodos];
        int generadas = 0;

        while (generadas < aristas) {
            int u = rand.nextInt(nodos);
            int v = rand.nextInt(nodos);
            int peso = rand.nextInt(10) + 1; // peso entre 1 y 10

            if (u != v && !existe[u][v] && !existe[v][u]) {
                grafo[generadas][0] = u;
                grafo[generadas][1] = v;
                grafo[generadas][2] = peso;
                existe[u][v] = true;
                existe[v][u] = true;
                generadas++;
            }
        }

        // Mostrar aristas generadas
        System.out.println("\n Aristas generadas aleatoriamente:");
        for (int i = 0; i < aristas; i++) {
            System.out.println((i + 1) + ". (" + grafo[i][0] + " - " + grafo[i][1] + ") peso: " + grafo[i][2]);
        }

        // Ordenar por peso (burbuja)
        for (int i = 0; i < aristas - 1; i++) {
            for (int j = 0; j < aristas - i - 1; j++) {
                if (grafo[j][2] > grafo[j + 1][2]) {
                    int[] temp = grafo[j];
                    grafo[j] = grafo[j + 1];
                    grafo[j + 1] = temp;
                }
            }
        }

        // Algoritmo de Kruskal
        System.out.println("\n Proceso paso a paso del algoritmo de Kruskal:");
        int total = 0;
        for (int i = 0; i < aristas; i++) {
            int u = grafo[i][0];
            int v = grafo[i][1];
            int peso = grafo[i][2];

            System.out.print("Evaluando arista (" + u + " - " + v + ") peso " + peso + ": ");
            if (encontrarPadre(u) != encontrarPadre(v)) {
                unir(u, v);
                total += peso;
                System.out.println(" Anadida");
            } else {
                System.out.println(" Ciclo - descartada");
            }
        }

        System.out.println("\n Peso total del Arbol de Recubrimiento Minimo: " + total);
        sc.close();
    }
}

```

## ¿Qué hace este código?

- Pide al usuario el número de **nodos** y **aristas**.
- Genera un grafo aleatorio (sin aristas repetidas ni bucles).
- Ordena las aristas por peso.
- Aplica el **algoritmo de Kruskal** paso a paso:
  - Verifica si la arista conecta componentes distintos.
  - Evita formar ciclos.
  - Suma el peso al total.
- Imprime el proceso en consola como una **simulación de escritorio**.

---

## Estructura del código

### `main()`
- Solicita datos al usuario.
- Genera el grafo aleatoriamente.
- Llama al algoritmo de Kruskal.

### `encontrarPadre(int nodo)`
- Usa búsqueda de conjunto para saber si dos nodos están conectados.
- Implementa **compresión de caminos** para optimizar.

### `unir(int u, int v)`
- Une dos componentes disjuntos.

---

## Ejemplo de salida
<img width="613" height="682" alt="image" src="https://github.com/user-attachments/assets/981c3009-462a-448d-b0e0-b4991e4c4bed" />

