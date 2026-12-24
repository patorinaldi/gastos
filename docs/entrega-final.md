<div class="portada">

Universidad Tecnológica Nacional

Tecnicatura Universitaria en Programación

Materia: Proyecto Final

# EntreCasa

**Aplicación web para el registro y análisis de gastos compartidos en unidades de convivencia**

Informe final · Grupo 109 · 2026

| | |
|---|---|
| **Integrantes** | Juan Francisco Reales · Elian Rivoira · Patricio Tomás Rinaldi |
| **Tutor** | Gerardo Adrián Herrera |
| **Repositorio** | [https://github.com/patorinaldi/gastos](https://github.com/patorinaldi/gastos) |
| **Aplicación** | [https://gastos-bq8.pages.dev](https://gastos-bq8.pages.dev) |
| **Video final** | *Pendiente: el enlace se agrega cuando el video esté publicado.* |

</div>

## Índice

1. [Problema y contexto](#1-problema-y-contexto)
2. [Objetivos y alcance](#2-objetivos-y-alcance)
3. [Análisis y modelo](#3-análisis-y-modelo)
4. [Arquitectura y tecnologías](#4-arquitectura-y-tecnologías)
5. [Implementación](#5-implementación)
6. [Pruebas y validación](#6-pruebas-y-validación)
7. [Resultados y conclusiones](#7-resultados-y-conclusiones)
8. [Anexos](#8-anexos)

Este informe explica el sistema sin necesidad de leer el código. Cada sección remite a los
documentos del repositorio que desarrollan su tema en detalle, todos en `docs/` y versionados junto
con el código.

En la propuesta y en la 2.ª entrega el proyecto figura como Gastos. El producto pasó a llamarse
EntreCasa, y los identificadores técnicos conservan el nombre original (sección 8.2).

---

## 1. Problema y contexto

### 1.1 Situación que dio origen al proyecto

En una unidad de convivencia el dinero se gasta de forma distribuida: cada integrante paga con su
propio medio, en momentos y comercios distintos, y muchas veces por bienes que benefician a todo el
grupo. El resultado es que nadie tiene una imagen completa del gasto conjunto.

Las alternativas habituales, una planilla compartida, un grupo de mensajería o la memoria, fallan
por la misma razón: dependen de un trabajo manual y repetitivo que nadie sostiene más de unas
semanas. El problema no es la falta de herramientas sino su costo de uso. Las aplicaciones de
finanzas personales piden abrir la aplicación, elegir una cuenta, buscar una categoría en una lista
larga y completar varios campos, y ese costo, multiplicado por cada compra, es lo que hace abandonar
el registro. Además están pensadas para una persona: cuando dos comparten economía, cada una termina
con un registro parcial y ninguna con el total.

### 1.2 Usuarios y actores

| Actor | Qué hace en el sistema |
|---|---|
| **Integrante del hogar** | Se registra, crea su hogar o se une a uno existente con un código, carga gastos, clasifica los que el sistema no reconoce y consulta el análisis del hogar. Todos los integrantes tienen los mismos permisos. |
| **Cliente automatizado** | Una automatización del teléfono, como el atajo de iPhone que se dispara al pagar con Apple Pay, que registra el gasto en nombre de un integrante con un token emitido por él. |
| **Proveedor de correo** | Entrega los enlaces de verificación de la cuenta y de restablecimiento de la contraseña. |

### 1.3 Evidencia utilizada para validar el problema

El problema surge de la experiencia de los integrantes del equipo en sus propios hogares, donde las
planillas y los grupos de mensajería se abandonaron por el mismo motivo que describe la sección 1.1.
**No se hicieron entrevistas, encuestas ni observaciones formales** con otros hogares. La propuesta
se presentó como inventiva propia, sin cliente externo, y la validación del problema se apoya en ese
caso real del equipo. Es una limitación de la validación, y figura como tal en la sección 7.3.

### 1.4 Necesidad concreta

Que un hogar tenga una sola vista del gasto conjunto, alimentada por todos sus integrantes, con un
costo de carga lo bastante bajo como para sostenerla en el tiempo: idealmente, ninguna acción extra
al pagar.

---

## 2. Objetivos y alcance

### 2.1 Objetivo general

Construir una aplicación web multiusuario en la que cada hogar registre sus gastos con el mínimo
esfuerzo, solo importe y comercio o directamente desde el pago con el teléfono, y consulte un
análisis compartido del gasto, con los datos de cada hogar aislados de los demás a nivel del motor
de base de datos.

### 2.2 Alcance finalmente implementado

Los **43 requerimientos funcionales** están implementados, y los **33 no funcionales** se verifican
con pruebas automatizadas, con la configuración del repositorio o con mediciones en el entorno
desplegado. El estado y la forma de verificación de cada uno están en
[requerimientos.md](requerimientos.md).

| Módulo | Requisitos | Qué cubre |
|---|---|---|
| M1 Identidad y acceso | RF-01 a RF-07 | Alta con hogar, verificación de correo, inicio de sesión, recuperación de contraseña y tokens de cliente máquina |
| M2 Hogares | RF-08 a RF-12 | Invitaciones por código, integrantes, ajustes y cambio de hogar |
| M3 Gastos | RF-13 a RF-18 | Alta, edición, baja lógica y listado paginado con filtros |
| M4 Categorización | RF-19 a RF-24, RF-43 | Catálogo de categorías, motor de reglas, bandeja de no categorizados y reclasificación |
| M5 Análisis | RF-25 a RF-29 | Total del período, desgloses, serie mensual con media histórica y ranking de comercios |
| M6 API de integración | RF-30 a RF-32 | Captura rápida desde clientes automatizados |
| M7 Interfaz de usuario | RF-33 a RF-38 | El cliente web, con diseño móvil y de escritorio |
| M8 Plataforma y calidad | RF-39 a RF-42 | Esquema, aislamiento, errores estandarizados, salud, pruebas y despliegue |

Los tres elementos originales de la propuesta quedaron implementados: el **aislamiento entre hogares
en el motor de base de datos** (sección 3.3), la **categorización determinista** por reglas, sin
aprendizaje automático ni servicios externos (sección 5.2), y la **captura desde clientes
automatizados** con un canal de autenticación propio (sección 4.4).

### 2.3 Lo que quedó fuera y por qué

No hubo recortes sobre el alcance comprometido. Se mantuvieron fuera las mismas funcionalidades que
la propuesta declaró como evolución posterior, cada una con su motivo en
[requerimientos.md](requerimientos.md#5-fuera-de-alcance):

- inicio de sesión con proveedores externos (Google, Apple);
- pertenencia simultánea a varios hogares;
- sincronización con entidades bancarias;
- presupuestos y alertas por categoría;
- liquidación de deudas entre integrantes;
- múltiples monedas;
- aplicaciones nativas móviles;
- registro de auditoría dedicado y exportación de datos.

Las dos primeras son decisiones de diseño y no recortes. El backend emite su propia sesión, así que
sumar un proveedor externo es agregar una fuente de identidad sin rehacer el mecanismo. Y en el
dominio de las unidades de convivencia cada persona pertenece a un hogar: soportar el caso múltiple
obliga a resolver la noción de "hogar activo" sin beneficio actual.

---

## 3. Análisis y modelo

### 3.1 Entidades y relaciones

![Diagrama entidad-relación](der/DER-gastos.svg)

| Entidad | Qué representa | Relaciones principales |
|---|---|---|
| `households` | Un hogar, la unidad de aislamiento | Todo dato de negocio pertenece a uno |
| `users` | Un integrante, identificado por su correo | Integra exactamente un hogar (`household_id`) |
| `categories` | Una categoría del catálogo del hogar | Del hogar, con baja lógica |
| `category_rules` | Un patrón de comercio asociado a una categoría | De una categoría del mismo hogar |
| `expenses` | Un gasto: importe, comercio, fecha y medio de pago | De un hogar, de un integrante y, si alguna regla coincidió, de una categoría |
| `household_invitations` | Un código para unirse a un hogar | Del hogar que invita, creado y canjeado por integrantes |
| `machine_tokens` | Una credencial de larga duración para un cliente automatizado | De un integrante y de su hogar |
| Tokens de verificación y de restablecimiento | Enlaces de un solo uso enviados por correo | De un usuario |

La descripción de cada tabla, con sus restricciones e índices, está en
[modelo-de-datos.md](modelo-de-datos.md), y el diagrama completo, en [der/](der/).

### 3.2 Reglas de negocio relevantes

El dominio tiene 18 reglas, documentadas en [reglas-de-negocio.md](reglas-de-negocio.md) con el
lugar donde se hace cumplir cada una: la aplicación, el motor o ambos. Las que definen el sistema son
estas:

- **RN-04.** Un usuario pertenece a exactamente un hogar. La garantiza el motor, con una columna no
  nula.
- **RN-08.** Las referencias de un gasto no pueden cruzar hogares, y nada se borra en cascada. Un
  gasto no puede apuntar a una categoría de otro hogar aunque la aplicación se equivoque, porque la
  clave foránea incluye el hogar.
- **RN-05.** Un código de invitación pertenece a un hogar, se canjea una sola vez y vence a los 7
  días. El canje único lo sostiene también el motor (V7).
- **RN-12 y RN-13.** Si ningún patrón coincide, el gasto queda sin categoría, en la bandeja. Crear
  una regla reclasifica hacia atrás, pero solo los gastos sin categoría: nunca pisa una
  clasificación ya decidida.
- **RN-17.** Si coinciden varias reglas, gana la del patrón más largo, que es la más específica.
- **RN-16.** Gastos y categorías se dan de baja de forma lógica: dejan de contar, pero el historial
  se conserva.
- **RN-18.** Al cambiarse de hogar, los gastos de la persona quedan en el hogar anterior, que los
  sigue contando.

### 3.3 Decisiones de modelado importantes

- **El aislamiento entre hogares vive en el motor.** Gastos, categorías y reglas tienen Row-Level
  Security de PostgreSQL, con políticas sobre el hogar de la transacción. Una consulta que olvide
  filtrar por hogar no devuelve filas de otro, y sin hogar en contexto las tablas se comportan como
  vacías: el sistema falla cerrado. La aplicación se conecta con un rol sin `BYPASSRLS`, distinto del
  que corre las migraciones, así que no puede saltear las políticas.
- **Claves foráneas compuestas con el hogar.** Las referencias entre tablas del hogar llevan
  `household_id` en la clave, para que el motor rechace cualquier cruce entre hogares (RN-08).
- **El hogar sale del usuario, no del token.** Se lee de `users.household_id` en cada petición. Si
  el token de sesión llevara el hogar, quien se cambia de hogar seguiría operando en el anterior
  hasta que el token venciera.
- **Versión de sesión.** `users.session_version` viaja en cada token. Restablecer la contraseña la
  incrementa, y eso invalida todas las sesiones abiertas del usuario sin guardar las sesiones en
  ningún lado.
- **Baja lógica con índices parciales.** La unicidad del nombre de categoría (RN-09) se exige solo
  entre las activas, así que dar de baja una categoría libera su nombre.
- **Importes en decimal exacto.** `numeric(12,2)`, nunca punto flotante, y en la API viajan como
  texto para no perder precisión en JavaScript.
- **El esquema es de las migraciones.** Flyway crea y modifica el esquema, de la V1 a la V7, e
  Hibernate solo valida al arrancar que las entidades coinciden (`ddl-auto: validate`). Si se
  desincronizan, la aplicación no arranca.

---

## 4. Arquitectura y tecnologías

### 4.1 Arquitectura final

Tres piezas desplegables independientes que se comunican por HTTP. El cliente web no contiene
lógica de negocio: toda regla, validación y decisión de autorización vive en la API, y el motor de
base de datos hace cumplir el aislamiento.

```mermaid
flowchart TB
    subgraph PRES["Presentación"]
        SPA["Cliente web SPA<br/>React + TypeScript + Vite"]
        AUT["Automatización<br/>del teléfono"]
    end

    subgraph LOG["Lógica de negocio · API REST sin estado"]
        direction LR
        L_SEC["security"]
        L_WEB["web"]
        L_SVC["service"]
        L_REP["repository"]
        L_SEC --> L_WEB --> L_SVC --> L_REP
    end

    subgraph DAT["Datos"]
        PG[("PostgreSQL 17<br/>RLS · checks · FK · triggers")]
    end

    MAILP["Proveedor de correo"]

    SPA -->|"HTTPS · JSON<br/>Bearer token de sesión"| L_SEC
    AUT -->|"HTTPS · JSON<br/>token de máquina"| L_SEC
    L_REP -->|"JDBC"| PG
    L_SVC -->|"correo transaccional"| MAILP
```

La API se organiza en capas con dependencias en un solo sentido, `web → service → repository →
domain` (RNF-22). Los controladores traducen entre los contratos de la API y los tipos del servicio,
y las entidades persistentes nunca se exponen. Los demás diagramas (componentes, secuencias,
actividad y despliegue) están en [diagramas.md](diagramas.md).

### 4.2 Tecnologías y responsabilidad de cada componente

| Componente | Tecnología | Por qué |
|---|---|---|
| API | Java 21, Spring Boot 4.1 | Java 21 es LTS y aporta records para los contratos. Spring Boot integra la capa web, el acceso a datos y la seguridad con configuración por convención. |
| Seguridad | Spring Security | Autenticación sin estado con dos canales separados, sesión y token de máquina, y bcrypt para las contraseñas. |
| Persistencia | Spring Data JPA con Hibernate | Repositorios declarativos, sin impedir consultas nativas donde la agregación lo pide. |
| Base de datos | PostgreSQL 17 | El dominio es relacional y las consultas centrales son agregaciones. Lo determinante es Row-Level Security nativo, que permite poner el aislamiento en el motor. |
| Migraciones | Flyway | Esquema versionado y reproducible, idéntico en desarrollo, pruebas y producción. |
| Cliente web | React 19, TypeScript, Vite, React Router, Recharts | Interfaz por componentes con los contratos de la API tipados. Vite produce un sitio estático que se sirve desde una CDN, sin servidor propio. |
| Pruebas | JUnit 5 con Testcontainers, Vitest | Las pruebas de integración corren contra un PostgreSQL 17 real, porque una base en memoria no tiene RLS, disparadores ni índices parciales. |
| Integración continua | GitHub Actions | Compila y prueba cada PR, y despliega la API en cada incorporación a `main`. |
| Despliegue | Azure App Service, Azure Database for PostgreSQL Flexible Server, Cloudflare Pages | Planes gratuitos o de bajo costo con PostgreSQL gestionado en la versión 17, y una CDN para el cliente web. |
| Correo | SMTP, con Gmail en producción | Cualquier proveedor SMTP sirve: cambiarlo es cambiar variables, no código. |

### 4.3 Integraciones realizadas

- **Atajo de iPhone.** Un atajo de iOS registra un gasto cada vez que se paga con Apple Pay: toma el
  importe y el comercio del pago y los envía a la captura rápida de la API (`POST /api/capture`). El
  archivo está en el repositorio, con su SHA-256 publicado para poder verificarlo
  ([atajo.md](atajo.md)).
- **Correo transaccional.** Verificación de la cuenta y restablecimiento de la contraseña, por SMTP.
  Los envíos salen en segundo plano, y al apagarse la API espera a que salgan los pendientes.
- **GitHub y Azure por OIDC.** La integración continua entra a Azure con tokens emitidos para este
  repositorio y su environment de producción. No hay ninguna contraseña de Azure guardada en GitHub.

### 4.4 Seguridad, autenticación y autorización

- **Contraseñas** con bcrypt, con un máximo de 72 bytes medido en bytes y no en caracteres, que es lo
  que bcrypt alcanza a leer.
- **Sesión** con un token firmado que vence a los 7 días y lleva la versión de sesión.
  Restablecer la contraseña cierra todas las sesiones, revoca los tokens de máquina y da el correo
  por verificado.
- **Verificación y recuperación** con tokens de un solo uso que vencen a las 24 horas. La base guarda
  solo su hash, y el enlace lleva el token en el fragmento de la dirección, que el navegador no manda
  a ningún servidor. Pedir un enlace responde igual exista o no la cuenta.
- **Tokens de cliente máquina** con un canal propio (`Authorization: Token ...`): solo autentican la
  captura, se emiten pidiendo la contraseña actual, se pueden revocar, y se revocan solos al
  cambiarse de hogar o al restablecer la contraseña.
- **Límites de intentos** sobre el inicio de sesión, el registro, los códigos de invitación, los
  pedidos de enlaces por correo y la emisión de tokens (RNF-06, RNF-30 a RNF-33). El de inicio de
  sesión cuenta a la vez por correo e IP, por IP y por correo, para frenar tanto la fuerza bruta
  sobre una cuenta como el barrido de muchas.
- **Sin secretos en el log** (RNF-09): los correos aparecen como un hash con clave, y el envío por
  consola de desarrollo se niega a escribir enlaces fuera de ese entorno.
- **Errores estandarizados** en `application/problem+json` en toda la API (RF-40), con el detalle en
  español y sin revelar el estado interno.

### 4.5 Concurrencia y consistencia

- **Canje simultáneo de un código de invitación.** Dos personas no pueden canjear el mismo código:
  lo impide la base (V7), y una prueba determinista retiene la fila en disputa hasta que los dos
  canjes están detenidos en ella.
- **Bloqueos en orden fijo.** El restablecimiento de contraseña bloquea siempre primero al usuario y
  después al token, para que dos canjes simultáneos no se bloqueen entre sí.
- **Análisis coherente.** El total y los desgloses del tablero se leen en una sola transacción
  `REPEATABLE READ`, así que siempre suman lo mismo aunque entre un gasto en el medio.
- **Actualizaciones parciales.** Las entidades escriben solo las columnas que cambiaron
  (`@DynamicUpdate`), para que dos modificaciones intercaladas no se pisen.

---

## 5. Implementación

### 5.1 Módulos desarrollados

| Módulo | Responsabilidad |
|---|---|
| M1 Identidad y acceso | Quién es el usuario y a qué hogar pertenece |
| M2 Hogares | Integrantes, invitaciones y cambio de hogar |
| M3 Gastos | Alta, edición, baja lógica y listado |
| M4 Categorización | Catálogo y motor de reglas |
| M5 Análisis | Totales, desgloses, serie mensual y comercios |
| M6 API de integración | Captura desde clientes automatizados |
| M7 Interfaz de usuario | El cliente web |
| M8 Plataforma y calidad | Esquema, aislamiento, errores, salud, pruebas y despliegue |

Los contratos de cada módulo, con sus decisiones de diseño, están en [modulos.md](modulos.md).

### 5.2 Recorridos principales

**Alta y hogar.** Una persona crea su cuenta, y con ella su hogar y un catálogo inicial de
categorías y reglas, todo en una sola transacción (RN-11). Confirma su correo con un enlace de un
solo uso, y desde **Hogar** genera un código para invitar al resto, que cada uno canjea desde su
cuenta.

![Pantalla del hogar, con los integrantes y la invitación](img/entrega-final/hogar.png)

**Carga de un gasto.** Pide solo importe y comercio. El sistema completa la fecha y el responsable, y
asigna la categoría con las reglas del hogar: el patrón tiene que coincidir desde el comienzo de una
palabra del comercio, sin distinguir mayúsculas ni tildes, y si coinciden varios gana el más largo.

![Alta de un gasto](img/entrega-final/nuevo-gasto.png)

**Bandeja de no categorizados.** Lo que ninguna regla reconoce queda en la bandeja. Clasificarlo
creando una regla lo resuelve de una vez, también para los gastos anteriores del mismo comercio.

![Bandeja de gastos sin categoría](img/entrega-final/bandeja.png)

**Tablero.** El total del período, su distribución por categoría, persona o medio de pago, la
evolución mensual contra la media histórica y los últimos movimientos. Tocar una porción del anillo
o un mes de la evolución filtra el resto de la pantalla.

![Tablero del hogar](img/entrega-final/tablero.png)

**Captura sin abrir la aplicación.** Desde **Hogar → Automatizaciones**, el integrante emite un token
con su contraseña, lo carga en el atajo del iPhone, y desde ahí cada pago con Apple Pay registra el
gasto solo.

![Automatizaciones: emisión y revocación de tokens](img/entrega-final/automatizaciones.png)

El caso más importante para la seguridad es el intento de leer un dato de otro hogar conociendo su
identificador. El sistema responde como si el dato no existiera:

```mermaid
sequenceDiagram
    actor A as Integrante del hogar A
    participant API as API
    participant L as HouseholdTransactionListener
    participant DB as PostgreSQL

    Note over A: conoce el id de un gasto del hogar B
    A->>API: GET /api/expenses/{id de B}
    API->>API: resuelve el hogar A desde la base
    API->>L: abre transacción
    L->>DB: fija app.current_household = A
    API->>DB: select from expenses where id = {id de B}

    Note over DB: la política USING agrega<br/>household_id = app_current_household()
    DB-->>API: cero filas
    API-->>A: 404 Not Found
```

Los ocho casos de uso completos, con sus flujos alternativos y de excepción, están en
[casos-de-uso.md](casos-de-uso.md).

### 5.3 Dificultades técnicas y cómo se resolvieron

| Dificultad | Causa | Solución |
|---|---|---|
| La migración de RLS no corría en Azure (#29) | Desde PostgreSQL 16, mencionar `SUPERUSER` en un `alter role` exige serlo, y en una base gestionada el administrador no lo es. Las pruebas no lo veían porque migraban como superusuario. | Se quitó el atributo de la migración, y las pruebas pasaron a migrar con un administrador sin superusuario, como en Azure. |
| El primer despliegue se reiniciaba en bucle (#31) | Una variable de entorno no estaba mapeada en la configuración, y las pruebas fijaban la propiedad directamente. El bucle agotó la cuota diaria de CPU del plan gratuito. | Mapeo explícito de cada variable y `ApplicationYamlTest`, que carga la configuración real con las variables de entorno. |
| Consultas que devolvían vacío sin error (#25) | Una consulta fuera de una transacción no fija el hogar, y RLS, que falla cerrado, no devuelve nada. | Los repositorios de las tablas con RLS son transaccionales por definición. |
| Actualizaciones perdidas (#35) | Hibernate escribía la fila entera: renombrar un hogar podía revivir uno archivado. | `@DynamicUpdate` y pruebas que reproducen la escritura intercalada. |
| Bloqueo mutuo entre dos restablecimientos (#43) | Dos canjes tomaban los bloqueos en orden distinto. | Orden fijo: siempre primero el usuario. |
| Un enlace de un solo uso quedaba en el log de producción (#43) | El envío por consola escribía el correo completo. | El envío por consola se niega a escribir secretos fuera de desarrollo, y con él la API responde `503` en lugar de enviar. |
| Categorización en medio de una palabra (#50) | El patrón se buscaba en cualquier posición del comercio. | La coincidencia arranca al comienzo de una palabra, recorriendo todas las apariciones. |

### 5.4 Revisión del código

Todo cambio entró por un pull request revisado por al menos otro integrante, y los que tocan
migraciones, políticas, autenticación o aislamiento, por los otros dos (RNF-24). Las revisiones
señalaban cada hallazgo con archivo y línea, la falla concreta y un arreglo propuesto, y muchas
veces quien revisaba reproducía el problema con una prueba. Varias cambiaron el diseño:

- **#25.** Un token vencido bloqueaba el inicio de sesión, y un 401 revelaba el estado de la cuenta.
- **#35.** La fuerza bruta sobre los códigos de invitación llevó a una PR propia, con sus límites y la
  migración V7.
- **#45.** Una sesión robada alcanzaba para emitir una credencial que no vence: emitir un token pasó a
  pedir la contraseña actual.
- **#46.** El total y los desgloses del tablero podían no coincidir: se leen en una sola transacción.

---

## 6. Pruebas y validación

### 6.1 Qué se probó

| Parte | Herramienta | Cantidad |
|---|---|---|
| API | JUnit 5 con Testcontainers y PostgreSQL 17 | 589 ejecuciones en 73 clases de prueba, contando cada caso parametrizado |
| Cliente web | Vitest | 206 pruebas en 18 archivos |

Las dos baterías pasan completas sobre el estado final de `main`, sin fallas ni pruebas omitidas.

Las pruebas de integración corren contra PostgreSQL 17 real, la misma versión mayor que producción
(RNF-28), y las migraciones se aplican con un administrador sin superusuario, como en Azure. El
cliente web prueba la lógica que no es dibujo: formato de importes y fechas, período del tablero,
filtros, patrones de reglas, validaciones y la capa de llamadas a la API. Corre con la zona horaria
de Buenos Aires, para que un error de manejo de fechas falle en cualquier máquina.

### 6.2 Reglas críticas y cómo se comprueban

- **Aislamiento entre hogares.** Hay pruebas en tres niveles: la base, sin contexto y con el contexto
  de otro hogar (`HouseholdIsolationTest`); los puntos de acceso de identidad y hogares; y la batería
  por punto de acceso, que intenta leer, modificar y eliminar datos de otro hogar conociendo sus
  identificadores. `EndpointIsolationInventoryTest` compara la lista de puntos de acceso cubiertos con
  los que registra Spring: uno nuevo sin prueba de aislamiento hace fallar la integración continua.
- **Concurrencia.** `InvitationConcurrencyTest` reproduce de forma determinista el canje simultáneo
  de un código, y otras pruebas fuerzan el restablecimiento simultáneo y la escritura intercalada.
- **Seguridad.** Límites de intentos de cada canal, vencimiento y uso único de los tokens, revocación
  de sesiones al restablecer la contraseña, canales de autenticación separados y respuestas que no
  revelan si una cuenta existe.
- **Estados.** Baja lógica de gastos y categorías, archivado del hogar al cambiarse de hogar, y
  reglas que se limpian al dar de baja su categoría.
- **Integraciones.** La captura rápida con importes en formato local, y `ApplicationYamlTest`, que
  comprueba que cada variable de entorno documentada llega a su propiedad.

### 6.3 Evidencia de funcionamiento

- **Integración continua.** Cada PR y cada incorporación a `main` compilan y corren las dos baterías.
  Los dos checks son obligatorios: una ejecución en rojo bloquea la incorporación. Cada incorporación
  a `main` que pasa se despliega sola, y el despliegue espera a que la API responda sana.
- **Verificación de punta a punta.** El recorrido completo sobre producción, registro, verificación,
  invitación, carga de gastos y análisis, está en [verificacion-e2e.md](verificacion-e2e.md). Los
  chequeos automatizados pasaron todos. El recorrido en el navegador se completó el 22 de diciembre
  de 2026 sobre el despliegue con el nombre EntreCasa, con dos cuentas de prueba, y sus 21 pasos
  pasaron. Una pasada anterior había encontrado que la interfaz no permitía emitir tokens de cliente
  máquina, y se resolvió con la pantalla de automatizaciones (#68). El recorrido final dejó
  registrados dos detalles menores de la interfaz, abiertos: la ayuda del patrón en la bandeja
  todavía habla de comercios que «contienen» el texto, cuando la coincidencia es al principio de una
  palabra, y un hogar sin meses anteriores muestra una media mensual de $ 0,00.
- **Rendimiento.** Con un hogar de 10.281 gastos en el entorno desplegado, la captura rápida responde
  en 208 ms en el percentil 95, contra un límite de 1 segundo (RNF-10), y la consulta de análisis más
  lenta, en 266 ms, contra 2 segundos (RNF-11). Pasar de un mes a toda la historia casi no cambia los
  tiempos, porque las agregaciones se resuelven en la base con índices que empiezan por el hogar
  ([rendimiento.md](rendimiento.md)).

### 6.4 Validación con usuarios

La validación la hizo el equipo, usando el sistema desplegado en sus propios hogares y recorriendo
la verificación de punta a punta. No hubo una prueba con usuarios externos al equipo.

---

## 7. Resultados y conclusiones

### 7.1 Criterios de éxito

La propuesta fijó cuatro criterios para considerar exitoso el proyecto:

| Criterio | Estado |
|---|---|
| La aplicación está desplegada y permite el recorrido completo: registro, verificación, invitación de un segundo integrante, carga de gastos y consulta del análisis | Cumplido ([verificacion-e2e.md](verificacion-e2e.md)) |
| Hay evidencia automatizada de que dos hogares no acceden a los datos del otro por ningún punto de acceso | Cumplido (sección 6.2) |
| El esquema se reconstruye íntegramente desde las migraciones, sin pasos manuales | Cumplido: cada ejecución de las pruebas crea una base vacía y aplica de la V1 a la V7 |
| Se entregan el informe escrito y el video explicativo | *Pendiente: el video* |

### 7.2 Qué cambió respecto de la situación inicial

Un hogar que usa EntreCasa tiene una sola vista del gasto conjunto, alimentada por todos. Registrar un
gasto pasó de completar un formulario a escribir importe y comercio, o a nada, con el atajo del
teléfono. Y enseñarle un comercio al sistema se hace una sola vez: la regla clasifica también lo
anterior.

### 7.3 Limitaciones conocidas

- **Validación del problema.** Se apoya en la experiencia del equipo, sin entrevistas ni encuestas,
  y no hubo pruebas con usuarios externos.
- **Arranque en frío.** En el plan gratuito, la API se detiene sin uso y el primer pedido tarda entre
  15 y 30 segundos.
- **Una sola moneda.** Los importes se guardan sin moneda, y el atajo acepta solo pesos.
- **Límites de intentos en memoria.** Alcanzan con una sola instancia, pero un reinicio los pone en
  cero, y con varias instancias cada una contaría por su lado.
- **Tokens vencidos sin purga.** Los de verificación y restablecimiento dejan de servir al vencer,
  pero no se borran.
- **Pantallas sin pruebas automatizadas.** El cliente web prueba su lógica, pero las pantallas se
  verificaron a mano, en tres anchos, en cada PR.
- **Atajo solo para iPhone**, con iOS 27 o posterior.

### 7.4 Implementado frente a trabajo futuro

**Implementado y probado:** todo lo descrito en las secciones 2 a 6, es decir, los 43 requerimientos
funcionales, con la evidencia de la sección 6.

**Trabajo futuro**, no implementado:

- las funcionalidades declaradas fuera de alcance (sección 2.3), empezando por los proveedores
  externos de identidad, que la sesión propia permite sumar sin rehacer el mecanismo;
- una tarea programada que purgue los tokens vencidos;
- pruebas automatizadas de las pantallas del cliente web;
- límites de intentos compartidos entre instancias, si la API pasa a tener más de una;
- una automatización equivalente al atajo para Android.

### 7.5 Aprendizajes y decisiones relevantes

- Poner el aislamiento en el motor desde el principio, antes que cualquier funcionalidad, evitó
  tener que revisar cada consulta: las fallas que aparecieron fueron de configuración, no fugas.
- Probar contra el mismo motor que producción encontró problemas que una base en memoria no habría
  mostrado, pero no todos: la diferencia entre migrar como superusuario y como administrador
  gestionado recién apareció en Azure.
- Fallar al arrancar ante una configuración incompleta resultó mejor que un valor por defecto: el
  costo fue un despliegue caído, y el beneficio, nunca quedar escribiendo tokens en el log.
- La revisión cruzada encontró defectos reales de seguridad y concurrencia que las pruebas no
  cubrían, y varias revisiones cambiaron el diseño.

---

## 8. Anexos

### 8.1 Dónde está cada cosa en el repositorio

| Contenido | Dónde está |
|---|---|
| Código fuente | `backend/` (API), `frontend/` (cliente web), `integraciones/ios/` (atajo), `.github/workflows/` (integración continua y despliegue) |
| Instalación y ejecución | [README principal](../README.md) |
| Requerimientos y trazabilidad | [requerimientos.md](requerimientos.md), [trazabilidad.md](trazabilidad.md) |
| Reglas de negocio | [reglas-de-negocio.md](reglas-de-negocio.md) |
| Casos de uso e historias de usuario | [casos-de-uso.md](casos-de-uso.md), [historias-de-usuario.md](historias-de-usuario.md) |
| Modelo de datos | [modelo-de-datos.md](modelo-de-datos.md), [der/](der/) |
| Módulos y contratos de la API | [modulos.md](modulos.md) |
| Diagramas | [diagramas.md](diagramas.md) |
| Despliegue | [despliegue.md](despliegue.md) |
| Verificación y rendimiento | [verificacion-e2e.md](verificacion-e2e.md), [rendimiento.md](rendimiento.md) |
| Atajo de iPhone | [atajo.md](atajo.md) |
| Entregas anteriores | [entrega-1-propuesta.md](entrega-1-propuesta.md), [entrega-2-esquema-y-modulos.md](entrega-2-esquema-y-modulos.md) |

### 8.2 Cambios respecto de la propuesta

Los cambios de la etapa de diseño están en la sección 5 de la 2.ª entrega. Durante la construcción
hubo estos otros, ninguno de los cuales reduce el alcance:

| Cambio | Motivo |
|---|---|
| El hogar de cada petición sale del usuario y no del token (RF-05, RN-18). | Con el hogar dentro del token, quien se cambia de hogar seguiría operando en el anterior hasta que el token venza. |
| Restablecer la contraseña cierra todas las sesiones, revoca los tokens de cliente máquina y verifica el correo. | Quien restablece suele sospechar que otra persona tiene la contraseña, y el enlace ya demuestra que la casilla es suya. |
| Límites de intentos sobre el registro, los enlaces por correo y la emisión de tokens (RNF-31 a RNF-33), además del de inicio de sesión. | Cada uno manda correos o emite credenciales: sin límite, cualquiera podría llenar una casilla ajena o generar credenciales sin tope. |
| Con el envío de correos de desarrollo, el registro y los enlaces responden 503. | Una cuenta que no puede recibir su enlace no se podría verificar nunca, y el enlace no puede quedar escrito en el log. |
| El producto pasó a llamarse EntreCasa: la aplicación, los correos, el atajo y la documentación. El repositorio, el paquete Java, los roles de la base y los dominios del despliegue conservan `gastos`. | «Gastos» es una palabra común que no distingue al producto; EntreCasa nombra lo que lo diferencia, la cuenta común de la casa. Cambiar los identificadores técnicos no aporta nada visible y obliga a tocar código estable y credenciales ya emitidas. |

### 8.3 Evolución del trabajo

El historial del repositorio permite reconstruir la evolución completa: 72 pull requests y casi 300
commits en `main`. En orden de construcción:

1. **Base técnica** (#1 a #12): base de desarrollo y de pruebas con PostgreSQL real, migraciones V1 y
   V2 con RLS, contexto del hogar por transacción, entidades, catálogo inicial y esqueleto del
   cliente web.
2. **Documentación y esquema definitivo** (#13 a #24): requerimientos, reglas, módulos, historias y
   casos de uso, baja lógica (V4), cambio de hogar (V5) y contratos tipados de la API.
3. **Identidad y plataforma** (#25 a #40): sesión con versión (V6), integración continua, diagramas,
   sistema de diseño, primer despliegue en Azure, errores estandarizados, límites de intentos, e
   invitaciones con canje único (V7).
4. **Funcionalidad de negocio** (#42 a #57): verificación y recuperación por correo, emisión de
   tokens, análisis, gastos, categorización y captura rápida.
5. **Interfaz completa y cierre** (#58 a #73): pantallas de gastos y bandeja, manejo de errores no
   previstos, verificación de punta a punta, automatizaciones, atajo de iPhone, catálogo de
   categorías y listado de reglas.
6. **Medición y documentación final** (#74 en adelante): rendimiento con 10.000 gastos, enlaces y
   limitaciones en el README.
