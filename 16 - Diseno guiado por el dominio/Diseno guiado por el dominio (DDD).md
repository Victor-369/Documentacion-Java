# Diseño guiado por el dominio (DDD)

> Versión de referencia: **Java 25 (LTS)** o superior. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25.
>
> Documentos relacionados: [Modelo de dominio anémico y rico](<Modelo de dominio anemico y rico.md>) · [Modelo de dominio siempre válido](<Modelo de dominio siempre valido.md>) · [Aislamiento del modelo de dominio](<Aislamiento del modelo de dominio.md>) · [Entidades y objetos de valor](<Entidades y objetos de valor.md>) · [Agregados](<Agregados.md>) · [Servicios de dominio](<Servicios de dominio.md>) · [Eventos de dominio](<Eventos de dominio.md>)

## Índice

1. [¿Qué es el «dominio»?](#1-qué-es-el-dominio)
2. [¿Qué es el diseño guiado por el dominio?](#2-qué-es-el-diseño-guiado-por-el-dominio)
3. [Cómo probar los ejemplos](#3-cómo-probar-los-ejemplos)
4. [El lenguaje ubicuo](#4-el-lenguaje-ubicuo)
5. [Diseño estratégico: dividir el problema](#5-diseño-estratégico-dividir-el-problema)
6. [Diseño táctico: las piezas del modelo](#6-diseño-táctico-las-piezas-del-modelo)
7. [La clasificación de Evans: entidades, valores y servicios](#7-la-clasificación-de-evans-entidades-valores-y-servicios)
8. [Un primer ejemplo completo](#8-un-primer-ejemplo-completo)
9. [DDD y la arquitectura de la aplicación](#9-ddd-y-la-arquitectura-de-la-aplicación)
10. [Cuándo merece la pena y cuándo no](#10-cuándo-merece-la-pena-y-cuándo-no)
11. [Errores frecuentes](#11-errores-frecuentes)
12. [Cómo leer esta sección](#12-cómo-leer-esta-sección)
13. [Glosario](#13-glosario)
14. [Referencias](#14-referencias)

---

## 1. ¿Qué es el «dominio»?

Todo programa existe para resolver un problema de **alguien**: una tienda quiere vender por internet, un hospital quiere organizar las citas, un banco quiere gestionar cuentas. Ese mundo real, con sus reglas, su vocabulario y sus excepciones, es el **dominio**.

> **Analogía:** si te contratan para hacer el programa de una pastelería, el dominio no es Java ni la base de datos: es la pastelería. Los encargos, las tartas por encargo que se pagan por adelantado, el pan que se vende el mismo día, los descuentos de última hora…

Algunos términos relacionados que verás a menudo:

| Término | Qué significa |
|---|---|
| **Dominio** (o dominio del problema) | El área de actividad para la que se hace el programa: ventas, logística, sanidad… |
| **Lógica de dominio** (o lógica de negocio, reglas de negocio) | Las **decisiones** que toma el programa y que tienen sentido para el negocio: «este pedido no se puede cancelar porque ya ha salido del almacén». |
| **Modelo de dominio** | La representación de ese dominio dentro del código: las clases y objetos que reproducen los conceptos y las reglas del negocio. |
| **Experto del dominio** | La persona que conoce el negocio: el pastelero, la enfermera, el gestor del banco. No suele saber programar, y no lo necesita. |

## 2. ¿Qué es el diseño guiado por el dominio?

El **diseño guiado por el dominio** (*Domain-Driven Design*, **DDD**) es una forma de diseñar programas en la que **el centro de todo es el negocio**, no la tecnología. Lo describió **Eric Evans** en 2003 en el libro *Domain-Driven Design: Tackling Complexity in the Heart of Software*, conocido como «el libro azul».

Su idea principal es sencilla:

> **El código debe parecerse al negocio.** Si el negocio habla de «pedidos», «confirmar» y «devoluciones», en el código debe haber pedidos que se confirman y devoluciones, con las mismas reglas que se usan en el mundo real.

Para conseguirlo, DDD propone:

1. **Trabajar codo con codo con los expertos del dominio**, para entender bien el problema antes de escribir código.
2. **Hablar un mismo idioma** entre quien programa y quien conoce el negocio (el *lenguaje ubicuo*).
3. **Dividir los problemas grandes** en partes más pequeñas y manejables (el *diseño estratégico*).
4. **Usar un conjunto de piezas** con un papel claro para construir el modelo: entidades, objetos de valor, agregados, servicios y eventos (el *diseño táctico*).

Martin Fowler lo resume así: lo esencial de DDD es construir un **modelo del dominio** rico en conocimiento, que refleje un entendimiento profundo del negocio, y desarrollarlo junto con los expertos.

## 3. Cómo probar los ejemplos

Los documentos de esta carpeta incluyen **programas completos** que puedes ejecutar:

1. Instala un JDK 25 o superior (comprueba la versión con `java -version`).
2. Copia el código en un fichero de texto con extensión `.java`, por ejemplo `Pedidos.java`.
3. Ejecútalo desde la terminal, en la misma carpeta:

```bash
java Pedidos.java
```

Java compila y ejecuta el fichero en un solo paso.

Los ejemplos usan dos facilidades de **Java 25** para programas de un solo fichero:

- **`void main()`**: el programa empieza aquí. No hace falta escribir `public static void main(String[] args)` ni declarar una clase alrededor.
- **`IO.println(...)`**: escribe un texto en la consola. Es lo mismo que `System.out.println(...)`, pero más corto.

> En un proyecto real (con Maven, Gradle o un IDE), cada clase iría en su propio fichero y en su paquete. Las ideas son exactamente las mismas.

### Vocabulario mínimo de Java

| Término | Qué significa | Ejemplo |
|---|---|---|
| **Clase** | El «molde» que describe cómo son unos objetos: qué datos guardan y qué saben hacer. | `class Pedido { ... }` |
| **Objeto** | Una cosa concreta creada a partir de una clase. | `new Pedido()` |
| **Atributo** | Un dato que guarda cada objeto. | `private int unidades;` |
| **Método** | Una acción que sabe hacer un objeto. | `pedido.confirmar()` |
| **`record`** | Forma corta de crear una clase que solo guarda datos que no cambian. | `record Dinero(BigDecimal cantidad) {}` |
| **Excepción** | Aviso de que algo ha ido mal; detiene la operación en curso. | `throw new IllegalStateException("...")` |
| **Interfaz** | Lista de métodos que una clase **promete** tener, sin decir cómo los hace. | `interface Pedidos { void guardar(Pedido p); }` |
| **`private`** | Solo se puede usar dentro de la propia clase. | `private Estado estado;` |
| **`final`** | No se puede cambiar una vez asignado. | `private final String id;` |
| **`enum`** | Tipo con una lista cerrada de valores. | `enum Estado { BORRADOR, CONFIRMADO }` |

## 4. El lenguaje ubicuo

### El problema: cada uno habla un idioma

Imagina esta conversación en el proyecto de una tienda en línea:

- La responsable de ventas dice: «Cuando el **cliente** **tramita** la **cesta**, se genera un **pedido**».
- En el código, la clase se llama `Order`, el método `process()` y la persona es un `User`.
- En la base de datos, la tabla se llama `tbl_compras`.

Cada vez que alguien habla de «tramitar» hay que traducir mentalmente a `process()` y a `tbl_compras`. En cada traducción se pierden detalles y aparecen malentendidos.

### La solución: un único vocabulario

El **lenguaje ubicuo** (*ubiquitous language*; «ubicuo» significa «que está en todas partes») es un vocabulario **común y preciso** que comparten las personas del negocio y las que programan. Se usa **en todas partes**: en las conversaciones, en los documentos, en las pruebas y, sobre todo, **en el código**.

```java
// Sin lenguaje ubicuo: nombres técnicos que el negocio no reconoce
user.getOrder().setStatus(2);

// Con lenguaje ubicuo: el código se lee como lo diría el negocio
cliente.tramitar(cesta);
```

Reglas prácticas:

- Si el negocio dice «**confirmar** un pedido», el método se llama `confirmar()`, no `setEstado(CONFIRMADO)` ni `update()`.
- Si dos personas usan la misma palabra para cosas distintas, **se aclara y se elige un término para cada concepto**.
- Si aparece una palabra nueva en el código, debe tener sentido para el experto del dominio.
- Cuando el lenguaje cambia (porque el negocio cambia o porque se entiende mejor), **el código se cambia también**.

> En esta documentación los ejemplos se escriben con nombres en castellano precisamente por esto: el lenguaje del negocio de los ejemplos es el castellano. En un equipo internacional el lenguaje ubicuo puede ser el inglés; lo importante es que sea **uno solo** y que **lo use todo el mundo**.

## 5. Diseño estratégico: dividir el problema

Un negocio grande es demasiado para un único modelo. El **diseño estratégico** ayuda a partirlo en trozos con sentido.

### Subdominios

Un **subdominio** es una parte del negocio que se puede estudiar por separado. En una tienda en línea habría, por ejemplo: catálogo, pedidos, pagos, envíos y atención al cliente.

No todos tienen la misma importancia:

| Tipo de subdominio | Qué es | Qué hacer con él | Ejemplo en una tienda |
|---|---|---|---|
| **Principal** (*core domain*) | Lo que hace especial al negocio y le da ventaja frente a la competencia. | Dedicarle el mejor equipo y el diseño más cuidadoso. | El motor de recomendaciones o la política de precios. |
| **De apoyo** (*supporting*) | Necesario y propio del negocio, pero no lo diferencia. | Hacerlo bien, pero sin invertir de más. | La gestión de devoluciones. |
| **Genérico** (*generic*) | Lo necesitan todas las empresas por igual. | Comprarlo o usar una solución existente. | Facturación, envío de correos, inicio de sesión. |

### Contextos delimitados

Una misma palabra puede significar cosas distintas según quién la use. Piensa en «**producto**»:

- Para el **catálogo**, un producto tiene nombre, fotos, descripción y precio de venta.
- Para el **almacén**, tiene peso, medidas, ubicación en la estantería y unidades disponibles.
- Para **contabilidad**, tiene un precio de coste y un tipo de IVA.

Intentar crear **una sola clase `Producto`** que sirva para todos acaba en una clase gigantesca que nadie entiende y que todos rompen. DDD propone otra cosa:

> Un **contexto delimitado** (*bounded context*) es una frontera dentro de la cual un modelo y su lenguaje tienen un significado **único y coherente**. Cada contexto tiene su propio modelo de «producto», adaptado a lo que necesita.

```
 ┌───────────── Catálogo ─────────────┐   ┌───────────── Almacén ──────────────┐
 │ Producto                           │   │ Producto                           │
 │   nombre, descripción, fotos,      │   │   peso, medidas, ubicación,        │
 │   precioDeVenta                    │   │   unidadesDisponibles              │
 └────────────────────────────────────┘   └────────────────────────────────────┘
                 │                                          ▲
                 └──── se comunican mediante el id ─────────┘
                       del producto y mensajes claros
```

Para distinguir ambas ideas: el **subdominio** es una parte del **problema** (el negocio), y el **contexto delimitado** es una parte de la **solución** (el código y los modelos que lo resuelven). Lo ideal es que coincidan uno a uno, aunque no siempre ocurre.

### Mapa de contextos y capa anticorrupción

Los contextos tienen que comunicarse. Un **mapa de contextos** (*context map*) dibuja qué contextos existen y cómo se relacionan.

Una relación muy útil es la **capa anticorrupción** (*anti-corruption layer*): cuando tu contexto recibe datos de otro sistema con un modelo distinto (o mal diseñado), una capa intermedia **traduce** esos datos a tu propio lenguaje. Así el modelo de fuera no «contamina» el tuyo.

> **Analogía:** un intérprete en una reunión internacional. Cada persona habla su idioma y el intérprete traduce; nadie tiene que aprender el idioma de los demás.

En una arquitectura de [microservicios](<../15 - Arquitectura/Microservicios.md>), cada contexto delimitado suele ser un buen candidato para convertirse en un servicio.

## 6. Diseño táctico: las piezas del modelo

Dentro de un contexto delimitado, DDD ofrece un conjunto de **piezas** (*building blocks*) con una función muy clara. Cada una tiene su propio documento en esta carpeta:

| Pieza | Qué es | Ejemplo | Documento |
|---|---|---|---|
| **Entidad** | Objeto con **identidad propia** que se mantiene aunque cambien sus datos. | Un cliente, un pedido. | [Entidades y objetos de valor](<Entidades y objetos de valor.md>) |
| **Objeto de valor** | Objeto que solo importa por **sus valores**; dos con los mismos valores son intercambiables. No cambia. | Una cantidad de dinero, una dirección, un correo electrónico. | [Entidades y objetos de valor](<Entidades y objetos de valor.md>) |
| **Agregado** | Grupo de objetos que se trata como **una sola unidad**, con un objeto principal (la **raíz**) que protege sus reglas. | Un pedido con sus líneas. | [Agregados](<Agregados.md>) |
| **Servicio de dominio** | Operación del negocio que **no pertenece de forma natural** a ninguna entidad ni objeto de valor. | Transferir dinero entre dos cuentas. | [Servicios de dominio](<Servicios de dominio.md>) |
| **Evento de dominio** | Registro de **algo importante que ha ocurrido** en el negocio. | «Pedido confirmado». | [Eventos de dominio](<Eventos de dominio.md>) |
| **Repositorio** | Objeto que permite **guardar y recuperar** agregados como si fueran una colección en memoria. | `Pedidos.buscarPorId(id)` | [Agregados](<Agregados.md>) |
| **Fábrica** | Objeto o método que se encarga de **crear** objetos complejos ya válidos. | `Pedido.nuevo(clienteId)` | [Patrones creacionales](<../07 - Diseno/Patrones/Patrones creacionales.md>) |

Hay además dos ideas de diseño que atraviesan todas estas piezas:

- Los objetos del modelo deben contener **datos y comportamiento** juntos (un modelo **rico**, no **anémico**): [Modelo de dominio anémico y rico](<Modelo de dominio anemico y rico.md>).
- Los objetos del modelo deben estar **siempre en un estado válido** y **aislados** del mundo exterior (base de datos, web, otros sistemas): [Modelo de dominio siempre válido](<Modelo de dominio siempre valido.md>) y [Aislamiento del modelo de dominio](<Aislamiento del modelo de dominio.md>).

## 7. La clasificación de Evans: entidades, valores y servicios

Martin Fowler destaca, de todo el libro de Evans, una clasificación especialmente útil de los objetos del dominio en tres tipos:

| Tipo | Lo que lo define | Ejemplos de Evans | ¿Cómo se comparan dos objetos? |
|---|---|---|---|
| **Entidad** (*Entity*) | Tiene una **identidad** que perdura en el tiempo y a través de distintas representaciones. También se las llama «objetos de referencia». | Cliente, barco, contrato de alquiler. | Por su identidad: dos clientes con el mismo nombre siguen siendo dos clientes distintos. |
| **Objeto de valor** (*Value Object*) | Solo importan **sus atributos**. Debería ser **inmutable**: para «cambiarlo», se sustituye por otro. | Fecha, cantidad de dinero, consulta a una base de datos. | Por sus valores: dos billetes de 10 € valen lo mismo. |
| **Servicio** (*Service*) | Una **operación independiente** dentro del dominio, que no encaja en una entidad ni en un valor. | Conexión a la base de datos, pasarela de mensajes, repositorio, fábrica de productos. | No se suelen comparar: normalmente hay uno solo en cada contexto. |

> ⚠️ **Cuidado con las palabras repetidas.** «Entidad» también se usa para una tabla de base de datos o para una clase anotada con `@Entity` en JPA; «servicio» también se usa para los servicios web o para la capa de servicio de Spring (`@Service`). Una **entidad DDD** es un concepto del negocio con identidad, se guarde como se guarde. Fowler admite que la frontera entre los tres tipos no siempre es nítida: «los reconozco cuando los veo».

## 8. Un primer ejemplo completo

Este programa muestra las piezas trabajando juntas en una tienda. Todavía no hace falta entender cada detalle: los documentos siguientes los explican uno a uno.

```java
import java.math.BigDecimal;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

// ---------- Objetos de valor: solo importan sus valores y no cambian ----------

record Dinero(BigDecimal cantidad) {
    Dinero {
        if (cantidad.signum() < 0) {
            throw new IllegalArgumentException("El dinero no puede ser negativo");
        }
    }

    static Dinero euros(String cantidad) {
        return new Dinero(new BigDecimal(cantidad));
    }

    Dinero sumar(Dinero otro) {
        return new Dinero(cantidad.add(otro.cantidad));
    }

    Dinero multiplicar(int veces) {
        return new Dinero(cantidad.multiply(BigDecimal.valueOf(veces)));
    }

    @Override
    public String toString() {
        return cantidad + " €";
    }
}

record PedidoId(UUID valor) {
    static PedidoId nuevo() {
        return new PedidoId(UUID.randomUUID());
    }
}

// ---------- Evento de dominio: algo importante que ha ocurrido ----------

record PedidoConfirmado(PedidoId pedido, Dinero total) {}

// ---------- Entidad y raíz del agregado: tiene identidad y protege sus reglas ----------

enum EstadoPedido { BORRADOR, CONFIRMADO }

record Linea(String producto, int unidades, Dinero precioUnidad) {
    Dinero importe() {
        return precioUnidad.multiplicar(unidades);
    }
}

class Pedido {
    private final PedidoId id;
    private final List<Linea> lineas = new ArrayList<>();
    private final List<Object> eventos = new ArrayList<>();
    private EstadoPedido estado = EstadoPedido.BORRADOR;

    Pedido(PedidoId id) {
        this.id = id;
    }

    void anadir(String producto, int unidades, Dinero precioUnidad) {
        if (estado != EstadoPedido.BORRADOR) {
            throw new IllegalStateException("Un pedido confirmado no se puede modificar");
        }
        if (unidades <= 0) {
            throw new IllegalArgumentException("Hay que pedir al menos una unidad");
        }
        lineas.add(new Linea(producto, unidades, precioUnidad));
    }

    void confirmar() {
        if (lineas.isEmpty()) {
            throw new IllegalStateException("No se puede confirmar un pedido vacío");
        }
        estado = EstadoPedido.CONFIRMADO;
        eventos.add(new PedidoConfirmado(id, total()));
    }

    Dinero total() {
        return lineas.stream().map(Linea::importe).reduce(Dinero.euros("0"), Dinero::sumar);
    }

    List<Object> eventos() {
        return List.copyOf(eventos);
    }
}

// ---------- Programa principal ----------

void main() {
    var pedido = new Pedido(PedidoId.nuevo());
    pedido.anadir("Libro de Java", 2, Dinero.euros("29.95"));
    pedido.anadir("Taza", 1, Dinero.euros("8.50"));
    IO.println("Total: " + pedido.total());

    pedido.confirmar();
    IO.println("Eventos: " + pedido.eventos().size() + " (" + pedido.eventos().getFirst().getClass().getSimpleName() + ")");

    try {
        pedido.anadir("Bolígrafo", 3, Dinero.euros("1.20"));
    } catch (IllegalStateException e) {
        IO.println("Error: " + e.getMessage());
    }
}
```

Salida:

```
Total: 68.40 €
Eventos: 1 (PedidoConfirmado)
Error: Un pedido confirmado no se puede modificar
```

Fíjate en lo que ha pasado:

- `Dinero` es un **objeto de valor**: no tiene identidad y nunca cambia; `sumar` devuelve un `Dinero` **nuevo**.
- `Pedido` es una **entidad** (tiene un `id`) y la **raíz de un agregado**: las líneas solo se añaden a través de él, y él comprueba las reglas («no se modifica un pedido confirmado»).
- Al confirmar, el pedido registra un **evento de dominio** (`PedidoConfirmado`) que otras partes del programa podrían usar para, por ejemplo, enviar un correo.
- Los nombres (`anadir`, `confirmar`, `total`) son los del **lenguaje ubicuo**: un experto en ventas los entendería sin saber programar.

## 9. DDD y la arquitectura de la aplicación

DDD dice **cómo modelar el negocio**; no obliga a una arquitectura concreta. Aun así, encaja de forma natural con las arquitecturas que ponen el **dominio en el centro** y lo protegen de los detalles técnicos:

- [Arquitectura hexagonal](<../15 - Arquitectura/Arquitectura hexagonal.md>): el dominio queda dentro del hexágono y se comunica con el exterior por medio de puertos y adaptadores.
- [Arquitectura limpia](<../15 - Arquitectura/Arquitectura limpia.md>): las entidades y los casos de uso ocupan los círculos interiores y no dependen de nada externo.

En una aplicación con Spring Boot, la estructura típica de un contexto delimitado sería:

```
pedidos/                      ← un contexto delimitado (o un módulo)
├── dominio/                  ← entidades, objetos de valor, agregados,
│                                servicios y eventos de dominio (Java puro)
├── aplicacion/               ← casos de uso: coordinan el dominio,
│                                abren transacciones y publican eventos
└── infraestructura/          ← controladores REST, repositorios JPA o MongoDB,
                                 envío de correos, configuración de Spring
```

## 10. Cuándo merece la pena y cuándo no

DDD tiene un coste: más tiempo hablando con el negocio, más clases y más disciplina. Compensa cuando **el negocio es complejo**.

| Merece la pena | Probablemente no merece la pena |
|---|---|
| Hay muchas reglas de negocio que cambian con el tiempo. | La aplicación es un simple formulario que guarda y muestra datos (un CRUD). |
| El negocio usa un vocabulario propio y lleno de matices. | No hay expertos del dominio accesibles. |
| La aplicación va a vivir y crecer durante años. | Es un prototipo o una prueba que se tirará pronto. |
| Varios equipos trabajan sobre partes distintas del negocio. | Todo el valor está en la tecnología (por ejemplo, un compresor de vídeo), no en reglas de negocio. |

> No es «todo o nada». Muchas ideas de DDD (lenguaje ubicuo, objetos de valor, entidades que protegen sus reglas) mejoran cualquier programa, aunque no se aplique el método completo.

## 11. Errores frecuentes

- **Empezar por las piezas tácticas y olvidar lo demás.** Crear clases llamadas `Aggregate` o `ValueObject` no es hacer DDD. Lo importante es entender el negocio y reflejarlo en el código.
- **Diseñar desde la base de datos.** Pensar primero en las tablas y luego «rellenar» clases con *getters* y *setters* lleva a un modelo anémico.
- **Un modelo único para todo.** Una clase `Producto` con cuarenta atributos que sirve a catálogo, almacén y contabilidad a la vez.
- **Usar nombres técnicos en lugar del lenguaje del negocio.** `procesar()`, `gestionar()` o `actualizarEstado()` no dicen nada al experto del dominio.
- **Aplicar DDD a un problema sencillo.** Para un CRUD sin reglas, añade complejidad sin beneficio.
- **Mezclar el dominio con detalles técnicos.** Entidades que llaman a la base de datos, envían correos o devuelven códigos HTTP.

## 12. Cómo leer esta sección

Los documentos de esta carpeta están pensados para leerse en este orden:

1. **Este documento**: la visión general.
2. [Modelo de dominio anémico y rico](<Modelo de dominio anemico y rico.md>): qué es la lógica de dominio y dónde debe vivir.
3. [Entidades y objetos de valor](<Entidades y objetos de valor.md>): las dos piezas básicas del modelo.
4. [Modelo de dominio siempre válido](<Modelo de dominio siempre valido.md>): cómo impedir que existan objetos incorrectos.
5. [Agregados](<Agregados.md>): cómo agrupar objetos y proteger reglas que afectan a varios de ellos.
6. [Servicios de dominio](<Servicios de dominio.md>): dónde poner la lógica que no pertenece a ningún objeto concreto.
7. [Eventos de dominio](<Eventos de dominio.md>): cómo avisar de que algo importante ha ocurrido.
8. [Aislamiento del modelo de dominio](<Aislamiento del modelo de dominio.md>): cómo mantener el modelo libre de bases de datos, APIs y *frameworks*.

Después, conviene leer [Arquitectura hexagonal](<../15 - Arquitectura/Arquitectura hexagonal.md>) y [Arquitectura limpia](<../15 - Arquitectura/Arquitectura limpia.md>) para ver cómo se integra todo en una aplicación completa.

## 13. Glosario

| Término | Significado |
|---|---|
| **DDD** | *Domain-Driven Design*, diseño guiado por el dominio: método de diseño que pone el negocio en el centro del código. |
| **Dominio** | El área de actividad o el problema del mundo real que resuelve el programa. |
| **Experto del dominio** | Persona que conoce a fondo el negocio. |
| **Lenguaje ubicuo** | Vocabulario común y preciso que usan tanto el negocio como el código. |
| **Modelo de dominio** | Conjunto de clases que representan los conceptos y las reglas del negocio. |
| **Subdominio** | Parte del negocio que se puede estudiar por separado (principal, de apoyo o genérico). |
| **Contexto delimitado** | Frontera dentro de la cual un modelo y sus palabras tienen un único significado. |
| **Mapa de contextos** | Dibujo de los contextos delimitados y de cómo se relacionan. |
| **Capa anticorrupción** | Capa que traduce el modelo de otro sistema al propio para que no lo contamine. |
| **Entidad** | Objeto del dominio con identidad propia que perdura en el tiempo. |
| **Objeto de valor** | Objeto inmutable que solo importa por sus valores. |
| **Agregado** | Grupo de objetos tratado como una unidad, con una raíz que protege sus reglas. |
| **Servicio de dominio** | Operación del negocio que no pertenece a ninguna entidad ni objeto de valor. |
| **Evento de dominio** | Registro de algo importante que ha ocurrido en el negocio. |
| **Repositorio** | Objeto que guarda y recupera agregados como si fueran una colección. |

## 14. Referencias

- Martin Fowler — Domain Driven Design: <https://martinfowler.com/bliki/DomainDrivenDesign.html>
- Martin Fowler — Evans Classification: <https://martinfowler.com/bliki/EvansClassification.html>
- Martin Fowler — Bounded Context: <https://martinfowler.com/bliki/BoundedContext.html>
- Martin Fowler — Ubiquitous Language: <https://martinfowler.com/bliki/UbiquitousLanguage.html>
- Eric Evans — *Domain-Driven Design: Tackling Complexity in the Heart of Software* (Addison-Wesley, 2003).
- Eric Evans — *Domain-Driven Design Reference* (resumen gratuito del libro): <https://www.domainlanguage.com/ddd/reference/>
