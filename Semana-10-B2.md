# Búsqueda Binaria

La **búsqueda binaria** es un algoritmo eficiente que permite encontrar un elemento dentro de una **lista ordenada** dividiéndola en mitades sucesivas. Pertenece a la estrategia de diseño **"divide y vencerás"**.

---

## ¿Cómo funciona?

1. Se toma el elemento del **medio** de la lista.
2. Si es el elemento buscado, se detiene.
3. Si el valor buscado es **menor**, se repite la búsqueda en la mitad izquierda.
4. Si es **mayor**, se busca en la mitad derecha.
5. El proceso se repite hasta encontrar el elemento o descartar todas las opciones.

> Es importante que la lista esté **ordenada previamente**.

---

## Complejidad del algoritmo

- La búsqueda binaria tiene una **complejidad de Θ(log n)**, lo que significa que **el número de pasos crece muy lentamente** incluso si la lista es grande.
- En comparación con una búsqueda lineal (Θ(n)), la binaria es **mucho más rápida**.

---

## Ilustración conceptual

Supón la lista ordenada:

```plaintext
[1, 3, 4, 5, 7, 9, 11, 13, 15, 18]
```

Si buscas el número 9:

- Primero se compara con el elemento central (índice 4 → valor 7).
- Como 9 > 7, se descarta la mitad izquierda.
- Se repite con la mitad derecha hasta encontrar el valor.

---

## Ventajas

- Muy eficiente en listas grandes.
- Rápido y fácil de implementar.

## Desventajas

- Solo se puede usar si la lista está **ordenada**.
- No sirve para estructuras sin acceso directo a los elementos (como listas enlazadas).

---
## Conclusión

La búsqueda binaria es un claro ejemplo del paradigma **divide y vencerás**, ya que en cada paso reduce el problema a la **mitad del tamaño** anterior. Su velocidad la convierte en una herramienta fundamental para resolver problemas de búsqueda eficientemente.

---
## Taller hecho en clase 
![Imagen de WhatsApp 2025-07-15 a las 00 10 19_9cac618e](https://github.com/user-attachments/assets/f4ac71ca-6fa3-472f-b354-da01bd11d9ca)

