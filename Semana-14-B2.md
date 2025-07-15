# Algoritmos de Monte Carlo

Los **algoritmos de Monte Carlo** son un tipo de algoritmo probabilista que **puede dar una solución incorrecta**, pero con una **probabilidad de error controlada y pequeña**. Se caracterizan por utilizar **aleatoriedad en su ejecución** para encontrar una solución aproximada o tomar decisiones.

---

## Características principales

- **Son rápidos**, especialmente en problemas donde los algoritmos deterministas serían lentos.
- El resultado puede **variar entre ejecuciones**, incluso con la misma entrada.
- **Existe la posibilidad de error**, pero esta se puede reducir repitiendo el algoritmo múltiples veces.
- Ofrecen soluciones **probablemente correctas**, no garantizadas.

---

## ¿Por qué se llaman Monte Carlo?

El nombre proviene del famoso casino de Mónaco, ya que estos algoritmos están basados en el **uso de números aleatorios**, como en los juegos de azar. Se inspiran en **simulaciones probabilísticas** para resolver problemas complejos o sin una solución exacta conocida.

---

## Ejemplo de uso

Uno de los ejemplos clásicos es la **estimación del número π**:

- Se generan puntos aleatorios dentro de un cuadrado.
- Se cuenta cuántos caen dentro del círculo inscrito.
- Se estima π usando proporciones.

---

## Ventajas

- Son útiles cuando los métodos deterministas son muy costosos.
- Se aplican a problemas de integración, optimización, simulaciones, etc.
- Su precisión puede mejorar aumentando el número de ejecuciones.

---

## Desventajas

- No garantizan exactitud absoluta.
- Es necesario realizar un **análisis estadístico** para determinar el nivel de confiabilidad de los resultados.




