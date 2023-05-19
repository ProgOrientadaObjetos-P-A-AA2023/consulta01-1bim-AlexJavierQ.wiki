Un constructor es un método especial que se utiliza para inicializar los atributos de una clase cuando se crea un nuevo objeto.

En el ejemplo de la clase "Jugador" que vimos anteriormente, no usamos un constructor.

`class Jugador:
nombre = "Lionel Messi"
edad = 35

def saludar(self):
    print(f"Hola, soy {self.nombre} y tengo {self.edad} años.")

jugador1 = Jugador()    
jugador1.saludar()       `

Pero podemos agregar uno para inicializar los atributos de los objetos de la clase "Jugador".

El constructor en Python se llama "init()" (con dos guiones bajos al principio y al final) y se utiliza para inicializar los atributos de la clase. Se ejecuta automáticamente cuando se crea un objeto a partir de una clase.

Ejemplo:

`class Jugador:
def __init__(self, nombre, edad):         # Inicializamos los atributos de la clase dentro del constructor
    self.nombre = nombre
    self.edad = edad

def saludar(self):
    print(f"Hola, soy {self.nombre} y tengo {self.edad} años.")

jugador1 = Jugador("Lionel Messi", 35)    # Creamos el objeto y le damos el valor de los parámetros 
                                          que declaramos en el constructor

jugador1.saludar()                        # Llamamos el método "saludar()"

 Salida: Hola, soy Lionel Messi y tengo 35 años.`

En este ejemplo, el constructor "init()" toma dos parámetros, nombre y edad. Dentro del constructor, inicializamos los atributos de la clase nombre y edad con los valores que se pasan como parámetros.

El constructor es útil porque nos permite establecer valores predeterminados para los atributos de una clase, y también nos permite hacer cualquier otra inicialización que sea necesaria antes de que se use un objeto.

Bibliografía:

https://keepcoding.io/blog/como-definir-un-constructor-en-python/

https://parzibyte.me/blog/2019/06/30/clases-constructores-python-poo/