Universidad Nacional Autónoma de México
Facultad de Ingeniería
Técnicas de Programación - Ingeniería Mecatrónica
Polimorfismo
No de práctica: 3

Objetivos de aprendizaje
I. Objetivos generales: Entender qué es y para qué sirve el polimorfismo.

II. Objetivos específicos:

Aprender qué es el polimorfismo.
Identificar cuándo puede utilizarse el polimorfismo.
Aprender a redefinir los métodos de una clase base en sus clases derivadas.
Introducción
El polimorfismo suele considerarse el tercer pilar de la programación orientada a objetos, además del encapsulamiento y la herencia.Polimorfismo es una palabra que proviene del griego, significa "con muchas formas" y tiene dos aspectos diferentes.

Desarrollo
I. Actividad 1

Definir una clase base

Programe una clase que incluya al menos un método que sea susceptible de tener un comportamiento distinto al ser heredado a una clase derivada. Declare este tipo de métodos como métodos virtuales. Elabore las pruebas de escritorio necesarias para verificar el funcionamiento correcto de toda la funcionalidad de la clase base.

II. Actividad 2

Implementación del polimorfismo

A partir de la clase base previamente definida, mediante la herencia, genere al menos una clase derivada que redefina apropiadamente el comportamiento todos sus métodos virtuales. Elabore las pruebas de escritorio necesarias para verificar el funcionamiento correcto de toda la funcionalidad de la clase derivada.

using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace PracticaPolimorfismo
{
    class Program
    {
        
        public static void Main(string[] args)
        {
            int op;
            int d;
            
            
            Console.WriteLine("introduce una opcion \n 1 avanzar\n 2 reversa");
            op = Convert.ToInt16(Console.ReadLine());
            if(op == 1)
            {
                //aqui va la llamada a mi clase sensor
                
                Console.WriteLine("introduce la distancia al objeto mas cercano");
                d = Convert.ToInt16(Console.ReadLine());
                SD S = new SD(d);
                Console.WriteLine( S.A());
                

                

            }
            else if( op == 2)
            {
                //aqui va la llamada a sensor
                Console.WriteLine("introduce la distancia al objeto mas cercano");
                d = Convert.ToInt16(Console.ReadLine());
                SI S = new SI(d);
                Console.WriteLine(S.A());
            }
            else
            {
                Console.WriteLine("opcion invalida");
                Console.ReadLine();
            }
            Console.ReadKey();     
        }
    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace PracticaPolimorfismo
{
    abstract class Sensor
    {
       protected int d;
        public abstract string A();
     
       
        //public abstract string R();



    }
}
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace PracticaPolimorfismo
{
     class SI:Sensor
    {
        public SI()
        {
            this.d = 0;
        }
        public SI(int D)
        {
            this.d = D;
        }
        public override string A()
        {
            if (5 < this.d)
            {
                return "avanza";
            }
            else
            {
                return "detenerse";
            }


        }
        
    }
}

namespace PracticaPolimorfismo
{
    class SD:Sensor
    {
        public SD()
        {
            this.d = 0;
        }
        public SD(int D)
        {
            this.d = D;
        }
        public override string A()
        { 
            if(100 > this.d  )
                {
                
                return "avanza";
                
            }
            else
            {
                return "detenerse";
            }

           
        }
    }
}

Bibliografía
CEBALLOS SIERRA, Francisco Javier. Microsoft C#. Curso de programación. México, Alfaomega, 2007
DEITEL, Harvey y Deitel, PAUL. C# Cómo programar. España, Pearson, 2007
LÓPEZ ROMÁN, Leobardo. Metodología de la programación orientada a objetos. México, Alfaomega, 2007