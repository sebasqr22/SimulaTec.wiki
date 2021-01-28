## **Corridas de Ejemplo**

### **Menu:**
![Menu de la aplicación](https://raw.githubusercontent.com/sebasqr22/SimulaTec/main/Corridas%20de%20Ejemplo/menu.png)
En esta imagen se puede observar el menu principal de la aplicación. Este cuenta con un botón para crear un archivo totalmente nuevo así como abrir proyectos guardados. Para esto se crea de forma recursiva un botón por cada archivo guardado que reconozca la aplicación. 

### **Modo Diseño desde cero:**
![Modo Diseño Vació](https://github.com/sebasqr22/SimulaTec/blob/main/Corridas%20de%20Ejemplo/simulacion%20vacio.png)
Este es el modo diseño apenas se abre la opción de crear un nuevo. Aquí es posible obser que se cuenta con una especie de matriz que ayuda al usario al crear un mejor dibujo. La equis de color rojo indica que el archivo aún no ha sido guardado. Al lado derecho se muestra los botones con las figuras a colocar (resistencias, fuentes de poder, nodos y cableado). Tambien se muestran los botones para guardar y diferentes opciones para borrar.

### **Abrir proyecto guardado:**
![Abriendo Proyecto Guardado](https://github.com/sebasqr22/SimulaTec/blob/main/Corridas%20de%20Ejemplo/meu%20abriendo.png)
Esta es la forma de abrir un archivo ya guardado con anterioridad. Para esto solo se presiona con el botón derecho del _mouse_ sobre el botón y automaticamente se volverá a cargar el proyecto. También si se presiona el click izquierdo del _mouse_, aparece un _messagebox_ preguntando si se desea borrar el archivo.

### **Archivo abierto en modo diseño**
![Modo diseño completo](https://github.com/sebasqr22/SimulaTec/blob/main/Corridas%20de%20Ejemplo/dise%C3%B1o%20completo.png)
Una vez se abre un proyecto guardado, el programa vuelve a dibujar lo guardado y se muestra la pantalla de modo diseño. Aquí se puede observar que la equis mostrada en la imagen 2 ahora cambió por un _check_ verde, que indica que se ha guardado la versión más reciente del proyecto. Si se hacen nuevos cambios volvería a cambiar a una equis indicandole al usuario que se debe guardar el proyecto. También, como el archivo ya fue guardado antes, se puede observar el nombre del mismo en la parte superior, siendo en este caso "Prueba #4". Aquí se puede ver también como se dibujaría un posible plano en esta aplicación. En la parte inferior se observa algunos botones que son: cambiar nombre, cambiar valor, conectar y borrar, que son acciones que se pueden realizar con cualquier objeto menos el cableado.

### **Ordenamiento Ascendente del modo Simulación:**
![Ordenamiento Ascendente](https://github.com/sebasqr22/SimulaTec/blob/main/Corridas%20de%20Ejemplo/ascendente.png)
Esta pantalla pertenece al modo simulación de la aplicación. Esto quiere decir que el programa simulará que existe un paso de corriente por el circuito elaborado. Del lado derecho se puede observar dos flechas, una apuntando hacia arriba y otra hacia abajo. Al precionar sobre la flecha hacia arriba, el programa ordenará el nombre de las resistencias ascedentemente utilizando el algoritmo _Insertion Sort_.

### **Ordenamiento Descendente del modo Simulación:**
![Ordenamiento Descendente](https://github.com/sebasqr22/SimulaTec/blob/main/Corridas%20de%20Ejemplo/descendente.png)
Aquí se hizo _click_ sobre la flecha mirando hacia arriba. Aquí el nombre de las resistencias se ordena de forma descendente, utilizando el algoritmo de _Quick Sort_.

### **Aplicación del algoritmo de Dijsktra:**
![Algoritmo de Dijskstra](https://github.com/sebasqr22/SimulaTec/blob/main/Corridas%20de%20Ejemplo/dijkstra.png)
Este algoritmo se utiliza para conocer el camino de menor tensión. En el caso de archivo "Prueba #4", se comprobó el camino de menor ensión desde el nodo A hasta el C. En la parte superior central, se observa que este camino consta derecorrer el nodo A, luego el B y por último el C; dando como resultado un peso de 200. También en letra azul se puede mostrar el valor de la corriente eléctrica que pasa por un nodo.