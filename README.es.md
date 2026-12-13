# CRM — la gestión de un estudio audiovisual autónomo

[English](README.md) · **Español**

> Un CRM privado y local que lleva el trabajo de un autónomo desde el primer presupuesto hasta el resumen fiscal: clientes, jornadas, presupuestos firmados, facturas con numeración legal, conciliación bancaria y cifras trimestrales.

Diseñado, construido y usado a diario por **Argos Anton** (técnico audiovisual y desarrollador, Barcelona).

<p align="center">
  <img src="assets/home.jpg" alt="Inicio de CRM: pendiente de facturar, avisos y cifras del año" width="100%">
</p>

> ℹ️ Este repositorio es una **presentación del proyecto**. El código fuente y todos los datos del negocio son privados. Las capturas salen de una instalación de demostración con datos inventados: clientes, importes y documentos son ficticios.

<table>
  <tr>
    <td width="50%"><img src="assets/clientes.jpg" alt="Listado de clientes con lo facturado y lo pendiente"><br><sub><b>Clientes</b> — lo facturado a cada uno y lo que aún debe</sub></td>
    <td width="50%"><img src="assets/cliente.jpg" alt="Ficha de cliente"><br><sub><b>Ficha de cliente</b> — datos fiscales, proyectos, facturas y cuánto tarda en pagar</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/proyectos.jpg" alt="Seguimiento de proyectos"><br><sub><b>Proyectos</b> — cada encargo desde el lead hasta la entrega</sub></td>
    <td width="50%"><img src="assets/tarifas.jpg" alt="Tarifas"><br><sub><b>Tarifas</b> — precio por jornada de cada cliente y partidas reutilizables</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/jornadas.jpg" alt="Bandeja de jornadas con clientes propuestos desde el calendario"><br><sub><b>Jornadas</b> — el calendario propone los días y el cliente de cada uno sale de su historial</sub></td>
    <td width="50%"><img src="assets/presupuesto.jpg" alt="Presupuesto firmado por partidas"><br><sub><b>Presupuesto</b> — por partidas, firmado y cerrado a cambios, listo para facturar</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/presupuesto_publico.jpg" alt="Página pública de un presupuesto"><br><sub><b>Enlace público</b> — lo que ve el cliente, con desglose y firma online</sub></td>
    <td width="50%"><img src="assets/facturas.jpg" alt="Listado de facturas con su estado"><br><sub><b>Facturas</b> — numeración legal al emitir y estado de cobro de cada una</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/factura_pdf.jpg" alt="PDF de una factura emitida"><br><sub><b>PDF de factura</b> — generado con fuentes embebidas, con IVA y retención</sub></td>
    <td width="50%"><img src="assets/cobros.jpg" alt="Conciliación de ingresos bancarios con facturas"><br><sub><b>Cobros</b> — cada ingreso del extracto propone su factura y explica por qué</sub></td>
  </tr>
  <tr>
    <td width="50%"><img src="assets/gastos.jpg" alt="Listado de gastos del año"><br><sub><b>Gastos</b> — base, IVA, deducibilidad y estado de pago</sub></td>
    <td width="50%"><img src="assets/resumen.jpg" alt="Resumen fiscal por trimestres"><br><sub><b>Resumen fiscal</b> — cifras por trimestre, con sus plazos de presentación</sub></td>
  </tr>
</table>

---

## El problema

Trabajo como técnico audiovisual autónomo, por jornadas, para clientes que van desde pequeñas empresas hasta organismos públicos. La administración de ese trabajo vivía repartida entre hojas de cálculo, calendarios, PDF y el correo.

Los programas de facturación genéricos no encajaban. No saben qué es una jornada, no distinguen a qué cliente pertenece un evento del calendario y no manejan los formatos de factura electrónica que piden los clientes públicos.

Así que construí la herramienta alrededor de cómo ocurre el trabajo de verdad.

## De la jornada a la declaración

| Etapa | Qué hace |
|---|---|
| **Jornadas** | Registro manual o desde calendarios iCal suscritos; una bandeja para confirmar o descartar lo que propone el calendario; jornadas repetibles, con precio por cliente o marcadas como no cobradas |
| **Clientes y tarifas** | Fichas con datos fiscales, plazos de pago, ritmo de facturación, retención y tarifa por cliente; tarifario común; validación de NIF/CIF |
| **Proyectos** | Seguimiento desde lead hasta presupuestado, en curso y revisión, enlazado con presupuestos, facturas, jornadas y gastos |
| **Presupuestos** | Por partidas, con PDF, duplicado y envío por correo; cada uno tiene un enlace público que registra cuándo se abre y permite firmarlo online |
| **Facturas** | Borradores a partir de jornadas o de un presupuesto firmado, numeración correlativa legal, rectificativas en serie propia, anulación, retención de IRPF, PDF y fecha de operación por mes completo |
| **Factura electrónica** | XML Facturae 3.2.1 para administraciones públicas, con el estado leído automáticamente de los avisos de e.FACT |
| **Cobros** | Importación de extractos bancarios, propuestas ordenadas de qué factura paga cada ingreso y confirmación reversible; recordatorios de cobro por correo |
| **Gastos** | Proveedor, base, IVA, retención, deducibilidad, estado de pago, proyecto y justificante adjunto |
| **Resumen fiscal** | Cifras por trimestre y mes, listas para copiar en el modelo, con fechas de presentación y exportación CSV para el gestor |
| **Inicio** | Lo cobrado, lo vencido y lo pendiente, de un vistazo |
| **Migración** | Importación de clientes y facturas antiguas desde hojas de cálculo reales, con vista previa antes de guardar nada |

## Cómo está construido

**Local por diseño.** Los datos fiscales de los clientes no salen de la máquina: la base de datos y la API solo escuchan en `127.0.0.1`, y la base vive en un volumen de Docker, lejos de las carpetas sincronizadas con la nube.

Parte del trabajo técnico:

- **Registro de facturas a prueba de manipulación** — cada factura emitida se escribe en un registro de solo adición, encadenado con SHA-256 a la entrada anterior; los triggers de la base rechazan cualquier modificación o borrado.
- **Reglas de negocio en Postgres** — la numeración, la emisión, las correcciones y los totales viven en funciones SQL, y una sola vista de totales alimenta pantallas, PDF y XML, para que nunca discrepen.
- **Seguridad por fila en toda la base** — la app firma un JWT en una cookie, PostgREST lo aplica y `auth.uid()` gobierna las políticas RLS, de modo que los permisos los impone la base y no la interfaz.
- **Atribución de calendario sin IA** — los apodos de cliente en los títulos no se pueden deducir del texto, así que la app aprende del historial y pesa cada palabra según cuánto distingue entre clientes, una idea clásica de recuperación de información que encaja con un vocabulario pequeño y repetitivo.
- **Lector iCal escrito a mano** — entiende eventos sueltos y repeticiones habituales (`INTERVAL`, `COUNT`, `UNTIL`, `EXDATE`), e informa de lo que no sabe interpretar en vez de perderlo en silencio.
- **Importadores tolerantes** — extractos y hojas se leen localizando la fila de títulos y reconociendo sinónimos de columnas en varios idiomas, porque los archivos reales nunca coinciden con una plantilla.
- **Conciliación que solo propone** — dos facturas pueden valer lo mismo, así que el sistema ordena las candidatas, explica por qué salen y decide la persona.
- **Recordatorios idempotentes** — cada aviso se apunta *antes* de enviarse, tras un índice único; es preferible perder uno a escribir dos veces a un cliente.
- **Firma de presupuestos con garantías** — exige nombre, NIF válido y conformidad expresa, y guarda la IP como prueba.
- **Correo tolerante a fallos** — un aviso que falla nunca tumba la operación que lo originó.
- **Generación de PDF** con fuentes embebidas, usando `pdf-lib` y `fontkit`.
- **Multilingüe** — la interfaz sigue el idioma de cada usuario y los documentos, el del espacio de trabajo.

**Automatización del correo.** Una tarea programada lee las facturas de gasto entrantes por IMAP en solo lectura, archiva cada PDF por trimestre y registra el gasto solo si los importes no dejan lugar a dudas. Evita contabilizar dos veces y deja lo dudoso para revisión humana.

**Stack:** Next.js 15 · React 19 · TypeScript · PostgreSQL 17 · PostgREST · Docker · `pdf-lib` · ImapFlow · Zod · unas 21.000 líneas de TypeScript y más de 40 archivos SQL

## Cómo ha evolucionado

Empezó como un SaaS multiinquilino con espacios, planes y servicios alojados. Cuando entendí qué necesitaba de verdad, quité la facturación y las dependencias externas y lo llevé a mi propia máquina. El aislamiento entre espacios se quedó, como seguridad por fila. Saber qué quitar fue tan útil como haberlo construido.

## Qué dice de cómo trabajo

- Construyo para problemas que tengo en mi propio trabajo, y uso cada día lo que construyo.
- Trato los datos y las exigencias legales como parte del diseño: la corrección fiscal, la trazabilidad y la privacidad dieron forma a la arquitectura.
- Prefiero mecanismos sencillos e inspeccionables cuando cumplen, y dejo en manos de las personas las decisiones con consecuencias reales.

---

<sub>Código fuente y datos del negocio no incluidos.</sub>
