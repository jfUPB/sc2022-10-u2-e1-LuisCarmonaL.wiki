#  Holaaa! Aquí estará la sustentación del parcial #2 dividido en los dos puntos que fueron propuestos.
## Punto #1 (getArray):
En este punto la función del GetArray esta destinada a instanciar un arreglo obteniendo los datos que el usuario puso en el input. Entonces en la realización de este punto se construyo identificando su tamaño y sus elementos del arreglo, pero, ¿Cómo fue esto?

Primero, necesitamos una variable la cual pueda declarar el tamaño del arreglo y después se define este valor como el size.
Segundo, se declaro un arreglo temporal ya que necesitábamos que el tamaño ingresado fuera convertido en ello y se creo un malloc para asignarle el espacio al mismo. Después de esto crearemos un ciclo for para ir almacenando los datos, ósea, que cada vez que el cilo for recorre se van almacenando los datos hasta que la cantidad de los datos ingresados sea igual al tamaño del arreglo ingresado anteriormente. 
Y ya con esto tenemos el código que identifica el tamaño del arreglo y va almacenando los datos hasta igualar el tamaño del arreglo.

## Punto #2 (arrayCommon)
En este punto la función arrayCommon esta destinada a tomar dos arreglos instanciados por la función y los va a comparar entre si para así obtener nuevos datos que se guardaran en el 3er arreglo, pero, ¿Cómo se realizo esto?

Primero, se declararon las variables de enteros como el datoPoscicion que fue instanciado para inicialice en "0", "i", "j", "h" y "l" que se instancio para que comience en 0. Las otras variables se instanciaron ya dentro de su respectiva linea de código aunque también se hubieran puesto desde el principio con las otras variables. Después de esto se creo un "malloc" para asignar el espacio del arreglo y una variable para el tamaño de el mismo.
Luego de esto se crean dos ciclos for el cual tienen la función de recorrer los arreglos que han sido asignados y dentro de estos mismos ciclos se comparan los punteros.
Después, se crean los condicionales que esto hace es para ver si se guarda el numero o se ve si ya ha sido guardado previamente y con el bool creado se encarga de no guardar otra vez el numero guardado previamente, y ya con esto se evita que los datos se repitan.
Finalmente, se igualan el tamaño final del arreglo al numero de posiciones.
