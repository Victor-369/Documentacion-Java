# Eventos de dominio

> Versión de referencia: **Java 25 (LTS)** o superior. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25, y los fragmentos de Spring se han compilado con Spring Boot 4.2.
>
> Documentos relacionados: [Agregados](<Agregados.md>) · [Patrones de comportamiento (Observer)](<../07 - Diseno/Patrones/Patrones comportamiento.md>) · [Microservicios](<../15 - Arquitectura/Microservicios.md>) · [Fechas](<../05 - Fechas y horas/Fechas.md>)

## Índice

1. [Algo ha pasado, y a otros les interesa](#1-algo-ha-pasado-y-a-otros-les-interesa)
2. [¿Qué es un evento de dominio?](#2-qué-es-un-evento-de-dominio)
3. [Cómo se nombra y qué contiene un evento](#3-cómo-se-nombra-y-qué-contiene-un-evento)
4. [Dos momentos: cuándo ocurrió y cuándo nos enteramos](#4-dos-momentos-cuándo-ocurrió-y-cuándo-nos-enteramos)
5. [Por qué usar eventos](#5-por-qué-usar-eventos)
6. [Ejemplo completo en Java puro](#6-ejemplo-completo-en-java-puro)
7. [Eventos con Spring Boot](#7-eventos-con-spring-boot)
8. [Eventos de dominio y eventos de integración](#8-eventos-de-dominio-y-eventos-de-integración)
9. [El registro de eventos y el *Event Sourcing*](#9-el-registro-de-eventos-y-el-event-sourcing)
10. [Errores frecuentes](#10-errores-frecuentes)
11. [Ejercicios](#11-ejercicios)
12. [Glosario](#12-glosario)
13. [Referencias](#13-referencias)

---

## 1. Algo ha pasado, y a otros les interesa

Cuando un cliente confirma un pedido en una tienda en línea, pasan muchas cosas:

- Se le envía un **correo** de confirmación.
- El almacén **reserva** las unidades.
- Contabilidad prepara la **factura**.
- El programa de fidelización le suma **puntos**.

Si el método `confirmar()` del pedido tuviera que hacer todo eso, el pedido acabaría conociendo el correo, el almacén, la contabilidad y los puntos. Y cada vez que se añadiera una tarea nueva, habría que modificar el pedido.

Hay una alternativa mucho más limpia: el pedido **solo anuncia lo que ha ocurrido** («¡pedido confirmado!»), y cada parte interesada **reacciona por su cuenta**.

> **Analogía:** el timbre del recreo en un colegio. El timbre no va aula por aula diciendo a cada profesor qué tiene que hacer. Simplemente **suena**, y cada uno reacciona: los alumnos salen al patio, el conserje abre la puerta, la cafetería empieza a servir. El timbre no sabe quién lo escucha, y se pueden añadir nuevas reacciones sin tocar el timbre.

## 2. ¿Qué es un evento de dominio?

Martin Fowler lo define así:

> Un **evento de dominio** (*domain event*) **captura el recuerdo de algo interesante que afecta al dominio**.

Es decir, es un objeto que **representa un hecho del negocio que ya ha ocurrido**: un pedido confirmado, un pago rechazado, un cliente que ha cambiado de dirección, una compra con tarjeta.

Características:

- **Describe el pasado**: algo que ya ha pasado y que **no se puede deshacer**. Se puede compensar con otro evento («pedido cancelado»), pero no borrar.
- **Es inmutable**: un hecho no cambia. En Java, un `record` es perfecto para representarlo.
- **Tiene significado para el negocio**: un experto del dominio diría «cuando se confirma un pedido, hay que…». Los cambios puramente técnicos («fila actualizada») no son eventos de dominio.
- **Lo genera el modelo de dominio**, normalmente la raíz de un [agregado](<Agregados.md>), en el momento en que cambia su estado.

## 3. Cómo se nombra y qué contiene un evento

### El nombre, en pasado

Un evento se nombra con un **sustantivo y un participio en pasado**, usando el lenguaje del negocio:

| ✔ Evento (hecho pasado) | ✘ No es un evento |
|---|---|
| `PedidoConfirmado` | `ConfirmarPedido` (es una orden, algo que se pide hacer) |
| `PagoRechazado` | `PagoEvent` (no dice qué ha pasado) |
| `ClienteSeHaMudado` | `ClienteActualizado` (demasiado genérico: ¿qué ha cambiado?) |
| `StockAgotado` | `StockCero` (describe un dato, no un hecho) |

La diferencia entre una **orden** (*command*) y un **evento** es importante: una orden se puede rechazar («no puedes confirmar un pedido vacío»); un evento ya ha ocurrido y solo se puede reaccionar a él.

### El contenido

Un evento contiene **lo necesario para entender qué pasó**, sin depender de que alguien vuelva a consultar los datos:

```java
record PedidoConfirmado(
        PedidoId pedido,          // de qué agregado se trata
        ClienteId cliente,        // datos relevantes del hecho
        Dinero total,
        Instant ocurridoEn        // cuándo ocurrió
) implements EventoDominio {}
```

Fowler distingue entre la **información de origen** del evento (lo que describe el hecho, que no cambia nunca) y la **información de procesamiento** (lo que el sistema ha hecho con él: si ya se ha procesado, con qué resultado). La primera forma parte del evento; la segunda, si hace falta, se guarda aparte.

## 4. Dos momentos: cuándo ocurrió y cuándo nos enteramos

Fowler pone un ejemplo con una tarjeta de crédito: compras algo el **martes**, pero la tienda no comunica la compra al banco hasta el **viernes**. ¿Cuándo ocurrió la compra?

- **Cuándo ocurrió** (*occurred*): el martes. Es el momento real del hecho.
- **Cuándo se registró** (*noticed*): el viernes. Es el momento en que el sistema se enteró.

Las dos fechas importan. Para calcular los intereses cuenta el martes; para auditar qué sabía el sistema en cada momento, cuenta el viernes. Por eso conviene que cada evento guarde, como mínimo, **cuándo ocurrió**, y, si el hecho puede llegar con retraso, también **cuándo se registró**, con nombres claros (`ocurridoEn`, `registradoEn`).

> Para representar momentos exactos en Java se usa `Instant` (ver [Fechas](<../05 - Fechas y horas/Fechas.md>)). En las pruebas, un `Clock` fijo permite controlar la hora.

## 5. Por qué usar eventos

| Ventaja | Explicación |
|---|---|
| **Desacoplamiento** | El agregado no sabe quién reacciona. Se pueden añadir reacciones nuevas (puntos de fidelidad) sin tocarlo. |
| **Un agregado por transacción** | Permite cambiar un [agregado](<Agregados.md>) y actualizar los demás después, reaccionando al evento (coherencia eventual). |
| **Lenguaje del negocio** | Los eventos son exactamente lo que cuentan los expertos: «cuando se confirma un pedido…». |
| **Historial y auditoría** | Si se guardan, forman un registro de todo lo que ha pasado y cuándo. |
| **Migraciones más fáciles** | Fowler señala que, si todo pasa por eventos, se pueden enviar también a un sistema nuevo para que funcione en paralelo con el antiguo. |

Fowler también advierte de un inconveniente: es un estilo de arquitectura que **al principio puede resultar extraño**, porque el flujo del programa ya no se lee de arriba abajo en un solo método.

## 6. Ejemplo completo en Java puro

El patrón más habitual tiene tres pasos:

1. El **agregado registra** los eventos en una lista interna cuando cambia.
2. El **servicio de aplicación**, después de guardar el agregado, **recoge** esos eventos y los **publica**.
3. Los **manejadores** (*handlers*) reaccionan a cada tipo de evento.

```java
import java.math.BigDecimal;
import java.time.Clock;
import java.time.Instant;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
import java.util.function.Consumer;

// ---------- Eventos: hechos inmutables, en pasado ----------

sealed interface EventoDominio permits PedidoConfirmado, PedidoCancelado {
    Instant ocurridoEn();
}

record PedidoConfirmado(String pedido, String cliente, BigDecimal total, Instant ocurridoEn)
        implements EventoDominio {}

record PedidoCancelado(String pedido, String motivo, Instant ocurridoEn)
        implements EventoDominio {}

// ---------- Agregado que registra eventos ----------

class Pedido {
    private final String id;
    private final String cliente;
    private final BigDecimal total;
    private boolean confirmado;
    private boolean cancelado;
    private final List<EventoDominio> eventos = new ArrayList<>();

    Pedido(String id, String cliente, BigDecimal total) {
        this.id = id;
        this.cliente = cliente;
        this.total = total;
    }

    void confirmar(Clock reloj) {
        if (confirmado) throw new IllegalStateException("Ya estaba confirmado");
        confirmado = true;
        eventos.add(new PedidoConfirmado(id, cliente, total, reloj.instant()));
    }

    void cancelar(String motivo, Clock reloj) {
        if (cancelado) throw new IllegalStateException("Ya estaba cancelado");
        cancelado = true;
        eventos.add(new PedidoCancelado(id, motivo, reloj.instant()));
    }

    // Entrega los eventos pendientes y vacía la lista
    List<EventoDominio> retirarEventos() {
        var pendientes = List.copyOf(eventos);
        eventos.clear();
        return pendientes;
    }
}

// ---------- Publicador muy sencillo (en Spring lo hace el propio framework) ----------

class Publicador {
    private final Map<Class<?>, List<Consumer<EventoDominio>>> suscriptores = new HashMap<>();

    @SuppressWarnings("unchecked")
    <E extends EventoDominio> void suscribir(Class<E> tipo, Consumer<E> manejador) {
        suscriptores.computeIfAbsent(tipo, _ -> new ArrayList<>()).add((Consumer<EventoDominio>) manejador);
    }

    void publicar(List<EventoDominio> eventos) {
        for (var evento : eventos) {
            suscriptores.getOrDefault(evento.getClass(), List.of()).forEach(m -> m.accept(evento));
        }
    }
}

// ---------- Servicio de aplicación: cambia, guarda y DESPUÉS publica ----------

class ConfirmarPedido {
    private final Publicador publicador;
    private final Clock reloj;

    ConfirmarPedido(Publicador publicador, Clock reloj) {
        this.publicador = publicador;
        this.reloj = reloj;
    }

    void ejecutar(Pedido pedido) {
        pedido.confirmar(reloj);
        IO.println("[aplicación] pedido guardado en la base de datos");
        publicador.publicar(pedido.retirarEventos());
    }
}

void main() {
    var reloj = Clock.fixed(Instant.parse("2026-12-21T10:15:00Z"), java.time.ZoneOffset.UTC);
    var publicador = new Publicador();

    // Cada parte interesada se suscribe sin que el Pedido lo sepa
    publicador.suscribir(PedidoConfirmado.class,
            e -> IO.println("[correo] confirmación enviada al cliente " + e.cliente()));
    publicador.suscribir(PedidoConfirmado.class,
            e -> IO.println("[almacén] reservando unidades del pedido " + e.pedido()));
    publicador.suscribir(PedidoConfirmado.class,
            e -> IO.println("[fidelización] " + e.total().intValue() + " puntos para " + e.cliente()));
    publicador.suscribir(PedidoCancelado.class,
            e -> IO.println("[almacén] liberando unidades: " + e.motivo()));

    var pedido = new Pedido("P-1", "C-42", new BigDecimal("149.80"));
    new ConfirmarPedido(publicador, reloj).ejecutar(pedido);

    // Un manejador puede tratar todos los eventos a la vez con switch y patrones
    pedido.cancelar("el cliente se ha arrepentido", reloj);
    for (var evento : pedido.retirarEventos()) {
        String descripcion = switch (evento) {
            case PedidoConfirmado c -> "confirmado " + c.pedido() + " por " + c.total() + " €";
            case PedidoCancelado c -> "cancelado " + c.pedido() + " (" + c.motivo() + ")";
        };
        IO.println("[auditoría] " + evento.ocurridoEn() + " → " + descripcion);
    }
}
```

Salida:

```
[aplicación] pedido guardado en la base de datos
[correo] confirmación enviada al cliente C-42
[almacén] reservando unidades del pedido P-1
[fidelización] 149 puntos para C-42
[auditoría] 2026-12-21T10:15:00Z → cancelado P-1 (el cliente se ha arrepentido)
```

Puntos clave:

- El `Pedido` **no conoce** el correo, el almacén ni la fidelización. Solo **anota** lo que ha pasado.
- Los eventos se publican **después de guardar**. Si el guardado fallara, nadie recibiría un aviso de algo que en realidad no ha ocurrido.
- Añadir una nueva reacción (por ejemplo, avisar a contabilidad) es **una línea más de suscripción**, sin tocar `Pedido`.
- Gracias a la interfaz `sealed`, el `switch` del auditor está obligado a tratar **todos** los tipos de evento; si mañana se añade `PedidoEnviado`, el compilador avisará.
- Es el patrón **Observer** aplicado al dominio (ver [Patrones de comportamiento](<../07 - Diseno/Patrones/Patrones comportamiento.md>)).

## 7. Eventos con Spring Boot

Spring trae de serie un sistema de eventos, así que no hace falta escribir el `Publicador`.

### Publicar y escuchar eventos

```java
// El evento: un record normal (no necesita heredar de nada)
public record PedidoConfirmado(UUID pedido, String cliente, BigDecimal total, Instant ocurridoEn) {}
```

```java
@Service
public class ConfirmarPedido {

    private final PedidoRepository pedidos;
    private final ApplicationEventPublisher eventos;

    public ConfirmarPedido(PedidoRepository pedidos, ApplicationEventPublisher eventos) {
        this.pedidos = pedidos;
        this.eventos = eventos;
    }

    @Transactional
    public void ejecutar(UUID id) {
        Pedido pedido = pedidos.findById(id).orElseThrow();
        pedido.confirmar();
        eventos.publishEvent(new PedidoConfirmado(id, pedido.cliente(), pedido.total(), Instant.now()));
    }
}
```

```java
@Component
class EnviarCorreoDeConfirmacion {

    // Se ejecuta SOLO si la transacción se ha confirmado con éxito
    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    void al(PedidoConfirmado evento) {
        // enviar el correo...
    }
}
```

| Anotación | Cuándo se ejecuta el manejador |
|---|---|
| `@EventListener` | En el mismo momento en que se publica el evento, dentro de la transacción en curso. Si algo falla después, el manejador ya se ha ejecutado. |
| `@TransactionalEventListener` | Por defecto, **después de que la transacción se confirme** (`AFTER_COMMIT`). Es lo adecuado para efectos externos como enviar correos: nunca se envía un correo de un pedido que al final no se guardó. |

> Los manejadores de `@TransactionalEventListener(AFTER_COMMIT)` se ejecutan cuando la transacción ya ha terminado. Si el manejador necesita **guardar** algo en la base de datos, debe abrir su propia transacción (por ejemplo, con `@Transactional(propagation = Propagation.REQUIRES_NEW)`).

### Que el agregado registre sus propios eventos: `AbstractAggregateRoot`

Con la opción anterior, el **servicio** crea el evento. Para que sea el **agregado** quien lo registre (como en el ejemplo en Java puro), Spring Data ofrece la clase `AbstractAggregateRoot`. Los eventos registrados se publican **automáticamente** cuando se llama a `save(...)` del repositorio:

```java
@Entity
public class Pedido extends AbstractAggregateRoot<Pedido> {

    @Id
    private UUID id;
    private String cliente;
    private BigDecimal total;
    private boolean confirmado;

    protected Pedido() { }

    public void confirmar() {
        if (confirmado) {
            throw new IllegalStateException("Ya estaba confirmado");
        }
        confirmado = true;
        registerEvent(new PedidoConfirmado(id, cliente, total, Instant.now()));
    }
}
```

```java
@Transactional
public void ejecutar(UUID id) {
    Pedido pedido = pedidos.findById(id).orElseThrow();
    pedido.confirmar();
    pedidos.save(pedido);    // ← al guardar, Spring publica PedidoConfirmado
}
```

> ⚠️ Los eventos solo se publican al llamar a `save` (o `saveAll`, `delete`…) del repositorio. Si confías en el guardado automático de JPA sin llamar a `save`, **no se publicarán**.

### No perder eventos: Spring Modulith

Si la aplicación se cae justo después de guardar el pedido y antes de enviar el correo, el evento se pierde. **Spring Modulith** incluye un **registro de publicación de eventos** que guarda en la base de datos, dentro de la misma transacción, qué eventos quedan pendientes de procesar, y los reintenta al volver a arrancar.

## 8. Eventos de dominio y eventos de integración

| | **Evento de dominio** | **Evento de integración** |
|---|---|---|
| **Quién lo escucha** | Partes de la **misma aplicación** (o del mismo contexto delimitado). | **Otras aplicaciones** o microservicios. |
| **Cómo viaja** | En memoria (como en los ejemplos anteriores). | Por un sistema de mensajería: Kafka, RabbitMQ… |
| **Formato** | Objetos de Java del propio dominio. | Mensajes en JSON (o similar), con un formato estable y versionado. |
| **Puede cambiar libremente** | Sí, solo afecta a tu código. | No: otros sistemas dependen de él. |

Lo habitual es que un evento de dominio se **traduzca** a un evento de integración cuando otro sistema necesita saberlo. Para no perder mensajes entre la base de datos y el sistema de mensajería se usa el **patrón *outbox*** (bandeja de salida): el mensaje se guarda en una tabla en la misma transacción que los datos, y un proceso aparte lo envía. Ver [Microservicios](<../15 - Arquitectura/Microservicios.md>).

## 9. El registro de eventos y el *Event Sourcing*

Fowler describe un estilo de sistema en el que **toda la información que llega** (pantallas, mensajes, cambios en la base de datos) se convierte en eventos de dominio y se guarda en un **registro de eventos** (*event log*). Un procesador lee ese registro y actúa en consecuencia.

Ventajas de guardar los eventos:

- El registro sirve como **auditoría**: se sabe exactamente qué pasó y cuándo.
- Los **errores se corrigen con eventos nuevos**, no borrando los antiguos. Fowler llama a esto **evento retroactivo** (*retroactive event*): si un cargo era incorrecto, se registra un evento que lo corrige, y el historial sigue intacto, como en la contabilidad tradicional.

Llevado al extremo, este enfoque se llama ***Event Sourcing***: el estado de un agregado **no se guarda directamente**, sino que se reconstruye «reproduciendo» todos sus eventos desde el principio (como el saldo de una cuenta, que se obtiene sumando todos sus movimientos). Fowler indica que los eventos de dominio son un requisito previo para el *Event Sourcing*. Es una técnica potente pero compleja, y no hace falta para aprovechar los eventos de dominio.

## 10. Errores frecuentes

- **Nombres en imperativo** (`ConfirmarPedido`) o genéricos (`PedidoActualizado`).
- **Eventos modificables**: un hecho del pasado no debe cambiar. Usa *records*.
- **Publicar antes de guardar**: se envía el correo de un pedido que al final no se guardó por un error.
- **Hacer el trabajo pesado dentro del agregado**: enviar correos o llamar a otros sistemas desde `confirmar()` en lugar de anotar el evento.
- **Meter en el evento objetos modificables del dominio** (la entidad `Pedido` entera). El evento debe contener datos inmutables: identificadores y valores.
- **Encadenar decenas de eventos** que disparan otros eventos hasta que nadie entiende el flujo.
- **Confiar en que nunca se pierde un evento** cuando el manejador hace algo crítico, sin un mecanismo de reintento.

## 11. Ejercicios

### Ejercicio 1: nombrar eventos

Convierte estas frases del negocio en nombres de eventos de dominio: «el cliente paga el pedido», «el repartidor entrega el paquete», «el producto se queda sin existencias», «el cliente cambia su contraseña».

<details>
<summary>Solución</summary>

`PedidoPagado`, `PaqueteEntregado`, `ProductoAgotado` (o `StockAgotado`), `ContrasenaCambiada`.

</details>

### Ejercicio 2: un nuevo evento

Añade al ejemplo en Java puro un evento `PedidoEnviado(String pedido, String transportista, Instant ocurridoEn)`, un método `enviar(String transportista, Clock reloj)` en `Pedido` (solo si está confirmado) y un manejador que imprima «[correo] tu pedido va con …». ¿Qué te dice el compilador del `switch` del auditor si olvidas añadir el nuevo caso?

<details>
<summary>Solución</summary>

Hay que añadir `PedidoEnviado` a la lista `permits` de `EventoDominio`. Si se olvida el caso en el `switch` del auditor, el compilador da un error indicando que el `switch` **no cubre todos los valores posibles**. Es una de las ventajas de usar una interfaz `sealed`.

</details>

## 12. Glosario

| Término | Significado |
|---|---|
| **Evento de dominio** | Objeto inmutable que representa un hecho del negocio que ya ha ocurrido. |
| **Orden** (*command*) | Petición para que algo ocurra; se puede rechazar. |
| **Manejador** (*handler*) | Código que reacciona a un tipo de evento. |
| **Publicar** | Entregar un evento a todos los manejadores interesados. |
| **Coherencia eventual** | Los datos acaban cuadrando poco después, cuando los manejadores reaccionan. |
| **Evento de integración** | Mensaje que se envía a otras aplicaciones para comunicarles un hecho. |
| **Patrón *outbox*** | Guardar los mensajes pendientes en la base de datos, en la misma transacción que los datos, para enviarlos después sin perder ninguno. |
| **Registro de eventos** | Lista ordenada de todos los eventos que han ocurrido. |
| **Evento retroactivo** | Evento nuevo que corrige uno anterior sin borrarlo. |
| ***Event Sourcing*** | Técnica que guarda los eventos en lugar del estado y reconstruye el estado a partir de ellos. |

## 13. Referencias

- Martin Fowler — Domain Event: <https://martinfowler.com/eaaDev/DomainEvent.html>
- Martin Fowler — What do you mean by "Event-Driven"?: <https://martinfowler.com/articles/201701-event-driven.html>
- Martin Fowler — Event Sourcing: <https://martinfowler.com/eaaDev/EventSourcing.html>
- Spring Framework — Eventos estándar y personalizados (`ApplicationEventPublisher`, `@EventListener`): <https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html#context-functionality-events>
- Spring Framework — Eventos ligados a transacciones (`@TransactionalEventListener`): <https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html>
- Spring Data — Publicar eventos desde las raíces de agregado: <https://docs.spring.io/spring-data/commons/reference/repositories/core-domain-events.html>
- Spring Modulith — Eventos: <https://docs.spring.io/spring-modulith/reference/events.html>
