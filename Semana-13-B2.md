# Algoritmos Probabilistas

## Tiempo Esperado

En los algoritmos probabilistas, el tiempo de ejecución puede variar en cada ejecución, incluso con la **misma entrada**. Por eso, en lugar de analizar el tiempo exacto o el promedio sobre todas las entradas, se usa el concepto de **tiempo esperado**.

---

### Diferencia clave:

| Concepto         | Tiempo promedio                            | Tiempo esperado                          |
|------------------|---------------------------------------------|------------------------------------------|
| Tipo de algoritmo| Determinista                                | Probabilista (aleatorizado)              |
| Variabilidad     | En la **entrada**                           | En el **comportamiento interno**         |
| Promedio sobre   | Todas las entradas posibles                 | Todas las ejecuciones posibles (aleatorias) |
| Entrada          | Varía                                       | Es fija                                  |
| Uso              | Evaluar el rendimiento general del algoritmo| Evaluar el comportamiento bajo aleatoriedad |

---

### Ejemplo:

> Un elfo ofrece una solución inmediata a cambio de una parte del tesoro, mientras que el viajero puede esperar unos días para encontrar la solución por su cuenta.  
> Se analiza el tiempo y beneficio esperado en distintos escenarios, incluyendo uno donde se **lance una moneda** para tomar una decisión aleatoria.

Este tipo de análisis considera **cuánto se espera ganar (o gastar)** en promedio dependiendo de las decisiones probabilísticas tomadas.

---

## Algoritmos Numéricos

En algoritmos probabilistas se trabaja con **números aleatorios o pseudoaleatorios**, fundamentales para tomar decisiones al azar o simular procesos.

---

### ¿Qué son los números pseudoaleatorios?

Son **números generados por algoritmos deterministas**, que simulan el comportamiento de los aleatorios reales. Aunque siguen una fórmula, tienen propiedades estadísticas similares a los números aleatorios.

---

### Método del generador lineal congruencial

Es uno de los más usados para generar números pseudoaleatorios. Su fórmula es:

```math
Xₙ₊₁ = (a * Xₙ + c) mod m
```

Donde:

- `Xₙ` → semilla o valor inicial  
- `a`, `c`, `m` → constantes cuidadosamente elegidas

---
### Aplicación:

Este tipo de generadores se utilizan para:

- Simulaciones
- Juegos
- Algoritmos de Monte Carlo
- Pruebas estadísticas
- Algoritmos que usan decisiones aleatorias

---
# Taller:
<img width="1381" height="757" alt="image" src="https://github.com/user-attachments/assets/fb3121a3-809f-42c0-bc22-166a7f2ac5d4" />

### Codigo en Java 


```java
public class GeneradorCongruencial {

    // Parámetros del generador
    private static final long a = 1664525L;
    private static final long c = 1013904223L;
    private static final long m = (long) Math.pow(2, 32);

    // Método para generar una secuencia de números pseudoaleatorios normalizados
    public static double[] generarSecuencia(long semilla, int cantidad) {
        double[] secuencia = new double[cantidad];
        long x = semilla;

        for (int i = 0; i < cantidad; i++) {
            x = (a * x + c) % m; // fórmula MCL
            secuencia[i] = (double) x / m; // normalizado a [0,1)
        }

        return secuencia;
    }

    public static void main(String[] args) {
        long semilla = 123456789L; // puedes cambiar esta semilla
        int cantidad = 100;

        double[] numeros = generarSecuencia(semilla, cantidad);

        // Mostrar los primeros 10 números generados
        System.out.println("Primeros 10 números generados (normalizados en [0,1)):");
        for (int i = 0; i < 10; i++) {
            System.out.println((i + 1) + ": " + numeros[i]);
        }
    }
}
```
## Resultado
<img width="684" height="711" alt="image" src="https://github.com/user-attachments/assets/d91656d3-0dd1-464b-9095-655d72a43fd4" />

---

# Taller:
<img width="1085" height="741" alt="image" src="https://github.com/user-attachments/assets/39ab563f-f911-4d9c-b0e5-adda35a1b028" />

## Resultado Obtenido 
<img width="639" height="697" alt="image" src="https://github.com/user-attachments/assets/93ceeca6-b525-454d-95ee-e52ee03f82d4" />

## Análisis de la distribución

### ¿La distribución es aproximadamente uniforme?

Sí. Aunque no es exacta, los valores generados se reparten de forma bastante pareja entre los intervalos. Eso es lo esperado si el generador está bien configurado.

### ¿Qué efecto tiene cambiar la semilla?

Al cambiar la semilla se genera una secuencia distinta. Aun así, la distribución debería seguir siendo uniforme si los parámetros del generador son correctos.
