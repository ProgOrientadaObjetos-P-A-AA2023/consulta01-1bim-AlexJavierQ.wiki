En Python, los objetos son instancias de una clase. Cuando creamos una clase, definimos un conjunto de atributos y métodos que describen las propiedades y el comportamiento de los objetos que se crean a partir de ella. Podemos percibir en los objetos como cosas reales que nos rodean incorporadas en nuestro código.

Para explicar la manera de declarar un objeto en Python utilizaremos el ejemplo anterior de la clase "Jugador":

class Jugador:
    nombre = "Lionel Messi"
    edad = 35

    def saludar(self):
      print(f"Hola, soy {self.nombre} y tengo {self.edad} años.")
Por ejemplo, para acceder al atributo "nombre" de un objeto de la clase "Jugador", se escribe "obj.nombre", y para llamar al método "saludar()", se escribe "obj.saludar()", donde "obj" es el nombre que se le dio al objeto al momento de instanciar la clase.

En el siguiente ejemplo, el objeto "jugador1" es una instancia de la clase "Jugador", y por lo tanto tiene acceso a los atributos "nombre" y "edad", y al método "saludar()".

class Jugador:
    nombre = "Lionel Messi"
    edad = 35

    def saludar(self):
        print(f"Hola, soy {self.nombre} y tengo {self.edad} años.")

 Objeto
jugador1 = Jugador()     # Creamos un objeto de la clase "Jugador", en este caso se llamará "jugador1"

jugador1.saludar()       # Llamaremos al método "saludar()" de la siguiente manera

 Salida: Hola, soy Lionel Messi y tengo 35 años.
Por otro lado, los métodos también pueden recibir parámetros adicionales además de "self", que pueden ser utilizados dentro del método para realizar operaciones. Estos parámetros se especifican entre los paréntesis cuando definimos un método, por ejemplo:

class Jugador:
    nombre = "Lionel Messi"
    edad = 35

    def saludar(self, equipo):
        print(f"Hola, soy {self.nombre} tengo {self.edad} años y juego en el {equipo}.")


jugador1 = Jugador()

jugador1.saludar("PSG")      # Aqui proporcionamos el parámetro que pasaremos a la variable "equipo"

Salida: Hola, soy Lionel Messi tengo 35 años y juego en el PSG.
Los objetos son dinámicos y pueden cambiar de clase, lo que significa que se pueden modificar los atributos y métodos de un objeto después de que se crea. Además, los objetos pueden ser pasados como argumentos a funciones y métodos, y pueden ser almacenados en listas, diccionarios y otros contenedores de datos.

Bibliografía:

https://kinsta.com/es/blog/programacion-orientada-objetos-python/#:~:text=Un%20objeto%20en%20Python%20es,cosas%20reales%20que%20te%20rodean.&text=Una%20calculadora%20puede%20ser%20un%20objeto.

https://docs.python.org/es/3/reference/datamodel.html#:~:text=Objects%20son%20la%20abstracci%C3%B3n%20de,tambi%C3%A9n%20est%C3%A1%20representado%20por%20objetos.)