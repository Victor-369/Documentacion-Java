# Aislamiento del modelo de dominio

> Versión de referencia: **Java 25 (LTS)** o superior. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25.
>
> Documentos relacionados: [Modelo de dominio anémico y rico](<Modelo de dominio anemico y rico.md>) · [Servicios de dominio](<Servicios de dominio.md>) · [Arquitectura hexagonal](<../15 - Arquitectura/Arquitectura hexagonal.md>) · [Arquitectura limpia](<../15 - Arquitectura/Arquitectura limpia.md>) · [Programación funcional](<../02 - Programacion funcional/Programacion funcional.md>)

## Índice

1. [La idea: un modelo que no sale de casa](#1-la-idea-un-modelo-que-no-sale-de-casa)
2. [¿Qué significa «aislado»?](#2-qué-significa-aislado)
3. [La prueba del dibujo](#3-la-prueba-del-dibujo)
4. [La regla de clausura](#4-la-regla-de-clausura)
5. [Ejemplo: un modelo que se escapa](#5-ejemplo-un-modelo-que-se-escapa)
6. [El mismo ejemplo, aislado](#6-el-mismo-ejemplo-aislado)
7. [Fugas habituales y cómo taparlas](#7-fugas-habituales-y-cómo-taparlas)
8. [¿Quién sí puede hablar con el exterior?](#8-quién-sí-puede-hablar-con-el-exterior)
9. [Núcleo puro y capa exterior](#9-núcleo-puro-y-capa-exterior)
10. [Beneficios](#10-beneficios)
11. [Cuando el aislamiento total no compensa](#11-cuando-el-aislamiento-total-no-compensa)
12. [Errores frecuentes](#12-errores-frecuentes)
13. [Glosario](#13-glosario)
14. [Referencias](#14-referencias)

---

## 1. La idea: un modelo que no sale de casa

> **Analogía:** el cocinero de un restaurante. Su trabajo es decidir cómo se prepara cada plato: cuánto tiempo, qué temperatura, en qué orden. **No sale al mercado** a comprar, **no atiende** a los clientes en la sala y **no cobra** en la caja. Otras personas le traen los ingredientes y se llevan los platos. Gracias a eso, el cocinero puede concentrarse en cocinar, y puedes cambiar de proveedor o de camarero sin que la receta cambie.

El **modelo de dominio** es el cocinero: contiene las reglas del negocio. Un modelo **aislado** se limita a **decidir**; no lee de la base de datos, no llama a otras aplicaciones, no lee ficheros ni envía correos. Todo eso lo hacen otras partes del programa, que le **traen los datos** y **ejecutan sus decisiones**.

## 2. ¿Qué significa «aislado»?

Vladimir Khorikov lo define con precisión: un modelo de dominio está aislado cuando **sus entidades y objetos de valor solo se comunican entre sí**. No hablan con nada que esté **fuera del proceso** del programa: base de datos, APIs de terceros, sistema de ficheros, reloj del sistema, colas de mensajes…

Es la versión «a pequeña escala» de lo que piden la [arquitectura hexagonal](<../15 - Arquitectura/Arquitectura hexagonal.md>) y la [arquitectura limpia](<../15 - Arquitectura/Arquitectura limpia.md>): **las dependencias apuntan hacia dentro**, hacia el dominio, y nunca hacia fuera.

```
   Mundo exterior: base de datos, APIs, ficheros, correo, reloj
 ┌──────────────────────────────────────────────────────────────┐
 │  Servicios de aplicación, repositorios, adaptadores          │
 │        (hablan con el exterior y con el dominio)             │
 │      ┌──────────────────────────────────────────────┐        │
 │      │   MODELO DE DOMINIO                          │        │
 │      │   Entidades y objetos de valor               │        │
 │      │   (solo hablan entre ellos)                  │        │
 │      └──────────────────────────────────────────────┘        │
 └──────────────────────────────────────────────────────────────┘
```

## 3. La prueba del dibujo

Khorikov propone una comprobación muy visual:

1. Dibuja en un papel las **entidades** y los **objetos de valor** de tu modelo.
2. Dibuja una flecha por cada clase que **usan** (que reciben, llaman o crean).
3. Si **alguna flecha sale del dibujo** hacia algo que no es del modelo (un repositorio, un cliente HTTP, una clase de un *framework*), el modelo **tiene una fuga**.

```
  ✔ Aislado                               ✘ Con fugas

  Pedido ──▶ LineaPedido                   Pedido ──▶ PedidoRepository  ──▶ (base de datos)
     │                                        │
     └──▶ Dinero                              └──▶ Direccion ──▶ ApiDeMapas ──▶ (internet)
```

## 4. La regla de clausura

Otra forma de comprobarlo es mirar los **métodos** del modelo. Khorikov lo formula así:

> **Todas las operaciones del modelo de dominio deben estar «cerradas» sobre sus entidades y objetos de valor.**

Es decir, los **parámetros** y los **valores devueltos** de los métodos de las entidades y objetos de valor deben ser:

- tipos básicos (`int`, `String`, `boolean`, `BigDecimal`, `Instant`…), o
- otras clases **del propio modelo**.

Nunca un repositorio, un `HttpClient`, un `JdbcTemplate`, una clase de una librería externa o un DTO de la API.

```java
// ✔ Cerrado: recibe y devuelve tipos del modelo o básicos
Dinero total();
void anadir(ProductoId producto, Dinero precio, int unidades);

// ✘ Abierto: recibe piezas del mundo exterior
void guardar(PedidoRepository repositorio);
void actualizarDesde(StripeCharge cargoDeStripe);
```

## 5. Ejemplo: un modelo que se escapa

Una tienda calcula los gastos de envío según la **distancia** entre el almacén y la dirección del cliente. Para obtener las coordenadas de una dirección hay que llamar a un servicio externo de mapas.

La tentación es que la propia `Direccion` llame al servicio de mapas, y que el `Pedido` se guarde a sí mismo:

```java
// ✘ VERSIÓN CON FUGAS (no hagas esto)

class Direccion {
    private final String texto;
    private final ApiDeMapas api;               // ← dependencia del mundo exterior

    Direccion(String texto, ApiDeMapas api) {
        this.texto = texto;
        this.api = api;
    }

    double kilometrosHasta(Coordenadas almacen) {
        Coordenadas aqui = api.geolocalizar(texto); // ← llamada por internet desde el dominio
        return aqui.distanciaKm(almacen);
    }
}

class Pedido {
    private final Direccion destino;
    private final PedidoRepository repositorio; // ← el dominio conoce la base de datos

    void confirmar() {
        estado = CONFIRMADO;
        repositorio.guardar(this);              // ← se guarda a sí mismo
    }
}
```

Problemas:

- **No se puede probar** `kilometrosHasta` sin conexión a internet (o sin preparar un objeto falso que imite la API).
- **Cada cálculo hace una llamada externa**: lento, puede fallar y puede costar dinero.
- **Es difícil saber qué hace realmente** `confirmar()`: ¿solo cambia el estado o también escribe en la base de datos?
- **El modelo cambia por motivos técnicos**: si cambias de proveedor de mapas o de base de datos, tienes que tocar las entidades.

## 6. El mismo ejemplo, aislado

La solución es invertir el reparto: el **servicio de aplicación** habla con el exterior, obtiene los datos y **se los pasa al dominio**, que solo calcula y decide.

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.HashMap;
import java.util.Map;

// ================= MODELO DE DOMINIO (aislado) =================

record Coordenadas(double latitud, double longitud) {
    double distanciaKm(Coordenadas otra) {
        // Fórmula del haversine: distancia sobre la superficie de la Tierra
        double radioTierra = 6371;
        double dLat = Math.toRadians(otra.latitud - latitud);
        double dLon = Math.toRadians(otra.longitud - longitud);
        double a = Math.pow(Math.sin(dLat / 2), 2)
                + Math.cos(Math.toRadians(latitud)) * Math.cos(Math.toRadians(otra.latitud))
                * Math.pow(Math.sin(dLon / 2), 2);
        return radioTierra * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    }
}

// La dirección ya NO llama a nadie: recibe sus coordenadas hechas
record Direccion(String texto, Coordenadas coordenadas) {}

record GastosDeEnvio(BigDecimal importe) {
    static GastosDeEnvio para(double km) {
        // Regla del negocio: 3 € fijos + 0,05 € por kilómetro; gratis a menos de 10 km
        if (km < 10) return new GastosDeEnvio(BigDecimal.ZERO.setScale(2));
        var importe = BigDecimal.valueOf(3).add(BigDecimal.valueOf(km).multiply(new BigDecimal("0.05")));
        return new GastosDeEnvio(importe.setScale(2, RoundingMode.HALF_UP));
    }
}

class Pedido {
    private final String id;
    private final Direccion destino;
    private GastosDeEnvio envio;
    private boolean confirmado;

    Pedido(String id, Direccion destino) {
        this.id = id;
        this.destino = destino;
    }

    // Recibe un dato del modelo (las coordenadas del almacén) y DECIDE
    void confirmar(Coordenadas almacen) {
        if (confirmado) throw new IllegalStateException("Ya confirmado");
        envio = GastosDeEnvio.para(destino.coordenadas().distanciaKm(almacen));
        confirmado = true;
    }

    String id() { return id; }
    GastosDeEnvio envio() { return envio; }
}

// ================= FUERA DEL DOMINIO =================

// "Puerto" hacia el servicio de mapas (en la realidad, lo implementaría un cliente HTTP)
interface Geolocalizador {
    Coordenadas localizar(String direccion);
}

interface Pedidos {
    void guardar(Pedido pedido);
}

// Servicio de aplicación: habla con el exterior y orquesta
class ConfirmarPedido {
    private static final Coordenadas ALMACEN_MADRID = new Coordenadas(40.4168, -3.7038);

    private final Geolocalizador geolocalizador;
    private final Pedidos pedidos;

    ConfirmarPedido(Geolocalizador geolocalizador, Pedidos pedidos) {
        this.geolocalizador = geolocalizador;
        this.pedidos = pedidos;
    }

    Pedido ejecutar(String id, String direccionTexto) {
        var coordenadas = geolocalizador.localizar(direccionTexto);         // exterior
        var pedido = new Pedido(id, new Direccion(direccionTexto, coordenadas));
        pedido.confirmar(ALMACEN_MADRID);                                    // dominio
        pedidos.guardar(pedido);                                             // exterior
        return pedido;
    }
}

void main() {
    // Implementaciones de prueba: sin internet ni base de datos
    Geolocalizador mapasDePrueba = direccion -> switch (direccion) {
        case "Gran Vía 1, Madrid" -> new Coordenadas(40.4199, -3.7016);
        case "Plaza de Cataluña, Barcelona" -> new Coordenadas(41.3870, 2.1701);
        default -> throw new IllegalArgumentException("Dirección desconocida");
    };
    Map<String, Pedido> baseDeDatosEnMemoria = new HashMap<>();
    Pedidos pedidos = p -> baseDeDatosEnMemoria.put(p.id(), p);

    var servicio = new ConfirmarPedido(mapasDePrueba, pedidos);
    IO.println("Madrid: " + servicio.ejecutar("P-1", "Gran Vía 1, Madrid").envio().importe() + " €");
    IO.println("Barcelona: " + servicio.ejecutar("P-2", "Plaza de Cataluña, Barcelona").envio().importe() + " €");
    IO.println("Pedidos guardados: " + baseDeDatosEnMemoria.keySet().stream().sorted().toList());

    // El dominio se prueba SOLO, sin servicio, sin mapas y sin base de datos
    var pedido = new Pedido("P-3", new Direccion("Toledo", new Coordenadas(39.8628, -4.0273)));
    pedido.confirmar(new Coordenadas(40.4168, -3.7038));
    IO.println("Toledo (prueba directa del dominio): " + pedido.envio().importe() + " €");
}
```

Salida:

```
Madrid: 0.00 €
Barcelona: 28.26 €
Pedidos guardados: [P-1, P-2]
Toledo (prueba directa del dominio): 6.37 €
```

Qué ha cambiado:

- `Direccion`, `Coordenadas`, `GastosDeEnvio` y `Pedido` **solo usan tipos básicos y clases del modelo**: cumplen la regla de clausura.
- La **llamada a los mapas** y el **guardado** los hace `ConfirmarPedido`, el servicio de aplicación.
- El dominio se puede **probar directamente**, en milisegundos, como muestra la última parte del programa.
- Cambiar de proveedor de mapas o de base de datos **no toca ni una línea del dominio**.

## 7. Fugas habituales y cómo taparlas

| Fuga | Por qué es un problema | Cómo taparla |
|---|---|---|
| **La entidad usa un repositorio** (`cliente.guardar()`, patrón *Active Record*). | Mezcla reglas y persistencia; no se puede probar sin base de datos. | El servicio de aplicación carga y guarda con el repositorio. |
| **Un objeto de valor llama a una API** (como la `Direccion` del ejemplo). | Lento, frágil y difícil de probar. | El servicio de aplicación obtiene el dato y se lo pasa ya resuelto. |
| **La entidad lee la hora del sistema** (`LocalDateTime.now()` dentro del método). | El resultado depende de cuándo se ejecute; las pruebas son impredecibles. | Pasar la fecha u hora como parámetro, o un `Clock` (ver [Fechas](<../05 - Fechas y horas/Fechas.md>)). |
| **Usar clases de una librería externa dentro del dominio** (por ejemplo, el objeto `Charge` del SDK de una pasarela de pago). | Khorikov lo llama **contaminación semántica**: el lenguaje de otro sistema invade el tuyo, y un cambio en la librería obliga a cambiar el dominio. | Traducir esas clases a objetos propios en la frontera (una **capa anticorrupción**, ver [DDD](<Diseno guiado por el dominio (DDD).md>)). |
| **Inyectar una interfaz en una entidad** para que «llame a algo» (`new Direccion(texto, geolocalizador)`). | Khorikov lo considera un truco: la dependencia sigue ahí, solo que escondida. | Pasar el **resultado**, no la herramienta para obtenerlo. |
| **Entidades que lanzan excepciones o devuelven códigos HTTP** (`ResponseStatusException`). | La capa web se ha colado en el dominio. | Excepciones propias del dominio, traducidas en el controlador (ver [Gestión de errores](<../14 - Spring-Boot/APIs-REST/Gestion de errores.md>)). |
| **Usar DTO de la API como objetos del dominio.** | Cambiar el JSON obliga a cambiar las reglas. | DTO en la capa web y conversión al dominio (ver [DTOs y validación](<../14 - Spring-Boot/APIs-REST/DTOs y validacion.md>)). |

> **¿Y las interfaces del dominio?** Inyectar una interfaz en una entidad solo es aceptable si representa **un concepto real del dominio** (por ejemplo, una política de descuentos con varias variantes de negocio), no un disfraz de una dependencia técnica. Khorikov recuerda el **principio de las abstracciones reutilizadas**: una interfaz con una única implementación probablemente no es una abstracción de verdad, sino una forma de esconder una dependencia.

### ¿Y las anotaciones de JPA?

Poner `@Entity` o `@Column` en las clases del dominio es una «fuga suave»: no hace llamadas al exterior, pero ata el modelo a una tecnología. Hay dos posturas, ambas válidas:

- **Pragmática:** aceptar las anotaciones en las entidades (un solo modelo, menos código). Es lo más habitual en proyectos Spring Boot.
- **Estricta:** dominio sin anotaciones y un modelo de persistencia separado, con conversión entre ambos (como en la [arquitectura hexagonal](<../15 - Arquitectura/Arquitectura hexagonal.md>)).

Lo que **no** es aceptable en ninguna de las dos es que la entidad **use** el `EntityManager` o un repositorio.

## 8. ¿Quién sí puede hablar con el exterior?

El aislamiento estricto se exige a **entidades y objetos de valor**. Otras piezas pueden (y a veces deben) comunicarse con el exterior:

| Pieza | ¿Puede hablar con el exterior? |
|---|---|
| Entidades y objetos de valor | **No.** |
| [Servicios de dominio](<Servicios de dominio.md>) | Solo a través de **interfaces definidas por el dominio** (por ejemplo, `TiposDeCambio`). |
| Repositorios (su implementación) | Sí: es su trabajo. |
| Fábricas que necesitan datos externos | Sí, a través de interfaces. |
| Servicios de aplicación | Sí: coordinan dominio y exterior. |
| Controladores y adaptadores | Sí. |

## 9. Núcleo puro y capa exterior

Este reparto se conoce también como **núcleo funcional, capa imperativa** (*functional core, imperative shell*):

- El **núcleo** (el dominio) toma decisiones a partir de los datos que recibe.
- La **capa exterior** (los servicios de aplicación) lee del mundo, llama al núcleo y escribe en el mundo.

Khorikov matiza que el dominio aislado **no tiene por qué ser funcionalmente puro**: las entidades pueden cambiar su propio estado (un pedido pasa a «confirmado»). Lo importante es que esos cambios **se queden dentro** del modelo y que los efectos sobre el mundo exterior (escribir en la base de datos, enviar un correo) ocurran fuera.

Sobre funciones puras y efectos secundarios, ver [Programación funcional](<../02 - Programacion funcional/Programacion funcional.md>).

## 10. Beneficios

- **Menos complejidad:** cada clase hace una sola cosa. Las reglas no se mezclan con detalles técnicos.
- **Pruebas sencillas y rápidas:** el dominio se prueba comprobando **el resultado** o **el estado final**, sin bases de datos, sin servidores y casi sin objetos simulados (*mocks*).
- **Cambios técnicos sin miedo:** se puede cambiar de base de datos, de proveedor externo o de *framework* sin tocar las reglas.
- **Código más fácil de leer:** quien abre `Pedido` ve solo reglas del negocio.

## 11. Cuando el aislamiento total no compensa

Khorikov describe que no siempre se pueden tener a la vez estas tres cosas:

1. **Un dominio completo** (toda la lógica de negocio dentro del modelo).
2. **Un dominio puro** (sin dependencias del exterior).
3. **Buen rendimiento** (sin cargar más datos de los necesarios).

Ejemplo: para comprobar que un correo no está repetido, un dominio completo y puro tendría que **cargar todos los clientes** en memoria (mal rendimiento). Las alternativas son: dejar esa comprobación en el servicio de aplicación con una consulta (se pierde algo de completitud, que suele ser la opción preferible) o pasar un repositorio al dominio (se pierde pureza). Es una decisión consciente, no un descuido.

## 12. Errores frecuentes

- **Entidades que se guardan a sí mismas** (`pedido.save()`).
- **Llamar a `now()` dentro del dominio** en lugar de recibir la fecha.
- **Pasar el repositorio o el cliente HTTP como parámetro** de un método de negocio.
- **Inyectar interfaces técnicas en las entidades** y llamarlo «inversión de dependencias».
- **Clases de librerías externas** (SDK, JSON, HTTP) en las firmas de los métodos del dominio.
- **Confundir aislamiento con anemia**: aislar el dominio no significa vaciarlo de reglas; significa que las reglas no dependan del exterior.

## 13. Glosario

| Término | Significado |
|---|---|
| **Aislamiento del dominio** | Las entidades y objetos de valor solo se comunican entre sí, nunca con el exterior. |
| **Dependencia fuera del proceso** | Algo externo al programa: base de datos, API, fichero, correo, reloj del sistema. |
| **Regla de clausura** | Los métodos del modelo solo reciben y devuelven tipos básicos o clases del propio modelo. |
| ***Active Record*** | Patrón en el que cada objeto sabe guardarse y cargarse a sí mismo de la base de datos. |
| **Contaminación semántica** | El vocabulario de otro sistema o librería invade el modelo propio. |
| **Capa anticorrupción** | Capa que traduce los datos de otro sistema al modelo propio. |
| **Núcleo funcional, capa imperativa** | Reparto en el que el núcleo decide y la capa exterior lee y escribe en el mundo. |
| ***Mock*** | Objeto falso que imita a otro en las pruebas. |

## 14. Referencias

- Vladimir Khorikov — Domain model isolation: <https://enterprisecraftsmanship.com/posts/domain-model-isolation/>
- Vladimir Khorikov — Domain model purity vs. domain model completeness: <https://enterprisecraftsmanship.com/posts/domain-model-purity-completeness/>
- Martin Fowler — Domain Model: <https://martinfowler.com/eaaCatalog/domainModel.html>
- Martin Fowler — Active Record: <https://martinfowler.com/eaaCatalog/activeRecord.html>
- Gary Bernhardt — Functional Core, Imperative Shell: <https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell>
