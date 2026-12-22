# Rendimiento

Proyecto EntreCasa. Trabajo Final Integrador, TUP UTN.

La medición de RNF-10 y RNF-11 sobre el entorno desplegado, con el plan que fijó la
[segunda entrega](entrega-2-esquema-y-modulos.md): cargar 10.000 gastos en un hogar y medir el
percentil 95 del tiempo de respuesta de la captura rápida y de las consultas de análisis.

**Resultado.** Los dos requisitos se cumplen con margen. La captura rápida responde en 208 ms en el
percentil 95, contra un límite de 1 segundo. La consulta de análisis más lenta responde en 266 ms,
contra un límite de 2 segundos.

## 1. Entorno

| | |
|---|---|
| **API** | Azure App Service, Linux, Java 21, plan gratuito, región Canada Central |
| **Base de datos** | Azure Database for PostgreSQL – Flexible Server, PostgreSQL 17 |
| **Cliente de la medición** | Un script en la computadora de un integrante del equipo, por Internet |
| **Fecha** | 10 de diciembre de 2026 |

El detalle del despliegue está en [despliegue.md](despliegue.md).

## 2. Datos

Un hogar de prueba del entorno desplegado, con dos integrantes, cargado a través de la API
(`POST /api/expenses`), igual que lo cargaría el cliente web.

- **Volumen.** 10.000 gastos, más 281 que el hogar ya tenía: 10.281 durante la medición. Es el
  volumen de referencia de los requisitos y, para el hogar que describe la segunda entrega (60 a 150
  gastos por mes), más de cinco años de uso.
- **Fechas.** De junio de 2021 a diciembre de 2026: 67 meses, unos 150 gastos por mes.
- **Comercios.** 46 comercios argentinos, escritos como llegan del resumen de la tarjeta o de Wallet
  (`COTO SUC 42`, `MERPAGO*RAPPI`, `UBER *TRIP`). La mayoría se clasifica con las reglas del
  catálogo inicial; 1.819 gastos quedaron en la bandeja, sin categoría.
- **Medios de pago.** Efectivo, Tarjeta y Transferencia.
- **Importes.** Escalados por año, para que la evolución mensual tenga la forma de los precios en
  pesos de cada año.

## 3. Método

Un script hace los pedidos de a uno, sobre una conexión HTTPS ya abierta, como la usa un navegador,
y toma el tiempo de ida y vuelta desde el cliente. Ese tiempo incluye la red hasta la región de la
API: es la medición más exigente, porque es lo que espera quien usa la aplicación.

- **RNF-10.** 200 capturas seguidas por `POST /api/capture`, con un token de cliente máquina emitido
  para la medición y revocado al terminar. Los importes van en formato local (`12.345,67`), así que
  cada captura también los normaliza y resuelve la categoría con las reglas del hogar.
- **RNF-11.** Cada consulta de análisis, 50 veces, en tres períodos: el mes actual, que es lo que
  muestra el tablero al abrirlo; el año, y toda la historia del hogar, que es el peor caso porque
  agrega los 10.281 gastos.
- **Estadística.** Mediana, percentil 95 (por rango, sobre las muestras ordenadas) y máximo.
- **Antes de medir.** Se descartan los primeros pedidos, que calientan la JVM. El arranque en frío
  se trata aparte (sección 5).

Como referencia de la red, `GET /actuator/health`, que casi no hace trabajo en el servidor, tarda
140 ms de mediana y 192 ms en el percentil 95 por la misma conexión. La mayor parte de cada tiempo
de las tablas de abajo es ese viaje; el trabajo de la API y la base es la diferencia.

## 4. Resultados

### RNF-10: captura rápida

Límite: 1 segundo en el percentil 95.

| Pedido | Muestras | Mediana | Percentil 95 | Máximo | Errores | Resultado |
|---|---|---|---|---|---|---|
| `POST /api/capture` | 200 | 164 ms | 208 ms | 396 ms | 0 | Cumple |

### RNF-11: consultas de análisis

Límite: 2 segundos en el percentil 95. Cada fila, 50 muestras y ningún error.

| Consulta | Período | Mediana | Percentil 95 | Máximo | Resultado |
|---|---|---|---|---|---|
| `GET /api/expenses/summary` | Mes | 165 ms | 208 ms | 212 ms | Cumple |
| `GET /api/expenses/summary` | Año | 165 ms | 216 ms | 257 ms | Cumple |
| `GET /api/expenses/summary` | Historia | 205 ms | 251 ms | 266 ms | Cumple |
| `GET /api/expenses/monthly` | 12 meses, como el tablero | 204 ms | 266 ms | 305 ms | Cumple |
| `GET /api/expenses/monthly` | Historia | 204 ms | 252 ms | 309 ms | Cumple |
| `GET /api/expenses/merchants` | Mes | 176 ms | 250 ms | 300 ms | Cumple |
| `GET /api/expenses/merchants` | Año | 172 ms | 240 ms | 307 ms | Cumple |
| `GET /api/expenses/merchants` | Historia | 197 ms | 240 ms | 258 ms | Cumple |

El tablero pide además los últimos movimientos del período. No es una consulta de análisis, pero
se midió igual: `GET /api/expenses` del mes, con 8 elementos, responde en 170 ms de mediana y 239 ms
en el percentil 95.

Pasar del mes a toda la historia, de unos 150 gastos a más de 10.000, suma unos 40 ms de mediana al
resumen, unos 20 ms al ranking y nada a la serie mensual. Las agregaciones se resuelven en la base, con
índices que empiezan por el hogar (RNF-13, [modulos.md](modulos.md), M5), así que el tiempo casi no
depende del volumen.

## 5. Arranque en frío

El plan gratuito de App Service no permite *Always On*: después de un rato sin pedidos la API se
detiene, y el primer pedido la vuelve a levantar
([despliegue.md](despliegue.md#arranque-en-frío)). Ese pedido tarda segundos, no milisegundos, y no
depende del volumen de datos ni de la consulta. Por eso queda fuera de la medición. En esta corrida
la API ya estaba despierta: el primer pedido respondió en 0,7 s.

Es una limitación del plan, no de la aplicación. Con un plan que permita *Always On*, no ocurre.

## 6. Repetir la medición

Los gastos de prueba quedan en el hogar. Para repetirla, alcanza con iniciar sesión con esa cuenta
y volver a medir los mismos pedidos, con el mismo método. Cada corrida de RNF-10 suma al hogar los
gastos que captura.
