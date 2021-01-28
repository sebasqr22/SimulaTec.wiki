# Descripción de las estructuras de datos desarrolladas:


## Grafo:

Para la construcción de los circuitos se utilizo un grafo donde se generan nodos los cuales estan conectados por pesos. Ya que estamos tratando con circuitos los nodos se consideran los cables que son dividos por resistencias, las cuales son los pesos del grafo.

La manera en que se implementó el grafo fue utilizando el diccionario de python el cual se ve algo así:

`{'a':{'b':10,'c':70}, 'b':{'d':20,'c':90},'c':{'d':5,'a':40}, 'd':{}}` 

Utilizando este ejemplo de grafo vamos a explicar como se comporta el diccionario. Cada string  antes de ":" ,como el 'a' o 'b', se demoniman keys. Funcionan muy parecidos a los index de as listas, donde estas se utilizan para poder accesar al elemento que se encuentra en esa posición. Por ejemplo si llamo a ese grafo "G", puedo accesar el elemento en la posición 'c' de la siguiente manera:

`Input:
print(G['c'])`

`Output:
{'d':5,'a':40}
`
En nuestro caso cada key del diccionario representa un nodo del grafo y elementos que estos contienen representan la lista de adjacencia de ese nodo con los demas nodos del grafo.

Por ejemplo el siguiente grafo se puede reprentar graficamente se la siguiente manera:

`{'a':{'b':100,'c':200},'b':{'c':300},'c':{'d':400},'d':{}}`

![](https://github.com/sebasqr22/SimulaTec/blob/main/UML%20Diagrams/unknown.png)



