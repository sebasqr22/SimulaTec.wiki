# Descripción de las estructuras de datos desarrolladas:


## Grafo:

Para la construcción de los circuitos se utilizo un grafo donde se generan nodos los cuales estan conectados por pesos. Ya que estamos tratando con circuitos los nodos se consideran los cables que son dividos por resistencias, las cuales son los pesos del grafo.

La manera en que se implementó el grafo fue utilizando el diccionario de python el cual se ve algo así:

```{'a':{'b':10,'c':70}, 'b':{'d':20,'c':90},'c':{'d':5,'a':40}, 'd':{}}``` 

Utilizando este ejemplo de grafo vamos a explicar como se comporta el diccionario. Cada string  antes de ":" ,como el 'a' o 'b', se denominan keys. Funcionan muy parecidos a los index de las listas, donde estas se utilizan para poder accesar al elemento que se encuentra en esa posición. Por ejemplo si llamo a ese grafo "G", puedo accesar el elemento en la posición 'c' de la siguiente manera:

```
Input:
print(G['c'])
```

```
Output:
{'d':5,'a':40}
```
En nuestro caso, cada key del diccionario representa un nodo del grafo y elementos que estos contienen representan la lista de adjacencia de ese nodo con los demas nodos del grafo.

Por ejemplo el siguiente grafo se puede reprentar graficamente se la siguiente manera:

```{'a':{'b':100,'c':200},'b':{'c':300},'c':{'d':400},'d':{}}```

![](https://github.com/sebasqr22/SimulaTec/blob/main/UML%20Diagrams/unknown.png)


Ahora teniendo esto en cuenta, ahora nos enfocaremos en como se agregan nodos y como se modifican:

Se creo una clase Graph la cual se encarga de manereja la funcionalidad del grafo.

```
class Graph:
    def __init__(self):
        self.v = {}
        self.size = 0
        self.i = 1
```


Esta clase tiene 2 métodos principales: add_Vertex y add_Edge

## add_Vertex

Este método se encarga de insertas nuevos nodos al grafo.

```
def add_Vertex(self, name):
        self.v[name] = {}
        self.size += 1
```


## add_Edge

Este método se encarga de conectar dos nodos utilizando la resistencia como el peso de la conexión dirigida. También revisa si el nodo que se quiere añadir ya tiene una conexión con el nodo selccionado, por lo que este le cambia el nombre añadiendole un contador. Esto se debe a que en un diccionario solo se puede tener dos keys iguales entonces por eso de debe variar el nombre en el caso de que tenga 2 conexiones con el mismo nodos

``` 
def add_Edge(self, frm, to, res):
        if to in self.v[frm]:
            to = str(to) + str(self.i)
            self.i += 1
            self.add_Vertex(to)
            self.v[frm].update({to: res.get_Res()})
```

Utilizando esta clase pudimos realizar las acciones necesarias para poder formar los circuitos y como se explicara en otra sección el algoritmo de dijkstra.