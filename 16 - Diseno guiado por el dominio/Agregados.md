# Agregados

> Versión de referencia: **Java 25 (LTS)** o superior. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25.
>
> Documentos relacionados: [Entidades y objetos de valor](<Entidades y objetos de valor.md>) · [Modelo de dominio siempre válido](<Modelo de dominio siempre valido.md>) · [Eventos de dominio](<Eventos de dominio.md>) · [Spring Data](<../14 - Spring-Boot/Persistencia/Spring data.md>)

## Índice

1. [El problema: reglas que afectan a varios objetos](#1-el-problema-reglas-que-afectan-a-varios-objetos)
2. [¿Qué es un agregado?](#2-qué-es-un-agregado)
3. [La raíz del agregado](#3-la-raíz-del-agregado)
4. [Ejemplo completo: el pedido y sus líneas](#4-ejemplo-completo-el-pedido-y-sus-líneas)
5. [Las cuatro reglas para diseñar agregados](#5-las-cuatro-reglas-para-diseñar-agregados)
6. [Referencias entre agregados: solo por identificador](#6-referencias-entre-agregados-solo-por-identificador)
7. [Repositorios: uno por agregado](#7-repositorios-uno-por-agregado)
8. [Agregados y transacciones](#8-agregados-y-transacciones)
9. [Agregados con Spring Boot](#9-agregados-con-spring-boot)
10. [¿Cómo de grande debe ser un agregado?](#10-cómo-de-grande-debe-ser-un-agregado)
11. [Errores frecuentes](#11-errores-frecuentes)
12. [Ejercicios](#12-ejercicios)
13. [Glosario](#13-glosario)
14. [Referencias](#14-referencias)

---

## 1. El problema: reglas que afectan a varios objetos

Algunas reglas de negocio no se pueden comprobar mirando **un solo objeto**. Por ejemplo, en una tienda:

- «Un pedido no puede tener más de **10 líneas**».
- «El importe total de un pedido no puede superar los **5000 €**».
- «No puede haber **dos líneas del mismo producto**: se suman las unidades».

Estas reglas afectan al pedido **y a todas sus líneas a la vez**. Si cualquier parte del programa pudiera añadir, quitar o cambiar líneas directamente, nadie garantizaría que se cumplen.

> **Analogía:** un coche. Puedes conducirlo, repostarlo o llevarlo al taller, pero siempre tratas con **el coche** como un todo. No vas por la calle cambiando la presión de una rueda de un coche ajeno ni sustituyendo piezas sueltas sin que el coche «se entere». El coche es una unidad, y sus piezas solo tienen sentido como parte de él.

## 2. ¿Qué es un agregado?

Martin Fowler lo define así:

> Un **agregado** DDD es un grupo de objetos del dominio que se puede tratar como **una sola unidad**.

El ejemplo clásico es un **pedido con sus líneas**: son objetos separados, pero es útil tratar el pedido (con sus líneas) como un único agregado.

Características:

- Tiene una **frontera** clara: se sabe qué objetos están dentro y cuáles fuera.
- Tiene **un único punto de entrada**, la **raíz del agregado** (*aggregate root*).
- Se **carga y se guarda entero**: es la unidad de persistencia.
- Sus **reglas internas se cumplen siempre** al terminar cada operación.
- Es un **concepto del negocio** (un pedido, una visita a una clínica, una lista de reproducción), no una estructura técnica como una lista o un mapa. Un agregado suele contener varias colecciones y otros datos.

> ⚠️ **No confundir** con la «agregación» de UML (un tipo de flecha en los diagramas de clases) ni con la «agregación» de MongoDB (un sistema de consultas). Son conceptos distintos que comparten nombre.

## 3. La raíz del agregado

Cada agregado tiene **una entidad principal**, la **raíz**, que es la única puerta de entrada:

```
                    ┌──────────── Agregado «Pedido» ────────────┐
                    │                                           │
   Resto del   ───▶ │   Pedido  (RAÍZ)                          │
   programa         │     · id, estado, clienteId               │
                    │     · anadir(), quitar(), confirmar()     │
                    │        │                                  │
                    │        ├── LineaPedido                    │
                    │        ├── LineaPedido                    │
                    │        └── DireccionDeEnvio (valor)       │
                    └───────────────────────────────────────────┘

   ✔ pedido.anadir(producto, 2)         ✘ linea.cambiarUnidades(50)
```

Reglas de la raíz:

1. **Desde fuera solo se guardan referencias a la raíz**, nunca a los objetos internos. Fowler insiste en que así se asegura la **integridad del agregado en su conjunto**.
2. **Todos los cambios pasan por la raíz**: para cambiar una línea, se le pide al pedido.
3. **La raíz comprueba todas las reglas** del agregado antes de aceptar un cambio.
4. Los objetos internos se pueden **mostrar** (para consultarlos), pero de forma que no se puedan modificar desde fuera.

## 4. Ejemplo completo: el pedido y sus líneas

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

// ---------- Identificadores (objetos de valor) ----------

record PedidoId(UUID valor) {
    static PedidoId nuevo() { return new PedidoId(UUID.randomUUID()); }
}

record ClienteId(String valor) {}

record ProductoId(String valor) {}

// ---------- Objeto de valor ----------

record Dinero(BigDecimal cantidad) {
    static final Dinero CERO = new Dinero(BigDecimal.ZERO);

    Dinero {
        if (cantidad.signum() < 0) throw new IllegalArgumentException("Dinero negativo");
    }

    static Dinero euros(String cantidad) { return new Dinero(new BigDecimal(cantidad)); }
    Dinero sumar(Dinero otro) { return new Dinero(cantidad.add(otro.cantidad)); }
    Dinero por(int unidades) { return new Dinero(cantidad.multiply(BigDecimal.valueOf(unidades))); }
    boolean superaA(Dinero otro) { return cantidad.compareTo(otro.cantidad) > 0; }

    @Override
    public String toString() { return cantidad + " €"; }
}

// ---------- Entidad interna del agregado ----------
// No es pública fuera del agregado y sus cambios solo los hace la raíz.

final class LineaPedido {
    private final ProductoId producto;
    private final Dinero precioUnidad;
    private int unidades;

    LineaPedido(ProductoId producto, Dinero precioUnidad, int unidades) {
        this.producto = producto;
        this.precioUnidad = precioUnidad;
        this.unidades = unidades;
    }

    void sumarUnidades(int mas) { unidades += mas; }
    Dinero importe() { return precioUnidad.por(unidades); }
    ProductoId producto() { return producto; }
    int unidades() { return unidades; }
}

// Vista de solo lectura de una línea, para quien consulte el pedido desde fuera
record VistaLinea(String producto, int unidades, Dinero importe) {}

// ---------- Raíz del agregado ----------

final class Pedido {
    static final int MAX_LINEAS = 10;
    static final Dinero MAX_TOTAL = Dinero.euros("5000");

    private final PedidoId id;
    private final ClienteId cliente;          // otro agregado: solo su identificador
    private final List<LineaPedido> lineas = new ArrayList<>();
    private boolean confirmado;

    Pedido(ClienteId cliente) {
        this.id = PedidoId.nuevo();           // el pedido nace con su identidad
        this.cliente = cliente;
    }

    void anadir(ProductoId producto, Dinero precioUnidad, int unidades) {
        if (confirmado) throw new IllegalStateException("El pedido ya está confirmado");
        if (unidades <= 0) throw new IllegalArgumentException("Al menos una unidad");

        // Regla: el total no puede superar el máximo
        var nuevoTotal = total().sumar(precioUnidad.por(unidades));
        if (nuevoTotal.superaA(MAX_TOTAL)) {
            throw new IllegalStateException("El pedido superaría " + MAX_TOTAL);
        }

        // Regla: no hay dos líneas del mismo producto
        for (var linea : lineas) {
            if (linea.producto().equals(producto)) {
                linea.sumarUnidades(unidades);
                return;
            }
        }

        // Regla: como mucho 10 líneas
        if (lineas.size() == MAX_LINEAS) {
            throw new IllegalStateException("Un pedido admite como mucho " + MAX_LINEAS + " líneas");
        }
        lineas.add(new LineaPedido(producto, precioUnidad, unidades));
    }

    void confirmar() {
        if (lineas.isEmpty()) throw new IllegalStateException("Pedido vacío");
        confirmado = true;
    }

    Dinero total() {
        return lineas.stream().map(LineaPedido::importe).reduce(Dinero.CERO, Dinero::sumar);
    }

    List<VistaLinea> lineas() {
        return lineas.stream()
                .map(l -> new VistaLinea(l.producto().valor(), l.unidades(), l.importe()))
                .toList();   // lista nueva e inmodificable
    }

    PedidoId id() { return id; }
    ClienteId cliente() { return cliente; }
}

// ---------- Programa ----------

void main() {
    var pedido = new Pedido(new ClienteId("C-42"));
    var teclado = new ProductoId("TECLADO");
    var raton = new ProductoId("RATON");

    pedido.anadir(teclado, Dinero.euros("59.90"), 1);
    pedido.anadir(raton, Dinero.euros("15.00"), 2);
    pedido.anadir(teclado, Dinero.euros("59.90"), 1);    // se suma a la línea existente

    pedido.lineas().forEach(l -> IO.println(l.producto() + " x" + l.unidades() + " = " + l.importe()));
    IO.println("Total: " + pedido.total());

    try {
        pedido.anadir(new ProductoId("PORTATIL"), Dinero.euros("4999.00"), 1);
    } catch (IllegalStateException e) {
        IO.println("Rechazado: " + e.getMessage());
    }

    pedido.confirmar();
    try {
        pedido.anadir(raton, Dinero.euros("15.00"), 1);
    } catch (IllegalStateException e) {
        IO.println("Rechazado: " + e.getMessage());
    }
}
```

Salida:

```
TECLADO x2 = 119.80 €
RATON x2 = 30.00 €
Total: 149.80 €
Rechazado: El pedido superaría 5000 €
Rechazado: El pedido ya está confirmado
```

Lo importante:

- **Nadie fuera del pedido puede tocar una `LineaPedido`**: solo recibe `VistaLinea`, que es un `record` de solo lectura.
- **Todas las reglas que implican varias líneas** (máximo de líneas, total máximo, sin productos repetidos) se comprueban en la raíz, que es la única que ve todas las líneas a la vez.
- El pedido guarda al cliente como `ClienteId`, **no como un objeto `Cliente`**. El cliente es otro agregado (se explica en el apartado 6).

> En un proyecto real con paquetes, `Pedido` y `LineaPedido` estarían en el mismo paquete y `LineaPedido` (y su constructor) **no serían públicos**, de modo que el compilador impediría usarlos desde fuera.

## 5. Las cuatro reglas para diseñar agregados

Vaughn Vernon, en su serie de artículos *Effective Aggregate Design*, propone cuatro reglas que hoy se consideran la referencia:

### Regla 1: modela las invariantes reales dentro de la frontera

Un agregado existe para proteger **reglas que deben cumplirse siempre y de inmediato** («el total no supera 5000 €»). La pregunta para decidir qué va dentro es: **¿qué datos tienen que ser coherentes entre sí al terminar cada operación?** Esos van juntos. Lo que no comparte ninguna regla, va en otro agregado.

### Regla 2: diseña agregados pequeños

Cuanto más grande es un agregado:

- Más datos hay que cargar de la base de datos cada vez.
- Más probable es que **dos personas lo modifiquen a la vez** y una de las dos reciba un error de concurrencia.
- Más difícil es de entender.

Lo habitual es que un agregado sea **una entidad raíz con algunos objetos de valor**, y solo a veces alguna entidad interna.

### Regla 3: referencia a otros agregados solo por su identificador

El pedido guarda `ClienteId`, no `Cliente`. Así:

- No se carga el cliente cada vez que se carga un pedido.
- Es imposible modificar el cliente «de rebote» a través del pedido.
- Cada agregado se puede guardar incluso en bases de datos distintas.

### Regla 4: entre agregados, coherencia eventual

Si una operación afecta a **varios agregados** (confirmar un pedido y reservar stock en el almacén), no se cambian todos en la misma transacción. Se cambia **uno**, y los demás se actualizan **poco después** reaccionando a un [evento de dominio](<Eventos de dominio.md>) («pedido confirmado»). A esto se le llama **coherencia eventual**: durante un instante los datos no cuadran del todo, pero acaban cuadrando.

```
 Transacción 1                           Transacción 2 (poco después)
 ┌───────────────────────┐  evento       ┌────────────────────────────┐
 │ Pedido.confirmar()    │ ───────────▶  │ Stock.reservar(productos)  │
 │ → PedidoConfirmado    │               │                            │
 └───────────────────────┘               └────────────────────────────┘
```

## 6. Referencias entre agregados: solo por identificador

```java
// ✘ Mal: el pedido contiene el cliente entero
class Pedido {
    private Cliente cliente;          // al cargar el pedido se carga también el cliente...
}
pedido.getCliente().cambiarEmail(...);  // ...y se puede modificar desde aquí

// ✔ Bien: el pedido solo sabe QUIÉN es el cliente
class Pedido {
    private ClienteId cliente;
}
```

Si un caso de uso necesita datos de ambos (por ejemplo, para mostrar el nombre del cliente junto al pedido), el **servicio de aplicación** carga cada agregado desde su repositorio, o se hace una **consulta de lectura** específica que devuelve un DTO.

## 7. Repositorios: uno por agregado

Un **repositorio** es el objeto que permite **guardar y recuperar agregados** como si estuvieran en una colección en memoria. En DDD:

- Hay **un repositorio por agregado**, y trabaja **con la raíz**: `Pedidos`, sí; `LineasPedido`, no.
- Guarda y carga **el agregado completo**.
- Su interfaz se define **en el dominio**, con el lenguaje del negocio. Su implementación (JPA, MongoDB…) está en la infraestructura.

```java
// En el dominio: qué se necesita, sin decir cómo
public interface Pedidos {
    Optional<Pedido> buscar(PedidoId id);
    void guardar(Pedido pedido);
    List<Pedido> pendientesDeEnvioDe(ClienteId cliente);
}
```

La implementación con Spring Data se explica en [Arquitectura hexagonal](<../15 - Arquitectura/Arquitectura hexagonal.md>), donde esta interfaz es un **puerto de salida**.

## 8. Agregados y transacciones

Fowler lo resume en una frase:

> **Las transacciones no deberían cruzar las fronteras de los agregados.**

Es decir: **una transacción, un agregado**. Al terminar cada transacción, las reglas del agregado se cumplen.

¿Qué pasa si dos personas modifican el mismo pedido a la vez? Para evitar que una pise los cambios de la otra, se usa el **bloqueo optimista**: el agregado lleva un número de versión, y al guardar se comprueba que nadie lo ha cambiado mientras tanto. En JPA se consigue con `@Version` (ver [Spring Data JPA](<../14 - Spring-Boot/Persistencia/Spring data jpa.md>)). Por eso conviene que los agregados sean pequeños: cuanto más grande, más conflictos.

## 9. Agregados con Spring Boot

### Con JPA

La raíz es una `@Entity`; las entidades internas, también, pero con `cascade` y `orphanRemoval` para que se guarden y borren **siempre junto con la raíz**. Los objetos de valor, como `@Embeddable`:

```java
@Entity
public class Pedido {

    @Id
    private UUID id;

    @Version
    private long version;                    // bloqueo optimista

    private String clienteId;                // otro agregado: solo el id

    @OneToMany(cascade = CascadeType.ALL, orphanRemoval = true)
    @JoinColumn(name = "pedido_id")
    private List<LineaPedido> lineas = new ArrayList<>();

    @Embedded
    private DireccionDeEnvio direccion;      // objeto de valor

    protected Pedido() { }                   // para JPA

    public void anadir(...) { ... }          // las reglas, en la raíz
}

// Repositorio SOLO para la raíz
public interface PedidoRepository extends JpaRepository<Pedido, UUID> { }
```

### Con MongoDB

MongoDB encaja de forma natural con los agregados: **un agregado = un documento**. Las líneas y los objetos de valor se guardan como subdocumentos, y la escritura de un documento es atómica. Ver [Spring Data MongoDB](<../14 - Spring-Boot/Persistencia/Spring data mongodb.md>) y [MongoDB: modelado de datos](<../10 - Bases de datos/NoSQL/MongoDB - modelado de datos y diseno.md>).

```json
{
  "_id": "3f2a…",
  "clienteId": "C-42",
  "estado": "CONFIRMADO",
  "lineas": [
    { "producto": "TECLADO", "unidades": 2, "precioUnidad": 59.90 },
    { "producto": "RATON",   "unidades": 2, "precioUnidad": 15.00 }
  ]
}
```

### Spring Data JDBC

**Spring Data JDBC** está diseñado expresamente alrededor de la idea de agregado: cada repositorio trabaja con una raíz, carga el agregado entero y, al guardar, guarda también todo lo que contiene. Es una alternativa más sencilla que JPA cuando se sigue DDD.

### Eventos desde la raíz

Spring Data ofrece la clase `AbstractAggregateRoot`, que permite a la raíz **registrar eventos de dominio** que se publican automáticamente al guardarla con el repositorio. Se explica en [Eventos de dominio](<Eventos de dominio.md>).

## 10. ¿Cómo de grande debe ser un agregado?

Preguntas para decidir:

| Pregunta | Si la respuesta es «sí»… |
|---|---|
| ¿Hay una regla que deba cumplirse **inmediatamente** entre estos objetos? | Probablemente van en el mismo agregado. |
| ¿Tiene sentido que uno exista **sin el otro**? | Probablemente son agregados distintos. |
| ¿Los modifican **personas distintas** a la vez con frecuencia? | Sepáralos para evitar conflictos. |
| ¿Basta con que estén coherentes **«en unos segundos»**? | Agregados distintos, unidos por eventos. |
| ¿La colección interna puede crecer **sin límite** (miles de elementos)? | No la metas en el agregado: modela cada elemento como su propio agregado. |

Ejemplo: ¿los **comentarios** de un producto van dentro del agregado `Producto`? No: pueden ser miles, cada uno lo escribe una persona distinta y no hay ninguna regla que deba cumplirse al instante entre el producto y sus comentarios. Cada `Comentario` es su propio agregado, con un `ProductoId`.

## 11. Errores frecuentes

- **Agregados gigantes**: `Cliente` con todos sus pedidos, facturas y direcciones dentro. Cargar un cliente acaba trayendo media base de datos.
- **Referenciar objetos de otro agregado** en lugar de su identificador.
- **Exponer la lista interna** (`getLineas()` que devuelve la lista real) y permitir modificarla desde fuera.
- **Crear repositorios para entidades internas** (`LineaPedidoRepository`), saltándose la raíz.
- **Modificar varios agregados en la misma transacción** como norma general.
- **Confundir agregado con «tabla con relaciones»**: el agregado se decide por las reglas del negocio, no por el diagrama de la base de datos.

## 12. Ejercicios

### Ejercicio 1: dibujar fronteras

En una aplicación de **reservas de un restaurante** hay: restaurante, mesas, reservas, clientes y valoraciones. La regla principal es: «una mesa no puede tener dos reservas a la misma hora». ¿Qué agregados harías?

<details>
<summary>Solución</summary>

Una propuesta razonable:

- **Restaurante** (raíz) con sus **mesas** dentro (las mesas no tienen sentido sin el restaurante y cambian poco).
- **Reserva** como agregado propio, con `RestauranteId`, número de mesa, `ClienteId` y franja horaria. Para la regla de «no dos reservas a la misma hora» hay dos opciones: comprobarla en un servicio de dominio consultando el repositorio de reservas (y apoyarse en una restricción única de la base de datos), o crear un agregado **AgendaDeMesa** (por mesa y día) que contenga las reservas de ese día y proteja la regla él mismo.
- **Cliente** como agregado propio.
- **Valoración** como agregado propio (pueden ser miles y no comparten reglas inmediatas con el restaurante).

</details>

### Ejercicio 2: ampliar el pedido

Añade al `Pedido` del ejemplo un método `quitar(ProductoId producto)` que elimine la línea de ese producto. Solo se puede hacer si el pedido no está confirmado.

<details>
<summary>Solución</summary>

```java
void quitar(ProductoId producto) {
    if (confirmado) throw new IllegalStateException("El pedido ya está confirmado");
    boolean quitada = lineas.removeIf(l -> l.producto().equals(producto));
    if (!quitada) throw new IllegalArgumentException("El pedido no contiene " + producto.valor());
}
```

La operación vive en la raíz, que es la única que puede modificar la lista de líneas.

</details>

## 13. Glosario

| Término | Significado |
|---|---|
| **Agregado** | Grupo de objetos del dominio que se trata como una sola unidad. |
| **Raíz del agregado** | Entidad principal del agregado; única puerta de entrada desde fuera. |
| **Frontera del agregado** | Línea que separa lo que pertenece al agregado de lo que no. |
| **Invariante** | Regla que debe cumplirse siempre (ver [Modelo de dominio siempre válido](<Modelo de dominio siempre valido.md>)). |
| **Repositorio** | Objeto que guarda y recupera agregados completos a partir de su raíz. |
| **Coherencia eventual** | Los datos de varios agregados pueden no cuadrar durante un instante, pero acaban cuadrando. |
| **Bloqueo optimista** | Técnica que detecta, mediante un número de versión, si alguien ha modificado los datos mientras otra persona los editaba. |
| **Transacción** | Conjunto de cambios que se guardan todos juntos o no se guarda ninguno. |

## 14. Referencias

- Martin Fowler — DDD Aggregate: <https://martinfowler.com/bliki/DDD_Aggregate.html>
- Vaughn Vernon — Effective Aggregate Design (partes I, II y III): <https://www.dddcommunity.org/library/vernon_2011/>
- Spring Data JDBC — Domain Driven Design y agregados: <https://docs.spring.io/spring-data/relational/reference/jdbc/domain-driven-design.html>
- Spring Data — Publicar eventos desde las raíces de agregado: <https://docs.spring.io/spring-data/commons/reference/repositories/core-domain-events.html>
