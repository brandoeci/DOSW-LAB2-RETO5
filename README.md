# DOSW-LAB2-RETO5
RETO5 ESCUELAING
# DOSW_Lab2_challenge5
reto 5 del segundo laboratorio de DOSW
# RETO #5: El Café Personalizado

## Descripción del Problema
La Cafetería Creativa permite a los clientes personalizar su café agregando toppings, salsas y complementos. Cada topping tiene un precio adicional y puede combinarse con otros. El sistema debe permitir agregar nuevos toppings sin modificar la clase base del café.

---

## Patrón de Diseño

**Categoría:** Patron Estructural 

**Patrón Utilizado:** Decorator ya que las combinaciones de toppings son muchas entonces deben ser manejadas dinamicamente 

---

## Justificación

Se eligió el patrón Decorator porque:

1. **Extensibilidad dinámica:** Permite agregar funcionalidades (toppings) a objetos (café) en tiempo de ejecución sin modificar su estructura base.

2. **Evita explosión de clases:** Sin Decorator, necesitaríamos crear una clase por cada combinación posible de toppings (CafeConLeche, CafeConLecheYChocolate, etc.), lo cual es inmanejable.

3. **Open/Closed Principle:** El sistema está abierto a extensión (agregar nuevos toppings) pero cerrado a modificación (no tocamos la clase Cafesimple).

4. **Composición sobre herencia:** Usamos composición para combinar comportamientos en lugar de crear jerarquías de herencia complejas.

5. **Flexibilidad:** Los clientes pueden agregar cualquier combinación de toppings en cualquier orden.

---

## Cómo Lo Aplico

### Estructura de Clases
<img width="1044" height="691" alt="image" src="https://github.com/user-attachments/assets/b5bf7aa1-a950-4ca4-8c01-fd10302d2d4d" />


#### 1. Componente Base (Interfaz)
```java
public interface Cafe {
    String descripcion();
    double obtenerPrecio();
}
```

#### 2. Componente Concreto
```java
public class Cafesimple implements Cafe {
    // Implementa el café base sin decoraciones
}
```

#### 3. Decorador Abstracto
```java
public abstract class Cafepersonalizado implements Cafe {
    protected Cafe cafeDecorado;
    // Mantiene referencia al café que está decorando
}
```

#### 4. Decoradores Concretos
```java
public class CafeConLeche extends Cafepersonalizado { }
public class CafeLate extends Cafepersonalizado { }
public class CafeConCaramelo extends Cafepersonalizado { }
public class CafeConCremaBatida extends Cafepersonalizado { }
public class CafeConMenta extends Cafepersonalizado { }
```

### Diagrama UML
<img width="1140" height="689" alt="image" src="https://github.com/user-attachments/assets/68bf5390-f5b6-4b4a-9029-170fad2f3c74" />


### Flujo de Ejecución

1. El usuario crea un café base
2. Selecciona los toppings deseados
3. Cada topping "envuelve" el café anterior
4. Al calcular precio/descripción, se recorre la cadena de decoradores
5. Cada decorador suma su precio y agrega su descripción

### Ejemplo de Uso
```java
Cafe miCafe = new Cafesimple();
miCafe = new CafeConLeche(miCafe);
miCafe = new CafeLate(miCafe);
miCafe = new CafeConCaramelo(miCafe);

System.out.println(miCafe.descripcion());
// Output: "Café base + Leche + Caramelo"

System.out.println(miCafe.obtenerPrecio());
// Output: 5700
```

---

## Principios SOLID Aplicados

### S - Single Responsibility Principle
- **Cafesimple:** Solo maneja el café base
- **Cada Decorador:** Solo maneja su topping específico
- **No mezclamos responsabilidades**

### O - Open/Closed Principle
- **Abierto a extensión:** Puedo agregar nuevos toppings creando nuevas clases decoradoras
- **Cerrado a modificación:** No necesito modificar Cafesimple ni otros decoradores existentes

### L - Liskov Substitution Principle
- Cualquier objeto que implemente `Cafe` puede ser sustituido por otro sin romper la funcionalidad
- Un `Cafesimple` puede ser reemplazado por un `CafeConLeche` transparentemente

### I - Interface Segregation Principle
- La interfaz `Cafe` solo contiene métodos relevantes (descripcion, obtenerPrecio)
- No forzamos a implementar métodos innecesarios

### D - Dependency Inversion Principle
- Los decoradores dependen de la abstracción `Cafe`, no de implementaciones concretas
- Esto permite máxima flexibilidad y bajo acoplamiento

---

## Polimorfismo

El polimorfismo se aplica en varios niveles:

1. **Interfaz Cafe:** Tanto `Cafesimple` como todos los decoradores implementan la misma interfaz
2. **Tratamiento uniforme:** El código cliente trata todos los cafés (decorados o no) de la misma forma
3. **Método polimórfico:** `obtenerPrecio()` y `descripcion()` se comportan diferente según el decorador
```java
List<Cafe> cafes = Arrays.asList(
    new Cafesimple(),
    new CafeConLeche(new Cafesimple()),
    new CafeLate(new CafeConLeche(new Cafesimple()))
);

// Todos responden al mismo mensaje polimórficamente
cafes.forEach(cafe -> System.out.println(cafe.obtenerPrecio()));
```

---

## Encapsulamiento

- **Atributos privados:** Todos los atributos son privados (precio, descripción)
- **Acceso mediante getters:** Solo se expone lo necesario mediante métodos públicos
- **Composición protegida:** La variable `cafeDecorado` está `protected` para que solo los decoradores hijos la accedan
- **Inmutabilidad:** El precio de cada topping es `final` y no puede cambiar después de la creación

---

## Uso de Streams
```java
// Calcular total de múltiples cafés
List<Cafe> pedido = Arrays.asList(cafe1, cafe2, cafe3);

double total = pedido.stream()
    .mapToDouble(Cafe::obtenerPrecio)
    .sum();

// Filtrar cafés con precio mayor a 5000
List<Cafe> cafesCaros = pedido.stream()
    .filter(cafe -> cafe.obtenerPrecio() > 5000)
    .collect(Collectors.toList());

// Obtener todas las descripciones
List<String> descripciones = pedido.stream()
    .map(Cafe::descripcion)
    .collect(Collectors.toList());
```

---

## Instrucciones de Ejecución

1. Compilar el proyecto con Maven:
```bash
   mvn clean compile
```

2. Ejecutar desde la clase principal:
```bash
   java -cp target/classes com.hackathon.Application
```

3. O desde el método específico:
```java
   Reto5CafePersonalizado.ejecutar();
```

---

## Autor
Hildebrando Peña
