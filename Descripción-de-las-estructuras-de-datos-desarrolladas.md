# Descripción de las estructuras de datos desarrolladas:


## Grafo:

Para la construcción de los circuitos se utilizo un grafo donde se generan nodos los cuales estan conectados por pesos. Ya que estamos tratando con circuitos los nodos se consideran los cables que son dividos por resistencias, las cuales son los pesos del grafo.

La manera en que se implementó el grafo fue utilizando el diccionario de python el cual se comporta de la siguiente manera:

`{'a':{'b':10,'c':70}, 'b':{'d':20,'c':90},'c':{'d':5,'a':40}, 'd':{}}` 
