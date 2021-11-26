Bienvenido a Proyecto 3 - Pathfinder Wiki

---------------------------------------------------------------------------------------------------------------------------------------------------------

a) Breve descripción del problema:
Una de las principales aplicaciones de las estructuras de datos generales, es en el modelado de lugares y distancias. Por ejemplo, las aplicaciones como Waze o Google Maps, modelan las cuidades como grafos con nodos interconectados, donde un nodo corresponde a un lugar en específico (un restaurante, una tienda, un pueblo, etcétera) y el vértice que conecta cada nodo corresponde a una calle en particular. En este proyecto debe diseñar una aplicación para vehículos, capaz de encontrar la mejor ruta (la ruta que dure menos) entre dos puntos cualesquiera de un mapa. 

---------------------------------------------------------------------------------------------------------------------------------------------------------

b) ![Diagrama de clases](https://github.com/dylangf16/Proyecto-03-Path-Finder/blob/main/Diagrama%20de%20Clases.png)

---------------------------------------------------------------------------------------------------------------------------------------------------------

c) Descripción del algoritmo de Djikstra:
Es un algoritmo para la determinación del camino más corto dado un vértice origen al resto de vértices en un grafo con pesos en cada arista.

-La clase Dijkstra_Algorithm:
* Método "dijkstra(int[][] graph, int sourceVertex, int arrival)": Se encarga de realizar el cálculo del camino más pequeño entre nodos establecidos desde la interfaz gráfica. 

* Método mostrartexto(): Se encarga de devolver el resultado del cálculo del método dijkstra.
---------------------------------------------------------------------------------------------------------------------------------------------------------

d) Descripción detallada de los algoritmos desarrollados:

-De la clase "Datos_Application" del paquete "com.example.proyecto03pathfinder" están presentes:
* Método "start(Stage stage)": Se encarga de ejecutar el Datos.fxml, la cuál contiene la interfaz gráfica de los datos de cada lugar representado por un nodo.

-De la clase "Datos_Controller" del paquete "com.example.proyecto03pathfinder" están presentes:
* Método "initialize(URL url, ResourceBundle rb)": Se encarga de generar las columnas que se mostrarán en la interfaz gráfica de los datos.
* Método "search(KeyEvent event)": Se encarga de la función de búsqueda en las columnas de datos que se muestran en la interfaz gráfica de datos.
* Método "Plc(String name, String people, String intPlace, String foodPlace, String gasPlace)": se encarga de obtener los datos de cada lugar, una vez organizados por la clase "SortPlaces"

-De la clase "Mapa_Application" del paquete "com.example.proyecto03pathfinder" están presentes:
* Método "start(Stage stage)": Se encarga de ejecutar el Mapa.fxml, la cuál contiene el mapa con los nodos de cada lugar.

-De la clase "Mapa_Controller" del paquete "com.example.proyecto03pathfinder" están presentes:
* Método "Enviar(MouseEvent event)": se encarga de añadir minutos extra a uno de los pesos entre nodos escogidos por el usuario.
* Método "Ruta(MouseEvent event)": Se encarga de ejecutar el algoritmo de Djikstra con los pesos del mapa.

-De la clase "SortPlaces" del paquete "com.example.proyecto03pathfinder" están presentes:
* Método "createNodeList()": crea la LinkedList con todos los nodos y su respectiva información.
* Método "createNames()": genera la lista en desorden con el nombre de todos los lugares.
* Método "SortedPlaces()": Llama el metodo con la lista en desorden, llama el sort para ordenarla y retorna la lista ordenada.
* Método "sort(String[] a)": Crea el primer y ultimo valor de la lista, llama el quicksort.
* Método "quickSort(int left, int right, String[] a)": Ordena la lista alfabeticamente por medio de recursividad.
* Método "partition(int left, int right, String pivot, String[] a)": Compara los valores de la lista y los cambia de lugar de ser necesario.
* Método "getMedian(int left, int right, String[] a)": Obtiene el valor del indice de en medio de la lista.
* Método "swap(int left, int right, String[] a)": Cambia de luagr dos valores de la lista.
---------------------------------------------------------------------------------------------------------------------------------------------------------

e) Problemas encontrados en forma de bugs:
* Error en el algoritmo de Dijkstra: Se presenta un error al realizar el cálculo de la distancia más corta entre el nodo "X" y el nodo 0.
* Ingreso a un else: Al intentar cambiar los pesos, si realiza el cambio pero también ingresa a un "else" lo cual marca un error en la consola que no se esta dando.
* No hay encapsulamiento de los nodos de la ruta: Cuando el usuario define una ruta, no hay un limite de los nodos del mapa que están definidos en el mismo.
* Bubble Sort: Algoritmo Bubble sort impide ejecutar la interfaz gráfica de datos
---------------------------------------------------------------------------------------------------------------------------------------------------------

