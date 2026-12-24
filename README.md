# EntreCasa

[![CI](https://github.com/patorinaldi/gastos/actions/workflows/ci.yml/badge.svg)](https://github.com/patorinaldi/gastos/actions/workflows/ci.yml)

**Aplicación web para el registro y análisis de gastos compartidos en unidades de convivencia.**

Cada persona se registra con su correo y al hacerlo se crea su hogar, al que invita al resto
mediante un código; desde ahí todos los gastos alimentan una misma vista compartida. Registrar
un gasto requiere solo el importe y el comercio: el sistema asigna la fecha, identifica a la
persona por sus credenciales y determina la categoría aplicando las reglas del hogar. Sobre esa
base, un tablero muestra el total del período, la distribución por categoría, persona o medio de
pago, y la evolución mensual contra la media histórica.

El aislamiento de datos entre hogares se implementa con Row-Level Security de PostgreSQL, no con
condiciones escritas a mano en cada consulta: una política del motor alcanza a todas las
consultas y falla de forma cerrada.

Trabajo Final Integrador — Tecnicatura Universitaria en Programación, UTN.

El proyecto se presentó con el nombre Gastos y el producto pasó a llamarse EntreCasa. El
repositorio, el paquete Java, los roles de la base de datos y los dominios del despliegue
conservan `gastos` como identificador técnico.

| | |
|---|---|
| **Integrantes** | Juan Francisco Reales · Elian Rivoira · Patricio Tomás Rinaldi |
| **Tutor** | Gerardo Adrián Herrera |
| **Aplicación** | [https://gastos-bq8.pages.dev](https://gastos-bq8.pages.dev) |
| **API** | `https://gastos-api-rrr-d2eyhtcmcabudrgk.canadacentral-01.azurewebsites.net` ([estado](https://gastos-api-rrr-d2eyhtcmcabudrgk.canadacentral-01.azurewebsites.net/actuator/health)) |
| **Documentación** | [`docs/`](docs/README.md) |
| **Entregas** | [Propuesta (1.ª)](docs/entrega-1-propuesta.md) · [Esquema y módulos (2.ª)](docs/entrega-2-esquema-y-modulos.md) · [Informe final (PDF)](docs/entrega-final.pdf) |

La API corre en el plan gratuito de App Service: si estuvo un rato sin uso, el primer pedido tarda
unos segundos en responder.

---

## Estructura del repositorio

```
backend/     API REST en Spring Boot, organizada por capas, con sus pruebas y las
             migraciones versionadas del esquema
frontend/    Cliente web (React + TypeScript + Vite), build estático apto para CDN
docs/        Documentación técnica e informes de todas las entregas
integraciones/ios/
             El atajo de iPhone que registra los pagos con Apple Pay
.github/     Canalizaciones de integración y despliegue continuo
```

El backend se organiza en capas bajo `io.github.patorinaldi.gastos.api`, con dependencias en un
solo sentido:

| Capa | Contenido |
|---|---|
| `web` | Controladores y objetos de transferencia (DTOs) |
| `service` | Lógica de negocio y límites transaccionales |
| `repository` | Acceso a datos |
| `domain` | Entidades persistentes |
| `security` | Autenticación y propagación del contexto del hogar |
| `config` | Configuración transversal |

Las entidades persistentes y los objetos de transferencia son tipos distintos: el modelo interno
nunca se expone en la API.

---

## Tecnologías

| Capa | Tecnología |
|---|---|
| Lenguaje backend | Java 21 (LTS) |
| Framework backend | Spring Boot 4.1 |
| Persistencia | Spring Data JPA / Hibernate |
| Seguridad | Spring Security |
| Base de datos | PostgreSQL 17 (Row-Level Security) |
| Migraciones | Flyway |
| Construcción | Maven (wrapper incluido en el repositorio) |
| Frontend | React 19 + TypeScript + Vite |
| Visualizaciones | Recharts |
| Pruebas | JUnit 5 + Testcontainers (backend) · Vitest (frontend) |
| CI/CD | GitHub Actions |
| Despliegue | Cloudflare Pages (cliente web) · Azure App Service y Azure Database for PostgreSQL Flexible Server (API y base) |
| Correo | SMTP, con Gmail en producción |

---

## Requisitos

| Herramienta | Versión | Necesaria para |
|---|---|---|
| JDK | 21 o superior | Compilar y ejecutar el backend |
| Node.js | 20 o superior | Cliente web |
| Docker | reciente | PostgreSQL de desarrollo y pruebas de integración |

Maven **no** hace falta instalarlo: el repositorio incluye el wrapper (`backend/mvnw`), que
descarga la versión declarada en `backend/.mvn/wrapper/maven-wrapper.properties`.

El backend compila con `release 21`, por lo que un JDK más nuevo (24, por ejemplo) también sirve
sin cambiar nada.

## Instalación y ejecución local

```bash
git clone https://github.com/patorinaldi/gastos.git
cd gastos
```

### Base de datos

El backend se conecta a un PostgreSQL 17 real, también en desarrollo (`ddl-auto: validate`
no admite bases en memoria). El repositorio incluye un `compose.yaml` que lo levanta:

```bash
docker compose up -d          # Postgres en localhost:5432 (db/user/pass: gastos)
```

Los datos persisten en un volumen entre reinicios. Mientras el esquema todavía cambia de
forma destructiva, `docker compose down -v` borra el volumen y arranca de cero.

### Backend

Con la base levantada:

```bash
cd backend
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
# en Windows: mvnw.cmd spring-boot:run -Dspring-boot.run.profiles=dev
```

El perfil `dev` fija `gastos.email.sender=console`: los correos se escriben en el log en lugar
de enviarse, con sus enlaces, para poder seguirlos sin un proveedor real. Sin ese perfil, y sin la variable `EMAIL_SENDER`, la aplicación no arranca. Es
deliberado: evita que un despliegue distraído quede escribiendo en el log los enlaces de
verificación con sus tokens.

La API queda en `http://localhost:8080`. Para comprobar que arrancó:

```bash
curl http://localhost:8080/actuator/health
# {"groups":["liveness","readiness"],"status":"UP"}
```

Compilar y ejecutar la batería de pruebas (no necesita el `compose.yaml`: las pruebas de
integración levantan su propio PostgreSQL con Testcontainers, pero sí requieren Docker):

```bash
cd backend
./mvnw verify
```

El empaquetado deja el ejecutable en `backend/target/gastos-<versión>.jar`, que se lanza con
`java -jar`.

### Frontend

```bash
cd frontend
npm install
npm run dev                     # http://localhost:5173
```

La URL de la API se lee de `VITE_API_URL`. En desarrollo, si no está definida, apunta a
`http://localhost:8080`; para cambiarla, copiar `frontend/.env.example` a `frontend/.env`. En
producción es obligatoria y se define como variable del entorno de build.

Chequeo de tipos y build de producción (deja el sitio estático en `frontend/dist/`), lint y
pruebas con Vitest:

```bash
cd frontend
npm run build
npm run lint
npm test
```

---

## Integración continua

Cada pull request y cada incorporación a `main` ejecutan
[`.github/workflows/ci.yml`](.github/workflows/ci.yml), con dos trabajos en paralelo:

| Trabajo | Qué corre |
|---|---|
| Backend | `./mvnw verify` con JDK 21: compila, ejecuta la batería completa —las pruebas de integración levantan su propio PostgreSQL con Testcontainers— y empaqueta el jar. |
| Frontend | `npm ci`, `npm run build` (que incluye el chequeo de tipos), `npm run lint` y `npm test` con Node 22. |

Si el backend falla, los informes de las pruebas quedan como artefacto de la ejecución durante
siete días.

Los dos trabajos corren en todas las PR, también en las que solo tocan documentación: un check
obligatorio que no se ejecuta queda pendiente para siempre y deja la PR sin poder incorporarse.

Los dos checks son obligatorios en la protección de la rama `main`: una ejecución en rojo bloquea
la incorporación.

---

## Despliegue

| | |
|---|---|
| **Cliente web** | [https://gastos-bq8.pages.dev](https://gastos-bq8.pages.dev), en Cloudflare Pages |
| **API** | `https://gastos-api-rrr-d2eyhtcmcabudrgk.canadacentral-01.azurewebsites.net`, en Azure App Service |

El cliente web lo compila y publica Cloudflare Pages en cada incorporación a `main`, sin pasar por
GitHub Actions.

El backend corre en **Azure App Service** (Linux, Java 21) y usa una **Azure Database for
PostgreSQL – Flexible Server** (PostgreSQL 17). Lo despliega el trabajo *Despliegue del backend*
de [`ci.yml`](.github/workflows/ci.yml) en cada incorporación a `main`, después de que pasan
`Backend` y `Frontend`:

1. publica en App Service el mismo jar que se acaba de probar;
2. espera a que `/actuator/health` responda 200, y si no lo hace, marca el despliegue como fallido.

GitHub entra a Azure por OIDC: el environment `production` guarda los identificadores de Azure
(`AZURE_CLIENT_ID`, `AZURE_TENANT_ID`, `AZURE_SUBSCRIPTION_ID`), y Azure solo acepta tokens emitidos
para este repositorio y ese environment. No hay ninguna contraseña de Azure guardada en GitHub.

La guía completa está en [docs/despliegue.md](docs/despliegue.md): las variables de entorno de
App Service y de Cloudflare Pages, la preparación de la base, el primer despliegue, el orden para
cargar variables nuevas, la verificación después de desplegar y los problemas frecuentes.

Lo mínimo para tener presente:

- **La API no arranca si falta `EMAIL_SENDER`, `JWT_SECRET` o `WEB_URL`**, ni con
  `EMAIL_SENDER=smtp` sin la configuración del proveedor. Es a propósito, y el log del arranque
  nombra la variable que falta.
- **Las variables nuevas se cargan antes de desplegar el código que las lee.**
- **`WEB_URL`, `CORS_ALLOWED_ORIGINS` y la `VITE_API_URL` del cliente web tienen que coincidir**
  con las direcciones reales de las dos partes.

---

## Atajo de iPhone

Un atajo de iOS registra un gasto cada vez que se paga con Apple Pay, a través de la captura rápida
de la API y un token emitido desde **Hogar → Automatizaciones**. La instalación, el uso y las
limitaciones están en [docs/atajo.md](docs/atajo.md), y el archivo, en
[`integraciones/ios/`](integraciones/ios/).

---

## Limitaciones y dependencias externas

### Limitaciones conocidas

- **Arranque en frío.** En el plan gratuito de App Service, la API se detiene después de un rato
  sin uso, y el primer pedido siguiente tarda entre 15 y 30 segundos en responder (ver
  [arranque en frío](docs/despliegue.md#arranque-en-frío)).
- **Una sola moneda.** Los importes se guardan sin moneda y se suman entre sí, y el atajo acepta
  solo pesos. Las monedas múltiples están declaradas fuera de alcance.
- **Límites de intentos en memoria.** Los límites del login, los códigos de invitación, el registro,
  los enlaces por correo y la emisión de tokens se cuentan en la memoria de la API. Alcanza con una
  sola instancia, pero un reinicio, también el del arranque en frío, los pone en cero. Con más de
  una instancia, cada una contaría por su lado.
- **Tokens vencidos sin purga.** Los tokens de verificación de correo y de restablecimiento de
  contraseña dejan de servir al vencer, pero no se borran de la base: no hay una tarea que los
  limpie.
- **Atajo.** Solo para iPhone con iOS 27 o posterior, y la firma del archivo vence el 1 de
  diciembre de 2027 (ver [limitaciones del atajo](docs/atajo.md#6-limitaciones)).
- **Correo.** Se envía desde una cuenta personal de Gmail, sujeta al tope diario de envíos que
  Google fija para ese tipo de cuenta.

Lo que se dejó fuera del alcance a propósito, con el motivo de cada recorte, está en
[requerimientos.md](docs/requerimientos.md#5-fuera-de-alcance).

### Dependencias externas

| Servicio | Para qué se usa |
|---|---|
| Azure App Service | Ejecuta la API |
| Azure Database for PostgreSQL Flexible Server | Base de datos de producción |
| Cloudflare Pages | Compila y publica el cliente web |
| Gmail (SMTP) | Envía los correos de verificación y de restablecimiento de contraseña |
| GitHub Actions | Integración continua y despliegue de la API, con acceso a Azure por OIDC |
| iCloud | Distribuye el atajo de iPhone |

### Funcionalidades simuladas

Ninguna en producción. En desarrollo, el perfil `dev` escribe los correos en el log en lugar de
enviarlos, para poder seguir los enlaces sin un proveedor real.

---

## Convenciones

- **Idioma.** Los identificadores del código se escriben en inglés; los valores de datos del
  dominio permanecen en español.
- **Esquema de base de datos.** Es propiedad exclusiva de las migraciones versionadas. La capa de
  mapeo se configura con `ddl-auto: validate`: valida que las entidades coincidan con el esquema
  existente, sin poder crearlo ni modificarlo. Si se desincronizan, la aplicación falla al
  arrancar de forma deliberada.
- **Secretos.** No se versiona ninguno —cadenas de conexión, claves de firma, credenciales del
  proveedor de correo—: se inyectan como variables de entorno del servicio.
- **Ramas y revisión.** La rama principal está protegida. El trabajo se hace en ramas de
  funcionalidad e ingresa mediante pull request con revisión de al menos otro integrante. Todo PR
  que toque migraciones, políticas RLS, el rol de base, los filtros de autenticación, la
  propagación del contexto de hogar o las pruebas de aislamiento requiere a los **otros dos**
  integrantes como revisores. Una ejecución fallida de las pruebas bloquea la incorporación.
