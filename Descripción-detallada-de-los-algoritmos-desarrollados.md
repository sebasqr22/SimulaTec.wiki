## Algoritmo de Dijkstra:
Este algoritmo toma un diccionario de entrada, el cual está formateado para indicar, en un grafo dirigido, las rutas que parten de un nodo y llegan a otro, junto con sus pesos. 

Este algoritmo empieza creando una lista de distancias finales partiendo del nodo de entrada, el cual resulta en una lista que tiene 0 en su primer elemento, porque no hay que moverse desde un nodo para llegar al mismo nodo. El resto de los elementos serán "infinito" o un número muy grande que represente el infinito, para indicar que todavía no se sabe si se puede llegar a ese nodo o no. El código que genera la lista es el siguiente:
```
for node in unseenNodes:
    shortest_distance[node] = infinity
shortest_distance[start] = 0
```

Luego, utilizando unseenNodes, el cual es una lista representativa de cada elemento del diccionario, se va a pasar por un while, el cual empieza con un for que busque la ruta más pequeña que parte del nodo inicial, y va a reemplazar cualquier infinito por un lugar que tenga una ruta. Por ejemplo, si uno parte de un nodo 'a', el cual puede ir hacia un nodo 'b' con un peso de 10, el infinito representativo de la ruta de 'a' a 'b' será reemplazado por 10. Esto sucede para cada elemento al que puede ir 'a'. Una vez que se sepa el peso de todas las rutas de 'a', este se remueve de la lista, para partir ahora de los nodos al que 'a' puede ir. 

Después, el mismo proceso de repite, pero cada vez "desbloqueando" más nodos, de tal manera que el algoritmo reemplaza rutas en shortest_distance que sean menores a rutas ya establecidas, por ejemplo, si 'a' puede ir a 'b' con un peso de '10', pero 'a' tiene una conexión a 'c' con un peso de 3 y 'c' tiene una conexión a 'b' con un peso de 4, ahora hay una ruta que parte de 'a', pasa por 'c' y llega a 'b' con un peso de 7, el cual es menor que el '10' que estaba establecido anteriormente. El algoritmo funciona así sucesivamente, reemplazando cada peso hasta que se tenga el peso mínimo partiendo de cada nodo hasta cada nodo. 

Lo anterior ocurre en el código que sigue:
```
while unseenNodes:
        minNode = None
        for node in unseenNodes:
            if minNode is None:
                minNode = node
            elif shortest_distance[node] < shortest_distance[minNode]:
                minNode = node
        for childNode, weight in graph.v[minNode].items():
            if weight + shortest_distance[minNode] < shortest_distance[childNode]:
                shortest_distance[childNode] = weight + shortest_distance[minNode]
                predecessor[childNode] = minNode
        unseenNodes.remove(minNode)
```

Algo importante de notar es que en cada iteración para cada elemento, se esetá guardando el nodo del que parte, para que al final, se construya la ruta de menor peso llendo en orden inverso, partiendo del nodo final al que se quiere llegar, y retroceder los elementos por los que hay que pasar hasta llegar al nodo inicial. 

En caso de que no exista un "predecessor", es decir un nodo al que se pueda retroceder, significa que no hay ruta y el algoritmo termina ahí.

La ruta se construye con:
```
currentNode = goal
    while currentNode != start:
        try:
            path.insert(0,currentNode)
            currentNode = predecessor[currentNode]
        except KeyError:
            print('Path not reachable')
            shortest_distance[goal] = "Path not reachable"
            break
    path.insert(0,start)
```

Finalmente, se retornan los resultados, el elemento en shortest distance del peso total que hay para llegar al nodo final, el cual es la suma de los pesos más pequeños por los que se puede pasar, y la lista path que presenta la ruta de los nodos en el orden que hay que ir para que se logre llegar del nodo inicial al final con el menor peso posible.

```
if shortest_distance[goal] != infinity:
        print('Shortest distance is ' + str(shortest_distance[goal]))
        print('And the path is ' + str(path))

    return (shortest_distance[goal],path)
```

## QuickSort:
test

## InsertionSort:
test
