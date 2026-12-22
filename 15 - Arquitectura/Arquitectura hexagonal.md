# Arquitectura hexagonal (puertos y adaptadores)

> Versión de referencia: **Java 25 (LTS)** o superior, con **Spring Boot 4**. Los programas completos de este documento se han compilado y ejecutado con OpenJDK 25, y el ejemplo de Spring Boot (con sus pruebas) con Spring Boot 4.2.
>
> Documentos relacionados: [Arquitectura limpia](<Arquitectura limpia.md>) · [Arquitectura por capas](<Arquitectura por capas.md>) · [Arquitectura avanzada](<Arquitectura avanzada.md>) · [Aislamiento del modelo de dominio](<../16 - Diseno guiado por el dominio/Aislamiento del modelo de dominio.md>) · [Principios SOLID](<../07 - Diseno/Principios/Principio SOLID.md>)

## Índice

1. [El problema que quiere resolver](#1-el-problema-que-quiere-resolver)
2. [La idea: dentro y fuera](#2-la-idea-dentro-y-fuera)
3. [Puertos y adaptadores](#3-puertos-y-adaptadores)
4. [Lado conductor y lado conducido](#4-lado-conductor-y-lado-conducido)
5. [¿Por qué un hexágono?](#5-por-qué-un-hexágono)
6. [Un primer ejemplo en Java puro](#6-un-primer-ejemplo-en-java-puro)
7. [La regla de dependencia y la inversión de dependencias](#7-la-regla-de-dependencia-y-la-inversión-de-dependencias)
8. [Desarrollar y probar por etapas](#8-desarrollar-y-probar-por-etapas)
9. [Ejemplo completo con Spring Boot](#9-ejemplo-completo-con-spring-boot)
10. [Probar cada pieza](#10-probar-cada-pieza)
11. [Vigilar las reglas con ArchUnit](#11-vigilar-las-reglas-con-archunit)
12. [Ventajas e inconvenientes](#12-ventajas-e-inconvenientes)
13. [Relación con otras arquitecturas](#13-relación-con-otras-arquitecturas)
14. [Errores frecuentes](#14-errores-frecuentes)
15. [Glosario](#15-glosario)
16. [Referencias](#16-referencias)

---

## 1. El problema que quiere resolver

En 2005, **Alistair Cockburn** describió dos problemas que veía una y otra vez en las aplicaciones:

1. **La lógica de negocio se mezcla con la interfaz de usuario.** Las reglas acaban escritas dentro de las pantallas o de los controladores web. Consecuencias: no se pueden probar sin la pantalla, no se pueden usar desde otro sitio (un proceso nocturno, otra aplicación) y, si cambia la pantalla, se rompen las reglas.
2. **La aplicación depende de la base de datos.** No se puede ejecutar ni probar sin tener una base de datos real funcionando. Si la base de datos está caída o en obras, todo el equipo se queda parado.

Cockburn se dio cuenta de que **los dos problemas tienen la misma causa**: la lógica de negocio está **enredada** con cosas externas a ella (personas, pantallas, bases de datos, otros sistemas).

> **Analogía:** un portátil. El portátil no sabe si está conectado a un monitor de una marca u otra, a un teclado con cable o inalámbrico, o a un disco externo concreto. Tiene **puertos** (USB, HDMI…) con unas normas claras, y cualquier dispositivo que cumpla la norma, directamente o con un **adaptador**, funciona. Puedes cambiar el monitor sin cambiar el portátil.

## 2. La idea: dentro y fuera

La propuesta de Cockburn, que llamó **arquitectura hexagonal** o **puertos y adaptadores** (*Ports and Adapters*), tiene un objetivo claro:

> **Que la aplicación pueda ser usada igual de bien por personas, por otros programas, por pruebas automáticas o por procesos por lotes, y que se pueda desarrollar y probar aislada de las bases de datos y de los dispositivos con los que acabará funcionando.**

Para ello divide el programa en dos zonas:

- **Dentro**: la **aplicación**, con su lógica de negocio. No sabe nada de pantallas, HTTP, bases de datos ni correos.
- **Fuera**: todo lo demás. Personas, navegadores, otras aplicaciones, bases de datos, servicios de correo, colas de mensajes…

La regla es: **el código de dentro no debe filtrarse hacia fuera, ni el de fuera hacia dentro**. Cockburn insiste en que la asimetría importante es **dentro frente a fuera**, no «arriba frente a abajo» ni «izquierda frente a derecha», como en los dibujos de capas.

```
                         FUERA
        Navegador     Pruebas automáticas     Proceso nocturno
             │                │                     │
             ▼                ▼                     ▼
          ┌────────────────────────────────────────────┐
          │  adaptador        adaptador      adaptador │
          │      └───────────────┼───────────────┘     │
          │                  ┌───▼───┐                 │
          │                  │ PUERTO│                 │
          │          ┌───────┴───────┴───────┐         │
          │          │       DENTRO          │         │
          │          │  lógica de negocio    │         │
          │          └───────┬───────┬───────┘         │
          │              ┌───▼──┐ ┌──▼───┐             │
          │              │PUERTO│ │PUERTO│             │
          │              └───┬──┘ └──┬───┘             │
          │          adaptador       adaptador         │
          └──────────────┼───────────────┼─────────────┘
                         ▼               ▼
                   Base de datos     Servicio de correo
                         FUERA
```

## 3. Puertos y adaptadores

- Un **puerto** es una **conversación con un propósito** entre la aplicación y el exterior. En Java se expresa como una **interfaz**, definida **por la aplicación** y con su lenguaje: «registrar un cliente», «guardar un pedido», «enviar una notificación».
- Un **adaptador** es el código que **traduce** entre una tecnología concreta y un puerto. Convierte, por ejemplo, una petición HTTP en una llamada al puerto, o una llamada al puerto en una sentencia SQL.

Para **un mismo puerto puede haber varios adaptadores**:

| Puerto | Adaptadores posibles |
|---|---|
| «Registrar cliente» (entrada) | Controlador REST, formulario web, línea de comandos, prueba automática. |
| «Guardar clientes» (salida) | Repositorio JPA (PostgreSQL), repositorio MongoDB, repositorio en memoria para pruebas. |
| «Enviar notificación» (salida) | Correo SMTP, SMS, mensaje a una cola, adaptador falso que solo lo anota. |

## 4. Lado conductor y lado conducido

Cockburn distingue dos tipos de actores, y con ellos, dos lados del hexágono:

| | **Lado conductor** (*driving*, primario) | **Lado conducido** (*driven*, secundario) |
|---|---|---|
| **Quién inicia la conversación** | El actor externo: **él usa** la aplicación. | La aplicación: **ella usa** al actor externo. |
| **Actores típicos** | Una persona con un navegador, otra aplicación que llama a tu API, una prueba automática, un proceso programado. | La base de datos, el servicio de correo, una API de pagos, una cola de mensajes. |
| **Puerto** | **De entrada**: lo que la aplicación ofrece (casos de uso). | **De salida**: lo que la aplicación necesita. |
| **Adaptador** | Llama al puerto (por ejemplo, un `@RestController`). | Implementa el puerto (por ejemplo, un repositorio JPA). |
| **Dónde se dibuja** | A la izquierda (o arriba). | A la derecha (o abajo). |

## 5. ¿Por qué un hexágono?

El número seis **no tiene ningún significado especial**. Cockburn eligió un hexágono para romper con los dibujos de capas (que sugieren solo «arriba» y «abajo») y para tener **espacio para dibujar varios puertos** alrededor. Según su experiencia, una aplicación suele tener **entre dos y cuatro puertos**: no hace falta uno por cada tabla o por cada pantalla, sino uno por cada **conversación con un propósito**.

## 6. Un primer ejemplo en Java puro

Cockburn ilustra la idea con un ejemplo mínimo: una aplicación que calcula **descuentos**, donde el porcentaje depende del importe y está guardado «en algún sitio». La versión en Java:

```java
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.List;

// ======================= DENTRO DEL HEXÁGONO =======================

// Puerto de ENTRADA: lo que la aplicación ofrece
interface CalcularDescuento {
    BigDecimal descuentoPara(BigDecimal importe);
}

// Puerto de SALIDA: lo que la aplicación necesita (¿de dónde salen las tarifas?)
interface Tarifas {
    BigDecimal tasaPara(BigDecimal importe);
}

// La aplicación: solo conoce los puertos, nunca la tecnología
class Descuentos implements CalcularDescuento {
    private final Tarifas tarifas;

    Descuentos(Tarifas tarifas) {           // el adaptador de salida se recibe desde fuera
        this.tarifas = tarifas;
    }

    @Override
    public BigDecimal descuentoPara(BigDecimal importe) {
        return importe.multiply(tarifas.tasaPara(importe)).setScale(2, RoundingMode.HALF_UP);
    }
}

// ======================= FUERA: ADAPTADORES DE SALIDA =======================

// Adaptador de prueba: tasa fija, sin base de datos
class TarifaFija implements Tarifas {
    @Override
    public BigDecimal tasaPara(BigDecimal importe) {
        return new BigDecimal("0.01");
    }
}

// Adaptador "real": tarifas por tramos (en la realidad vendrían de una base de datos)
class TarifasPorTramos implements Tarifas {
    @Override
    public BigDecimal tasaPara(BigDecimal importe) {
        if (importe.compareTo(new BigDecimal("1000")) >= 0) return new BigDecimal("0.05");
        if (importe.compareTo(new BigDecimal("100")) >= 0) return new BigDecimal("0.02");
        return BigDecimal.ZERO;
    }
}

// ======================= FUERA: ADAPTADORES DE ENTRADA =======================

// Adaptador de entrada 1: una "pantalla" de consola
void pantalla(CalcularDescuento app, String importe) {
    IO.println("Importe " + importe + " € → descuento " + app.descuentoPara(new BigDecimal(importe)) + " €");
}

// Adaptador de entrada 2: un banco de pruebas automático que comprueba una tabla de casos
void bancoDePruebas(CalcularDescuento app) {
    record Caso(String importe, String esperado) {}
    var casos = List.of(new Caso("50", "0.00"), new Caso("100", "2.00"), new Caso("2000", "100.00"));
    for (var caso : casos) {
        var obtenido = app.descuentoPara(new BigDecimal(caso.importe()));
        var ok = obtenido.compareTo(new BigDecimal(caso.esperado())) == 0;
        IO.println((ok ? "✔ " : "✘ ") + caso.importe() + " → " + obtenido);
    }
}

void main() {
    IO.println("--- Pantalla + tarifa fija (sin base de datos) ---");
    pantalla(new Descuentos(new TarifaFija()), "500");

    IO.println("--- Pantalla + tarifas por tramos ---");
    pantalla(new Descuentos(new TarifasPorTramos()), "500");

    IO.println("--- Banco de pruebas automático + tarifas por tramos ---");
    bancoDePruebas(new Descuentos(new TarifasPorTramos()));
}
```

Salida:

```
--- Pantalla + tarifa fija (sin base de datos) ---
Importe 500 € → descuento 5.00 €
--- Pantalla + tarifas por tramos ---
Importe 500 € → descuento 10.00 €
--- Banco de pruebas automático + tarifas por tramos ---
✔ 50 → 0.00
✔ 100 → 2.00
✔ 2000 → 100.00
```

La clase `Descuentos` (la aplicación) **no ha cambiado ni una línea** en las tres combinaciones. Lo único que cambia son los adaptadores que se le conectan por cada lado.

## 7. La regla de dependencia y la inversión de dependencias

Fíjate en hacia dónde apuntan las dependencias en el ejemplo:

```
 pantalla ─────usa─────▶ CalcularDescuento ◀──implementa── Descuentos ───usa───▶ Tarifas ◀──implementa── TarifasPorTramos
 (fuera)                 (puerto, dentro)                  (dentro)              (puerto, dentro)        (fuera)
```

**Todas las flechas apuntan hacia dentro.** Lo más llamativo es el lado derecho: la aplicación **usa** las tarifas, pero no depende de `TarifasPorTramos`; es `TarifasPorTramos` la que depende de la interfaz `Tarifas`, que pertenece a la aplicación. Esto es el **principio de inversión de dependencias** (la «D» de [SOLID](<../07 - Diseno/Principios/Principio SOLID.md>)) aplicado a la arquitectura.

¿Y quién decide qué adaptador se conecta? Alguien **desde fuera**, al arrancar el programa (en el ejemplo, `main`). Cockburn lo relaciona con la **inyección de dependencias**: la aplicación recibe sus adaptadores en el constructor. En Spring, de eso se encarga el contenedor (ver [IoC e inyección de dependencias](<../14 - Spring-Boot/Fundamentos/IoC e inyeccion de dependencias.md>)).

## 8. Desarrollar y probar por etapas

Una consecuencia muy práctica de esta arquitectura es que se puede **avanzar por etapas**, cambiando un adaptador cada vez. Cockburn propone este orden:

| Etapa | Lado conductor | Lado conducido | Para qué sirve |
|---|---|---|---|
| 1 | Pruebas automáticas | Adaptadores falsos en memoria | Desarrollar y probar toda la lógica sin pantalla ni base de datos. |
| 2 | Interfaz de usuario | Adaptadores falsos en memoria | Probar la interfaz sin depender de la base de datos. |
| 3 | Pruebas automáticas | Base de datos real | Comprobar que el adaptador de la base de datos funciona (pruebas de integración). |
| 4 | Interfaz de usuario | Base de datos real | La aplicación en funcionamiento. |

En Spring Boot, la etapa 1 son pruebas unitarias normales; la etapa 3 son pruebas con `@DataJpaTest` o Testcontainers (ver [Testing con Spring Boot y TDD](<../14 - Spring-Boot/Testing/Testing y TDD.md>)).

## 9. Ejemplo completo con Spring Boot

Caso de uso: **registrar un cliente con un correo único**.

### Estructura de paquetes

```
com.ejemplo.tienda.cliente
├── dominio
│   ├── Cliente.java                       ← Java puro
│   └── EmailYaRegistradoException.java
├── aplicacion
│   ├── RegistrarCliente.java              ← caso de uso (puerto de entrada)
│   └── puerto
│       └── ClienteRepositorio.java        ← puerto de salida (interfaz)
└── infraestructura
    ├── web
    │   └── ClienteController.java         ← adaptador de entrada
    ├── persistencia
    │   ├── ClienteJpaEntity.java          ← entidad JPA (detalle técnico)
    │   ├── ClienteJpaRepository.java      ← Spring Data
    │   └── ClienteRepositorioJpa.java     ← adaptador de salida
    └── ClienteConfig.java                 ← conecta todo con Spring
```

Las carpetas reflejan el hexágono: `dominio` y `aplicacion` están **dentro**; `infraestructura` está **fuera**.

### Dominio: Java puro, sin anotaciones de Spring ni de JPA

```java
package com.ejemplo.tienda.cliente.dominio;

import java.util.Locale;
import java.util.Objects;

public record Cliente(Long id, String nombre, String email) {

    public Cliente {
        Objects.requireNonNull(nombre, "El nombre es obligatorio");
        Objects.requireNonNull(email, "El email es obligatorio");
        email = email.strip().toLowerCase(Locale.ROOT);
    }

    public static Cliente nuevo(String nombre, String email) {
        return new Cliente(null, nombre, email);
    }
}
```

```java
package com.ejemplo.tienda.cliente.dominio;

public class EmailYaRegistradoException extends RuntimeException {

    public EmailYaRegistradoException(String email) {
        super("El email " + email + " ya está registrado");
    }
}
```

El **constructor compacto** del `record` (`public Cliente { ... }`) valida y normaliza los datos: es imposible crear un `Cliente` inválido (ver [Modelo de dominio siempre válido](<../16 - Diseno guiado por el dominio/Modelo de dominio siempre valido.md>)).

### Aplicación: el puerto de salida y el caso de uso

```java
package com.ejemplo.tienda.cliente.aplicacion.puerto;

import com.ejemplo.tienda.cliente.dominio.Cliente;

public interface ClienteRepositorio {

    boolean existeEmail(String email);

    Cliente guardar(Cliente cliente);
}
```

```java
package com.ejemplo.tienda.cliente.aplicacion;

import com.ejemplo.tienda.cliente.aplicacion.puerto.ClienteRepositorio;
import com.ejemplo.tienda.cliente.dominio.Cliente;
import com.ejemplo.tienda.cliente.dominio.EmailYaRegistradoException;

public class RegistrarCliente {

    private final ClienteRepositorio repositorio;

    public RegistrarCliente(ClienteRepositorio repositorio) {
        this.repositorio = repositorio;
    }

    public Cliente ejecutar(String nombre, String email) {
        Cliente nuevo = Cliente.nuevo(nombre, email);
        if (repositorio.existeEmail(nuevo.email())) {
            throw new EmailYaRegistradoException(nuevo.email());
        }
        return repositorio.guardar(nuevo);
    }
}
```

Fíjate: **ni una sola importación de Spring o de JPA**. Este código se puede probar con un repositorio falso en memoria, en milisegundos.

> Aquí el caso de uso `RegistrarCliente` hace a la vez de **puerto de entrada** (lo que la aplicación ofrece). En proyectos más grandes es habitual declarar el puerto de entrada como una interfaz (`interface RegistrarClienteUseCase`) y que el caso de uso la implemente; así el controlador depende solo de la interfaz.

### Infraestructura: el adaptador de persistencia

```java
package com.ejemplo.tienda.cliente.infraestructura.persistencia;

import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.Table;

@Entity
@Table(name = "clientes")
class ClienteJpaEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    Long id;

    @Column(nullable = false)
    String nombre;

    @Column(nullable = false, unique = true)
    String email;

    protected ClienteJpaEntity() {
    }

    ClienteJpaEntity(String nombre, String email) {
        this.nombre = nombre;
        this.email = email;
    }
}
```

```java
package com.ejemplo.tienda.cliente.infraestructura.persistencia;

import org.springframework.data.jpa.repository.JpaRepository;

interface ClienteJpaRepository extends JpaRepository<ClienteJpaEntity, Long> {

    boolean existsByEmail(String email);
}
```

```java
package com.ejemplo.tienda.cliente.infraestructura.persistencia;

import org.springframework.stereotype.Component;

import com.ejemplo.tienda.cliente.aplicacion.puerto.ClienteRepositorio;
import com.ejemplo.tienda.cliente.dominio.Cliente;

@Component
class ClienteRepositorioJpa implements ClienteRepositorio {

    private final ClienteJpaRepository jpa;

    ClienteRepositorioJpa(ClienteJpaRepository jpa) {
        this.jpa = jpa;
    }

    @Override
    public boolean existeEmail(String email) {
        return jpa.existsByEmail(email);
    }

    @Override
    public Cliente guardar(Cliente cliente) {
        var guardado = jpa.save(new ClienteJpaEntity(cliente.nombre(), cliente.email()));
        return new Cliente(guardado.id, guardado.nombre, guardado.email);
    }
}
```

Las clases de persistencia no son `public`: **nadie fuera de su paquete puede usarlas**. El resto de la aplicación solo ve el puerto `ClienteRepositorio`.

### Infraestructura: configuración y adaptador web

Como `RegistrarCliente` no tiene anotaciones de Spring, se registra como *bean* en una clase de configuración:

```java
package com.ejemplo.tienda.cliente.infraestructura;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import com.ejemplo.tienda.cliente.aplicacion.RegistrarCliente;
import com.ejemplo.tienda.cliente.aplicacion.puerto.ClienteRepositorio;

@Configuration
class ClienteConfig {

    @Bean
    RegistrarCliente registrarCliente(ClienteRepositorio repositorio) {
        return new RegistrarCliente(repositorio);
    }
}
```

```java
package com.ejemplo.tienda.cliente.infraestructura.web;

import java.net.URI;

import org.springframework.http.ResponseEntity;
import org.springframework.transaction.annotation.Transactional;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.ejemplo.tienda.cliente.aplicacion.RegistrarCliente;

import jakarta.validation.Valid;
import jakarta.validation.constraints.Email;
import jakarta.validation.constraints.NotBlank;

@RestController
@RequestMapping("/api/v1/clientes")
class ClienteController {

    record RegistrarClienteRequest(@NotBlank String nombre, @NotBlank @Email String email) {}

    record ClienteResponse(Long id, String nombre, String email) {}

    private final RegistrarCliente registrarCliente;

    ClienteController(RegistrarCliente registrarCliente) {
        this.registrarCliente = registrarCliente;
    }

    @PostMapping
    @Transactional
    public ResponseEntity<ClienteResponse> registrar(@Valid @RequestBody RegistrarClienteRequest peticion) {
        var cliente = registrarCliente.ejecutar(peticion.nombre(), peticion.email());
        var respuesta = new ClienteResponse(cliente.id(), cliente.nombre(), cliente.email());
        return ResponseEntity.created(URI.create("/api/v1/clientes/" + cliente.id())).body(respuesta);
    }
}
```

> Poner `@Transactional` en el adaptador de entrada es una de varias opciones. Otra muy común es permitir anotaciones de Spring (`@Service`, `@Transactional`) en la capa de aplicación, aceptando esa dependencia a cambio de menos código de configuración. Elige una y aplícala en todo el proyecto.

Para que la excepción `EmailYaRegistradoException` se convierta en una respuesta `409 Conflict`, se añade un manejador global (ver [Gestión de errores](<../14 - Spring-Boot/APIs-REST/Gestion de errores.md>)). Ese manejador también es un **adaptador**: traduce un concepto del dominio al lenguaje de HTTP.

## 10. Probar cada pieza

La gran ventaja del hexágono aparece en las pruebas: **el caso de uso se prueba sin Spring y sin base de datos**, conectándole un adaptador en memoria.

```java
package com.ejemplo.tienda.cliente.aplicacion;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import java.util.ArrayList;
import java.util.List;

import org.junit.jupiter.api.Test;

import com.ejemplo.tienda.cliente.aplicacion.puerto.ClienteRepositorio;
import com.ejemplo.tienda.cliente.dominio.Cliente;
import com.ejemplo.tienda.cliente.dominio.EmailYaRegistradoException;

class RegistrarClienteTest {

    // Adaptador de salida para pruebas: una lista en memoria
    static class ClienteRepositorioEnMemoria implements ClienteRepositorio {
        final List<Cliente> clientes = new ArrayList<>();

        @Override
        public boolean existeEmail(String email) {
            return clientes.stream().anyMatch(c -> c.email().equals(email));
        }

        @Override
        public Cliente guardar(Cliente cliente) {
            var guardado = new Cliente((long) clientes.size() + 1, cliente.nombre(), cliente.email());
            clientes.add(guardado);
            return guardado;
        }
    }

    private final ClienteRepositorioEnMemoria repositorio = new ClienteRepositorioEnMemoria();
    private final RegistrarCliente registrarCliente = new RegistrarCliente(repositorio);

    @Test
    void registraUnClienteNuevoConElEmailNormalizado() {
        var cliente = registrarCliente.ejecutar("Ana", "  Ana@Correo.ES ");

        assertThat(cliente.id()).isEqualTo(1L);
        assertThat(cliente.email()).isEqualTo("ana@correo.es");
    }

    @Test
    void rechazaUnEmailYaRegistrado() {
        registrarCliente.ejecutar("Ana", "ana@correo.es");

        assertThatThrownBy(() -> registrarCliente.ejecutar("Otra Ana", "ANA@correo.es"))
                .isInstanceOf(EmailYaRegistradoException.class);
        assertThat(repositorio.clientes).hasSize(1);
    }
}
```

Cada tipo de pieza tiene su forma natural de probarse:

| Pieza | Cómo se prueba |
|---|---|
| Dominio y casos de uso | Pruebas unitarias con adaptadores en memoria (como la anterior). Rapidísimas. |
| Adaptador de persistencia | `@DataJpaTest` o Testcontainers con una base de datos real. |
| Adaptador web | `@WebMvcTest`, simulando el caso de uso. |
| Todo junto | Unas pocas pruebas de integración de extremo a extremo. |

## 11. Vigilar las reglas con ArchUnit

Las reglas de la arquitectura («el dominio no depende de Spring», «nadie de dentro usa la infraestructura») se pueden romper sin querer con una simple importación. **ArchUnit** es una librería que permite **comprobarlas con una prueba automática**: si alguien se las salta, la prueba falla.

Dependencia (Maven):

```xml
<dependency>
    <groupId>com.tngtech.archunit</groupId>
    <artifactId>archunit-junit5</artifactId>
    <version>1.5.1</version>
    <scope>test</scope>
</dependency>
```

Prueba:

```java
package com.ejemplo.tienda;

import static com.tngtech.archunit.lang.syntax.ArchRuleDefinition.noClasses;

import com.tngtech.archunit.core.importer.ImportOption;
import com.tngtech.archunit.junit.AnalyzeClasses;
import com.tngtech.archunit.junit.ArchTest;
import com.tngtech.archunit.lang.ArchRule;

@AnalyzeClasses(packages = "com.ejemplo.tienda", importOptions = ImportOption.DoNotIncludeTests.class)
class ArquitecturaHexagonalTest {

    @ArchTest
    static final ArchRule elDominioNoDependeDeNadieExterno = noClasses()
            .that().resideInAPackage("..dominio..")
            .should().dependOnClassesThat().resideInAnyPackage(
                    "..aplicacion..", "..infraestructura..",
                    "org.springframework..", "jakarta.persistence..");

    @ArchTest
    static final ArchRule laAplicacionNoConoceLaInfraestructura = noClasses()
            .that().resideInAPackage("..aplicacion..")
            .should().dependOnClassesThat().resideInAnyPackage(
                    "..infraestructura..", "org.springframework..", "jakarta.persistence..");
}
```

Para aplicaciones organizadas por módulos de negocio, **Spring Modulith** ofrece comprobaciones parecidas a nivel de módulo (ver [Arquitectura avanzada](<Arquitectura avanzada.md>)).

## 12. Ventajas e inconvenientes

| Ventajas | Inconvenientes |
|---|---|
| Las reglas de negocio son Java puro, fáciles de leer y de probar. | Más clases y más conversiones (dominio ↔ JPA ↔ DTO). |
| Cambiar la base de datos o el *framework* afecta solo a los adaptadores. | Más difícil de entender al principio. |
| La misma lógica sirve para web, procesos por lotes, mensajes o pruebas. | Puede ser excesivo para un CRUD sencillo. |
| Las dependencias son explícitas y controladas. | Requiere disciplina del equipo para no «saltarse» los puertos. |
| Permite desarrollar y probar por etapas, sin esperar a la base de datos. | |

> **No hay una arquitectura «mejor» en abstracto.** Para un CRUD sencillo, la [arquitectura por capas](<Arquitectura por capas.md>) basta. Cuando las reglas de negocio son ricas y la aplicación va a vivir muchos años, la arquitectura hexagonal compensa su coste.

## 13. Relación con otras arquitecturas

| Arquitectura | Relación con la hexagonal |
|---|---|
| **Por capas** | La hexagonal sustituye «la capa de negocio depende de la de persistencia» por «la persistencia depende de un puerto definido por el negocio». |
| **[Arquitectura limpia](<Arquitectura limpia.md>)** (Robert C. Martin, 2012) | Comparte la misma idea central (las dependencias apuntan hacia dentro) y la detalla en círculos con nombre: entidades, casos de uso, adaptadores de interfaz y *frameworks*. |
| **Arquitectura cebolla** (*Onion*, Jeffrey Palermo, 2008) | Otra variante de la misma idea, con el modelo de dominio en el centro y capas concéntricas a su alrededor. |
| **[DDD](<../16 - Diseno guiado por el dominio/Diseno guiado por el dominio (DDD).md>)** | DDD dice cómo modelar lo que hay **dentro** del hexágono; la arquitectura hexagonal dice cómo protegerlo de lo que hay **fuera**. Encajan de forma natural. |

## 14. Errores frecuentes

- **Puertos que hablan el lenguaje de la tecnología**: `guardarEnTablaClientes(ClienteJpaEntity e)`. El puerto debe usar el lenguaje del negocio y objetos del dominio.
- **El dominio importa clases de infraestructura** «solo esta vez».
- **El controlador llama directamente al repositorio JPA**, saltándose el caso de uso.
- **Un puerto por tabla** o por clase, en lugar de uno por conversación con propósito.
- **Copiar la estructura de carpetas sin aplicar la regla de dependencia**: tener paquetes llamados `dominio` e `infraestructura` no sirve de nada si el dominio depende de la infraestructura.
- **Adaptadores con lógica de negocio**: el adaptador solo traduce; las decisiones son del dominio.

## 15. Glosario

| Término | Significado |
|---|---|
| **Arquitectura hexagonal** | Arquitectura que separa la aplicación (dentro) de todo lo externo (fuera) mediante puertos y adaptadores. |
| **Puerto** | Interfaz definida por la aplicación que describe una conversación con el exterior. |
| **Adaptador** | Implementación que traduce entre una tecnología concreta y un puerto. |
| **Puerto de entrada** (conductor, primario) | Lo que la aplicación ofrece; lo usan los actores que la manejan. |
| **Puerto de salida** (conducido, secundario) | Lo que la aplicación necesita; lo implementan los adaptadores de bases de datos, correo… |
| **Actor primario** | Quien usa la aplicación: una persona, otra aplicación, una prueba. |
| **Actor secundario** | Aquello que la aplicación usa: base de datos, servicio de correo. |
| **Inversión de dependencias** | Hacer que los detalles dependan de interfaces definidas por el núcleo, y no al revés. |
| **Caso de uso** | Operación concreta que ofrece la aplicación («registrar cliente»). |
| **ArchUnit** | Librería para comprobar reglas de arquitectura con pruebas automáticas. |

## 16. Referencias

- Alistair Cockburn — Hexagonal Architecture: <https://alistair.cockburn.us/hexagonal-architecture>
- Alistair Cockburn y Juan Manuel Garrido de Paz — *Hexagonal Architecture Explained* (2024).
- Jeffrey Palermo — The Onion Architecture: <https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/>
- Baeldung — Hexagonal Architecture, DDD, and Spring: <https://www.baeldung.com/hexagonal-architecture-ddd-spring>
- ArchUnit — Guía de usuario: <https://www.archunit.org/userguide/html/000_Index.html>
- Spring Modulith: <https://spring.io/projects/spring-modulith>
