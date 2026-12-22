# Entidades y objetos de valor

> Versión de referencia: **Java 25 (LTS)** o superior. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25.
>
> Documentos relacionados: [Diseño guiado por el dominio (DDD)](<Diseno guiado por el dominio (DDD).md>) · [Records](<../01 - Fundamentos del lenguaje/Records.md>) · [Calistenia de objetos](<../07 - Diseno/Principios/Calistenia de objetos.md>) · [Agregados](<Agregados.md>)

## Índice

1. [Dos formas de ser «el mismo»](#1-dos-formas-de-ser-el-mismo)
2. [Entidades](#2-entidades)
3. [Objetos de valor](#3-objetos-de-valor)
4. [Por qué los objetos de valor no deben cambiar](#4-por-qué-los-objetos-de-valor-no-deben-cambiar)
5. [Objetos de valor en Java 25: los *records*](#5-objetos-de-valor-en-java-25-los-records)
6. [Trampas de la igualdad en los *records*](#6-trampas-de-la-igualdad-en-los-records)
7. [Entidades en Java](#7-entidades-en-java)
8. [¿Entidad u objeto de valor?](#8-entidad-u-objeto-de-valor)
9. [Adiós a los tipos primitivos sueltos](#9-adiós-a-los-tipos-primitivos-sueltos)
10. [Guardar entidades y objetos de valor](#10-guardar-entidades-y-objetos-de-valor)
11. [Errores frecuentes](#11-errores-frecuentes)
12. [Ejercicios](#12-ejercicios)
13. [Glosario](#13-glosario)
14. [Referencias](#14-referencias)

---

## 1. Dos formas de ser «el mismo»

Piensa en dos situaciones de la vida diaria:

- **Un billete de 10 €.** Si le prestas a alguien un billete de 10 € y te devuelve otro billete distinto de 10 €, te da igual. Lo que importa es **cuánto vale**, no **cuál** es.
- **Tu hermana.** Si cambia de peinado, de dirección o incluso de nombre, sigue siendo **la misma persona**. Lo que importa es **quién es**, no sus datos de hoy.

Esas dos formas de ser «el mismo» son la base de las dos piezas fundamentales de un modelo de dominio:

| | **Objeto de valor** (como el billete) | **Entidad** (como tu hermana) |
|---|---|---|
| Lo que importa | Sus valores. | Su identidad. |
| Dos objetos son iguales si… | Tienen los mismos valores. | Tienen la misma identidad, aunque sus datos sean distintos. |
| ¿Cambia con el tiempo? | No: si cambia algo, es otro valor. | Sí: sus datos cambian, pero sigue siendo la misma. |
| Ejemplos | Dinero, fecha, dirección, correo electrónico, color, coordenadas. | Cliente, pedido, cuenta bancaria, reserva, paciente. |

Esta clasificación la propuso Eric Evans en el libro de *Domain-Driven Design*, y Martin Fowler la destaca como una de las ideas más útiles del libro (junto con los **servicios**, que se explican en [Servicios de dominio](<Servicios de dominio.md>)).

## 2. Entidades

Una **entidad** (*entity*) es un objeto definido por su **identidad**, una identidad que **perdura en el tiempo** y a través de distintas representaciones (en memoria, en la base de datos, en un JSON…). Fowler recuerda que también se las llama **objetos de referencia**.

Características:

- Tiene un **identificador** que no cambia nunca: un número de cliente, un código de pedido, un DNI.
- Sus demás datos **pueden cambiar** (el cliente se muda, el pedido pasa de «borrador» a «enviado»), pero sigue siendo la misma entidad.
- Tiene un **ciclo de vida**: se crea, cambia de estado y, a veces, termina (se cancela, se da de baja).
- Dos entidades con **los mismos datos pero distinto identificador** son **distintas**: dos clientes llamados «Ana García» que viven en la misma calle siguen siendo dos clientes.

## 3. Objetos de valor

Un **objeto de valor** (*value object*) es un objeto que **solo importa por sus atributos**. Fowler lo explica con un ejemplo: si tienes dos objetos que representan la fecha «16 de enero de 2026», para ti son **la misma fecha**, aunque en la memoria del ordenador sean dos objetos diferentes.

Características:

- **Se comparan por sus valores**: dos objetos `Dinero(10, EUR)` son iguales.
- **No tienen identidad**: no tiene sentido preguntar «¿cuál de los dos billetes de 10 € es?».
- **Son inmutables** (no cambian): para «modificar» un valor, se crea **otro** nuevo.
- **Se validan a sí mismos**: un `Email` sin arroba o un `Dinero` negativo no deberían poder existir.
- **Tienen comportamiento**: un `Dinero` sabe sumarse; un `RangoDeFechas` sabe si contiene una fecha.
- Pueden estar formados por **varios datos**: una `Direccion` tiene calle, número, código postal y ciudad; un `Dinero`, cantidad y moneda.

> Los objetos de valor no son solo «datos pequeños». Su verdadera ventaja es que **concentran reglas**: en lugar de comprobar en veinte sitios que un correo tiene arroba, se comprueba una sola vez, al crear el `Email`.

## 4. Por qué los objetos de valor no deben cambiar

Fowler insiste en que los objetos de valor deben ser **inmutables**. El motivo es un error muy traicionero llamado **problema de los alias** (*aliasing*): dos variables apuntan al **mismo** objeto y, al cambiarlo a través de una, cambia también para la otra sin que nadie se dé cuenta.

```java
// Un objeto de valor MAL hecho: se puede modificar
class FechaModificable {
    int dia;
    int mes;

    FechaModificable(int dia, int mes) {
        this.dia = dia;
        this.mes = mes;
    }

    @Override
    public String toString() {
        return dia + "/" + mes;
    }
}

class Reserva {
    final String cliente;
    final FechaModificable llegada;

    Reserva(String cliente, FechaModificable llegada) {
        this.cliente = cliente;
        this.llegada = llegada;
    }
}

void main() {
    var fecha = new FechaModificable(10, 8);
    var reservaAna = new Reserva("Ana", fecha);
    var reservaLuis = new Reserva("Luis", fecha);   // misma fecha... ¡y mismo objeto!

    // Luis cambia su llegada al día 15
    reservaLuis.llegada.dia = 15;

    IO.println("Ana llega el " + reservaAna.llegada);
    IO.println("Luis llega el " + reservaLuis.llegada);
}
```

Salida:

```
Ana llega el 15/8
Luis llega el 15/8
```

¡La reserva de Ana ha cambiado sin que nadie la tocara! Las dos reservas compartían el mismo objeto fecha. Con un objeto de valor inmutable esto es **imposible**: Luis tendría que crear una fecha nueva y la de Ana seguiría intacta.

> Java aprendió esta lección por las malas: las antiguas clases `java.util.Date` y `Calendar` eran modificables y causaron muchísimos errores. Las clases modernas de `java.time` (`LocalDate`, `LocalDateTime`…) son **objetos de valor inmutables**. Ver [Fechas](<../05 - Fechas y horas/Fechas.md>).

## 5. Objetos de valor en Java 25: los *records*

Un [`record`](<../01 - Fundamentos del lenguaje/Records.md>) es la forma natural de escribir un objeto de valor en Java moderno, porque ya trae de serie casi todo lo necesario:

| Necesidad de un objeto de valor | Lo que aporta el `record` |
|---|---|
| Inmutable | Sus atributos son `final`: no se pueden cambiar. |
| Igualdad por valores | Genera `equals` y `hashCode` que comparan todos los atributos. |
| Validarse al crearse | El **constructor compacto** permite comprobar los datos antes de guardarlos. |
| Tener comportamiento | Se le pueden añadir métodos normales. |
| Mostrarse de forma legible | Genera `toString`. |

### Ejemplo completo: `Dinero`, `Email` y `RangoDeFechas`

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.time.LocalDate;
import java.util.Currency;
import java.util.Locale;

record Dinero(BigDecimal cantidad, Currency moneda) {

    Dinero {
        if (cantidad == null || moneda == null) {
            throw new IllegalArgumentException("Cantidad y moneda son obligatorias");
        }
        if (cantidad.signum() < 0) {
            throw new IllegalArgumentException("El dinero no puede ser negativo");
        }
        // Siempre con los decimales de la moneda (2 para el euro): 10 y 10.00 serán iguales
        cantidad = cantidad.setScale(moneda.getDefaultFractionDigits(), RoundingMode.HALF_EVEN);
    }

    static Dinero euros(String cantidad) {
        return new Dinero(new BigDecimal(cantidad), Currency.getInstance("EUR"));
    }

    Dinero sumar(Dinero otro) {
        exigirMismaMoneda(otro);
        return new Dinero(cantidad.add(otro.cantidad), moneda);   // devuelve uno NUEVO
    }

    Dinero porcentaje(int tanto) {
        return new Dinero(cantidad.multiply(BigDecimal.valueOf(tanto)).divide(BigDecimal.valueOf(100)), moneda);
    }

    private void exigirMismaMoneda(Dinero otro) {
        if (!moneda.equals(otro.moneda)) {
            throw new IllegalArgumentException("No se pueden sumar " + moneda + " y " + otro.moneda);
        }
    }

    @Override
    public String toString() {
        return cantidad + " " + moneda.getSymbol(Locale.of("es", "ES"));
    }
}

record Email(String valor) {

    Email {
        if (valor == null || !valor.strip().matches("[^@\\s]+@[^@\\s]+\\.[^@\\s]+")) {
            throw new IllegalArgumentException("Correo electrónico no válido: " + valor);
        }
        valor = valor.strip().toLowerCase(Locale.ROOT);   // se normaliza
    }
}

record RangoDeFechas(LocalDate desde, LocalDate hasta) {

    RangoDeFechas {
        if (hasta.isBefore(desde)) {
            throw new IllegalArgumentException("La fecha final es anterior a la inicial");
        }
    }

    boolean contiene(LocalDate dia) {
        return !dia.isBefore(desde) && !dia.isAfter(hasta);
    }

    boolean seSolapaCon(RangoDeFechas otro) {
        return !otro.hasta.isBefore(desde) && !otro.desde.isAfter(hasta);
    }
}

void main() {
    // Igualdad por valores
    IO.println(Dinero.euros("10").equals(Dinero.euros("10.00")));     // true
    IO.println(new Email("Ana@Correo.ES").equals(new Email("ana@correo.es")));  // true

    // Comportamiento: siempre devuelve objetos nuevos
    var precio = Dinero.euros("80");
    var iva = precio.porcentaje(21);
    var total = precio.sumar(iva);
    IO.println(precio + " + " + iva + " = " + total);

    // Rango de fechas con sus propias reglas
    var agosto = new RangoDeFechas(LocalDate.of(2026, 8, 1), LocalDate.of(2026, 8, 31));
    var quincena = new RangoDeFechas(LocalDate.of(2026, 8, 25), LocalDate.of(2026, 9, 8));
    IO.println("¿15 de agosto en agosto? " + agosto.contiene(LocalDate.of(2026, 8, 15)));
    IO.println("¿Se solapan? " + agosto.seSolapaCon(quincena));

    // No se pueden crear valores incorrectos
    try {
        new Email("esto-no-es-un-correo");
    } catch (IllegalArgumentException e) {
        IO.println("Error: " + e.getMessage());
    }
}
```

Salida:

```
true
true
80.00 € + 16.80 € = 96.80 €
¿15 de agosto en agosto? true
¿Se solapan? true
Error: Correo electrónico no válido: esto-no-es-un-correo
```

Observa:

- `sumar` y `porcentaje` **no cambian** el `Dinero` original: devuelven uno nuevo. `precio` sigue valiendo 80 €.
- El constructor compacto **valida** (nada de dinero negativo ni correos sin arroba) y **normaliza** (dos decimales, minúsculas). Así, dos valores que significan lo mismo son iguales.
- Las reglas («no sumar euros con dólares», «¿se solapan dos rangos?») viven **dentro** del objeto de valor, no repartidas por el programa.

> ℹ️ **¿Y las *value classes* de Java?** El proyecto **Valhalla** de OpenJDK trabaja en un tipo especial de clase (*value class*) pensado para objetos de valor, más eficiente en memoria. **No forma parte de Java 25**: en Java 25 se usan *records* o clases inmutables normales.

## 6. Trampas de la igualdad en los *records*

El `equals` que genera un `record` compara cada atributo con **su propio** `equals`. Eso esconde dos trampas habituales.

### Trampa 1: `BigDecimal` tiene en cuenta los decimales

```java
import java.math.BigDecimal;

record PrecioIngenuo(BigDecimal cantidad) {}

void main() {
    IO.println(new BigDecimal("10.0").equals(new BigDecimal("10.00")));            // false
    IO.println(new BigDecimal("10.0").compareTo(new BigDecimal("10.00")) == 0);      // true
    IO.println(new PrecioIngenuo(new BigDecimal("10.0"))
            .equals(new PrecioIngenuo(new BigDecimal("10.00"))));                   // false
}
```

Salida:

```
false
true
false
```

Para `BigDecimal`, `10.0` y `10.00` **no son iguales** con `equals` (sí lo son con `compareTo`). Por eso el `Dinero` del ejemplo anterior **normaliza** la escala en el constructor compacto: después, `equals` funciona como se espera.

### Trampa 2: listas y arrays dentro del *record*

Un `record` es inmutable «por fuera», pero si contiene una lista modificable, alguien puede cambiar su contenido. Y si contiene un **array**, `equals` compara si es **el mismo array**, no si tiene los mismos elementos.

```java
import java.util.ArrayList;
import java.util.List;

record Etiquetas(List<String> valores) {
    Etiquetas {
        valores = List.copyOf(valores);   // copia defensiva e inmodificable
    }
}

void main() {
    var original = new ArrayList<>(List.of("oferta", "verano"));
    var etiquetas = new Etiquetas(original);
    original.add("¡cambiada!");                      // no afecta: se guardó una copia
    IO.println(etiquetas.valores());

    try {
        etiquetas.valores().add("otra");              // tampoco se puede desde fuera
    } catch (UnsupportedOperationException e) {
        IO.println("La lista no se puede modificar");
    }
}
```

Salida:

```
[oferta, verano]
La lista no se puede modificar
```

Regla práctica: **dentro de un objeto de valor, usa `List.copyOf`, `Set.copyOf` o `Map.copyOf`, y evita los arrays.**

## 7. Entidades en Java

Una entidad suele escribirse como una **clase normal** (no como `record`), porque sus datos cambian a lo largo del tiempo. Sus rasgos en el código:

- Un atributo **identificador** `final`, que se asigna al crearla y nunca cambia.
- **`equals` y `hashCode` basados solo en el identificador.** Fowler señala que las entidades normalmente no redefinen la igualdad; hacerlo por identificador es útil cuando el mismo cliente se carga dos veces desde la base de datos y se quiere tratar como el mismo.
- **Operaciones de negocio** en lugar de *setters*.
- Su identificador suele ser, a su vez, un **objeto de valor** (`ClienteId`), para no confundir un id de cliente con uno de pedido.

```java
import java.util.Objects;
import java.util.UUID;

record ClienteId(UUID valor) {
    static ClienteId nuevo() {
        return new ClienteId(UUID.randomUUID());
    }
}

record Email(String valor) {
    Email {
        if (!valor.contains("@")) {
            throw new IllegalArgumentException("Correo no válido");
        }
    }
}

class Cliente {
    private final ClienteId id;      // la identidad: no cambia nunca
    private String nombre;           // el resto de datos sí puede cambiar
    private Email email;

    Cliente(ClienteId id, String nombre, Email email) {
        this.id = Objects.requireNonNull(id);
        this.nombre = Objects.requireNonNull(nombre);
        this.email = Objects.requireNonNull(email);
    }

    void cambiarEmail(Email nuevo) {      // operación de negocio, no un setter genérico
        this.email = Objects.requireNonNull(nuevo);
    }

    ClienteId id() { return id; }
    String nombre() { return nombre; }
    Email email() { return email; }

    // Dos clientes son el mismo si tienen la misma identidad
    @Override
    public boolean equals(Object otro) {
        return otro instanceof Cliente c && id.equals(c.id);
    }

    @Override
    public int hashCode() {
        return id.hashCode();
    }
}

void main() {
    var id = ClienteId.nuevo();
    var ana = new Cliente(id, "Ana García", new Email("ana@correo.es"));
    var mismaAnaCargadaOtraVez = new Cliente(id, "Ana García", new Email("ana@correo.es"));
    var otraAna = new Cliente(ClienteId.nuevo(), "Ana García", new Email("ana@correo.es"));

    IO.println("¿Misma identidad? " + ana.equals(mismaAnaCargadaOtraVez));   // true
    IO.println("¿Mismos datos, distinta identidad? " + ana.equals(otraAna));  // false

    ana.cambiarEmail(new Email("ana.garcia@correo.es"));
    IO.println("¿Sigue siendo la misma tras cambiar el correo? " + ana.equals(mismaAnaCargadaOtraVez));
}
```

Salida:

```
¿Misma identidad? true
¿Mismos datos, distinta identidad? false
¿Sigue siendo la misma tras cambiar el correo? true
```

> ⚠️ **Entidad DDD no es lo mismo que `@Entity` de JPA.** Una entidad DDD es un **concepto del negocio** con identidad. `@Entity` es una **anotación técnica** para guardar una clase en una tabla. A veces coinciden en la misma clase, pero también puedes guardar un objeto de valor con JPA, o tener entidades de dominio sin ninguna anotación. Sobre `equals` y `hashCode` en entidades JPA (donde el id puede no existir hasta guardarlas), ver [Relaciones y modelado](<../14 - Spring-Boot/Persistencia/Relaciones y modelado.md>).

## 8. ¿Entidad u objeto de valor?

La respuesta **depende del contexto**, no del concepto en sí. Algunas preguntas que ayudan:

1. **¿Me importa *cuál* es o solo *cómo* es?** Si solo importa cómo es → objeto de valor.
2. **¿Tiene sentido que «cambie» y siga siendo el mismo?** Sí → entidad.
3. **¿Necesito seguirle la pista a lo largo del tiempo?** Sí → entidad.
4. **¿Puedo sustituirlo por otro igual sin que nadie note la diferencia?** Sí → objeto de valor.

| Concepto | En un contexto… | …es | Porque |
|---|---|---|---|
| Dirección | Tienda en línea (dirección de envío) | Objeto de valor | Solo importa a dónde se envía. |
| Dirección | Compañía eléctrica (punto de suministro) | Entidad | Cada dirección tiene un contador, un contrato y un historial. |
| Asiento | Cine sin numerar | Objeto de valor | Cualquier asiento libre vale. |
| Asiento | Teatro con butacas numeradas | Entidad | Importa exactamente qué butaca es. |
| Billete de 10 € | Una tienda | Objeto de valor | Todos valen lo mismo. |
| Billete de 10 € | El Banco de España (control de billetes falsos) | Entidad | Cada billete tiene un número de serie que se rastrea. |

> En caso de duda, **empieza por objeto de valor**: es más sencillo, más seguro y más fácil de probar. Conviértelo en entidad solo si aparece la necesidad de identidad.

## 9. Adiós a los tipos primitivos sueltos

Un error muy común es representar todo con tipos básicos (`String`, `int`, `double`, `BigDecimal`). Se conoce como **obsesión por los primitivos** (*primitive obsession*):

```java
// ¿Qué es cada String? ¿Qué pasa si los paso en otro orden?
void registrar(String nombre, String email, String telefono, String dni) { ... }

registrar("ana@correo.es", "Ana", "12345678Z", "600111222");   // ¡compila sin errores!
```

Con objetos de valor, el compilador detecta el error y cada dato se valida en un único sitio:

```java
void registrar(Nombre nombre, Email email, Telefono telefono, Dni dni) { ... }

registrar(new Email("ana@correo.es"), new Nombre("Ana"), ...);   // error de compilación
```

Ventajas:

- **El compilador te protege** de mezclar datos.
- **Cada regla vive en un solo sitio** (el DNI se valida en `Dni`, y en ningún otro lugar).
- **El código cuenta más**: un método que recibe un `Dinero` dice mucho más que uno que recibe un `BigDecimal`.

Esta idea es también la regla 3 de la [Calistenia de objetos](<../07 - Diseno/Principios/Calistenia de objetos.md>): «encapsula todos los primitivos y cadenas».

## 10. Guardar entidades y objetos de valor

Las bases de datos tienen formas naturales de guardar ambos tipos:

| | Base de datos relacional (JPA) | MongoDB |
|---|---|---|
| **Entidad** | Su propia tabla, con clave primaria (`@Entity` + `@Id`). | Un documento con su `_id`. |
| **Objeto de valor** | Columnas dentro de la tabla de la entidad que lo contiene (`@Embeddable` / `@Embedded`). | Un subdocumento dentro del documento de la entidad. |
| **Colección de objetos de valor** | Una tabla secundaria (`@ElementCollection`). | Un array de subdocumentos. |

Con Hibernate 6.2 o superior (el que usa Spring Boot 4), un `record` puede ser `@Embeddable`:

```java
@Embeddable
public record Direccion(String calle, String codigoPostal, String ciudad) {}

@Entity
public class Cliente {
    @Id
    private Long id;

    @Embedded
    private Direccion direccion;   // se guarda como columnas calle, codigo_postal, ciudad
}
```

Más detalles en [Spring Data JPA](<../14 - Spring-Boot/Persistencia/Spring data jpa.md>) y [Relaciones y modelado](<../14 - Spring-Boot/Persistencia/Relaciones y modelado.md>).

## 11. Errores frecuentes

- **Objetos de valor modificables** (con *setters*): abren la puerta al problema de los alias.
- **No validar en el constructor**: un `Email` que admite cualquier texto no aporta nada frente a un `String`.
- **Comparar entidades por todos sus atributos**: dos clientes con el mismo nombre acabarían siendo «el mismo».
- **Dar identidad a todo**: poner un `id` a una `Direccion` de envío o a un `Dinero` solo porque «así se guarda en la base de datos».
- **Olvidar la escala de `BigDecimal`** al usarlo dentro de un `record`.
- **Listas o arrays modificables** dentro de un objeto de valor.
- **Confundir la entidad DDD con la anotación `@Entity`**.

## 12. Ejercicios

### Ejercicio 1: clasificar

Indica si cada concepto sería entidad u objeto de valor en una aplicación de **biblioteca pública**: socio, ISBN de un libro, ejemplar físico de un libro, fecha de devolución, préstamo, multa en euros.

<details>
<summary>Solución</summary>

- **Socio**: entidad (tiene número de socio y un historial).
- **ISBN**: objeto de valor (un código que solo importa por su valor).
- **Ejemplar físico**: entidad (la biblioteca necesita saber *qué* ejemplar concreto tiene cada socio, porque cada uno tiene su estado y su código de barras).
- **Fecha de devolución**: objeto de valor.
- **Préstamo**: entidad (se crea, se puede renovar y termina al devolverse).
- **Multa en euros**: la **cantidad** es un objeto de valor (`Dinero`); si la multa tiene su propio ciclo de vida (pendiente, pagada), la multa en sí sería una entidad.

</details>

### Ejercicio 2: un objeto de valor `Porcentaje`

Crea un `record Porcentaje(int valor)` que solo admita valores entre 0 y 100, y un método `aplicarA(BigDecimal cantidad)` que devuelva ese porcentaje de la cantidad.

<details>
<summary>Solución</summary>

```java
import java.math.BigDecimal;

record Porcentaje(int valor) {
    Porcentaje {
        if (valor < 0 || valor > 100) {
            throw new IllegalArgumentException("Un porcentaje va de 0 a 100: " + valor);
        }
    }

    BigDecimal aplicarA(BigDecimal cantidad) {
        return cantidad.multiply(BigDecimal.valueOf(valor)).divide(BigDecimal.valueOf(100));
    }
}

void main() {
    IO.println(new Porcentaje(25).aplicarA(new BigDecimal("80")));
    try {
        new Porcentaje(150);
    } catch (IllegalArgumentException e) {
        IO.println("Error: " + e.getMessage());
    }
}
```

Salida:

```
20
Error: Un porcentaje va de 0 a 100: 150
```

</details>

## 13. Glosario

| Término | Significado |
|---|---|
| **Entidad** | Objeto definido por su identidad, que perdura aunque cambien sus datos. |
| **Objeto de valor** | Objeto inmutable que solo importa por sus valores. |
| **Identidad** | Lo que distingue a una entidad de cualquier otra, normalmente un identificador. |
| **Inmutable** | Que no puede cambiar después de crearse. |
| **Problema de los alias** | Error que aparece cuando dos partes del programa comparten un objeto modificable y una lo cambia sin que la otra lo sepa. |
| **Copia defensiva** | Copia que un objeto hace de una lista o colección recibida para que nadie pueda cambiarla desde fuera. |
| **Constructor compacto** | Constructor de un `record` sin lista de parámetros, usado para validar y normalizar los datos. |
| **Obsesión por los primitivos** | Usar tipos básicos (`String`, `int`…) para conceptos del negocio que merecerían su propio tipo. |
| **`equals` / `hashCode`** | Métodos de Java que deciden si dos objetos son iguales y calculan un número que los resume. |

## 14. Referencias

- Martin Fowler — Value Object: <https://martinfowler.com/bliki/ValueObject.html>
- Martin Fowler — Evans Classification: <https://martinfowler.com/bliki/EvansClassification.html>
- Martin Fowler — Aliasing Bug: <https://martinfowler.com/bliki/AliasingBug.html>
- JEP 395 — Records: <https://openjdk.org/jeps/395>
- Proyecto Valhalla (OpenJDK): <https://openjdk.org/projects/valhalla/>
- Hibernate ORM — documentación de tipos embebibles: <https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#embeddables>
