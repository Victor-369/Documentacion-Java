# Modelo de dominio anémico y modelo de dominio rico

> Versión de referencia: **Java 25 (LTS)** o superior. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25.
>
> Documentos relacionados: [Diseño guiado por el dominio (DDD)](<Diseno guiado por el dominio (DDD).md>) · [Modelo de dominio siempre válido](<Modelo de dominio siempre valido.md>) · [Tell, Don't Ask](<../07 - Diseno/Principios/Tell dont ask.md>) · [Herencia, encapsulación y polimorfismo](<../01 - Fundamentos del lenguaje/Herencia, encapsulacion y polimorfismo.md>)

## Índice

1. [Datos y comportamiento](#1-datos-y-comportamiento)
2. [¿Qué es la lógica de dominio?](#2-qué-es-la-lógica-de-dominio)
3. [Dos formas de organizar la lógica: guion de transacción y modelo de dominio](#3-dos-formas-de-organizar-la-lógica-guion-de-transacción-y-modelo-de-dominio)
4. [El modelo de dominio anémico](#4-el-modelo-de-dominio-anémico)
5. [El modelo de dominio rico](#5-el-modelo-de-dominio-rico)
6. [Comparación lado a lado](#6-comparación-lado-a-lado)
7. [¿Y qué hace entonces el servicio?](#7-y-qué-hace-entonces-el-servicio)
8. [Cómo pasar de un modelo anémico a uno rico](#8-cómo-pasar-de-un-modelo-anémico-a-uno-rico)
9. [Modelo rico con Spring Boot y JPA](#9-modelo-rico-con-spring-boot-y-jpa)
10. [¿Cuándo es aceptable un modelo anémico?](#10-cuándo-es-aceptable-un-modelo-anémico)
11. [Errores frecuentes](#11-errores-frecuentes)
12. [Ejercicios](#12-ejercicios)
13. [Glosario](#13-glosario)
14. [Referencias](#14-referencias)

---

## 1. Datos y comportamiento

En la programación orientada a objetos, un **objeto** reúne dos cosas:

- **Datos** (atributos): lo que el objeto *sabe*. Una cuenta bancaria sabe su saldo.
- **Comportamiento** (métodos): lo que el objeto *sabe hacer*. Una cuenta bancaria sabe ingresar y retirar dinero.

La gracia de juntar ambas cosas es que **el objeto se encarga de proteger sus propios datos**. Nadie puede dejar el saldo en negativo «por accidente», porque la única forma de cambiar el saldo es pedírselo a la cuenta, y la cuenta comprueba las reglas.

> **Analogía:** un cajero automático no te deja abrir la caja fuerte y coger billetes; le **pides** dinero y él decide si te lo da. Si cualquiera pudiera abrir la caja, las reglas («no sacar más de lo que tienes») dependerían de la buena voluntad de cada persona.

Este documento trata de una pregunta muy concreta: **¿dónde se colocan las reglas del negocio?** ¿Dentro de los objetos que representan el negocio, o fuera de ellos?

## 2. ¿Qué es la lógica de dominio?

Antes de decidir dónde va la lógica, hay que saber **qué** es lógica de dominio y qué no.

Vladimir Khorikov propone una prueba muy útil:

> **Un fragmento de código es lógica de dominio si toma decisiones que tienen significado para el negocio.**

Todo lo demás es **coordinación**: preparar los datos para que se tome la decisión, o llevar a cabo sus consecuencias (guardar en la base de datos, mostrar algo al usuario, llamar a otro sistema).

Fíjate en las palabras que suelen usarse como sinónimos: **lógica de dominio**, **lógica de negocio**, **reglas de negocio** y **conocimiento del dominio** describen lo mismo: el conocimiento del negocio expresado en código.

### Ejemplo: sacar dinero de un cajero

Un cliente quiere sacar 100 € de un cajero que cobra una comisión del 1 %. El proceso completo es:

| Paso | ¿Toma una decisión de negocio? | Tipo |
|---|---|---|
| Leer los datos del cajero desde la base de datos | No | Coordinación |
| **¿Hay suficiente dinero en el cajero?** | **Sí** | **Lógica de dominio** |
| **¿Cuánto se cobra con la comisión?** | **Sí** | **Lógica de dominio** |
| Cobrar la cantidad en la tarjeta (llamar al banco) | No: ejecuta la decisión | Coordinación |
| Guardar el nuevo estado del cajero | No | Coordinación |
| Avisar a la pantalla del resultado | No | Coordinación |

Solo dos de los seis pasos son lógica de dominio, pero son **los importantes**: si fallan, el negocio pierde dinero. La idea central de un buen diseño es que esas decisiones vivan **en el modelo de dominio** y que el resto del código solo las **orqueste**.

## 3. Dos formas de organizar la lógica: guion de transacción y modelo de dominio

Martin Fowler describe en *Patterns of Enterprise Application Architecture* dos formas principales de organizar la lógica de negocio:

| Patrón | Cómo funciona | Cuándo encaja |
|---|---|---|
| **Guion de transacción** (*Transaction Script*) | Cada operación es un procedimiento de principio a fin: lee datos, decide, calcula y guarda, todo en el mismo método. | Lógica sencilla, pocas reglas. |
| **Modelo de dominio** (*Domain Model*) | Una red de objetos que representan los conceptos del negocio; cada objeto contiene **los datos y las reglas** que le corresponden. | Lógica compleja, muchas reglas que se combinan y cambian. |

Fowler define el **modelo de dominio** como *un modelo de objetos del dominio que incorpora tanto el comportamiento como los datos*. La palabra clave es **ambos**.

El problema aparece cuando un proyecto **parece** usar un modelo de dominio (hay clases `Pedido`, `Cliente`, `Factura`…), pero en realidad esas clases solo tienen datos y toda la lógica está fuera. Eso es un **modelo anémico**.

## 4. El modelo de dominio anémico

### Qué es

En 2003, Martin Fowler bautizó como **modelo de dominio anémico** (*Anemic Domain Model*) a este antipatrón:

- A primera vista parece un modelo de dominio de verdad: hay objetos con los nombres del negocio y relaciones entre ellos.
- Pero esos objetos **casi no tienen comportamiento**: son bolsas de datos con *getters* y *setters*.
- Las reglas del negocio están en **clases de servicio** que leen los datos de los objetos, deciden y vuelven a escribirlos.

«Anémico» significa «sin fuerza, sin sangre»: los objetos existen, pero no hacen nada.

Fowler lo considera un antipatrón porque **va en contra de la idea básica de la orientación a objetos** (juntar datos y comportamiento) y porque se pagan todos los costes de tener un modelo de dominio (por ejemplo, convertirlo a tablas de la base de datos) **sin obtener ninguno de sus beneficios**. En la práctica es un guion de transacción disfrazado.

### Un ejemplo anémico

Una tienda tiene pedidos con estas reglas:

1. Solo se pueden añadir productos a un pedido en estado **borrador**.
2. Hay que pedir al menos una unidad de cada producto.
3. Un pedido vacío no se puede confirmar.
4. Un pedido enviado no se puede cancelar.

Así quedaría con un modelo anémico:

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

enum Estado { BORRADOR, CONFIRMADO, ENVIADO, CANCELADO }

// La "entidad": solo datos, con getters y setters para todo
class Pedido {
    private Estado estado = Estado.BORRADOR;
    private List<String> productos = new ArrayList<>();
    private BigDecimal total = BigDecimal.ZERO;

    Estado getEstado() { return estado; }
    void setEstado(Estado estado) { this.estado = estado; }
    List<String> getProductos() { return productos; }
    void setProductos(List<String> productos) { this.productos = productos; }
    BigDecimal getTotal() { return total; }
    void setTotal(BigDecimal total) { this.total = total; }
}

// El "servicio": aquí están todas las reglas
class PedidoService {

    void anadirProducto(Pedido pedido, String producto, int unidades, BigDecimal precio) {
        if (pedido.getEstado() != Estado.BORRADOR) {
            throw new IllegalStateException("Solo se modifican pedidos en borrador");
        }
        if (unidades <= 0) {
            throw new IllegalArgumentException("Hay que pedir al menos una unidad");
        }
        pedido.getProductos().add(producto);
        pedido.setTotal(pedido.getTotal().add(precio.multiply(BigDecimal.valueOf(unidades))));
    }

    void confirmar(Pedido pedido) {
        if (pedido.getProductos().isEmpty()) {
            throw new IllegalStateException("No se puede confirmar un pedido vacío");
        }
        pedido.setEstado(Estado.CONFIRMADO);
    }

    void cancelar(Pedido pedido) {
        if (pedido.getEstado() == Estado.ENVIADO) {
            throw new IllegalStateException("Un pedido enviado no se puede cancelar");
        }
        pedido.setEstado(Estado.CANCELADO);
    }
}

void main() {
    var servicio = new PedidoService();
    var pedido = new Pedido();
    servicio.anadirProducto(pedido, "Libro", 2, new BigDecimal("20.00"));
    servicio.confirmar(pedido);
    IO.println("Usando el servicio: " + pedido.getEstado() + ", total " + pedido.getTotal());

    // Pero nada impide saltarse las reglas desde cualquier otro sitio:
    pedido.getProductos().add("Regalo gratis");     // añadido a un pedido ya confirmado
    pedido.setTotal(new BigDecimal("-50"));          // total negativo
    pedido.setEstado(Estado.ENVIADO);
    pedido.setEstado(Estado.CANCELADO);              // cancelado después de enviado
    IO.println("Saltándose el servicio: " + pedido.getEstado() + ", total " + pedido.getTotal()
            + ", productos " + pedido.getProductos());
}
```

Salida:

```
Usando el servicio: CONFIRMADO, total 40.00
Saltándose el servicio: CANCELADO, total -50, productos [Libro, Regalo gratis]
```

### Por qué es un problema

El código funciona **si todo el mundo usa el servicio**. Pero:

- **Las reglas se pueden saltar.** Cualquier parte del programa puede llamar a `setEstado` o modificar la lista de productos. El pedido no se defiende.
- **Las reglas se duplican.** Si mañana hay un `ImportadorDePedidos` o un `PedidoAdminService`, lo más probable es que repitan (o olviden) alguna comprobación.
- **Es difícil saber qué reglas existen.** Para entender cómo funciona un pedido hay que buscar en todos los servicios que lo tocan.
- **El total puede no cuadrar.** El total se calcula fuera y se guarda aparte; si alguien añade un producto sin pasar por el servicio, el total ya no corresponde a los productos.
- **Se incumple el principio *Tell, Don't Ask*** («ordena, no preguntes»): el servicio **pregunta** al pedido por su estado y luego decide por él, en lugar de **ordenarle** que se confirme.

## 5. El modelo de dominio rico

### Qué es

En un **modelo de dominio rico**, cada objeto del negocio contiene **sus datos y las reglas que los protegen**. No expone *setters*: ofrece **operaciones con significado de negocio** (`anadir`, `confirmar`, `cancelar`, `enviar`) que comprueban las reglas antes de cambiar nada.

### El mismo ejemplo, rico

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;

enum Estado { BORRADOR, CONFIRMADO, ENVIADO, CANCELADO }

record Linea(String producto, int unidades, BigDecimal precioUnidad) {
    Linea {
        if (unidades <= 0) {
            throw new IllegalArgumentException("Hay que pedir al menos una unidad");
        }
    }

    BigDecimal importe() {
        return precioUnidad.multiply(BigDecimal.valueOf(unidades));
    }
}

class Pedido {
    private Estado estado = Estado.BORRADOR;
    private final List<Linea> lineas = new ArrayList<>();

    void anadir(String producto, int unidades, BigDecimal precioUnidad) {
        exigirEstado(Estado.BORRADOR, "Solo se modifican pedidos en borrador");
        lineas.add(new Linea(producto, unidades, precioUnidad));
    }

    void confirmar() {
        exigirEstado(Estado.BORRADOR, "Solo se confirman pedidos en borrador");
        if (lineas.isEmpty()) {
            throw new IllegalStateException("No se puede confirmar un pedido vacío");
        }
        estado = Estado.CONFIRMADO;
    }

    void enviar() {
        exigirEstado(Estado.CONFIRMADO, "Solo se envían pedidos confirmados");
        estado = Estado.ENVIADO;
    }

    void cancelar() {
        if (estado == Estado.ENVIADO) {
            throw new IllegalStateException("Un pedido enviado no se puede cancelar");
        }
        estado = Estado.CANCELADO;
    }

    // El total no se guarda aparte: se calcula siempre a partir de las líneas
    BigDecimal total() {
        return lineas.stream().map(Linea::importe).reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    Estado estado() {
        return estado;
    }

    // Se devuelve una copia que no se puede modificar
    List<Linea> lineas() {
        return List.copyOf(lineas);
    }

    private void exigirEstado(Estado esperado, String mensaje) {
        if (estado != esperado) {
            throw new IllegalStateException(mensaje);
        }
    }
}

void main() {
    var pedido = new Pedido();
    pedido.anadir("Libro", 2, new BigDecimal("20.00"));
    pedido.confirmar();
    IO.println(pedido.estado() + ", total " + pedido.total());

    intentar("Añadir tras confirmar", () -> pedido.anadir("Regalo gratis", 1, BigDecimal.ZERO));
    intentar("Modificar la lista desde fuera", () -> pedido.lineas().add(new Linea("Truco", 1, BigDecimal.ONE)));

    pedido.enviar();
    intentar("Cancelar tras enviar", pedido::cancelar);
    IO.println(pedido.estado() + ", total " + pedido.total());
}

void intentar(String accion, Runnable operacion) {
    try {
        operacion.run();
        IO.println(accion + ": permitido");
    } catch (IllegalStateException | IllegalArgumentException | UnsupportedOperationException e) {
        IO.println(accion + ": rechazado (" + e.getClass().getSimpleName() + ")");
    }
}
```

Salida:

```
CONFIRMADO, total 40.00
Añadir tras confirmar: rechazado (IllegalStateException)
Modificar la lista desde fuera: rechazado (UnsupportedOperationException)
Cancelar tras enviar: rechazado (IllegalStateException)
ENVIADO, total 40.00
```

Qué ha cambiado:

- **No hay *setters*.** El estado solo cambia a través de `confirmar`, `enviar` y `cancelar`, que comprueban las reglas.
- **Las reglas están en un único sitio**: la clase `Pedido`. Para saber cómo funciona un pedido, basta con leerla.
- **La lista no se puede manipular desde fuera**: `lineas()` devuelve una copia inmodificable (`List.copyOf`).
- **El total siempre cuadra**, porque se calcula a partir de las líneas en lugar de guardarse aparte.
- **Los nombres son del lenguaje del negocio**: `confirmar()` en lugar de `setEstado(CONFIRMADO)`.
- La regla «al menos una unidad» vive en `Linea`, el objeto al que pertenece de verdad.

## 6. Comparación lado a lado

| Aspecto | Modelo anémico | Modelo rico |
|---|---|---|
| Dónde están las reglas | En servicios, repartidas. | Dentro de los objetos del dominio. |
| Cómo se cambia el estado | Con *setters* desde cualquier sitio. | Con operaciones del negocio que comprueban las reglas. |
| ¿Se pueden saltar las reglas? | Sí, basta con no usar el servicio. | No: el objeto se protege a sí mismo. |
| Duplicación | Alta: cada servicio repite comprobaciones. | Baja: cada regla existe una vez. |
| Legibilidad | Hay que leer varios servicios para entender un concepto. | Una clase cuenta toda la historia del concepto. |
| Pruebas | Hay que preparar el servicio y sus dependencias. | Se prueba el objeto directamente, sin nada más. |
| Encaja con | Aplicaciones con poca lógica (CRUD). | Aplicaciones con reglas de negocio complejas. |
| Relación con la POO | Separa datos y comportamiento: estilo procedimental. | Junta datos y comportamiento: orientación a objetos. |

## 7. ¿Y qué hace entonces el servicio?

Un modelo rico **no elimina los servicios**; les cambia el papel. Fowler recuerda que la **capa de servicios** (o capa de aplicación) debe ser **delgada**: coordina el trabajo y delega las decisiones en los objetos del dominio.

```java
// Servicio de aplicación con un modelo rico: solo coordina
class ConfirmarPedido {

    private final Pedidos pedidos;            // repositorio
    private final Notificador notificador;    // envío de correos

    ConfirmarPedido(Pedidos pedidos, Notificador notificador) {
        this.pedidos = pedidos;
        this.notificador = notificador;
    }

    void ejecutar(PedidoId id) {
        Pedido pedido = pedidos.buscar(id);       // 1. obtener los datos   (coordinación)
        pedido.confirmar();                       // 2. DECIDIR             (dominio)
        pedidos.guardar(pedido);                  // 3. guardar el resultado (coordinación)
        notificador.pedidoConfirmado(pedido);     // 4. efectos externos     (coordinación)
    }
}
```

El servicio sigue existiendo, pero **no contiene ningún `if` de negocio**. Es exactamente el reparto del ejemplo del cajero: el dominio decide; el servicio orquesta.

| Responsabilidad | ¿Dónde va? |
|---|---|
| Reglas y decisiones del negocio | Entidades, objetos de valor y [servicios de dominio](<Servicios de dominio.md>). |
| Cargar y guardar datos | Servicio de aplicación + repositorio. |
| Transacciones | Servicio de aplicación. |
| Enviar correos, llamar a otros sistemas | Servicio de aplicación (a través de interfaces). |
| Convertir JSON, códigos HTTP | Controlador (capa web). |

## 8. Cómo pasar de un modelo anémico a uno rico

Si heredas un proyecto anémico, no hace falta reescribirlo entero. Se puede mejorar poco a poco:

1. **Escribe pruebas** del comportamiento actual del servicio, para detectar si algo se rompe ([TDD](<../08 - Testing/Test-Driven Development (TDD).md>) ayuda mucho aquí).
2. **Busca en el servicio los `if` que miran datos de un solo objeto**: «si el pedido está en borrador…», «si la lista está vacía…». Esas decisiones son del objeto.
3. **Mueve cada decisión a un método del objeto** con nombre de negocio (`pedido.confirmar()`), y haz que el servicio lo llame.
4. **Elimina los *setters* que ya no se usen.** Si un *setter* sigue haciendo falta, pregúntate qué operación de negocio representa y renómbralo (`setEstado(CANCELADO)` → `cancelar()`).
5. **Protege las colecciones**: devuelve copias inmodificables y ofrece métodos para añadir o quitar elementos.
6. **Convierte los datos sueltos en objetos de valor** (`BigDecimal precio` → `Dinero`, `String email` → `Email`) para que cada uno valide sus propias reglas.
7. **Repite** hasta que el servicio solo coordine.

## 9. Modelo rico con Spring Boot y JPA

Con JPA (Hibernate) es posible tener entidades ricas. Solo hay que respetar lo que JPA necesita sin abrir la puerta a todo el mundo:

```java
@Entity
@Table(name = "pedidos")
public class Pedido {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Enumerated(EnumType.STRING)
    private Estado estado = Estado.BORRADOR;

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "pedido_id")
    private List<LineaPedido> lineas = new ArrayList<>();

    // JPA necesita un constructor sin parámetros, pero no hace falta que sea público
    protected Pedido() {
    }

    public static Pedido nuevo() {
        return new Pedido();
    }

    public void confirmar() {
        if (lineas.isEmpty()) {
            throw new PedidoVacioException();
        }
        estado = Estado.CONFIRMADO;
    }

    // ... sin setters públicos: solo operaciones de negocio
}
```

Claves:

- **Constructor `protected`** sin parámetros: JPA lo usa, el resto del código no.
- **Sin *setters* públicos**: Hibernate puede leer y escribir los atributos directamente (acceso por campo, que es el que se usa cuando `@Id` está sobre el atributo).
- **Métodos de negocio** que comprueban las reglas.
- **Excepciones propias del dominio** (`PedidoVacioException`), que luego la capa web traduce a un código HTTP (ver [Gestión de errores](<../14 - Spring-Boot/APIs-REST/Gestion de errores.md>)).

Otra opción, más estricta, es separar el **modelo de dominio** (Java puro) del **modelo de persistencia** (clases JPA), como se hace en la [arquitectura hexagonal](<../15 - Arquitectura/Arquitectura hexagonal.md>). Es más trabajo, pero el dominio queda totalmente libre de anotaciones; lo explica [Aislamiento del modelo de dominio](<Aislamiento del modelo de dominio.md>).

> **Los DTO sí son bolsas de datos, y está bien.** Un [DTO](<../14 - Spring-Boot/APIs-REST/DTOs y validacion.md>) (`record PedidoResponse(...)`) solo transporta datos hacia fuera o hacia dentro de la API. No forma parte del modelo de dominio, así que no es «anémico»: simplemente no tiene que tomar decisiones.

## 10. ¿Cuándo es aceptable un modelo anémico?

El modelo rico tiene sentido cuando **hay reglas que proteger**. Hay casos en los que un modelo anémico (o directamente un guion de transacción) es razonable:

- **Aplicaciones CRUD** que solo guardan y muestran datos, sin apenas reglas.
- **Prototipos** o herramientas internas de vida corta.
- **Informes y consultas**: leer datos para mostrarlos no necesita lógica de dominio.
- **Datos que solo se transportan**: DTO, mensajes, respuestas de una API.

> La pregunta clave no es «¿anémico o rico?», sino «**¿hay decisiones de negocio?**». Si las hay, deben vivir en el modelo.

## 11. Errores frecuentes

- **Generar *getters* y *setters* para todo de forma automática.** Es el camino más rápido hacia un modelo anémico. Añade solo los que tengan sentido.
- **Llamar «modelo de dominio» a las clases de la base de datos.** Que una clase tenga `@Entity` no la convierte en un modelo de dominio rico.
- **Servicios «dios».** Un `PedidoService` de 2000 líneas con todas las reglas de pedidos, clientes y pagos.
- **Pasarse al otro extremo.** Meter en la entidad cosas que no le corresponden: guardar en la base de datos, enviar correos o llamar a una API. Eso no es «rico», es **acoplado** (ver [Aislamiento del modelo de dominio](<Aislamiento del modelo de dominio.md>)).
- **Devolver la lista interna** en un método de consulta, lo que permite modificarla desde fuera.
- **Guardar valores calculados aparte** (como el total) que pueden dejar de cuadrar con los datos de los que salen.

## 12. Ejercicios

### Ejercicio 1: detectar la lógica de dominio

En este proceso de reserva de un hotel, ¿qué pasos son lógica de dominio y cuáles coordinación?

1. Leer la habitación de la base de datos.
2. Comprobar si la habitación está libre en esas fechas.
3. Calcular el precio aplicando la tarifa de temporada alta.
4. Cobrar con la pasarela de pago.
5. Guardar la reserva.
6. Enviar un correo de confirmación.

<details>
<summary>Solución</summary>

Lógica de dominio: **2** (decide si se puede reservar) y **3** (decide cuánto cuesta). El resto (1, 4, 5 y 6) es coordinación: obtener datos o ejecutar las consecuencias de las decisiones.

</details>

### Ejercicio 2: enriquecer una cuenta bancaria

Esta clase es anémica. Conviértela en un modelo rico con las reglas: no se pueden ingresar ni retirar cantidades negativas o cero, y no se puede retirar más del saldo disponible.

```java
class Cuenta {
    private BigDecimal saldo = BigDecimal.ZERO;
    BigDecimal getSaldo() { return saldo; }
    void setSaldo(BigDecimal saldo) { this.saldo = saldo; }
}
```

<details>
<summary>Solución</summary>

```java
import java.math.BigDecimal;

class Cuenta {
    private BigDecimal saldo = BigDecimal.ZERO;

    void ingresar(BigDecimal cantidad) {
        exigirPositiva(cantidad);
        saldo = saldo.add(cantidad);
    }

    void retirar(BigDecimal cantidad) {
        exigirPositiva(cantidad);
        if (cantidad.compareTo(saldo) > 0) {
            throw new IllegalStateException("Saldo insuficiente");
        }
        saldo = saldo.subtract(cantidad);
    }

    BigDecimal saldo() {
        return saldo;
    }

    private static void exigirPositiva(BigDecimal cantidad) {
        if (cantidad.signum() <= 0) {
            throw new IllegalArgumentException("La cantidad debe ser positiva");
        }
    }
}

void main() {
    var cuenta = new Cuenta();
    cuenta.ingresar(new BigDecimal("100"));
    cuenta.retirar(new BigDecimal("30"));
    IO.println("Saldo: " + cuenta.saldo());
    try {
        cuenta.retirar(new BigDecimal("500"));
    } catch (IllegalStateException e) {
        IO.println("Error: " + e.getMessage());
    }
}
```

Salida:

```
Saldo: 70
Error: Saldo insuficiente
```

Ya no existe `setSaldo`: el saldo solo cambia con `ingresar` y `retirar`, que comprueban las reglas.

</details>

## 13. Glosario

| Término | Significado |
|---|---|
| **Lógica de dominio** | Código que toma decisiones con significado para el negocio. Sinónimos: lógica de negocio, reglas de negocio. |
| **Coordinación (orquestación)** | Código que prepara los datos para una decisión o ejecuta sus consecuencias (guardar, enviar, mostrar). |
| **Guion de transacción** | Forma de organizar la lógica en procedimientos que hacen todo de principio a fin. |
| **Modelo de dominio** | Red de objetos que representan el negocio y contienen sus datos y sus reglas. |
| **Modelo anémico** | Modelo cuyos objetos solo tienen datos; las reglas están fuera, en servicios. |
| **Modelo rico** | Modelo cuyos objetos contienen datos y reglas, y se protegen a sí mismos. |
| ***Getter* / *setter*** | Métodos para leer (`getX`) o cambiar (`setX`) un atributo directamente. |
| **Servicio de aplicación** | Clase que coordina un caso de uso: carga datos, llama al dominio, guarda y avisa. |
| **Encapsulación** | Ocultar los datos de un objeto para que solo se puedan cambiar a través de sus métodos. |

## 14. Referencias

- Martin Fowler — Anemic Domain Model: <https://martinfowler.com/bliki/AnemicDomainModel.html>
- Martin Fowler — Domain Model (catálogo de *Patterns of Enterprise Application Architecture*): <https://martinfowler.com/eaaCatalog/domainModel.html>
- Martin Fowler — Transaction Script: <https://martinfowler.com/eaaCatalog/transactionScript.html>
- Vladimir Khorikov — What is domain logic?: <https://enterprisecraftsmanship.com/posts/what-is-domain-logic/>
- Baeldung — Anemic vs. Rich Domain Objects: <https://www.baeldung.com/java-anemic-vs-rich-domain-objects>
