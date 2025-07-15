# 🎲 Algoritmos Probabilistas

## ⏱️ Tiempo Esperado

En los algoritmos probabilistas, el tiempo de ejecución puede variar en cada ejecución, incluso con la **misma entrada**. Por eso, en lugar de analizar el tiempo exacto o el promedio sobre todas las entradas, se usa el concepto de **tiempo esperado**.

---

### 📌 Diferencia clave:

| Concepto         | Tiempo promedio                            | Tiempo esperado                          |
|------------------|---------------------------------------------|------------------------------------------|
| Tipo de algoritmo| Determinista                                | Probabilista (aleatorizado)              |
| Variabilidad     | En la **entrada**                           | En el **comportamiento interno**         |
| Promedio sobre   | Todas las entradas posibles                 | Todas las ejecuciones posibles (aleatorias) |
| Entrada          | Varía                                       | Es fija                                  |
| Uso              | Evaluar el rendimiento general del algoritmo| Evaluar el comportamiento bajo aleatoriedad |

---

### 📍 Ejemplo:

> Un elfo ofrece una solución inmediata a cambio de una parte del tesoro, mientras que el viajero puede esperar unos días para encontrar la solución por su cuenta.  
> Se analiza el tiempo y beneficio esperado en distintos escenarios, incluyendo uno donde se **lance una moneda** para tomar una decisión aleatoria.

Este tipo de análisis considera **cuánto se espera ganar (o gastar)** en promedio dependiendo de las decisiones probabilísticas tomadas.

---

## 🔢 6.2 Algoritmos Numéricos

En algoritmos probabilistas se trabaja con **números aleatorios o pseudoaleatorios**, fundamentales para tomar decisiones al azar o simular procesos.

---

### 📌 ¿Qué son los números pseudoaleatorios?

Son **números generados por algoritmos deterministas**, que simulan el comportamiento de los aleatorios reales. Aunque siguen una fórmula, tienen propiedades estadísticas similares a los números aleatorios.

---

### 🔧 Método del generador lineal congruencial

Es uno de los más usados para generar números pseudoaleatorios. Su fórmula es:

```math
Xₙ₊₁ = (a * Xₙ + c) mod m
```

Donde:

- `Xₙ` → semilla o valor inicial  
- `a`, `c`, `m` → constantes cuidadosamente elegidas

---

### 🧪 Aplicación:

Este tipo de generadores se utilizan para:

- Simulaciones
- Juegos
- Algoritmos de Monte Carlo
- Pruebas estadísticas
- Algoritmos que usan decisiones aleatorias

