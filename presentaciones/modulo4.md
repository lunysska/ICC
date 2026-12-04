# Módulo 4. Clases y objetos en Java

## Teoria
### Clases en Java
- Uso de la palabra reservada **class**
- Convenciones para el nombrado de clases
- bloque de clases

### Atributos de la clase
- el *;* es el fin de la expresión
- tipos de datos, qué son, para qué sirven.
- lenguajes de programación tipificados, no-tipificados (qué pasa con el manejo de la memoria).
- tipos de datos en Java: tipos de datos primitivos y clases
- ejemplos de construcción de clase mínima con atributos primitivos:
```java
class Estudiante {
    int edad;
}
```
### Usando el operador punto para probar una clase. 
Se hace una clase Main, que tiene el metodo main (como inicio de ejecucion), se crea una variable basica en el main y se manda a salida estandar (se explica de manera general el System.out.println, mas el operador de concatenacion + y se verifica la diferencia con + en 3+4). <br>
Se crea un objeto, se explica de manera general lo que hace un constructor,se usa **new**, se le asigna un valor al atributo usando el operador **.** y se manda a la salida estándar.
Cuando ya se vió que funciona, entonces se modifica el diagrama de la clase Estudiante agregando varios atributos (5), y se vuelve a hacer todo el proceso.

### Introducción a métodos
Del ejercicio dejado, vimos que repetir código en el main no es la mejor opción, sino que hay que introducir métodos en la clase.
- Se cambia el diseño de clase
- Se presenta un método básico 
 **imprimirInfo()** explicamos detalles de la firma, con palabra reservada **void**
  -se implementa y se debe probar en el **main** con un sólo objeto, al ver que funciona, se modifica para todos los objetos

#### Comentarios
**//** de línea
**//* *// ** de bloque.
Vimos el header simple de comentarios en los codigos. Ya será una petición para todos los códigos.

#### Tema: Metodologías de programación
- Seguimiento a metodologías ágiles de programación
- Esta tipo de metodología es la que se usará en el curso

### Sesion . Teoría

#### Tema: String no es un tipo básico. Es una clase
#### Tema: Presentación del sistema de semestre
- Inventario
- Qué clase es la más básica: Producto
- Propuesta básica de clase Producto. Generar un archivo *Producto.java*
  
```java
class Producto {
    String nombre;
    float precio;
    char tipo;
}
```
#### Tema: el método main
- Clase de pruebas.
- Se debe crear una clase de pruebas para cada prueba de clase a realizar.
- Generar el archivo: *PruebaProducto.java*
- El método *main*
  
```java
class PruebaProducto {
    public static void main( String args[]){
    }
}
```

#### Tema: creando objetos en Java
- el uso de el operador *new*
```java
class PruebaProducto {
    public static void main( String args[]){
        Producto producto1 = new Producto();
    }
}
```

 #### Tema: el operador *.*
- asignando valores a los atributos del objeto
```java
class PruebaProducto {
    public static void main( String args[]){
        Producto producto1 = new Producto();
        producto1.nombre = "borrador";
        producto1.precio = 12.45;
        producto1.tipo = 'P';
    }
}
```

#### Tema: comunicación con la salida estandar.
- *System.out.println()*
- concatenando cadenas para el formato de la salida estandar
```java
class PruebaProducto {
    public static void main( String args[]){
        Producto producto1 = new Producto();
        producto1.nombre = "borrador";
        producto1.precio = 12.45;
        producto1.tipo = 'P';
        System.out.println("El nombre es:"+producto1.nombre);
        System.out.println("El precio es:"+producto1.precio);
        System.out.println("El tipo es:"+producto1.tipo);
    }
}
```

### Sesion 2. Ayudantía Teoría

  1. Ver de manera general una introducción a tipos de datos, para poder usarlos de manera general en diferentes clases básicas de Java.
  2. Ver de manera muy general el concepto de expresiones, para poderlas usar de forma general en la definición de clases básicas en Java.
  3. Mostrar otros ejemplos de clases donde usen atributos de tipos variados y menos comunes de uso. Y donde empiecen a usar algunas expresiones que usen algunos operadores básicos.

## Semana 5
### Sesión 1. Teoría
#### Tema: Encapsulacion 
- concepto teórico
- en código:
```java
private
public
```
- El acceso a atributos se restringe cuando se  cambian a private
- pero como aun se tiene que poder modificar los valores de los atributos, se busca algun otro mecanismo para lograrlo. Y se logra por medio de un metodo.
```java
public void  setAtributo(tipoDeAtributo valor{ atributo = valor }
```
- el nombrado de los metodos es una convencion, no regla sintactico.
- se conocen como setters o metodos de modificación
- de esta manera se logra ese codigo
```java
class Producto {
    private String nombre;
    private float precio;
    private char tipo;

    public void  setNombre(String n){
        nombre = valor;
    }
    public void  setPrecio(String p){
        precio = p;
    }
    public void  setTipo(char t){
        tipo = t;
    }
}
```
- por supuesto la clase de prueba tiene que cambiar, ya que la manera en que estaba funcionando en la versión anterior, ahora ya no funcionaría.
- ¿cómo quedaria?

#### Tema: Comunicación con la salida estándar en un método. 
* ahora la comunicacion a la pantalla tampoco se logra como se tenia, pues el acceso de los atributos se encuentra restringido.
* Una manera de hacerlo, con mejor diseño, es hacer un método que haga este proceso.
```java
public void imprimirDetalles(){
        System.out.println("El nombre es:"+nombre);
        System.out.println("El precio es:"+.precio);
        System.out.println("El tipo es:"+.tipo);
}
```
- por supuesto también debe cambiar la clase prueba para que funcione con estos cambios.
- ¿cómo quedaria?

## Semana 6
### Sesión 1. Ayudantía de Teoría
#### Tema: Encapsulacion
- Ejemplo: clase RegistroMedico, que registrará el perfil médico de un paciente en un consultorio. Por sencillez se consideran solo cinco atributos.

```java
class RegistroMedico{
    private String nombre, apellidos;
    private int edad, peso;
    private double estatura;
}  
```
- Se usará una clase PruebaRegistroMedico para hacer las pruebas. ¿Qué ocurre con lo siguiente al intentar compilar?
```java
public class PruebaRegistroMedico{

    public static void main(String[] args){
    
        RegistroMedico rm = new RegistroMedico();        
        rm.edad = 20;

     }
}
```
- Se producirá un error: PruebaRegistroMedico.java:15: error: edad has private access in RegistroMedico.
- Se modifica la clase RegistroMedico con un setter.
```java
    public void setEdad(int e){
        edad = e;
    }
```
- Ahora se puede hacer:
```java
        rm.setEdad(20);
```
- Pero si se hace lo siguiente:
```java
        System.out.println(rm.edad);
```
- Se producirá un error nuevamente: PruebaRegistroMedico.java:26: error: edad has private access in RegistroMedico.
- Se verán 3 formas diferentes de manejarlo.
- Forma 1: Con un getter.
```java
    public int getEdad(){
        return edad;
    }
```
- Ahora puede hacerse:
```java
        System.out.println(rm.getEdad());
```
- Forma 2: Con un método para imprimir la edad.
```java
    public void imprimeEdad(){
        System.out.println(edad);
    }
```
- Ahora puede hacerse:
```java
        rm.imprimeEdad();
```
- Forma 3: Usando el getter y guardando la edad en una variable auxiliar.
```java
        int edad1;
        edad1 = rm.getEdad();
        System.out.println(edad1);
```
- Se agregan a la clase RegistroMedico setters y un método para mostrar todos los atributos:
```java
    public void setNombre(String n){
        nombre = n;
    }
    
    public void setApellidos(String a){
        apellidos = a;
    }

    public void setPeso(int p){
        peso = p;
    }
    
    public void setEstatura(double e){
        estatura = e;
    }
    
    public void imprimeDetalles(){
        System.out.println("Nombre: "+nombre);
        System.out.println("Apellidos: "+apellidos);
        System.out.println("Edad: "+edad);
        System.out.println("Peso: "+peso);
        System.out.println("Estatura: "+estatura);
    }    
```
- Se prueba el funcionamiento con lo siguiente en la clase PruebaRegistroMedico:
```java
        rm.setNombre("Mario");        
        rm.setApellidos("Moncayo Tapia");
        rm.setPeso(70);
        rm.setEstatura(1.70);

        rm.imprimeDetalles();
```
- Se observa que la estatura se imprime como "Estatura: 1.7". ¿Cómo especificar el número de digitos después del punto?
- Uso de System.out.printf.
```java
    public void imprimeEstatura(){
        System.out.printf("Estatura: %.2f \n",estatura);
    }
```
- Se puede probar ahora haciendo:
```java
        rm.imprimeEstatura();
```

# Sesión. Teoría
# Tema: Métodos constructores. Métodos constructores en Java

Un **constructor** es un método especial de una clase que se ejecuta
automáticamente cuando se crea un objeto. Su principal función es
**inicializar los atributos del objeto**, asignándoles valores
iniciales.

## Características

-   Tiene el mismo nombre que la clase.
-   No tiene tipo de retorno, ni siquiera `void`.
-   Se ejecuta automáticamente al utilizar la palabra reservada `new`.
-   Puede recibir parámetros para inicializar los atributos con valores
    específicos.
-   Una clase puede tener varios constructores (sobrecarga).

## Ejemplo: clase `Cuenta` bancaria

``` java
public class Cuenta {

    String titular;
    double saldo;

    // Constructor
    public Cuenta(String titular, double saldo) {
        this.titular = titular;
        this.saldo = saldo;
    }
}
```

### Creación de objetos

``` java
public class Principal {
    public static void main(String[] args) {

        Cuenta cuenta1 = new Cuenta("Ana", 1500.0);
        Cuenta cuenta2 = new Cuenta("Luis", 3000.0);

    }
}
```

En este ejemplo:

-   `new Cuenta(...)` invoca al constructor.
-   `"Ana"` y `1500.0` son los argumentos que se envían al constructor.
-   `this.titular` hace referencia al atributo del objeto.
-   `titular` hace referencia al parámetro recibido.

## ¡Importante!
Si no declaramos ningún constructor, Java proporciona automáticamente un
**constructor por defecto sin parámetros**. Sin embargo, cuando
declaramos nuestros propios constructores, Java deja de proporcionar ese
constructor automáticamente.

**En resumen:** el constructor permite que un objeto nazca con un estado
inicial definido, evitando tener que asignar sus atributos uno por uno
después de crearlo.

#### Tema: El operador new y el manejo de memoria
# El operador `new` y el manejo de memoria en Java

El operador **`new`** permite crear objetos en Java. Cuando se utiliza, se reserva espacio en memoria para almacenar el objeto y se invoca su constructor para inicializarlo.

## 1. El operador `new`

Su función principal es crear una instancia de una clase.

**Ejemplo:**

```java
public class Principal {
    public static void main(String[] args) {

        Cuenta cuenta1 = new Cuenta("Ana", 1500.0);

    }
}
```

En esta instrucción ocurren tres cosas:

1. `new` solicita memoria para crear un nuevo objeto de tipo `Cuenta`.
2. Se ejecuta el constructor `Cuenta()`, que inicializa sus atributos.
3. Se devuelve una referencia al objeto creado, que se almacena en la variable `cuenta1`.

## 2. ¿Dónde se almacenan los objetos?

En Java, los objetos se almacenan en una región de memoria llamada **Heap (montículo)**.
Por otra parte, las variables locales y las referencias que se utilizan durante la ejecución de los métodos se almacenan normalmente en la memoria **Stack (pila)**.

Por ejemplo:

```java
Cuenta cuenta1 = new Cuenta("Ana", 1500.0);
```

Podemos entenderlo conceptualmente así:
- **Stack:** contiene la variable `cuenta1`, que almacena una referencia al objeto.
- **Heap:** contiene el objeto `Cuenta`, con sus atributos `titular` y `saldo`.

## 3. ¿Qué sucede cuando un objeto deja de utilizarse?

Java administra automáticamente la memoria mediante un mecanismo llamado **Garbage Collector (recolector de basura)**.
Este mecanismo identifica los objetos que ya no son accesibles desde el programa y recupera la memoria que ocupan.

Por ejemplo:

```java
Cuenta cuenta1 = new Cuenta("Ana", 1500.0);

cuenta1 = null;
```
Al asignar `null`, la variable `cuenta1` deja de hacer referencia al objeto. Si ninguna otra referencia apunta a él, el objeto queda disponible para que el Garbage Collector recupere su memoria.
**Importante:** el Garbage Collector no necesariamente elimina el objeto inmediatamente; Java decide cuándo realizar la recolección. La manera en que trabaja el recolector de basura también depende de la versión de Java, dado que los algoritmos han ido cambiando a lo largo de su historia.

#### Tema: Coml se define el stack y el heap
# Stack y Heap: manejo de memoria en Java

Cuando declaramos variables y creamos objetos en Java, la JVM utiliza diferentes regiones de memoria para almacenar la información.

Dos regiones importantes son:

- **Stack (Pila):** almacena, entre otras cosas, las variables locales de los métodos y sus valores primitivos o referencias.
- **Heap (Montículo):** almacena los objetos creados durante la ejecución del programa.

## 1. Variables primitivas

Los tipos de datos primitivos de Java son:

`byte`, `short`, `int`, `long`, `float`, `double`, `char` y `boolean`.

Cuando declaramos una variable primitiva local, su valor se almacena directamente en el marco de ejecución del método, que se encuentra en el Stack.

**Ejemplo:**

```java
int edad = 25;
double saldo = 1500.50;
char inicial = 'A';
boolean activo = true;
```

Representación conceptual:

```text
             STACK
    ┌──────────────────────┐
    │                      │
    │   edad = 25          │
    │                      │
    │   saldo = 1500.50    │
    │                      │
    │   inicial = 'A'      │
    │                      │
    │   activo = true      │
    │                      │
    └──────────────────────┘

             HEAP
    ┌──────────────────────┐
    │                      │
    │     (Sin objetos)    │
    │                      │
    └──────────────────────┘
```

En este caso, no se ha creado ningún objeto. Los valores de las variables primitivas locales se almacenan directamente en sus respectivas ubicaciones.

## 2. Construcción de objetos

Cuando utilizamos el operador `new`, Java crea un objeto y reserva memoria para él en el Heap.

La variable que recibe el resultado de esa operación almacena una referencia que permite acceder al objeto.

**Ejemplo:**

```java
Cuenta cuenta1 = new Cuenta("Ana", 1500.0);
```

Representación conceptual:

```text
             STACK
    ┌──────────────────────┐
    │                      │
    │   cuenta1 ───────────────┐
    │                      │  │
    └──────────────────────┘  │
                              │
                              ▼
             HEAP
    ┌──────────────────────┐
    │                      │
    │    OBJETO CUENTA     │
    │                      │
    │   titular = "Ana"    │
    │   saldo = 1500.0     │
    │                      │
    └──────────────────────┘
```

Observa que:

- `cuenta1` es una variable que contiene una referencia.
- El objeto `Cuenta` se encuentra en el Heap.
- Los atributos del objeto forman parte de su espacio de memoria.

## 3. ¿Qué sucede con los tipos primitivos dentro de un objeto?

Un detalle importante es que los atributos primitivos de un objeto forman parte de la memoria ocupada por ese objeto en el Heap.

**Ejemplo:**

```java
public class Cuenta {

    String titular;
    double saldo;
    int numeroCuenta;

}
```

Cuando creamos una cuenta:

```java
Cuenta cuenta1 = new Cuenta();
```

La representación conceptual es:

```text
             STACK
    ┌──────────────────────┐
    │                      │
    │   cuenta1 ───────────────┐
    │                      │  │
    └──────────────────────┘  │
                              │
                              ▼
             HEAP
    ┌────────────────────────────┐
    │       OBJETO CUENTA        │
    │                            │
    │   titular ─────────────┐   │
    │                        │   │
    │   saldo = 0.0           │   │
    │                        │   │
    │   numeroCuenta = 0      │   │
    │                            │
    └────────────────────────────┘
                             │
                             ▼
                      Objeto String
                      (en el Heap)
```

En este caso:

- `saldo` y `numeroCuenta` son atributos primitivos y forman parte del objeto.
- `titular` es una referencia a otro objeto de tipo `String`.
- Los atributos primitivos tienen valores iniciales por defecto cuando se crea el objeto: `0.0` y `0`, respectivamente.
- Las referencias de instancia tienen como valor inicial `null`.

## 4. ¿Qué sucede cuando dos variables hacen referencia al mismo objeto?

En Java, podemos asignar una referencia a otra variable. Esto no crea un nuevo objeto, sino que ambas variables pueden apuntar al mismo objeto.

**Ejemplo:**

```java
Cuenta cuenta1 = new Cuenta();

Cuenta cuenta2 = cuenta1;
```

Representación conceptual:

```text
             STACK
    ┌──────────────────────┐
    │                      │
    │   cuenta1 ───────────────┐
    │                      │  │
    │   cuenta2 ───────────────┤
    │                      │  │
    └──────────────────────┘  │
                              │
                              ▼
             HEAP
    ┌──────────────────────┐
    │                      │
    │    OBJETO CUENTA     │
    │                      │
    │   titular = null     │
    │   saldo = 0.0        │
    │   numeroCuenta = 0   │
    │                      │
    └──────────────────────┘
```

Ambas variables contienen una referencia al mismo objeto.
Por lo tanto, si modificamos el objeto utilizando `cuenta1`, los cambios también serán visibles cuando accedamos a él mediante `cuenta2`.

#### Tema: Muchos objetos de una misma clase y sus respectivos espacios en memoria
Cuando creamos varios objetos de una misma clase, cada uno tendrá su propio espacio de memoria para almacenar sus atributos. Esto significa que, aunque todos los objetos se construyan a partir de la misma clase, sus datos son independientes.
![Múltiples objetos de una misma clase en Stack y Heap](imagenes/cuentasStackHeap.png)

#### Tema: El constructor por omision y su perdida
#### El constructor por omisión y su pérdida

En Java, cuando una clase no declara ningún constructor, el compilador proporciona automáticamente un **constructor por omisión (default)**, que permite crear objetos sin especificar valores iniciales.
Internamente, permite crear el objeto e inicializa todos sus atributos de instancia con los valores predeterminados correspondientes a sus tipos de datos (por ejemplo, 0 para tipos numéricos, false para boolean y null para referencias).

**Ejemplo:**

```java
public class Cuenta {
    String titular;
    double saldo;
}
```

Podemos crear un objeto así:

```java
Cuenta cuenta1 = new Cuenta();
```

**¿Qué sucede cuando declaramos un constructor?**

Si escribimos nuestro propio constructor, Java deja de proporcionar automáticamente el constructor por omisión.

```java
public class Cuenta {
    String titular;
    double saldo;

    public Cuenta(String titular, double saldo) {
        this.titular = titular;
        this.saldo = saldo;
    }
}
```

Ahora, esta instrucción ya no es válida:

```java
Cuenta cuenta1 = new Cuenta(); // Error
```

Debemos proporcionar los argumentos que solicita el constructor:

```java
Cuenta cuenta1 = new Cuenta("Ana", 1500.0);
```

**Importante:** Si necesitamos conservar la posibilidad de crear objetos sin argumentos, debemos declarar explícitamente un constructor sin parámetros:

```java
public Cuenta() {
}
```

#### Tema: Constructores por sustitución.
#### Diferentes constructores por sustitución

En Java, cuando una clase declara varios constructores, cada uno puede tener diferentes parámetros. Sin embargo, **declarar un constructor propio elimina la disponibilidad automática del constructor por omisión**.

Es decir, un constructor no sustituye físicamente a otro: lo que sucede es que, al declarar al menos un constructor, el compilador deja de generar el constructor sin parámetros.

**Ejemplo:**

```java
public class Cuenta {
    String titular;
    double saldo;

    public Cuenta(String titular) {
        this.titular = titular;
    }
}
```

En este caso, podemos crear objetos indicando el titular:

```java
Cuenta cuenta1 = new Cuenta("Ana");
```

Pero ya no podemos crear objetos sin argumentos:

```java
Cuenta cuenta2 = new Cuenta(); // Error
```

Si necesitamos ambas posibilidades, debemos declarar los dos constructores:

```java
public class Cuenta {
    String titular;
    double saldo;

    public Cuenta() {
    }

    public Cuenta(String t) {
        titular = t;
    }
}
```

Ahora podemos crear objetos de ambas formas:

```java
Cuenta cuenta1 = new Cuenta();
Cuenta cuenta2 = new Cuenta("Ana");
```

**Importante:** Los constructores no se sustituyen automáticamente entre sí. Cada constructor declarado está disponible según sus parámetros. El constructor por omisión generado por el compilador desaparece cuando declaramos cualquier constructor.


### Sesión 2. Ayudantía de Teoría
#### Tema: El método printf
- Sintaxis:  
> **System.out.printf("Cadena a formatear",argumentos);**  

Los *argumentos* son literales o variables, que van asociados con *especificadores de formato* incluidos en la *cadena a formatear* . Por ejemplo, en el código de la sesión anterior:
```java
    public void imprimeEstatura(){
        System.out.printf("Estatura: %.2f \n",estatura);
    }
```

- Se tiene el *especificador de formato* **%.2f**, que indica el formato que se le dará a la variable *estatura* (un *double* que será mostrado con dos decimales después del punto).  
- Sintaxis de los *especificadores de formato*:
> **%\<banderas>\<ancho>\<.precisión>[caracter de conversión]**  

En la expresión anterior, *banderas*, *ancho* y *.precisión* son opcionales.

- Banderas más comunes:

|Bandera|Función|
|--------|--------|
|    -    |    Justificar a la izquierda    |
|    +    |    Imprimir signo (- o +), para valores numéricos    |
|    0    |    Llenar el ancho con ceros a la izquierda, para valores numéricos    |
|    ,    |    Incluir las *comas de los miles* en valores numéricos    |
|    espacio (' ')    |    Imprimir el signo - en números negativos y un espacio previo en positivos, para valores numéricos.    |

- Caracteres de conversión más comunes:

|Caracter|Uso|
|--------|--------|
|    d    |    Enteros decimales (byte, short, int, long)    |
|    f    |    Números de punto flotante (float, double)    |
|    c    |    Caracter, C para pasar a mayúscula (char)    |
|    s    |    String, S para pasar la cadena completa a mayúsculas    |
|    n    |    Salto de línea (específico de la plataforma)    |
- Ejemplo: Implementar un método en la clase RegistroMedico para imprimir el nombre completo (nombre y apellidos) en mayúsculas, incluyendo el salto de línea.
- Solución:
```java
    public void imprimeNombreCompletoMayusculas(){
        System.out.printf("%S %S%n",nombre,apellidos);
    }
```
#### Tema: Constructores
- Ejemplo: constructor básico para la clase RegistroMedico.
```java
    public RegistroMedico(String n, String a, int e, int p, double es){
        nombre = n;
        apellidos = a;
        edad = e;
        peso = p;
        estatura = es;
    }
```
- En la clase PruebaRegistroMedico podemos ahora crear un nuevo objeto como:
```java
        RegistroMedico rm2 = new RegistroMedico("Arturo","Benavides Gama",21,80,1.75);
```
- Consideremos ahora un atributo adicional *IMC* (Índice de Masa Corporal) en nuestra clase RegistroMedico:
```java
    double IMC;
```
- Por definición se tiene que:  
$IMC = peso / estatura^2$  
- Se modifica el constructor para que inicialice el *IMC* adecuadamente:
```java
    public RegistroMedico(String n, String a, int e, int p, double es){
        nombre = n;
        apellidos = a;
        edad = e;
        peso = p;
        estatura = es;
        IMC = peso / (estatura*estatura);
    }
```
- Se observa que en la sentencia que calcula el *IMC* se está empleando un casting implícito.

### Sesión 2. Teoría
#### Tema: Metodos
# Métodos en Java

## 1. ¿Qué son los métodos?

Los métodos son bloques de código que realizan una tarea específica dentro de una clase. Permiten organizar el programa en operaciones independientes que pueden ejecutarse cuando son necesarias.

Por ejemplo, en una clase `Cuenta` podemos definir métodos para depositar dinero, retirar dinero o consultar el saldo.

```java
public class Cuenta {
    String titular;
    double saldo;
    int numeroCuenta;

    public void depositar(double cantidad) {
        saldo = saldo + cantidad;
    }
}
```

En este ejemplo, `depositar()` es un método que modifica el saldo de la cuenta.

## 2. Firma de un método

La firma de un método está formada por su **nombre y la lista de parámetros**, considerando su cantidad, tipo y orden.

Ejemplo:

```java
public void depositar(double cantidad) {
    saldo = saldo + cantidad;
}
```

La firma es:

```java
depositar(double)
```

La firma no incluye:
- El modificador de acceso (`public`, `private`, `protected`).
- El tipo de retorno (`void`).
- El nombre de los parámetros (`cantidad`).

## 3. Identificador único de un método

Dentro de una clase, la firma permite distinguir un método de otros métodos con el mismo nombre.

Por ejemplo:

```java
public void depositar(double cantidad) {
    saldo += cantidad;
}

public void retirar(double cantidad) {
    saldo -= cantidad;
}
```

Aunque ambos métodos reciben un parámetro de tipo `double`, tienen nombres diferentes y, por lo tanto, firmas diferentes.

**Importante:** Dos métodos de una misma clase no pueden tener exactamente la misma firma.

## 4. Parámetros y argumentos

Aunque suelen utilizarse como sinónimos, son conceptos diferentes:

- **Parámetros:** son las variables que se declaran en la definición del método y reciben los datos.
- **Argumentos:** son los valores concretos que se envían al método cuando se invoca.

Ejemplo:

```java
public void depositar(double cantidad) {
    saldo += cantidad;
}
```

En este caso, `cantidad` es un parámetro.

Cuando invocamos el método:

```java
cuenta1.depositar(500.0);
```

El valor `500.0` es el argumento que se envía al método.

## 5. Tipos de métodos

Podemos clasificar los métodos según su función dentro de una clase.

### a) Constructores

Son elementos especiales que permiten crear e inicializar objetos. Tienen el mismo nombre de la clase y no declaran un tipo de retorno.

```java
public Cuenta(String titular, double saldo) {
    this.titular = titular;
    this.saldo = saldo;
}
```

### b) Setters (métodos modificadores)

Permiten asignar o modificar los valores de los atributos de un objeto.

```java
public void setTitular(String titular) {
    this.titular = titular;
}
```

### c) Getters (métodos de consulta)

Permiten obtener y consultar el valor de los atributos de un objeto.

```java
public double getSaldo() {
    return saldo;
}
```

### d) Métodos de control

Realizan operaciones que modifican el estado del objeto o controlan su comportamiento.

Por ejemplo, en nuestra clase `Cuenta`:

```java
public void depositar(double cantidad) {
    saldo += cantidad;
}

public void retirar(double cantidad) {
    if (cantidad <= saldo) {
        saldo -= cantidad;
    }
}
```

### e) Métodos auxiliares

Son métodos que realizan tareas de apoyo para otros métodos. Ayudan a organizar el código y evitar repetir instrucciones.

Por ejemplo:

```java
private boolean tieneSaldoSuficiente(double cantidad) {
    return saldo >= cantidad;
}
```

Este método puede utilizarse dentro de `retirar()` para verificar si existe saldo suficiente.

**Nota:** Esta clasificación es funcional y didáctica. En Java, los constructores no son métodos propiamente dichos y las demás categorías no son tipos especiales definidos por el lenguaje.

## 6. Sobrecarga de métodos (Overloading)

La sobrecarga consiste en definir varios métodos con el mismo nombre, pero con diferentes firmas.

Las diferencias pueden estar en:
- La cantidad de parámetros.
- El tipo de los parámetros.
- El orden de los parámetros.

Ejemplo:

```java
public void depositar(double cantidad) {
    saldo += cantidad;
}

public void depositar(double cantidad, String concepto) {
    saldo += cantidad;
    System.out.println("Depósito por: " + concepto);
}
```

Ambos métodos se llaman `depositar`, pero tienen firmas diferentes:

```java
depositar(double)
depositar(double, String)
```

Podemos invocarlos de diferentes maneras:

```java
cuenta1.depositar(500.0);

cuenta1.depositar(1000.0, "Ahorro");
```

**Importante:** Cambiar únicamente el tipo de retorno o el nombre de los parámetros no genera una firma diferente.

## 7. Valor de retorno de un método

Un método puede devolver un resultado después de realizar una operación. Para ello, se especifica el tipo de dato que regresará y se utiliza la palabra reservada `return`.

Ejemplo:

```java
public double getSaldo() {
    return saldo;
}
```

En este caso:
- `double` indica el tipo de dato que devuelve el método.
- `return saldo` devuelve el valor del atributo `saldo`.

Podemos almacenar el resultado en una variable:

```java
double saldoActual = cuenta1.getSaldo();
```

### Métodos que no devuelven valores

Cuando un método realiza una operación, pero no necesita devolver un resultado, se utiliza la palabra reservada `void`.

Ejemplo:

```java
public void depositar(double cantidad) {
    saldo += cantidad;
}
```

Este método modifica el saldo, pero no devuelve ningún valor.

**Importante:** El tipo de retorno forma parte de la declaración del método, pero no de su firma.

### Sesión 1. Ayudantía de Teoría
#### Tema: El método printf
- **Ejemplo**: Definir un método en la clase RegistroMedico que imprima el nombre completo con el siguiente formato:  
<pre>
Nombre:               &lt;Nombre&gt;
Apellidos:         &lt;Apellidos&gt;
</pre>
donde se imprime el texto en un espacio de exactamente 30 caracteres de ancho.
- Primera aproximación (código en RegistroMedico):
```java
    public void imprimeNombreCompleto30Espacios(){
        System.out.printf("Nombre: %22s%n",nombre);
        System.out.printf("Apellidos: %19s%n",apellidos);
    }
```
- Sin embargo, con este código se presentará un problema con nombres o apellidos demasiado largos: se excederá el espacio de 30 caracteres (el ancho indicado es un mínimo). Solución: usar la precisión, que en *Strings* indica longitud máxima de impresión.
```java
    public void imprimeNombreCompleto30Espacios(){
        System.out.printf("Nombre: %22.22s%n",nombre);
        System.out.printf("Apellidos: %19.19s%n",apellidos);
    }
```
- Con este código se cortará la impresión cuando se haya alcanzado el máximo de caracteres, por lo que se asegura que el texto ocupará exactamente 30 caracteres.
#### Tema: Sobrecarga de constructores
- **Ejemplo**: Definir un constructor adicional en la clase RegistroMedico que reciba únicamente como parámetros el nombre y apellidos.
```java
    public RegistroMedico(String n, String a){
        nombre = n;
        apellidos = a;
    }
```
- Al generar un objeto (códgio en PruebaRegistroMedico):
```java
        RegistroMedico rm4 = new RegistroMedico("Pablo","Lara Guzman");
```
el resto de los atributos tendrán inicialmente sus valores por defecto (que es 0 en el caso de tipos primitivos numéricos).
- **Ejemplo**: Definir un constructor adicional en la clase RegistroMedico que reciba el mismo número de parámetros que el primer constructor definido, pero donde el peso recibido sea de tipo double.
```java
    public RegistroMedico(String n, String a, int e, double p, double es){
        nombre = n;
        apellidos = a;
        edad = e;
        peso = (int)p;
        estatura = es;
        IMC = peso / (estatura*estatura);
    }
```
-**Observación**: Al hacer el casting para pasar el peso a *int*, el valor se trunca. Para redondear al entero más cercano puede hacerse en su lugar:
```java
        peso = (int)(Math.round(p));
```
donde se usa el método *Math.round()*.
- Puede ahora generarse un objeto de tipo *RegistroMedico* enviando como parámetro un *double* para el peso (código en PruebaRegistroMedico):
```java
        RegistroMedico rm5 = new RegistroMedico("Laura","Altamira Quintanar",24,72.8,1.65);
```

### Sesión 2. Teoría

Métodos:
-**void** o
El tipo de retorno. La coincidencia de tipos: entre la firma y el valor de retorno.
- package
- import
- El api de java. Jdk.

## Semana 8
### Sesión 1. (No hubo clase)
### Sesión 2. Teoría

Análisis de robustez, para usar dentro de la generación de paquetes de un proyecto

Se tienen tres distintos estereotipos:
- Entidad
- Borde
- Control

Referencia: https://academicos.azc.uam.mx/jfg/diapositivas/adsi/Unidad_7.pdf

## Semana 9
### Sesión 1. Teoría
#### Tema. Relaciones entre clases
##### Relaciones uno a uno.
Ejemplo:
```java
clase Fecha{
    private int dia;
    private int mes;
    private int año;

    //constructores

    //setters

    //getters

    //imprime detalles
}
```

```java
// solo se resaltan las partes que tienen que ver
//con los cambios que requieren el haber agregado un atributo de tipo Fecha
clase Producto{
    // todos los atributos
    private Fecha fechaIngreso;

    //constructores
    public Producto( ..., Fecha f){
        fechaIngreso = f;
    }

    //setters
    public void setFechaIngreso( Fecha f ){
        fechaIngreso =  f;
    }

    //getters
    public Fecha getFechaIngreso(){
        return fechaIngreso;
    }

    //imprime detalles
    public void imprimeDetalles(){
        //todo el código que ya se tenía
        //...
        fechaIngreso.imprimeDetalles();
    }
}
```



