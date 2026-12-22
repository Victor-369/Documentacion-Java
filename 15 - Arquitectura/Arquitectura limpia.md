# Arquitectura limpia (*Clean Architecture*)

> Versión de referencia: **Java 25 (LTS)** o superior, con **Spring Boot 4**. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25.
>
> Documentos relacionados: [Arquitectura hexagonal](<Arquitectura hexagonal.md>) · [Arquitectura por capas](<Arquitectura por capas.md>) · [Arquitectura avanzada](<Arquitectura avanzada.md>) · [Diseño guiado por el dominio (DDD)](<../16 - Diseno guiado por el dominio/Diseno guiado por el dominio (DDD).md>) · [Principios SOLID](<../07 - Diseno/Principios/Principio SOLID.md>)

## Índice

1. [Origen: separar lo importante de los detalles](#1-origen-separar-lo-importante-de-los-detalles)
2. [La primera idea (2011): interactores y estructuras de datos simples](#2-la-primera-idea-2011-interactores-y-estructuras-de-datos-simples)
3. [Los círculos de la arquitectura limpia (2012)](#3-los-círculos-de-la-arquitectura-limpia-2012)
4. [La regla de dependencia](#4-la-regla-de-dependencia)
5. [Cruzar las fronteras](#5-cruzar-las-fronteras)
6. [Qué datos cruzan las fronteras](#6-qué-datos-cruzan-las-fronteras)
7. [Ejemplo completo en Java puro](#7-ejemplo-completo-en-java-puro)
8. [Una arquitectura que «grita» el negocio](#8-una-arquitectura-que-grita-el-negocio)
9. [Arquitectura limpia con Spring Boot](#9-arquitectura-limpia-con-spring-boot)
10. [Arquitectura limpia y arquitectura hexagonal](#10-arquitectura-limpia-y-arquitectura-hexagonal)
11. [Desacoplar sin diseñarlo todo por adelantado](#11-desacoplar-sin-diseñarlo-todo-por-adelantado)
12. [Ventajas e inconvenientes](#12-ventajas-e-inconvenientes)
13. [Errores frecuentes](#13-errores-frecuentes)
14. [Glosario](#14-glosario)
15. [Referencias](#15-referencias)

---

## 1. Origen: separar lo importante de los detalles

**Robert C. Martin** («Uncle Bob»), uno de los autores más influyentes en diseño de software y autor de los principios [SOLID](<../07 - Diseno/Principios/Principio SOLID.md>), publicó en 2011 y 2012 dos artículos en los que propuso la **arquitectura limpia** (*Clean Architecture*). Más tarde la desarrolló en el libro *Clean Architecture* (2017).

No partió de cero: reunió las ideas comunes de varias arquitecturas anteriores, como la [arquitectura hexagonal](<Arquitectura hexagonal.md>) de Alistair Cockburn, la arquitectura cebolla de Jeffrey Palermo y las arquitecturas DCI y BCE. Todas perseguían lo mismo: **separar las reglas del negocio de los detalles técnicos**.

Según Martin, un sistema construido así es:

| Cualidad | Qué significa |
|---|---|
| **Independiente de los *frameworks*** | Los *frameworks* (Spring, por ejemplo) son herramientas que se usan, no una jaula en la que meter el sistema. |
| **Fácil de probar** | Las reglas de negocio se prueban sin interfaz, sin base de datos, sin servidor web. |
| **Independiente de la interfaz de usuario** | Se puede cambiar la web por una aplicación de consola sin tocar las reglas. |
| **Independiente de la base de datos** | Se puede cambiar PostgreSQL por MongoDB sin tocar las reglas. |
| **Independiente de cualquier agente externo** | Las reglas no saben nada del mundo exterior. |

> **Analogía:** una casa. Los cimientos y la estructura (las reglas del negocio) se diseñan para durar décadas. Los muebles, la pintura y los electrodomésticos (la web, la base de datos, los *frameworks*) se cambian cada pocos años. Una buena casa permite cambiar la nevera sin tocar los cimientos. Una mala casa tiene la nevera empotrada en un muro de carga.

## 2. La primera idea (2011): interactores y estructuras de datos simples

En su primer artículo sobre el tema, Martin describe cómo debería viajar una petición web por la aplicación, para que las reglas del negocio no dependan de la web:

```
  Petición HTTP
       │
       ▼
 ┌────────────┐  estructura de datos   ┌────────────┐  usa  ┌─────────────────┐
 │ Controlador│ ─────── simple ──────▶ │ Interactor │ ────▶ │ Objetos de      │
 │            │   (petición)           │ (caso de   │       │ negocio         │
 └────────────┘                        │  uso)      │       │ (entidades)     │
                                       └─────┬──────┘       └─────────────────┘
                                             │ estructura de datos simple (respuesta)
                                             ▼
                                       ┌────────────┐
                                       │   Vista    │  solo muestra la respuesta
                                       └────────────┘
```

1. El **controlador** recibe la petición HTTP, la **desempaqueta** y la convierte en una **estructura de datos simple**, sin nada de HTTP.
2. Pasa esa estructura a un **interactor**, un objeto que representa **un caso de uso** («cancelar pedido»).
3. El interactor **aplica el caso de uso** llamando a los **objetos de negocio** (las entidades).
4. El interactor reúne el resultado en **otra estructura de datos simple** y la devuelve.
5. La **vista** solo lee esa estructura y la muestra. **No conoce los objetos de negocio.**

Así, las reglas de negocio no saben nada de HTTP ni de HTML, y **se pueden probar sin servidor web ni *framework***.

## 3. Los círculos de la arquitectura limpia (2012)

En el artículo de 2012, *The Clean Architecture*, Martin dibujó la idea como **círculos concéntricos**. Cuanto más al centro, **más importante y más estable** es el código; cuanto más afuera, más **técnico y cambiante**.

```
 ┌───────────────────────────────────────────────────────────────────┐
 │ 4. FRAMEWORKS Y DRIVERS                                           │
 │    Web, base de datos, interfaz, dispositivos, librerías externas │
 │   ┌───────────────────────────────────────────────────────────┐   │
 │   │ 3. ADAPTADORES DE INTERFAZ                                │   │
 │   │    Controladores, presentadores, pasarelas (gateways)     │   │
 │   │   ┌───────────────────────────────────────────────────┐   │   │
 │   │   │ 2. CASOS DE USO                                   │   │   │
 │   │   │    Reglas de negocio de la aplicación             │   │   │
 │   │   │   ┌───────────────────────────────────────────┐   │   │   │
 │   │   │   │ 1. ENTIDADES                              │   │   │   │
 │   │   │   │    Reglas de negocio de la empresa        │   │   │   │
 │   │   │   └───────────────────────────────────────────┘   │   │   │
 │   │   └───────────────────────────────────────────────────┘   │   │
 │   └───────────────────────────────────────────────────────────┘   │
 └───────────────────────────────────────────────────────────────────┘
                 Las dependencias apuntan siempre HACIA DENTRO
```

| Círculo | Qué contiene | Ejemplo en una tienda | ¿Cuándo cambia? |
|---|---|---|---|
| **1. Entidades** | Las **reglas de negocio de la empresa**: las que existirían aunque no hubiera ningún programa. Pueden ser objetos con métodos o funciones y estructuras de datos. | `Pedido` con la regla «un pedido enviado no se puede cancelar». | Muy pocas veces: solo si cambia el propio negocio. |
| **2. Casos de uso** | Las **reglas de negocio de la aplicación**: cómo se usa el programa. Orquestan el flujo de datos hacia y desde las entidades. | `CancelarPedido`: busca el pedido, le pide que se cancele, lo guarda y prepara la respuesta. | Cuando cambia lo que la aplicación ofrece. |
| **3. Adaptadores de interfaz** | **Convierten** los datos entre el formato que conviene a los casos de uso y el que conviene a lo externo (web, base de datos). | Controladores, presentadores, vistas-modelo, pasarelas (repositorios). Aquí vive todo lo relacionado con SQL o JSON. | Cuando cambia la forma de mostrar o guardar. |
| **4. *Frameworks* y *drivers*** | Las **herramientas**: el *framework* web, la base de datos, el servidor. Martin lo llama «donde van todos los detalles». Suele haber poco código propio aquí, solo el «pegamento». | Spring Boot, Tomcat, PostgreSQL, Hibernate. | Con cada versión nueva de la tecnología. |

> Martin aclara que **no hay que tener exactamente cuatro círculos**: es un esquema. Lo que no cambia es la regla de dependencia.

## 4. La regla de dependencia

Es la regla que hace que todo funcione:

> **Las dependencias del código fuente solo pueden apuntar hacia dentro.** Nada de un círculo interior puede saber nada de algo de un círculo exterior.

En la práctica, en Java:

- Una clase de un círculo interior **no puede importar** una clase de un círculo exterior.
- Un círculo interior **no puede mencionar el nombre** de nada que esté fuera: ni clases, ni funciones, ni variables.
- Los **formatos de datos** de fuera (una fila de la base de datos, un JSON, una clase generada por un *framework*) **no deben entrar** en los círculos interiores.

```java
// ✘ El caso de uso (círculo 2) conoce a Spring MVC y a JPA (círculo 4)
import org.springframework.http.ResponseEntity;
import jakarta.persistence.EntityManager;

// ✔ El caso de uso solo conoce entidades e interfaces propias
import com.ejemplo.tienda.pedidos.entidades.Pedido;
import com.ejemplo.tienda.pedidos.casosdeuso.PedidosGateway;
```

## 5. Cruzar las fronteras

Hay un problema aparente. El flujo de una petición **entra** por el controlador (fuera), pasa por el caso de uso (dentro) y **sale** por el presentador (fuera). Si el caso de uso tiene que llamar al presentador, ¿no estaría el interior dependiendo del exterior?

La solución es el **principio de inversión de dependencias** (la «D» de SOLID):

1. El caso de uso **define una interfaz** (un **puerto de salida**, al que Martin llama *output boundary*) con lo que necesita: «presentar el resultado».
2. El presentador, que está fuera, **implementa esa interfaz**.
3. El caso de uso llama a la interfaz, sin saber quién hay detrás.

```
            FLUJO DE CONTROL ──────────────────────────────────────────▶

 ┌────────────┐        ┌──────────────────────┐        ┌──────────────┐
 │ Controlador│ ─usa─▶ │ «interfaz»           │        │ Presentador  │
 │  (fuera)   │        │ Puerto de entrada    │        │   (fuera)    │
 └────────────┘        └──────────▲───────────┘        └──────┬───────┘
                                  │ implementa                │ implementa
                       ┌──────────┴───────────┐        ┌──────▼───────────────┐
                       │ Interactor           │ ─usa─▶ │ «interfaz»           │
                       │ (caso de uso, dentro)│        │ Puerto de salida     │
                       └──────────────────────┘        │ (dentro)             │
                                                       └──────────────────────┘

            DEPENDENCIAS DEL CÓDIGO: siempre hacia las interfaces de DENTRO
```

El **flujo de control** va de fuera a dentro y de vuelta a fuera, pero las **dependencias del código** siempre apuntan hacia dentro. Es exactamente lo mismo que los puertos y adaptadores de la [arquitectura hexagonal](<Arquitectura hexagonal.md>).

## 6. Qué datos cruzan las fronteras

Martin es muy concreto: lo que cruza de un círculo a otro deben ser **estructuras de datos simples y aisladas**, con el formato que más le convenga al círculo **interior**. No deben cruzar:

- **Las entidades** del dominio hacia la vista (la vista no debe conocer los objetos de negocio).
- **Las filas de la base de datos** ni las clases que genere un *framework* hacia los casos de uso.
- **Los objetos de petición HTTP** hacia los casos de uso.

En Java 25 estas estructuras de datos simples son, de forma natural, **`record`**: inmutables, sin lógica y sin dependencias.

```java
// Datos que entran al caso de uso (modelo de petición)
record SolicitudCancelacion(String pedidoId) {}

// Datos que salen del caso de uso (modelo de respuesta)
record RespuestaCancelacion(String pedidoId, String estado, BigDecimal reembolso) {}
```

## 7. Ejemplo completo en Java puro

Caso de uso: **cancelar un pedido**. Si el pedido ya se ha enviado, no se puede cancelar. Si se cancela, se reembolsa el importe pagado.

```java
import java.math.BigDecimal;
import java.util.HashMap;
import java.util.Map;
import java.util.Optional;

// ═════════════ CÍRCULO 1: ENTIDADES (reglas de la empresa) ═════════════

enum Estado { PAGADO, ENVIADO, CANCELADO }

class Pedido {
    private final String id;
    private final BigDecimal importe;
    private Estado estado;

    Pedido(String id, BigDecimal importe, Estado estado) {
        this.id = id;
        this.importe = importe;
        this.estado = estado;
    }

    boolean sePuedeCancelar() {
        return estado == Estado.PAGADO;
    }

    BigDecimal cancelar() {                  // devuelve lo que hay que reembolsar
        if (!sePuedeCancelar()) {
            throw new IllegalStateException("El pedido " + id + " no se puede cancelar");
        }
        estado = Estado.CANCELADO;
        return importe;
    }

    String id() { return id; }
    Estado estado() { return estado; }
}

// ═════════════ CÍRCULO 2: CASOS DE USO (reglas de la aplicación) ═════════════

// Estructuras de datos simples que cruzan la frontera
record SolicitudCancelacion(String pedidoId) {}
record RespuestaCancelacion(String pedidoId, String estado, BigDecimal reembolso) {}

// Puerto de entrada: lo que ofrece el caso de uso
interface CancelarPedidoEntrada {
    void cancelar(SolicitudCancelacion solicitud);
}

// Puerto de salida hacia la presentación: lo define el caso de uso
interface CancelarPedidoSalida {
    void pedidoCancelado(RespuestaCancelacion respuesta);
    void pedidoNoEncontrado(String pedidoId);
    void cancelacionNoPermitida(String pedidoId, String estadoActual);
}

// Puerto de salida hacia los datos: lo define el caso de uso
interface PedidosGateway {
    Optional<Pedido> buscar(String id);
    void guardar(Pedido pedido);
}

// El interactor: implementa el caso de uso
class CancelarPedidoInteractor implements CancelarPedidoEntrada {
    private final PedidosGateway pedidos;
    private final CancelarPedidoSalida salida;

    CancelarPedidoInteractor(PedidosGateway pedidos, CancelarPedidoSalida salida) {
        this.pedidos = pedidos;
        this.salida = salida;
    }

    @Override
    public void cancelar(SolicitudCancelacion solicitud) {
        var encontrado = pedidos.buscar(solicitud.pedidoId());
        if (encontrado.isEmpty()) {
            salida.pedidoNoEncontrado(solicitud.pedidoId());
            return;
        }
        var pedido = encontrado.get();
        if (!pedido.sePuedeCancelar()) {
            salida.cancelacionNoPermitida(pedido.id(), pedido.estado().name());
            return;
        }
        var reembolso = pedido.cancelar();
        pedidos.guardar(pedido);
        salida.pedidoCancelado(new RespuestaCancelacion(pedido.id(), pedido.estado().name(), reembolso));
    }
}

// ═════════════ CÍRCULO 3: ADAPTADORES DE INTERFAZ ═════════════

// Controlador: convierte la "petición web" en una solicitud simple
class PedidoController {
    private final CancelarPedidoEntrada casoDeUso;

    PedidoController(CancelarPedidoEntrada casoDeUso) {
        this.casoDeUso = casoDeUso;
    }

    void delete(String ruta) {                       // por ejemplo, "DELETE /pedidos/P-1"
        var id = ruta.substring(ruta.lastIndexOf('/') + 1);
        casoDeUso.cancelar(new SolicitudCancelacion(id));
    }
}

// Modelo de vista: lo que la pantalla necesita, ya preparado
record VistaRespuesta(int codigoHttp, String mensaje) {}

// Presentador: convierte la respuesta del caso de uso en algo que se pueda mostrar
class PedidoPresenter implements CancelarPedidoSalida {
    private VistaRespuesta vista;

    @Override
    public void pedidoCancelado(RespuestaCancelacion r) {
        vista = new VistaRespuesta(200, "Pedido " + r.pedidoId() + " cancelado. Te devolvemos " + r.reembolso() + " €.");
    }

    @Override
    public void pedidoNoEncontrado(String pedidoId) {
        vista = new VistaRespuesta(404, "No existe el pedido " + pedidoId + ".");
    }

    @Override
    public void cancelacionNoPermitida(String pedidoId, String estadoActual) {
        vista = new VistaRespuesta(409, "El pedido " + pedidoId + " está " + estadoActual.toLowerCase() + " y ya no se puede cancelar.");
    }

    VistaRespuesta vista() { return vista; }
}

// Pasarela: en un proyecto real hablaría con la base de datos; aquí, un mapa en memoria
class PedidosEnMemoria implements PedidosGateway {
    private final Map<String, Pedido> datos = new HashMap<>();

    @Override
    public Optional<Pedido> buscar(String id) { return Optional.ofNullable(datos.get(id)); }

    @Override
    public void guardar(Pedido pedido) { datos.put(pedido.id(), pedido); }
}

// ═════════════ CÍRCULO 4: FRAMEWORKS Y DRIVERS (aquí, el main) ═════════════

void main() {
    var pedidos = new PedidosEnMemoria();
    pedidos.guardar(new Pedido("P-1", new BigDecimal("49.90"), Estado.PAGADO));
    pedidos.guardar(new Pedido("P-2", new BigDecimal("120.00"), Estado.ENVIADO));

    // El "framework" conecta todas las piezas
    var presentador = new PedidoPresenter();
    var controlador = new PedidoController(new CancelarPedidoInteractor(pedidos, presentador));

    for (var ruta : new String[] {"DELETE /pedidos/P-1", "DELETE /pedidos/P-2", "DELETE /pedidos/P-9", "DELETE /pedidos/P-1"}) {
        controlador.delete(ruta);
        var vista = presentador.vista();
        IO.println(ruta + " → " + vista.codigoHttp() + " " + vista.mensaje());
    }
}
```

Salida:

```
DELETE /pedidos/P-1 → 200 Pedido P-1 cancelado. Te devolvemos 49.90 €.
DELETE /pedidos/P-2 → 409 El pedido P-2 está enviado y ya no se puede cancelar.
DELETE /pedidos/P-9 → 404 No existe el pedido P-9.
DELETE /pedidos/P-1 → 409 El pedido P-1 está cancelado y ya no se puede cancelar.
```

Recorrido de una petición:

1. El **controlador** recibe la ruta, extrae el id y crea una `SolicitudCancelacion` (sin nada de HTTP).
2. El **interactor** busca el pedido mediante la pasarela, aplica la regla del negocio (que está en la **entidad** `Pedido`) y entrega el resultado al **puerto de salida**.
3. El **presentador** decide **cómo se muestra**: el código HTTP y el texto. Ni la entidad ni el caso de uso saben qué es un 409.
4. El `main` (el «*framework*») es el único que conoce todas las piezas y las conecta.

## 8. Una arquitectura que «grita» el negocio

En otro artículo, *Screaming Architecture* (2011), Martin propone una prueba sencilla: al abrir las carpetas de un proyecto, **¿qué te cuentan?**

- Si lo primero que ves es `controller`, `service`, `repository`, `config`… la arquitectura grita «**¡soy una aplicación Spring!**».
- Si lo primero que ves es `pedidos`, `catalogo`, `pagos`, `envios`… grita «**¡soy una tienda en línea!**».

Una arquitectura limpia debería **gritar el negocio**, no el *framework*. Por eso el primer nivel de carpetas suele organizarse **por funcionalidad** (*package by feature*, ver [Arquitectura avanzada](<Arquitectura avanzada.md>)) y, **dentro** de cada funcionalidad, por círculos.

## 9. Arquitectura limpia con Spring Boot

### Estructura de paquetes

```
com.ejemplo.tienda
└── pedidos/                              ← la funcionalidad (grita el negocio)
    ├── entidades/                        ← círculo 1: Java puro
    │   └── Pedido.java
    ├── casosdeuso/                       ← círculo 2: Java puro
    │   ├── CancelarPedido.java           (interactor)
    │   ├── SolicitudCancelacion.java     (record)
    │   ├── RespuestaCancelacion.java     (record)
    │   └── PedidosGateway.java           (puerto de salida)
    ├── adaptadores/                      ← círculo 3
    │   ├── web/PedidoController.java     (@RestController)
    │   └── persistencia/
    │       ├── PedidoJpaEntity.java      (@Entity)
    │       ├── PedidoJpaRepository.java  (Spring Data)
    │       └── PedidosGatewayJpa.java    (implementa PedidosGateway)
    └── configuracion/                    ← círculo 4: el "pegamento"
        └── PedidosConfig.java            (@Configuration que crea los beans)
```

### Simplificación habitual: el caso de uso devuelve la respuesta

En las APIs REST con Spring es muy común **no usar un presentador** separado: el caso de uso **devuelve** el modelo de respuesta y el controlador lo convierte en la respuesta HTTP. Los errores se comunican con **excepciones del dominio**, que un manejador global traduce a códigos HTTP (ver [Gestión de errores](<../14 - Spring-Boot/APIs-REST/Gestion de errores.md>)).

```java
// Círculo 2: el caso de uso devuelve un record
public class CancelarPedido {

    private final PedidosGateway pedidos;

    public CancelarPedido(PedidosGateway pedidos) {
        this.pedidos = pedidos;
    }

    public RespuestaCancelacion ejecutar(SolicitudCancelacion solicitud) {
        Pedido pedido = pedidos.buscar(solicitud.pedidoId())
                .orElseThrow(() -> new PedidoNoEncontradoException(solicitud.pedidoId()));
        BigDecimal reembolso = pedido.cancelar();    // la entidad lanza su excepción si no se puede
        pedidos.guardar(pedido);
        return new RespuestaCancelacion(pedido.id(), pedido.estado().name(), reembolso);
    }
}
```

```java
// Círculo 3: el controlador traduce HTTP ⇄ caso de uso
@RestController
@RequestMapping("/api/v1/pedidos")
class PedidoController {

    private final CancelarPedido cancelarPedido;

    PedidoController(CancelarPedido cancelarPedido) {
        this.cancelarPedido = cancelarPedido;
    }

    @DeleteMapping("/{id}")
    RespuestaCancelacion cancelar(@PathVariable String id) {
        return cancelarPedido.ejecutar(new SolicitudCancelacion(id));
    }
}
```

```java
// Círculo 4: Spring conecta las piezas sin que los círculos interiores lo sepan
@Configuration
class PedidosConfig {

    @Bean
    CancelarPedido cancelarPedido(PedidosGateway pedidos) {
        return new CancelarPedido(pedidos);
    }
}
```

Es una simplificación razonable: se pierde la separación estricta entre caso de uso y presentación, pero el caso de uso **sigue sin saber nada de HTTP**. Usa el presentador cuando la misma operación tenga que mostrarse de formas muy distintas (web, móvil, informe en PDF…).

Las reglas de dependencia se pueden vigilar con **ArchUnit**, exactamente igual que en la [arquitectura hexagonal](<Arquitectura hexagonal.md#11-vigilar-las-reglas-con-archunit>), cambiando los nombres de los paquetes.

## 10. Arquitectura limpia y arquitectura hexagonal

Son **dos formas de contar la misma idea**. Esta tabla relaciona sus términos:

| Arquitectura limpia | Arquitectura hexagonal | En Java / Spring |
|---|---|---|
| Entidades | Dominio (dentro del hexágono) | Clases y *records* de Java puro. |
| Casos de uso (interactores) | Aplicación (dentro del hexágono) | Clases de Java puro (o `@Service`). |
| *Input boundary* | Puerto de entrada (conductor) | Interfaz o clase del caso de uso. |
| *Output boundary* / *gateway* | Puerto de salida (conducido) | Interfaz definida por el caso de uso. |
| Controladores | Adaptadores de entrada | `@RestController`, consumidores de mensajes. |
| Presentadores y vistas | Adaptadores de entrada (la parte de respuesta) | Conversión a DTO, `ResponseEntity`. |
| Pasarelas (*gateways*) | Adaptadores de salida | Repositorios JPA o MongoDB, clientes HTTP. |
| *Frameworks* y *drivers* | El exterior del hexágono | Spring Boot, Tomcat, PostgreSQL. |
| Regla de dependencia | Dentro no depende de fuera | Inversión de dependencias. |

La diferencia principal es de énfasis: la **hexagonal** se centra en la **frontera** entre dentro y fuera, y en que puede haber muchos tipos de actores a cada lado. La **limpia** **detalla el interior**, separando las reglas de la empresa (entidades) de las de la aplicación (casos de uso), y da nombre a cada pieza del recorrido.

## 11. Desacoplar sin diseñarlo todo por adelantado

En el artículo de 2011, Martin hace dos aclaraciones importantes:

- **No hace falta un gran diseño inicial.** Rechaza expresamente el «gran diseño por adelantado» (*Big Design Up Front*): el desacoplamiento se hace **sobre la marcha**, a medida que se escribe el código, separando reglas de negocio e interfaz desde el principio.
- **Desacoplar no frena el desarrollo; lo acelera**, porque permite probar las reglas sin arrancar el servidor ni la base de datos.

Y una idea que resume el propósito de toda buena arquitectura:

> Una buena arquitectura **permite aplazar las decisiones importantes** (qué base de datos, qué *framework*, qué servidor), aunque no obliga a aplazarlas.

Por ejemplo, con la arquitectura limpia se puede desarrollar toda la lógica de la tienda guardando los pedidos en memoria y decidir más tarde, con más información, si conviene PostgreSQL o MongoDB.

## 12. Ventajas e inconvenientes

| Ventajas | Inconvenientes |
|---|---|
| Las reglas de negocio no dependen de ninguna tecnología. | Muchas clases y conversiones entre círculos. |
| Pruebas rápidas y sencillas de entidades y casos de uso. | Curva de aprendizaje: hay que entender bien la regla de dependencia. |
| Se puede cambiar de *framework*, base de datos o interfaz con un coste acotado. | Excesiva para aplicaciones pequeñas o CRUD sin reglas. |
| La estructura del proyecto cuenta qué hace la aplicación. | Riesgo de seguir el dibujo «al pie de la letra» y crear capas vacías que no aportan nada. |
| Permite aplazar decisiones técnicas. | |

## 13. Errores frecuentes

- **Las entidades llevan anotaciones de JPA o Jackson** y se devuelven tal cual en la API, de modo que el formato del JSON y el de la base de datos quedan atados al dominio (a veces es una concesión aceptable, pero debe ser consciente).
- **El caso de uso devuelve `ResponseEntity`** o lanza `ResponseStatusException`: HTTP se ha colado en el círculo 2.
- **Pasar la entidad a la vista** en lugar de una estructura de datos simple.
- **Un caso de uso enorme** («GestionarPedidos») en lugar de uno por operación («CancelarPedido», «ConfirmarPedido»).
- **Crear todos los círculos e interfaces aunque no haya nada dentro**: pasar datos de clase en clase sin que ninguna aporte nada (el antipatrón «sumidero» de la [arquitectura avanzada](<Arquitectura avanzada.md>)).
- **Paquetes con los nombres correctos pero dependencias incorrectas**: lo que importa es hacia dónde apuntan las importaciones, no cómo se llaman las carpetas.

## 14. Glosario

| Término | Significado |
|---|---|
| **Arquitectura limpia** | Arquitectura en círculos concéntricos en la que las dependencias solo apuntan hacia dentro. |
| **Regla de dependencia** | Nada de un círculo interior puede conocer algo de un círculo exterior. |
| **Entidad** (en arquitectura limpia) | Objeto con las reglas de negocio de la empresa, independientes de la aplicación. |
| **Caso de uso / interactor** | Objeto que implementa una operación concreta de la aplicación orquestando las entidades. |
| **Frontera** (*boundary*) | Interfaz que separa dos círculos; puede ser de entrada o de salida. |
| **Presentador** | Adaptador que convierte la respuesta del caso de uso en un modelo de vista. |
| **Modelo de vista** | Estructura de datos con lo que la pantalla necesita, ya preparado para mostrar. |
| **Pasarela** (*gateway*) | Interfaz para acceder a datos externos; su implementación habla con la base de datos. |
| **Estructura de datos simple** | Objeto que solo transporta datos (en Java, un `record`). |
| ***Screaming Architecture*** | Idea de que la estructura del proyecto debe mostrar de qué trata el negocio. |

## 15. Referencias

- Robert C. Martin — Clean Architecture (2011): <https://blog.cleancoder.com/uncle-bob/2011/11/22/Clean-Architecture.html>
- Robert C. Martin — The Clean Architecture (2012): <https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html>
- Robert C. Martin — Screaming Architecture: <https://blog.cleancoder.com/uncle-bob/2011/09/30/Screaming-Architecture.html>
- Robert C. Martin — *Clean Architecture: A Craftsman's Guide to Software Structure and Design* (Prentice Hall, 2017).
- Baeldung — Clean Architecture with Spring Boot: <https://www.baeldung.com/spring-boot-clean-architecture>
- Alistair Cockburn — Hexagonal Architecture: <https://alistair.cockburn.us/hexagonal-architecture>
