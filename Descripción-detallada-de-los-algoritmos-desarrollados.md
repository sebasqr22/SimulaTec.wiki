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
El quicksort en este proyecto fue utilizado para ordenar los nombres de las resistencias en orden alfabético descendiente. Parte de la creación de 3 listas vacías, y crea un pivote el cual es el primer elemento de la lista de entrada. Luego este algoritmo va a comparar cada elemento de la lista con el primer elemento, y dependiente de que si un elemento es mayor, menor o igual al primer elemento de la lista, y lo añade a la lista respectiva. 

```
def QuickSort(array): #Descending
        minor = []
        equal = []
        major = []

        if len(array) > 1:
            pivote = array[0]

            for i in array:
                if i > pivote:
                    major.append(i)
                if i == pivote:
                    equal.append(i)
                if i < pivote:
                    minor.append(i)
```
Luego, se vuelve a llamar QuickSort recursivamente, con las listas que se construyeron, para volver a hacer comparaciones entre ellos, nuevamente dividiendolos en sublistas, hasta que se llegue a un punto donde la lista de entrada tiene exactamente 1 elemento, y se devuelve el elemento. Una vez devuelto, estos se unen en una lista final y como están en orden de mayor a menor, la lista queda con los elementos de la lista original pero ordenados de mayor a menor. 

```
return QuickSort(major) + equal + QuickSort(minor)
        
        else:
            return array
```

Para el caso de letras, las comparaciones de mayor y menor funcionan, siendo un elemento menor conforme más cerca esté al inicio del alfabeto.
El caso entre letras mayúsculas y minúsculas, la minúscula se considera mayor
## InsertionSort:
El insertion sort funciona ordenando los elementos en un orden ascendente, donde se agarra un elemento de la lista, y se mueve progresivamente hacia el inicio de la lista hasta que se encuentre un elemento que sea menor que el elemento que se esté trabajando. Una vez encontrado un elemento menor, se deja el elemento ahí y se agarra el siguiente elemento que no se haya movido. Este proceso se repite hasta que todos los elementos estén ordenados de manera ascendente, o en el caso de letras, partiendo de las letras iniciales del alfabeto hasta las letras finales del alfabeto, y entre minúsculas y mayúsculas, la minúscula nuevamente se considera como mayor.

```
def InsertionSort(array):
        length = len(array)

        for i in range(1, length):
            value = array[i]
            pos = i

            while pos > 0 and array[pos-1] > value:
                array[pos] = array[pos-1]
                pos -= 1

            array[pos] = value

        return array
```