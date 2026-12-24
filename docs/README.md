# Documentación

Documentación técnica e informes de todas las entregas del proyecto **EntreCasa**.

## Documentación del sistema

| Documento | Contenido |
|---|---|
| [requerimientos.md](requerimientos.md) | Requisitos funcionales (RF), no funcionales (RNF) y de dominio (RD), con prioridad, estado y matriz de trazabilidad. |
| [reglas-de-negocio.md](reglas-de-negocio.md) | Las 18 reglas del dominio (RN), dónde se hace cumplir cada una y por qué. |
| [modulos.md](modulos.md) | Definición funcional de M1 a M8: responsabilidad, contratos de la API, decisiones de diseño y dependencias. |
| [modelo-de-datos.md](modelo-de-datos.md) | Descripción de cada tabla, sus restricciones e índices, y el mecanismo de aislamiento entre hogares. |
| [casos-de-uso.md](casos-de-uso.md) | Los 8 flujos críticos con flujo principal, alternativos y de excepción. |
| [historias-de-usuario.md](historias-de-usuario.md) | Las 20 historias (INVEST) con criterios de aceptación en formato Given-When-Then. |
| [trazabilidad.md](trazabilidad.md) | Matrices que relacionan requisitos, historias, casos de uso, reglas de negocio y tablas de la base de datos. |
| [despliegue.md](despliegue.md) | Guía de despliegue: variables de entorno, primer despliegue, verificación y problemas frecuentes. |
| [rendimiento.md](rendimiento.md) | Medición de RNF-10 y RNF-11 sobre el entorno desplegado, con un hogar de 10.000 gastos: método, datos y resultados. |
| [atajo.md](atajo.md) | El atajo de iPhone que registra los pagos con Apple Pay: instalación, uso, notificaciones y limitaciones. |
| [verificacion-e2e.md](verificacion-e2e.md) | El recorrido completo sobre el entorno desplegado: registro, verificación, invitación, carga de gastos y análisis, con el resultado de cada paso. |
| [der/](der/) | Diagrama entidad-relación completo: [código DBML](der/DER-gastos-code.md) y [diagrama exportado](der/DER-gastos.svg). |

## Entregas

| Documento | Contenido |
|---|---|
| [entrega-1-propuesta.md](entrega-1-propuesta.md) | Propuesta de proyecto de la 1.ª entrega. Problema, alcance, stack, arquitectura, estrategia de datos y seguridad, plan de trabajo y riesgos. |
| [entrega-2-esquema-y-modulos.md](entrega-2-esquema-y-modulos.md) | Esquema de datos y definición de módulos de la 2.ª entrega. Esquema definitivo y aislamiento entre hogares, estado de los módulos, cambios respecto de la propuesta y respuesta a las observaciones recibidas. |
| [entrega-final.md](entrega-final.md) ([PDF](entrega-final.pdf)) | Informe final. Problema y contexto, objetivos y alcance, análisis y modelo, arquitectura y tecnologías, implementación, pruebas y validación, y resultados y conclusiones. |

## Cómo leer esta documentación

Según lo que se busque:

- **Qué hace el sistema** → [requerimientos.md](requerimientos.md), y
  [historias-de-usuario.md](historias-de-usuario.md) para la perspectiva de quien lo usa.
- **Cómo se comporta paso a paso** → [casos-de-uso.md](casos-de-uso.md).
- **Qué no puede violarse nunca** → [reglas-de-negocio.md](reglas-de-negocio.md).
- **Cómo está construido** → [modulos.md](modulos.md).
- **Cómo se guardan y se aíslan los datos** → [modelo-de-datos.md](modelo-de-datos.md).
- **Cómo se relaciona todo lo anterior** → [trazabilidad.md](trazabilidad.md).
- **Cómo se despliega y qué configurar** → [despliegue.md](despliegue.md).

Los documentos se referencian entre sí mediante identificadores estables: `RF-xx` requisito
funcional, `RNF-xx` no funcional, `RD-xx` de dominio, `RN-xx` regla de negocio, `HU-xx` historia de
usuario, `CU-xx` caso de uso, `Mx` módulo.
