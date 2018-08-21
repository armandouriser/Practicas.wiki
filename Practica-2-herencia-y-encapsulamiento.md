
Objetivos de aprendizaje
I. Objetivo general: Entender la reutilización de código a partir de una clase
base, obviando la implementación de los métodos y propiedades, y ocultando al usuario la estructura interna de programación.

II. Objetivos específicos:
Implementar una clase base.

Establecer restricciones de acceso al código.

Apreciar las ventajas que ofrece el uso de la herencia y el encapsulamiento.

Introducción
Herencia

Esta es la característica más importante de la POO. Según la propia documentación de Visual Studio .NET: "La herencia permite crear nuevas clases a partir de clases existentes. La herencia puede simplificar el diseño de la aplicación proporcionando una estructura de relaciones entre las distintas clases. También admite la reutilización de código porque sólo se debe codificar el comportamiento de clases nuevas o distintas.".

Una relación de herencia es una relación en la que un tipo (el tipo derivado) se deriva de otro (el tipo base), de tal forma que el espacio de declaración del tipo derivado contiene implícitamente todos los miembros de tipo no constructor del tipo base.

"La herencia es la capacidad de una clase de obtener la interfaz y comportamiento de una clase existente."
 "La encapsulación es la capacidad de contener y controlar el acceso a un grupo de elementos asociados. Las clases proporcionan una de las formas más comunes de encapsular elementos."

Cuando usamos las clases, éstas tienen una serie de características (los datos que manipula) así como una serie de comportamientos (las acciones a realizar con esos datos).
 La encapsulación es esa capacidad de la clase de ocultarnos sus interioridades para que sólo veamos lo que tenemos que ver, sin tener que preocuparnos de cómo está codificada para que haga lo que hace.
Desarrollo
I. Actividad 1 - Creación de una clase base
El alumno definirá y programará una clase que cuente con al menos tres atributos y los métodos necesarios para la lectura y/o escritura de los valores de cada atributo.

II. Actividad 2 - Creación de una clase derivada
El alumno definirá una clase derivada a partir de la clase base que definió previamente y deberá realizar un programa que demuestre que efectivamente fueron heredados todos los atributos y métodos de la clase base, sin necesidad de verificar ni de modificar el código fuente original. Una vez comprobado lo anterior, deberá añadirse al menos un atributo nuevo a la clase derivada, así como los métodos de lectura/escritura de valores que sean necesarios.

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace perro
{
    class Mascota
    {
        public string Tamaño;
        public string Raza;
        public string Sexo;
        public int peso;
        public string Color;
        public enum TIPOSDECOMIDA { CROQUETAS, BASURA, AGUA };

        public Mascota()
        {
           Raza = "pitbull";
           peso = 8;
           Sexo = "Macho";
           Tamaño = "grande";
        }
        public Mascota(string raza, int Peso, string sexo, string tamaño)
        {
            Raza = raza;
            peso = Peso;
            Sexo = sexo;
            Tamaño = tamaño;
        }

        public void Ladrar()
        {

        }

        public void Correr()
        {

        }
        public bool Comer(int alimento)
        {
            bool resultado = false;
            if (alimento == (int)TIPOSDECOMIDA.AGUA)
            {
                resultado = false;
            }
            else if (alimento == (int)TIPOSDECOMIDA.BASURA)
            {
                resultado = true;
            }
            else if (alimento == (int)TIPOSDECOMIDA.CROQUETAS)
            {
                resultado = true;
            }
            return resultado;

        }
}
Conclusión
se puede concluir que se cumplieron con los objetvos propuestos para esta practica asi como crear la clase mascota y las propiedades que se les dio a algunas variables como publicas o protejidas que se utilizaron para la herencia
Bibliografía
CEBALLOS SIERRA, Francisco Javier. Microsoft C#. Curso de programación. México, Alfaomega, 2007
DEITEL, Harvey y Deitel, PAUL. C# Cómo programar. España, Pearson, 2007
LÓPEZ ROMÁN, Leobardo. Metodología de la programación orientada a objetos. México, Alfaomega, 2007
