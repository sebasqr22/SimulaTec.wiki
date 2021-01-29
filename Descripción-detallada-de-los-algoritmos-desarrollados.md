Algoritmo de Dijkstra:
Este algoritmo toma un diccionario de entrada, el cual está formateado para indicar, en un grafo dirigido, las rutas que parten de un nodo y llegan a otro, junto con sus pesos. 

Este algoritmo empieza creando una lista de distancias finales partiendo del nodo de entrada, el cual resulta en una lista que tiene 0 en su primer elemento, porque no hay que moverse desde un nodo para llegar al mismo nodo. El resto de los elementos serán "infinito" o un número muy grande que represente el infinito, para indicar que todavía no se sabe si se puede llegar a ese nodo o no. El código que genera la lista es el siguiente:
´´´
for node in unseenNodes:
        shortest_distance[node] = infinity
    shortest_distance[start] = 0
´´´

