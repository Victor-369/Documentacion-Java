# Modelo de dominio siempre válido

> Versión de referencia: **Java 25 (LTS)** o superior. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25.
>
> Documentos relacionados: [Entidades y objetos de valor](<Entidades y objetos de valor.md>) · [Modelo de dominio anémico y rico](<Modelo de dominio anemico y rico.md>) · [DTOs y validación](<../14 - Spring-Boot/APIs-REST/DTOs y validacion.md>) · [Excepciones checked y unchecked](<../06 - Excepciones/Excepciones checked y unchecked.md>)

## Índice

1. [La idea en una frase](#1-la-idea-en-una-frase)
2. [¿Qué es una invariante?](#2-qué-es-una-invariante)
3. [Dos formas de validar](#3-dos-formas-de-validar)
4. [Validación e invariantes son la misma regla](#4-validación-e-invariantes-son-la-misma-regla)
5. [Excepción o resultado: cuándo usar cada uno](#5-excepción-o-resultado-cuándo-usar-cada-uno)
6. [Ejemplo completo: dos líneas de defensa](#6-ejemplo-completo-dos-líneas-de-defensa)
7. [Reglas que dependen del contexto: «¿puedo?» y «hazlo»](#7-reglas-que-dependen-del-contexto-puedo-y-hazlo)
8. [Deja que el compilador valide por ti](#8-deja-que-el-compilador-valide-por-ti)
9. [Los textos de error no son del dominio](#9-los-textos-de-error-no-son-del-dominio)
10. [Objeciones habituales y cómo resolverlas](#10-objeciones-habituales-y-cómo-resolverlas)
11. [Herramientas de Java 25 para objetos siempre válidos](#11-herramientas-de-java-25-para-objetos-siempre-válidos)
12. [Y en Spring Boot, ¿dónde va cada validación?](#12-y-en-spring-boot-dónde-va-cada-validación)
13. [Errores frecuentes](#13-errores-frecuentes)
14. [Glosario](#14-glosario)
15. [Referencias](#15-referencias)

---

## 1. La idea en una frase

> **Un objeto del dominio nunca puede estar en un estado incorrecto: o se crea válido, o no se crea.**

Si existe un objeto `Email`, es un correo válido. Si existe un `Pedido` confirmado, tiene al menos una línea. No hace falta comprobarlo cada vez que se usa, porque **es imposible que exista de otra manera**.

> **Analogía:** el carné de conducir. Para que te lo den, primero pasas los exámenes. Una vez lo tienes, nadie vuelve a examinarte cada vez que coges el coche: el carné **garantiza** que estás capacitado. Un objeto siempre válido es como ese carné: su mera existencia es una garantía.

## 2. ¿Qué es una invariante?

Una **invariante** es una condición que **debe cumplirse siempre** para un objeto. No «casi siempre», ni «después de llamar a `validar()`»: **siempre**.

Vladimir Khorikov lo explica con dos ejemplos muy gráficos:

- Un **unicornio sin cuerno** no es un unicornio: es un caballo.
- Un **triángulo con cuatro lados** no es un triángulo: es otra figura.

Es decir, las invariantes **definen lo que es** un objeto. Si no se cumplen, el objeto deja de ser lo que dice ser.

Ejemplos en una tienda:

| Objeto | Invariantes |
|---|---|
| `Email` | Contiene una arroba, tiene texto antes y un dominio después. |
| `Dinero` | La cantidad no es negativa y tiene una moneda. |
| `Linea` de pedido | Al menos una unidad. |
| `Pedido` | Un pedido confirmado tiene al menos una línea; un pedido enviado no se puede cancelar. |
| `RangoDeFechas` | La fecha final no es anterior a la inicial. |

## 3. Dos formas de validar

Hay dos enfoques opuestos para asegurar que los datos son correctos.

### Enfoque 1: validar cuando haga falta

Los objetos pueden estar en cualquier estado, y existe un método `esValido()` que se llama «cuando toca»:

```java
var cliente = new Cliente();
cliente.setEmail("esto no es un correo");   // permitido
// ... muchas líneas después ...
if (cliente.esValido()) {                   // ¿y si alguien se olvida de llamarlo?
    guardar(cliente);
}
```

Problemas:

- Hay que **acordarse** de llamar a `esValido()`. Basta un olvido para guardar datos incorrectos.
- Cualquier método que reciba un `Cliente` **no puede fiarse** de él y acaba volviendo a comprobarlo (código defensivo repetido por todas partes).
- Los errores se descubren **tarde**, lejos del sitio donde se cometieron, y cuesta encontrar su origen.

### Enfoque 2: siempre válido

Los objetos **se validan al crearse y en cada cambio**. Si los datos no son correctos, el objeto no llega a existir o el cambio no se produce:

```java
var email = new Email("esto no es un correo");   // lanza una excepción: el objeto no existe
```

Ventajas:

- **Cero olvidos**: la validación ocurre siempre, no depende de nadie.
- **Confianza total**: un método que recibe un `Email` sabe que es válido. No hay que volver a comprobarlo.
- **Fallar rápido** (*fail fast*): el error aparece justo donde se produce, con un mensaje claro.

Este documento defiende el segundo enfoque, el **modelo de dominio siempre válido** (*always-valid domain model*).

## 4. Validación e invariantes son la misma regla

Hay quien piensa que «validar los datos de entrada» y «proteger las invariantes» son cosas distintas. Khorikov argumenta que **son la misma regla de negocio vista desde dos lugares**:

- Desde **fuera del dominio** (el controlador, el servicio de aplicación), la regla se ve como **validación de la entrada**: «el correo que ha escrito el usuario no es válido».
- Desde **dentro del dominio**, la misma regla se ve como una **invariante**: «un `Email` siempre tiene arroba».

Por eso la regla se comprueba **dos veces**, en dos **líneas de defensa**:

```
     Datos del usuario
            │
            ▼
 ┌───────────────────────────┐
 │ 1.ª línea de defensa      │  Controlador / servicio de aplicación
 │ VALIDACIÓN DE LA ENTRADA  │  Filtra los datos incorrectos.
 │ → devuelve un error       │  Es lo esperado: los usuarios se equivocan.
 └───────────────────────────┘
            │ datos correctos
            ▼
 ┌───────────────────────────┐
 │ 2.ª línea de defensa      │  Modelo de dominio
 │ INVARIANTES               │  Comprueba de nuevo la regla.
 │ → lanza una excepción     │  Si falla, hay un ERROR DE PROGRAMACIÓN.
 └───────────────────────────┘
```

Que la regla se compruebe dos veces **no es duplicación de conocimiento** si ambas comprobaciones usan **el mismo código** (por ejemplo, el mismo método del objeto de valor), como verás en el ejemplo.

## 5. Excepción o resultado: cuándo usar cada uno

La clave está en distinguir entre lo **esperado** y lo **excepcional**:

| Situación | ¿Es esperable? | Qué hacer |
|---|---|---|
| El usuario escribe un correo sin arroba en un formulario. | **Sí**: la gente se equivoca constantemente. | Devolver un **resultado** que indique el error, para mostrarlo con calma. |
| Una parte del programa intenta crear un `Email` sin arroba. | **No**: si llega hasta aquí, alguien se ha saltado la validación. Es un fallo del programa. | Lanzar una **excepción** y **fallar rápido**. |

En Java 25, un **resultado** se puede expresar muy bien con una interfaz `sealed` y dos *records* (se explica a fondo en [Programación funcional](<../02 - Programacion funcional/Programacion funcional.md>)):

```java
sealed interface Resultado<T> permits Exito, Fallo {}
record Exito<T>(T valor) implements Resultado<T> {}
record Fallo<T>(CodigoError error) implements Resultado<T> {}
```

## 6. Ejemplo completo: dos líneas de defensa

Este programa simula el alta de clientes. El objeto de valor `Email` ofrece **dos formas de crearse**, ambas basadas en la **misma regla**:

- `Email.crear(texto)`: para datos que vienen **del usuario**. Devuelve un `Resultado` (nunca lanza excepción).
- `new Email(texto)`: para el resto del código. Si el texto no es válido, **lanza una excepción**.

```java
import java.util.Locale;

// ---------- Códigos de error del dominio (sin textos: los textos son de la presentación) ----------

enum CodigoError { EMAIL_VACIO, EMAIL_SIN_ARROBA, NOMBRE_VACIO }

// ---------- Resultado: éxito o fallo ----------

sealed interface Resultado<T> permits Exito, Fallo {}
record Exito<T>(T valor) implements Resultado<T> {}
record Fallo<T>(CodigoError error) implements Resultado<T> {}

// ---------- Objeto de valor siempre válido ----------

record Email(String valor) {

    // 2.ª línea de defensa: si algo llega aquí mal, es un error de programación
    Email {
        CodigoError error = comprobar(valor);
        if (error != null) {
            throw new IllegalArgumentException("Email inválido (" + error + "): " + valor);
        }
        valor = valor.strip().toLowerCase(Locale.ROOT);
    }

    // 1.ª línea de defensa: para datos que vienen del usuario
    static Resultado<Email> crear(String texto) {
        CodigoError error = comprobar(texto);
        return error == null ? new Exito<>(new Email(texto)) : new Fallo<>(error);
    }

    // La regla de negocio existe UNA sola vez
    private static CodigoError comprobar(String texto) {
        if (texto == null || texto.isBlank()) {
            return CodigoError.EMAIL_VACIO;
        }
        if (!texto.matches("\\s*[^@\\s]+@[^@\\s]+\\.[^@\\s]+\\s*")) {
            return CodigoError.EMAIL_SIN_ARROBA;
        }
        return null;
    }
}

// ---------- Entidad siempre válida ----------

class Cliente {
    private final String nombre;
    private Email email;

    Cliente(String nombre, Email email) {
        if (nombre == null || nombre.isBlank()) {
            throw new IllegalArgumentException("El nombre es obligatorio");
        }
        if (email == null) {
            throw new IllegalArgumentException("El email es obligatorio");
        }
        this.nombre = nombre.strip();
        this.email = email;
    }

    void cambiarEmail(Email nuevo) {
        if (nuevo == null) {
            throw new IllegalArgumentException("El email es obligatorio");
        }
        this.email = nuevo;
    }

    @Override
    public String toString() {
        return nombre + " <" + email.valor() + ">";
    }
}

// ---------- "Controlador": recibe datos del usuario y traduce los códigos a textos ----------

String mensaje(CodigoError error) {
    return switch (error) {
        case EMAIL_VACIO -> "Escribe tu correo electrónico.";
        case EMAIL_SIN_ARROBA -> "El correo debe tener el formato nombre@dominio.es.";
        case NOMBRE_VACIO -> "Escribe tu nombre.";
    };
}

void altaDesdeFormulario(String nombre, String textoEmail) {
    if (nombre == null || nombre.isBlank()) {
        IO.println("Formulario rechazado: " + mensaje(CodigoError.NOMBRE_VACIO));
        return;
    }
    switch (Email.crear(textoEmail)) {
        case Exito<Email>(Email email) -> IO.println("Cliente creado: " + new Cliente(nombre, email));
        case Fallo<Email>(CodigoError error) -> IO.println("Formulario rechazado: " + mensaje(error));
    }
}

void main() {
    altaDesdeFormulario("Ana", "  Ana@Correo.ES ");
    altaDesdeFormulario("Luis", "luis-arroba-correo.es");
    altaDesdeFormulario("Marta", "");
    altaDesdeFormulario("", "sin@nombre.es");

    // Un error de programación: alguien crea un Email sin pasar por la validación
    try {
        new Email("mal");
    } catch (IllegalArgumentException e) {
        IO.println("Fallo del programa detectado: " + e.getMessage());
    }
}
```

Salida:

```
Cliente creado: Ana <ana@correo.es>
Formulario rechazado: El correo debe tener el formato nombre@dominio.es.
Formulario rechazado: Escribe tu correo electrónico.
Formulario rechazado: Escribe tu nombre.
Fallo del programa detectado: Email inválido (EMAIL_SIN_ARROBA): mal
```

Puntos clave:

- La regla del correo vive **solo** en `Email.comprobar`. La usan las dos líneas de defensa.
- Los errores **esperados** (el usuario se equivoca) se devuelven como `Fallo` y se muestran con un mensaje amable.
- El error **inesperado** (código que crea un `Email` incorrecto) lanza una excepción inmediatamente.
- Una vez creado, un `Cliente` **siempre** tiene nombre y correo válidos. Nadie más necesita comprobarlo.

## 7. Reglas que dependen del contexto: «¿puedo?» y «hazlo»

Una objeción frecuente es: «la validez depende del contexto; un pedido se puede cancelar en unos casos y en otros no». Khorikov responde que **el contexto forma parte de la regla de negocio**, y que se puede expresar con una pareja de métodos:

- **«¿Puedo?»** (`puedeX()` o `comprobarX()`): consulta, sin cambiar nada, si la operación está permitida y por qué no.
- **«Hazlo»** (`x()`): realiza la operación. Antes, llama a «¿puedo?» y, si la respuesta es no, lanza una excepción.

```java
import java.util.Optional;

enum CodigoError { YA_ENVIADO, YA_CANCELADO }

enum Estado { CONFIRMADO, ENVIADO, CANCELADO }

class Pedido {
    private Estado estado = Estado.CONFIRMADO;

    // "¿Puedo?": no cambia nada, solo informa
    Optional<CodigoError> comprobarCancelacion() {
        return switch (estado) {
            case ENVIADO -> Optional.of(CodigoError.YA_ENVIADO);
            case CANCELADO -> Optional.of(CodigoError.YA_CANCELADO);
            case CONFIRMADO -> Optional.empty();
        };
    }

    // "Hazlo": reutiliza la misma regla y, si no se cumple, falla rápido
    void cancelar() {
        comprobarCancelacion().ifPresent(error -> {
            throw new IllegalStateException("No se puede cancelar: " + error);
        });
        estado = Estado.CANCELADO;
    }

    void enviar() {
        estado = Estado.ENVIADO;
    }

    Estado estado() {
        return estado;
    }
}

// Servicio de aplicación: pregunta primero y actúa solo si se puede
void solicitarCancelacion(Pedido pedido) {
    var error = pedido.comprobarCancelacion();
    if (error.isPresent()) {
        IO.println("Cancelación rechazada: " + error.get());
        return;
    }
    pedido.cancelar();
    IO.println("Pedido cancelado");
}

void main() {
    var pedido1 = new Pedido();
    solicitarCancelacion(pedido1);
    solicitarCancelacion(pedido1);

    var pedido2 = new Pedido();
    pedido2.enviar();
    solicitarCancelacion(pedido2);

    try {
        pedido2.cancelar();    // alguien se salta la comprobación
    } catch (IllegalStateException e) {
        IO.println("Error de programación: " + e.getMessage());
    }
}
```

Salida:

```
Pedido cancelado
Cancelación rechazada: YA_CANCELADO
Cancelación rechazada: YA_ENVIADO
Error de programación: No se puede cancelar: YA_ENVIADO
```

La interfaz de usuario también puede usar `comprobarCancelacion()` para **desactivar el botón «Cancelar»** cuando no se pueda cancelar, sin repetir la regla.

## 8. Deja que el compilador valide por ti

La mejor validación es la que **no hace falta escribir**, porque el propio sistema de tipos impide el error. Khorikov lo resume así: es preferible que la regla la garantice **el tipo** a que la compruebe **un `if` en tiempo de ejecución**.

Ejemplo: en una tienda hay **invitados** (sin cuenta) y **clientes registrados** (con correo). Solo los registrados pueden recibir facturas por correo.

Con un indicador de tipo, cada método tiene que comprobar a mano:

```java
// Con un enum y atributos opcionales: el email puede ser null según el tipo...
class Usuario {
    TipoUsuario tipo;    // INVITADO o REGISTRADO
    Email email;         // null si es invitado
}

void enviarFactura(Usuario u) {
    if (u.tipo != TipoUsuario.REGISTRADO || u.email == null) {   // hay que acordarse siempre
        throw new IllegalStateException("Solo para registrados");
    }
    // ...
}
```

Con tipos distintos (y una interfaz `sealed`), el error **ni siquiera compila**:

```java
record Email(String valor) {
    Email {
        if (!valor.contains("@")) {
            throw new IllegalArgumentException("Email inválido");
        }
    }
}

sealed interface Usuario permits Invitado, Registrado {}
record Invitado(String sesion) implements Usuario {}
record Registrado(String nombre, Email email) implements Usuario {}   // el email es obligatorio

// Solo acepta registrados: no hay nada que comprobar
void enviarFactura(Registrado cliente) {
    IO.println("Factura enviada a " + cliente.email().valor());
}

String saludo(Usuario usuario) {
    return switch (usuario) {               // el compilador exige tratar todos los casos
        case Invitado _ -> "Hola, ¿quieres crear una cuenta?";
        case Registrado r -> "Hola, " + r.nombre();
    };
}

void main() {
    Usuario ana = new Registrado("Ana", new Email("ana@correo.es"));
    Usuario anonimo = new Invitado("sesion-42");

    IO.println(saludo(ana));
    IO.println(saludo(anonimo));

    if (ana instanceof Registrado registrado) {
        enviarFactura(registrado);
    }
    // enviarFactura(anonimo);   // ← no compila: un Invitado no es un Registrado
}
```

Salida:

```
Hola, Ana
Hola, ¿quieres crear una cuenta?
Factura enviada a ana@correo.es
```

## 9. Los textos de error no son del dominio

¿Quién decide el **texto** que ve el usuario («El correo debe tener el formato nombre@dominio.es»)? La regla es del dominio, pero **el texto es cosa de la presentación**:

- El mismo error puede mostrarse en castellano, catalán o inglés.
- Una aplicación móvil y una web pueden necesitar textos distintos.
- Un cambio de redacción no debería obligar a tocar las reglas del negocio.

Por eso, en el ejemplo, el dominio devuelve **códigos de error** (`CodigoError.EMAIL_SIN_ARROBA`) y el controlador los traduce a texto. En Spring Boot, esta traducción se suele hacer con los ficheros de mensajes (`messages.properties`) o en el manejador global de errores (ver [Gestión de errores](<../14 - Spring-Boot/APIs-REST/Gestion de errores.md>)).

## 10. Objeciones habituales y cómo resolverlas

### «Tengo datos antiguos que no cumplen las reglas nuevas»

Imagina que hoy decides que todos los clientes deben tener dirección, pero en la base de datos hay miles de clientes antiguos sin ella. Si `Cliente` exige dirección, ¡no podrás cargarlos!

Solución de Khorikov en tres pasos:

1. Mantén la clase actual (`Cliente`, con dirección opcional) y crea una **clase de transición** más estricta (`ClienteConDireccion`) para las operaciones que ya exigen la regla nueva.
2. Pide a los clientes antiguos que completen sus datos (o complétalos con un proceso de migración).
3. Cuando todos los datos cumplan la regla, **elimina la clase antigua** y deja solo la estricta.

### «Mi formulario es muy largo y el usuario quiere guardar a medias»

Un alta de 30 campos que el usuario rellena en varios días no puede crear un `Cliente` completo desde el principio. No es un motivo para relajar las reglas de `Cliente`: es una señal de que **existe otro concepto del negocio**, más permisivo:

```
SolicitudDeAlta (borrador)  ──── el usuario la envía ────▶  Cliente
  · casi todo es opcional                                   · todo obligatorio y validado
  · se puede guardar a medias                               · siempre válido
```

`SolicitudDeAlta` también es siempre válida, solo que **sus** reglas son otras (por ejemplo, «el correo, si existe, tiene arroba»). Al enviarla, se convierte en un `Cliente` y en ese momento se aplican todas las reglas.

### «Validar dos veces es repetir código»

No si ambas comprobaciones reutilizan **el mismo método** del dominio, como `Email.comprobar` en el ejemplo. La regla existe una vez; se **consulta** desde dos sitios.

## 11. Herramientas de Java 25 para objetos siempre válidos

| Herramienta | Cómo ayuda | Más información |
|---|---|---|
| **Constructor compacto de `record`** | Valida y normaliza los datos antes de guardarlos. | [Records](<../01 - Fundamentos del lenguaje/Records.md>) |
| **Atributos `final` y sin *setters*** | Los datos no pueden cambiar sin pasar por un método que compruebe las reglas. | [Herencia, encapsulación y polimorfismo](<../01 - Fundamentos del lenguaje/Herencia, encapsulacion y polimorfismo.md>) |
| **Fábricas estáticas** (`Email.crear`) | Ofrecen una forma de crear el objeto que devuelve un resultado en lugar de lanzar una excepción. | [Patrones creacionales](<../07 - Diseno/Patrones/Patrones creacionales.md>) |
| **Interfaces `sealed` y `switch` con patrones** | Modelan estados o variantes como tipos distintos, y el compilador comprueba que se tratan todos. | [Programación funcional](<../02 - Programacion funcional/Programacion funcional.md>) |
| **Colecciones inmodificables** (`List.copyOf`) | Impiden cambiar las listas internas desde fuera. | [Colecciones](<../01 - Fundamentos del lenguaje/Colecciones.md>) |
| **Constructores flexibles** (Java 25) | Permiten validar los argumentos **antes** de llamar a `super(...)`, de modo que ni siquiera la clase padre llega a ver datos incorrectos. | [Herencia, encapsulación y polimorfismo](<../01 - Fundamentos del lenguaje/Herencia, encapsulacion y polimorfismo.md>) |

Ejemplo de constructor flexible:

```java
abstract class Documento {
    private final String codigo;

    Documento(String codigo) {
        this.codigo = codigo;
    }

    String codigo() {
        return codigo;
    }
}

class Factura extends Documento {

    Factura(String codigo) {
        // Desde Java 25 se puede comprobar ANTES de llamar a super(...)
        if (codigo == null || !codigo.matches("F-\\d{4}")) {
            throw new IllegalArgumentException("Código de factura no válido: " + codigo);
        }
        super(codigo);
    }
}

void main() {
    IO.println(new Factura("F-0001").codigo());
    try {
        new Factura("1234");
    } catch (IllegalArgumentException e) {
        IO.println("Error: " + e.getMessage());
    }
}
```

Salida:

```
F-0001
Error: Código de factura no válido: 1234
```

## 12. Y en Spring Boot, ¿dónde va cada validación?

| Lugar | Qué se valida | Herramienta |
|---|---|---|
| **DTO de entrada** (controlador) | Formato de los datos recibidos: campos obligatorios, longitudes, formato de correo. Es la **primera línea de defensa**. | Bean Validation (`@NotBlank`, `@Email`, `@Valid`). Ver [DTOs y validación](<../14 - Spring-Boot/APIs-REST/DTOs y validacion.md>). |
| **Servicio de aplicación** | Reglas que necesitan información externa: «¿ya existe un cliente con ese correo?». | Consultas al repositorio. |
| **Modelo de dominio** | Invariantes: lo que define a cada objeto. Es la **última línea de defensa**. | Constructores, objetos de valor y métodos de negocio que lanzan excepciones. |

Khorikov recomienda además **no usar las clases del dominio como DTO**: los objetos que entran y salen de la API (contratos) son una cosa y los objetos del dominio, otra. Así, el formato del JSON puede cambiar sin tocar las reglas, y el dominio no queda expuesto.

## 13. Errores frecuentes

- **Constructor vacío y *setters* para todo**: el objeto nace incompleto y depende de que alguien lo rellene bien.
- **Un método `esValido()` que hay que acordarse de llamar.**
- **Lanzar excepciones para errores de usuario esperables** y usarlas para controlar el flujo del formulario.
- **Escribir la misma regla en el controlador y en la entidad con código distinto**, que con el tiempo deja de coincidir.
- **Textos de error en el dominio**, mezclados con las reglas.
- **Relajar las reglas de una entidad para soportar un caso especial** en lugar de crear el concepto que falta (como `SolicitudDeAlta`).
- **Usar un `enum` de tipo y atributos que pueden ser `null`** cuando dos tipos distintos expresarían la regla sin ningún `if`.

## 14. Glosario

| Término | Significado |
|---|---|
| **Invariante** | Condición que un objeto debe cumplir siempre; define lo que el objeto es. |
| **Modelo siempre válido** | Modelo en el que los objetos no pueden existir ni quedar en un estado incorrecto. |
| **Validación de la entrada** | Comprobación de los datos que llegan desde fuera (usuario, otro sistema). |
| **Línea de defensa** | Punto del programa donde se comprueba una regla. |
| **Fallar rápido** | Detener la operación en cuanto se detecta un error, en el mismo lugar donde se produce. |
| **Resultado** | Objeto que representa el éxito (con un valor) o el fallo (con un error) de una operación, sin usar excepciones. |
| **Código de error** | Identificador de un error, sin texto; la presentación decide cómo mostrarlo. |
| **Clase de transición** | Clase temporal que permite introducir una regla nueva mientras los datos antiguos se adaptan. |
| **Constructor flexible** | Constructor que, desde Java 25, puede ejecutar código antes de llamar a `super(...)`. |

## 15. Referencias

- Vladimir Khorikov — Always-Valid Domain Model: <https://enterprisecraftsmanship.com/posts/always-valid-domain-model>
- Vladimir Khorikov — Validation and DDD: <https://enterprisecraftsmanship.com/posts/validation-and-ddd/>
- Martin Fowler — Replacing Throwing Exceptions with Notification in Validations: <https://martinfowler.com/articles/replaceThrowWithNotification.html>
- JEP 513 — Flexible Constructor Bodies (Java 25): <https://openjdk.org/jeps/513>
- JEP 409 — Sealed Classes: <https://openjdk.org/jeps/409>
