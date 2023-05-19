En Python, una clase representa una estructura de programación empleada para definir un objeto y sus atributos. Una clase puede comprender variables (llamadas también atributos) y funciones (métodos) que operan sobre dichas variables.

De manera general, se utiliza una clase como una plantilla para generar múltiples objetos que comparten características y comportamientos similares.

Para crear clases en Python, se utiliza la palabra reservada "class" seguida del nombre deseado para la clase. El nombre de la clase debe iniciar con mayúscula y el resto de las letras en minúscula. Se debe añadir ":" al final. Para tener una mejor comprensión, considera el siguiente ejemplo:

 `class Jugador:`

Ahora, debemos asignarle atributos a nuestra clase, una clase puede tener n número de atributos, para hacerlo, simplemente se define el atributo como una variable en la clase.

`    class Jugador:

     nombre = "Lionel Messi"   # Atributo 1
     edad = 35                 # Atributo 2 `

Dentro de las clases encontramos los métodos, un método es una función que está definida dentro de una clase y opera en los objetos creados a partir de esa clase.

Los métodos se escriben de manera similar a las funciones en Python, pero se definen dentro de una clase utilizando la palabra clave "def". Además, todos los métodos de una clase deben tener un primer parámetro llamado "self", que se refiere al objeto que llama al método.


class Jugador:
     nombre = "Lionel Messi"   
     edad = 35                 

     def saludar(self):      # Este sería el metodo de nuestra clase 
         print(f"Hola, soy {self.nombre} y tengo {self.edad} años.")`

Ahora, cuando ejecutemos el código, no obtendremos un resultado en la pantalla, por qué? Aún no hemos definido el objeto que tenga acceso a los atributos de nuestra clase y haya llamado al método que imprime el resultado.

Bibliografía:

https://pythones.net/clases-y-metodos-python-oop/#Sintaxis_de_clases_en_python_y_algunos_ejemplos

https://tutorial.recursospython.com/clases/