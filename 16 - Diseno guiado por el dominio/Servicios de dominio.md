# Servicios de dominio

> Versión de referencia: **Java 25 (LTS)** o superior. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25.
>
> Documentos relacionados: [Diseño guiado por el dominio (DDD)](<Diseno guiado por el dominio (DDD).md>) · [Entidades y objetos de valor](<Entidades y objetos de valor.md>) · [Modelo de dominio anémico y rico](<Modelo de dominio anemico y rico.md>) · [IoC e inyección de dependencias](<../14 - Spring-Boot/Fundamentos/IoC e inyeccion de dependencias.md>)

## Índice

1. [Cuando una regla no tiene «dueño»](#1-cuando-una-regla-no-tiene-dueño)
2. [¿Qué es un servicio de dominio?](#2-qué-es-un-servicio-de-dominio)
3. [Señales de que necesitas un servicio de dominio](#3-señales-de-que-necesitas-un-servicio-de-dominio)
4. [Ejemplo 1: transferir dinero entre cuentas](#4-ejemplo-1-transferir-dinero-entre-cuentas)
5. [Ejemplo 2: calcular el precio de un pedido](#5-ejemplo-2-calcular-el-precio-de-un-pedido)
6. [Tres tipos de servicio que no hay que confundir](#6-tres-tipos-de-servicio-que-no-hay-que-confundir)
7. [Servicios de dominio que necesitan información de fuera](#7-servicios-de-dominio-que-necesitan-información-de-fuera)
8. [Servicios de dominio con Spring Boot](#8-servicios-de-dominio-con-spring-boot)
9. [El peligro: volver al modelo anémico](#9-el-peligro-volver-al-modelo-anémico)
10. [Errores frecuentes](#10-errores-frecuentes)
11. [Ejercicios](#11-ejercicios)
12. [Glosario](#12-glosario)
13. [Referencias](#13-referencias)

---

## 1. Cuando una regla no tiene «dueño»

En un [modelo de dominio rico](<Modelo de dominio anemico y rico.md>), cada regla vive dentro del objeto al que pertenece: «un pedido vacío no se puede confirmar» va en `Pedido`; «el dinero no puede ser negativo» va en `Dinero`.

Pero hay operaciones del negocio que **no pertenecen de forma natural a ningún objeto**. Piensa en una **transferencia bancaria**:

- ¿Es algo que hace la cuenta de **origen**? ¿`origen.transferirA(destino, 100)`?
- ¿O la cuenta de **destino**? ¿`destino.recibirDe(origen, 100)`?
- Además, hay reglas que no son de ninguna de las dos: comisiones, límites diarios, prohibición de transferir entre monedas distintas…

Forzar esa operación dentro de una de las cuentas crea una relación extraña: la cuenta de origen tendría que conocer y modificar a otra cuenta. Para estos casos existe el **servicio de dominio**.

> **Analogía:** un notario. Cuando dos personas venden y compran una casa, la compraventa no es algo que «haga» el comprador ni el vendedor por su cuenta. Interviene un tercero que conoce las reglas, comprueba que todo está en orden y da fe de la operación. El notario no guarda las casas ni el dinero: solo **aplica las reglas** a los que participan.

## 2. ¿Qué es un servicio de dominio?

En la clasificación de Eric Evans (que Martin Fowler destaca en su artículo *Evans Classification*), los objetos del dominio son de tres tipos: **entidades**, **objetos de valor** y **servicios**. Un **servicio** es:

> Una **operación independiente** dentro del dominio, que no encaja de forma natural en ninguna entidad ni objeto de valor.

Características de un buen servicio de dominio:

- **Su nombre expresa una actividad del lenguaje del negocio**: `Transferencia`, `CalculadoraDePrecios`, `AsignadorDeRepartidores`. No `PedidoManager` ni `Utilidades`.
- **Trabaja con objetos del dominio**: recibe entidades y objetos de valor, y devuelve entidades, objetos de valor o datos simples.
- **Contiene lógica de negocio**: toma decisiones con significado para el negocio.
- **No guarda estado propio** entre una llamada y otra: todo lo que necesita lo recibe como parámetro. Evans lo pedía así; Fowler cuenta que después Evans lo suavizó a «está bien si puedes conseguirlo».
- **Suele haber uno solo** en cada contexto: no tiene sentido crear varios «transferidores».
- **Se esconde su implementación**: quien lo usa solo conoce lo que hace, no cómo.

## 3. Señales de que necesitas un servicio de dominio

| Señal | Ejemplo |
|---|---|
| La operación **involucra a varios agregados** y no es de ninguno. | Transferir dinero entre dos cuentas. |
| La regla necesita **información de varios objetos** que no se conocen entre sí. | El precio depende del pedido, del nivel del cliente y de la promoción vigente. |
| Al meterla en una entidad, esa entidad tendría que **conocer cosas que no le corresponden**. | Un `Pedido` que decide qué repartidor está libre. |
| El experto del dominio la describe como **una actividad**, no como una propiedad de algo. | «Hacemos la **tarificación** cada noche». |

Si ninguna de estas señales aparece, **la operación probablemente pertenece a una entidad o a un objeto de valor**. Empieza siempre por ahí.

## 4. Ejemplo 1: transferir dinero entre cuentas

Las cuentas siguen siendo ricas: saben ingresar y retirar con sus propias reglas. El servicio solo añade **lo que no es de ninguna de las dos**: la comisión y la comprobación de que ambas cuentas usan la misma moneda.

```java
import java.math.BigDecimal;

record Dinero(BigDecimal cantidad, String moneda) {
    Dinero {
        if (cantidad.signum() < 0) throw new IllegalArgumentException("Dinero negativo");
    }

    static Dinero euros(String cantidad) { return new Dinero(new BigDecimal(cantidad), "EUR"); }

    Dinero sumar(Dinero otro) { return new Dinero(cantidad.add(otro.cantidad), moneda); }
    Dinero restar(Dinero otro) { return new Dinero(cantidad.subtract(otro.cantidad), moneda); }
    boolean menorQue(Dinero otro) { return cantidad.compareTo(otro.cantidad) < 0; }

    @Override
    public String toString() { return cantidad + " " + moneda; }
}

// Entidad rica: protege SUS reglas
class Cuenta {
    private final String iban;
    private Dinero saldo;

    Cuenta(String iban, Dinero saldoInicial) {
        this.iban = iban;
        this.saldo = saldoInicial;
    }

    void ingresar(Dinero cantidad) {
        saldo = saldo.sumar(cantidad);
    }

    void retirar(Dinero cantidad) {
        if (saldo.menorQue(cantidad)) {
            throw new IllegalStateException("Saldo insuficiente en " + iban);
        }
        saldo = saldo.restar(cantidad);
    }

    String moneda() { return saldo.moneda(); }
    Dinero saldo() { return saldo; }
}

// Servicio de dominio: la regla que no pertenece a ninguna cuenta
class Transferencia {
    private static final Dinero COMISION = Dinero.euros("1.50");

    void ejecutar(Cuenta origen, Cuenta destino, Dinero cantidad) {
        if (!origen.moneda().equals(destino.moneda())) {
            throw new IllegalArgumentException("Las cuentas tienen monedas distintas");
        }
        origen.retirar(cantidad.sumar(COMISION));   // la cuenta comprueba su saldo
        destino.ingresar(cantidad);
    }
}

void main() {
    var ana = new Cuenta("ES11", Dinero.euros("100.00"));
    var luis = new Cuenta("ES22", Dinero.euros("20.00"));
    var transferencia = new Transferencia();

    transferencia.ejecutar(ana, luis, Dinero.euros("50.00"));
    IO.println("Ana: " + ana.saldo() + " | Luis: " + luis.saldo());

    try {
        transferencia.ejecutar(luis, ana, Dinero.euros("70.00"));
    } catch (IllegalStateException e) {
        IO.println("Rechazada: " + e.getMessage());
    }
    IO.println("Ana: " + ana.saldo() + " | Luis: " + luis.saldo());
}
```

Salida:

```
Ana: 48.50 EUR | Luis: 70.00 EUR
Rechazada: Saldo insuficiente en ES22
Ana: 48.50 EUR | Luis: 70.00 EUR
```

Fíjate en el reparto:

- «No retirar más del saldo» es una regla **de la cuenta** → está en `Cuenta`.
- «Cobrar 1,50 € de comisión» y «no mezclar monedas» son reglas **de la transferencia** → están en el servicio.
- El servicio **no guarda nada**: no tiene atributos que cambien.

> **Nota sobre agregados.** Cada cuenta es un [agregado](<Agregados.md>). La regla «una transacción, un agregado» desaconseja cambiar dos cuentas en la misma transacción. En un banco real, la transferencia se haría en dos pasos (cargo y abono) coordinados con [eventos de dominio](<Eventos de dominio.md>). El ejemplo los cambia a la vez para centrarse en el servicio.

## 5. Ejemplo 2: calcular el precio de un pedido

El precio final de un pedido depende de **tres cosas que no se conocen entre sí**: el pedido (su importe), el cliente (su nivel de fidelidad) y la promoción vigente. Ninguno de los tres debería saber cómo se combinan los otros dos. Es un caso de libro para un servicio de dominio.

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Optional;

enum Nivel { BRONCE, PLATA, ORO }

record Cliente(String nombre, Nivel nivel) {}

record Pedido(BigDecimal importe) {}

record Promocion(String codigo, int porcentaje, BigDecimal importeMinimo) {
    boolean aplicableA(Pedido pedido) {
        return pedido.importe().compareTo(importeMinimo) >= 0;
    }
}

record Precio(BigDecimal base, int descuentoAplicado, BigDecimal total) {}

// Servicio de dominio: decide cómo se combinan cliente, pedido y promoción
class CalculadoraDePrecios {

    Precio calcular(Pedido pedido, Cliente cliente, Optional<Promocion> promocion) {
        int porNivel = switch (cliente.nivel()) {
            case BRONCE -> 0;
            case PLATA -> 5;
            case ORO -> 10;
        };
        int porPromocion = promocion.filter(p -> p.aplicableA(pedido))
                .map(Promocion::porcentaje)
                .orElse(0);

        // Regla del negocio: los descuentos NO se suman; se aplica el mayor
        int descuento = Math.max(porNivel, porPromocion);

        var total = pedido.importe()
                .multiply(BigDecimal.valueOf(100 - descuento))
                .divide(BigDecimal.valueOf(100), 2, RoundingMode.HALF_EVEN);
        return new Precio(pedido.importe(), descuento, total);
    }
}

void main() {
    var calculadora = new CalculadoraDePrecios();
    var verano = Optional.of(new Promocion("VERANO", 15, new BigDecimal("100")));

    IO.println(calculadora.calcular(new Pedido(new BigDecimal("80")), new Cliente("Ana", Nivel.ORO), verano));
    IO.println(calculadora.calcular(new Pedido(new BigDecimal("150")), new Cliente("Ana", Nivel.ORO), verano));
    IO.println(calculadora.calcular(new Pedido(new BigDecimal("150")), new Cliente("Luis", Nivel.BRONCE), Optional.empty()));
}
```

Salida:

```
Precio[base=80, descuentoAplicado=10, total=72.00]
Precio[base=150, descuentoAplicado=15, total=127.50]
Precio[base=150, descuentoAplicado=0, total=150.00]
```

La regla «los descuentos no se suman, se aplica el mayor» es **conocimiento del negocio**, y ahora tiene un sitio claro y fácil de encontrar. Además, el servicio es **muy fácil de probar**: no necesita base de datos, solo objetos.

## 6. Tres tipos de servicio que no hay que confundir

La palabra «servicio» se usa para cosas muy distintas. En una aplicación con DDD conviven tres tipos:

| | **Servicio de dominio** | **Servicio de aplicación** | **Servicio de infraestructura** |
|---|---|---|---|
| **Qué hace** | Aplica reglas del negocio que no pertenecen a ningún objeto. | Coordina un caso de uso de principio a fin. | Hace un trabajo técnico concreto. |
| **¿Toma decisiones de negocio?** | **Sí.** | No: delega en el dominio. | No. |
| **Ejemplo** | `Transferencia`, `CalculadoraDePrecios`. | `RealizarTransferencia`: carga las cuentas, llama a `Transferencia`, guarda y envía un aviso. | `EnviadorDeCorreosSmtp`, `ClienteHttpBanco`. |
| **Conoce la base de datos, el correo, HTTP** | No. | Sí, a través de interfaces. | Sí: es su trabajo. |
| **Dónde vive** | Capa de dominio. | Capa de aplicación. | Capa de infraestructura. |

Así colaboran en un caso de uso:

```java
// Servicio de APLICACIÓN: coordina, no decide
class RealizarTransferencia {
    private final Cuentas cuentas;               // repositorio (interfaz)
    private final Transferencia transferencia;   // servicio de DOMINIO
    private final Notificador notificador;       // implementado por un servicio de INFRAESTRUCTURA

    void ejecutar(String ibanOrigen, String ibanDestino, Dinero cantidad) {
        Cuenta origen = cuentas.buscar(ibanOrigen);
        Cuenta destino = cuentas.buscar(ibanDestino);

        transferencia.ejecutar(origen, destino, cantidad);   // aquí se decide

        cuentas.guardar(origen);
        cuentas.guardar(destino);
        notificador.transferenciaRealizada(origen, destino, cantidad);
    }
}
```

## 7. Servicios de dominio que necesitan información de fuera

A veces una regla de negocio necesita un dato que está fuera del modelo, por ejemplo el **tipo de cambio** actual entre euros y dólares. ¿Puede el servicio de dominio llamar a una API de divisas?

La solución habitual es que el **dominio defina una interfaz** con su propio lenguaje, y que la **infraestructura la implemente**:

```java
// En el DOMINIO: lo que se necesita, con palabras del negocio
interface TiposDeCambio {
    BigDecimal de(String monedaOrigen, String monedaDestino);
}

// Servicio de dominio que usa la interfaz
class ConversorDeDivisas {
    private final TiposDeCambio tipos;

    ConversorDeDivisas(TiposDeCambio tipos) {
        this.tipos = tipos;
    }

    Dinero convertir(Dinero dinero, String monedaDestino) {
        var tipo = tipos.de(dinero.moneda(), monedaDestino);
        return new Dinero(dinero.cantidad().multiply(tipo), monedaDestino);
    }
}

// En la INFRAESTRUCTURA: la implementación real que llama a una API externa
class TiposDeCambioBancoCentral implements TiposDeCambio { ... }
```

Así el servicio sigue siendo fácil de probar (en las pruebas se le pasa una implementación falsa con tipos fijos) y el modelo no depende de ninguna tecnología.

> Ojo: esto vale para **servicios de dominio**, no para entidades ni objetos de valor. Una entidad que recibe interfaces para llamar al exterior pierde su aislamiento. Se explica en [Aislamiento del modelo de dominio](<Aislamiento del modelo de dominio.md>).

## 8. Servicios de dominio con Spring Boot

Un servicio de dominio es una clase normal de Java. Hay dos formas de ponerlo a disposición de Spring:

**Opción 1 (dominio sin Spring):** registrarlo como *bean* en una clase de configuración de la infraestructura. El dominio no tiene ninguna anotación.

```java
@Configuration
class DominioConfig {

    @Bean
    Transferencia transferencia() {
        return new Transferencia();
    }

    @Bean
    ConversorDeDivisas conversorDeDivisas(TiposDeCambio tipos) {   // Spring inyecta la implementación
        return new ConversorDeDivisas(tipos);
    }
}
```

**Opción 2 (más directa):** anotar la clase con `@Service` o `@Component`. Menos código, a cambio de que el dominio dependa de Spring.

Las dos son válidas; lo importante es **elegir una y aplicarla en todo el proyecto**. La opción 1 encaja con la [arquitectura hexagonal](<../15 - Arquitectura/Arquitectura hexagonal.md>) y la [arquitectura limpia](<../15 - Arquitectura/Arquitectura limpia.md>). Cómo funcionan los *beans* se explica en [IoC e inyección de dependencias](<../14 - Spring-Boot/Fundamentos/IoC e inyeccion de dependencias.md>).

## 9. El peligro: volver al modelo anémico

Los servicios de dominio son útiles, pero **muy fáciles de usar mal**. Si cada regla nueva acaba en un servicio «porque es más cómodo», las entidades se vacían y se vuelve al [modelo anémico](<Modelo de dominio anemico y rico.md>).

Antes de crear un servicio de dominio, pregúntate:

1. ¿Esta regla usa **solo datos de un objeto**? → Va en ese objeto.
2. ¿Usa datos de un objeto **y de sus partes internas**? → Va en la raíz del [agregado](<Agregados.md>).
3. ¿Es una regla sobre **un valor** (formato, rango, cálculo)? → Va en un objeto de valor.
4. ¿Involucra a **varios agregados** o a conceptos que no se conocen entre sí? → **Ahora sí**: servicio de dominio.

> Regla práctica: un modelo sano tiene **muchas entidades y objetos de valor con comportamiento** y **pocos servicios de dominio**.

## 10. Errores frecuentes

- **Servicios de dominio que son en realidad servicios de aplicación**: cargan de la base de datos, abren transacciones o envían correos.
- **Servicios con estado**: guardan datos en atributos entre una llamada y otra, y el resultado depende del orden de las llamadas.
- **Nombres genéricos**: `PedidoService`, `GestorDePedidos`, `Utils`. No dicen qué regla de negocio aplican.
- **Quitar las reglas a las entidades** para meterlas en servicios.
- **Dependencias técnicas directas** (un `JdbcTemplate`, un `RestClient`) dentro del servicio de dominio, en lugar de una interfaz definida por el dominio.

## 11. Ejercicios

### Ejercicio 1: ¿servicio o entidad?

¿Dónde pondrías cada regla?

1. «Un libro no se puede prestar si está en reparación».
2. «Un socio no puede tener más de 3 préstamos a la vez».
3. «Al devolver un libro con retraso, se calcula la multa según los días y el tipo de socio».
4. «El préstamo de un ejemplar se asigna al socio que lleva más tiempo en la lista de espera».

<details>
<summary>Solución</summary>

1. En la entidad **Ejemplar**: usa solo su propio estado.
2. En la entidad **Socio** (si el socio conoce sus préstamos activos) o en un servicio de dominio que consulte los préstamos del socio, si los préstamos son agregados aparte.
3. En un **objeto de valor** o **servicio de dominio** de tarificación de multas (`CalculadoraDeMultas`): combina días de retraso y tipo de socio, que no pertenecen al mismo objeto.
4. En un **servicio de dominio** (`AsignadorDeReservas`): involucra al ejemplar, a la lista de espera y a varios socios.

</details>

### Ejercicio 2: envío gratuito

Añade a `CalculadoraDePrecios` una regla: si el total tras el descuento supera los 100 €, el envío es gratuito; si no, cuesta 4,95 €. Devuelve el coste del envío dentro de `Precio`.

<details>
<summary>Pista</summary>

Añade un componente `BigDecimal envio` al `record Precio` y calcula el envío después del descuento con `total.compareTo(new BigDecimal("100")) > 0`. Es una regla de tarificación, así que su sitio natural es el mismo servicio.

</details>

## 12. Glosario

| Término | Significado |
|---|---|
| **Servicio de dominio** | Operación del negocio que no pertenece de forma natural a ninguna entidad ni objeto de valor. |
| **Servicio de aplicación** | Clase que coordina un caso de uso: carga, llama al dominio, guarda y avisa. |
| **Servicio de infraestructura** | Clase que hace un trabajo técnico (enviar correos, llamar a una API). |
| **Sin estado** (*stateless*) | Que no guarda datos entre una llamada y la siguiente. |
| **Clasificación de Evans** | División de los objetos del dominio en entidades, objetos de valor y servicios. |
| ***Bean*** | Objeto creado y gestionado por Spring. |

## 13. Referencias

- Martin Fowler — Evans Classification: <https://martinfowler.com/bliki/EvansClassification.html>
- Martin Fowler — Anemic Domain Model: <https://martinfowler.com/bliki/AnemicDomainModel.html>
- Eric Evans — *Domain-Driven Design Reference* (apartado *Services*): <https://www.domainlanguage.com/ddd/reference/>
- Vladimir Khorikov — Domain services vs Application services: <https://enterprisecraftsmanship.com/posts/domain-vs-application-services/>
