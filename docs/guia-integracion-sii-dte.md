# Guía definitiva — Integración ERP multi-tenant con SII Chile para Facturación Electrónica
Proyecto: Neges / ERP SaaS multiempresa
Versión: 0.1 POC
Fecha: 2026-05-08

## Resumen ejecutivo

Esta guía define una estrategia pragmática para integrar un ERP SaaS multi-tenant con el Servicio de Impuestos Internos de Chile (SII) para emitir Documentos Tributarios Electrónicos (DTE), partiendo con una POC controlada en Postman y evolucionando hacia un adapter/backend seguro.

La decisión recomendada para Neges no es que Postman “emita facturas” por sí solo. Postman debe usarse para entender, aislar y validar el flujo técnico: autenticación, firma, envío, recepción de TRACKID y consulta de estados. La emisión real debe quedar en un módulo backend o microservicio DTE, porque la firma digital, los certificados por empresa, los CAF/folios, los XML firmados, la trazabilidad y los estados tributarios requieren control transaccional y seguridad.

## 1. Contexto SII y concepto DTE

La factura electrónica en Chile es un documento digital legalmente válido que reemplaza a la factura tradicional en papel y forma parte del universo de Documentos Tributarios Electrónicos (DTE). El SII indica que la factura electrónica va firmada digitalmente por el emisor, que su numeración es autorizada vía Internet por el SII y que puede consultarse su validez en el sitio del SII.

Para un ERP SaaS multiempresa, el camino relevante es el “Sistema de Facturación Propio o de Mercado”, no el sistema gratuito manual del SII. El sistema gratuito sirve para emitir desde el portal del SII, pero no resuelve una integración nativa dentro del ERP. El sistema propio/de mercado permite construir o integrar un software que genera XML, firma, envía al SII y administra los estados.

## 2. Objetivo de la integración

Permitir que cada tenant/empresa pueda:

- Configurar sus datos tributarios.
- Cargar o vincular su certificado digital.
- Administrar CAF y folios autorizados.
- Emitir DTE desde ventas reales del ERP.
- Enviar el XML firmado al SII.
- Guardar el TRACKID y consultar estado.
- Generar representación impresa/PDF.
- Entregar el documento al cliente.
- Mantener trazabilidad completa por tenant, venta y documento.
- Operar inicialmente en certificación y luego en producción.

## 3. Alcance recomendado para la POC

La POC debe validar:

- Conexión a los Web Services del SII.
- Obtención de semilla mediante CrSeed.
- Firma externa de la semilla.
- Obtención de token mediante GetTokenFromSeed.
- Generación controlada de XML EnvioDTE de prueba.
- Firma del XML DTE.
- Upload automático del DTE.
- Captura de respuesta y TRACKID.
- Consulta de estado por envío.
- Consulta de estado del DTE.
- Diseño del adapter interno para encapsular todo el flujo.

Fuera del alcance inicial:

- UI final de facturación.
- Contabilidad completa.
- Libros de compra/venta.
- Cesión de facturas.
- Boleta electrónica.
- Emisión masiva.
- Certificación formal completa ante SII.
- Gestión comercial de certificados de clientes.

## 4. Arquitectura conceptual

Componentes principales:

- Frontend ERP SaaS: Angular/backoffice donde el usuario genera ventas y solicita emisión.
- Backend ERP/API: Strapi/Node o backend principal del ERP.
- Adapter DTE: módulo o microservicio responsable de XML, firma, token, upload y consultas.
- Storage seguro por tenant: certificado, CAF, folios, XML, PDF, logs y estados.
- SII Chile: Web Services SOAP y endpoints de upload/consulta.
- Postman: herramienta de POC y diagnóstico, no runtime productivo.

Diagrama visual generado: ver Google Doc o el PNG adjunto en el entregable del chat.


## 5. Diagrama Mermaid — Arquitectura base

```mermaid
flowchart LR
    U[Usuario / operador] --> FE[Frontend ERP SaaS]
    FE --> API[Backend ERP / API]
    API --> DTE[Adapter o Motor DTE]

    subgraph TENANT[Configuración por tenant]
      C1[Datos empresa]
      C2[Certificado digital]
      C3[CAF / folios]
      C4[Configuración tributaria]
      C5[Estados y auditoría]
    end

    DTE --> TENANT
    DTE --> SII[SII Chile]

    subgraph SII[SII Chile]
      CR[CrSeed]
      GT[GetTokenFromSeed]
      UP[DTEUpload]
      QE[QueryEstUp / QueryEstDte / QueryEstDteAv]
    end

    API --> DB[(BD ERP multi-tenant)]
    DTE --> OBJ[(Storage XML/PDF)]
```

## 6. Diagrama Mermaid — Flujo de emisión de DTE

```mermaid
sequenceDiagram
    autonumber
    actor Usuario as Usuario ERP
    participant FE as Frontend Angular
    participant API as Backend ERP
    participant DTE as Adapter DTE
    participant Store as Storage seguro tenant
    participant SII as SII Chile

    Usuario->>FE: Crea venta y solicita emitir DTE
    FE->>API: POST /api/dte/documents/emit
    API->>DTE: Solicita emisión con venta + tenant
    DTE->>Store: Obtiene datos empresa, CAF y certificado
    DTE->>DTE: Genera XML DTE / EnvioDTE
    DTE->>DTE: Firma XML DTE
    DTE->>SII: CrSeed.getSeed
    SII-->>DTE: Semilla
    DTE->>DTE: Firma semilla con certificado tenant
    DTE->>SII: GetTokenFromSeed.getToken
    SII-->>DTE: Token
    DTE->>SII: Upload EnvioDTE firmado
    SII-->>DTE: Recepción + TRACKID
    DTE->>Store: Guarda XML, TRACKID y estado inicial
    DTE->>SII: QueryEstUp / QueryEstDte
    SII-->>DTE: Estado aceptado/rechazado/en proceso
    DTE->>API: Resultado emisión
    API->>FE: Estado visible al usuario
```

## 7. Diagrama Mermaid — Estados internos sugeridos

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> xml_generated
    xml_generated --> xml_signed
    xml_signed --> auth_seed_requested
    auth_seed_requested --> token_obtained
    token_obtained --> uploaded
    uploaded --> waiting_sii
    waiting_sii --> accepted
    waiting_sii --> rejected
    waiting_sii --> retry_required
    accepted --> pdf_generated
    pdf_generated --> delivered
    rejected --> corrected
    corrected --> xml_generated
    delivered --> [*]
```

## 8. Endpoints oficiales SII usados en la colección Postman

Ambiente base por variable:
- {sii_base_url} = https://palena.sii.cl para certificación/referencia histórica de WS.
- {sii_base_url} = https://maullin.sii.cl u host que corresponda para producción, según documentación/entorno vigente del SII y pruebas reales.

Endpoints de autenticación:

- POST {sii_base_url}/DTEWS/CrSeed.jws
  Servicio: CrSeed.getSeed
  Objetivo: obtener semilla.
  WSDL: {sii_base_url}/DTEWS/CrSeed.jws?WSDL

- POST {sii_base_url}/DTEWS/GetTokenFromSeed.jws
  Servicio: GetTokenFromSeed.getToken
  Objetivo: enviar semilla firmada y obtener token.
  WSDL: {sii_base_url}/DTEWS/GetTokenFromSeed.jws?WSDL

Endpoint de upload:

- POST {sii_base_url}/cgi_dte/UPL/DTEUpload
  Objetivo: subir archivo XML EnvioDTE firmado mediante multipart/form-data.
  Nota: el XML ya debe venir generado y firmado. Postman sólo orquesta el envío.

Endpoints de consulta:

- POST {sii_base_url}/DTEWS/QueryEstUp.jws
  Servicio: QueryEstUp.getEstUp
  Objetivo: consultar estado de un envío por TRACKID.
  WSDL: {sii_base_url}/DTEWS/QueryEstUp.jws?WSDL

- POST {sii_base_url}/DTEWS/QueryEstDte.jws
  Servicio: QueryEstDte.getEstDte
  Objetivo: consultar estado de un DTE específico usando datos del documento.
  WSDL: {sii_base_url}/DTEWS/QueryEstDte.jws?WSDL

- POST {sii_base_url}/DTEWS/services/QueryEstDteAv
  Servicio: QueryEstDteAv.getEstDteAv
  Objetivo: consulta avanzada de estado de DTE.
  WSDL: {sii_base_url}/DTEWS/services/QueryEstDteAv?wsdl

## 9. Endpoints incluidos en la colección Postman

- 00 · Guía rápida > README · Cómo usar esta colección
  Método: GET
  URL: https://www.sii.cl/factura_electronica/factura_mercado/instructivo.htm
  Uso: Lee esto antes de probar:  1. Importa colección + ambiente de certificación. 2. Completa variables del tenant: RUT empresa, RUT firmante, receptor, tipo DTE, folio, fecha y monto. 3. Ejecuta `Obtener semilla`. 4. Firma `seed_unsigned_xml` usando un backend local o script externo. No dejes certificad
- 01 · SII Auth · Semilla y token > 01 · Obtener semilla · CrSeed.getSeed
  Método: POST
  URL: {{sii_base_url}}/DTEWS/CrSeed.jws
  Uso: Obtiene una semilla desde el Web Service CrSeed. Guarda `sii_seed` y `seed_unsigned_xml` en el ambiente.
- 01 · SII Auth · Semilla y token > 02 · Obtener token · GetTokenFromSeed.getToken
  Método: POST
  URL: {{sii_base_url}}/DTEWS/GetTokenFromSeed.jws
  Uso: Envía la semilla firmada en `signed_seed_xml` y guarda `sii_token` si el SII responde con token.
- 02 · SII Upload · Envío DTE > 01 · Upload EnvioDTE XML firmado · DTEUpload
  Método: POST
  URL: {{sii_base_url}}/cgi_dte/UPL/DTEUpload
  Uso: Sube un archivo XML EnvioDTE ya firmado. Postman no firma el XML; debes seleccionar localmente el archivo final firmado en el campo `archivo`.
- 03 · SII Estado · Consultas > 01 · Consultar estado de envío · QueryEstUp.getEstUp
  Método: POST
  URL: {{sii_base_url}}/DTEWS/QueryEstUp.jws
  Uso: Consulta el estado de un archivo DTE enviado mediante upload usando `rut_company`, `dv_company`, `track_id` y `sii_token`.
- 03 · SII Estado · Consultas > 02 · Consultar estado DTE · QueryEstDte.getEstDte
  Método: POST
  URL: {{sii_base_url}}/DTEWS/QueryEstDte.jws
  Uso: Consulta el estado de un DTE usando emisor, receptor, tipo, folio, fecha, monto y token.
- 03 · SII Estado · Consultas > 03 · Consulta avanzada estado DTE · QueryEstDteAv.getEstDteAv
  Método: POST
  URL: {{sii_base_url}}/DTEWS/services/QueryEstDteAv
  Uso: Consulta avanzada del estado del DTE. Requiere además `firma_dte_ted` tomada desde el TED/timbre del documento.
- 04 · WSDL y verificación de endpoints > CrSeed WSDL
  Método: GET
  URL: {{sii_base_url}}/DTEWS/CrSeed.jws?WSDL
  Uso: Inspecciona WSDL de CrSeed.
- 04 · WSDL y verificación de endpoints > GetTokenFromSeed WSDL
  Método: GET
  URL: {{sii_base_url}}/DTEWS/GetTokenFromSeed.jws?WSDL
  Uso: Inspecciona WSDL de GetTokenFromSeed.
- 04 · WSDL y verificación de endpoints > QueryEstUp WSDL
  Método: GET
  URL: {{sii_base_url}}/DTEWS/QueryEstUp.jws?WSDL
  Uso: Inspecciona WSDL de QueryEstUp.
- 04 · WSDL y verificación de endpoints > QueryEstDte WSDL
  Método: GET
  URL: {{sii_base_url}}/DTEWS/QueryEstDte.jws?WSDL
  Uso: Inspecciona WSDL de QueryEstDte.
- 04 · WSDL y verificación de endpoints > QueryEstDteAv WSDL
  Método: GET
  URL: {{sii_base_url}}/DTEWS/services/QueryEstDteAv?wsdl
  Uso: Inspecciona WSDL de QueryEstDteAv.
- 05 · Adapter backend multi-tenant · Propuesta Neges > 01 · Health del adapter DTE
  Método: GET
  URL: {{adapter_base_url}}/api/dte/health
  Uso: Verifica que el microservicio/módulo DTE local esté activo.
- 05 · Adapter backend multi-tenant · Propuesta Neges > 02 · Configurar tenant DTE
  Método: POST
  URL: {{adapter_base_url}}/api/dte/tenants/{{tenant_slug}}/config
  Uso: Crea/actualiza configuración DTE del tenant. En producción, el certificado debe almacenarse cifrado o en un vault.
- 05 · Adapter backend multi-tenant · Propuesta Neges > 03 · Obtener semilla vía adapter
  Método: POST
  URL: {{adapter_base_url}}/api/dte/sii/seed
  Uso: El adapter llama a CrSeed y retorna seed + XML base para firma.
- 05 · Adapter backend multi-tenant · Propuesta Neges > 04 · Firmar semilla vía adapter
  Método: POST
  URL: {{adapter_base_url}}/api/dte/sii/sign-seed
  Uso: Firma la semilla usando el certificado del tenant. Guarda signed_seed_xml si el adapter lo devuelve.
- 05 · Adapter backend multi-tenant · Propuesta Neges > 05 · Obtener token vía adapter
  Método: POST
  URL: {{adapter_base_url}}/api/dte/sii/token
  Uso: El adapter envía la semilla firmada a GetTokenFromSeed y retorna token.
- 05 · Adapter backend multi-tenant · Propuesta Neges > 06 · Generar preview XML DTE
  Método: POST
  URL: {{adapter_base_url}}/api/dte/documents/preview
  Uso: Genera XML preliminar del DTE sin enviarlo al SII. Útil para validar mapeo ERP→DTE.
- 05 · Adapter backend multi-tenant · Propuesta Neges > 07 · Emitir DTE completo
  Método: POST
  URL: {{adapter_base_url}}/api/dte/documents/emit
  Uso: Flujo ideal del ERP: generar XML, firmar, enviar al SII, guardar TrackId/estado y vincular con venta/stock/contabilidad.
- 05 · Adapter backend multi-tenant · Propuesta Neges > 08 · Consultar documento interno
  Método: GET
  URL: {{adapter_base_url}}/api/dte/documents/{{internal_dte_id}}
  Uso: Consulta el documento interno del ERP y su estado SII.
- 05 · Adapter backend multi-tenant · Propuesta Neges > 09 · Refrescar estado desde SII
  Método: POST
  URL: {{adapter_base_url}}/api/dte/documents/{{internal_dte_id}}/refresh-status
  Uso: Consulta QueryEstUp/QueryEstDte y actualiza el estado interno.

## 10. Variables Postman recomendadas

Variables SII:
- sii_base_url
- sii_crseed_ns
- sii_gettoken_ns
- sii_token
- sii_seed
- seed_unsigned_xml
- signed_seed_xml
- signed_envio_dte_path
- track_id

Variables tenant:
- tenant_slug
- tenant_id
- rut_company
- dv_company
- rut_sender
- dv_sender
- company_name
- business_activity
- branch_code
- environment_mode

Variables DTE:
- dte_type
- dte_folio
- dte_issue_date
- receiver_rut
- receiver_dv
- receiver_name
- net_amount
- iva_amount
- total_amount
- firma_dte_ted
- internal_dte_id

Variables adapter:
- adapter_base_url
- adapter_api_key
- adapter_access_token

## 11. Diseño del adapter backend multi-tenant

El adapter debe ser el único responsable de:

- Obtener y validar configuración tributaria del tenant.
- Resolver certificado digital del tenant desde storage seguro o vault.
- Controlar CAF y folios.
- Generar XML DTE y EnvioDTE.
- Firmar XML.
- Autenticarse ante SII.
- Subir XML al SII.
- Persistir estados, TRACKID, XML, PDF y eventos.
- Exponer API simple al ERP.
- Evitar que certificados y claves viajen al frontend o queden en Postman.

Endpoints internos propuestos:

- GET /api/dte/health
- POST /api/dte/tenants/:tenantSlug/config
- POST /api/dte/sii/seed
- POST /api/dte/sii/sign-seed
- POST /api/dte/sii/token
- POST /api/dte/documents/preview
- POST /api/dte/documents/emit
- GET /api/dte/documents/:internalDteId
- POST /api/dte/documents/:internalDteId/refresh-status

## 12. Modelo de datos sugerido

Tabla/colección tenant_dte_config:

- id
- tenant_id
- rut_company
- dv_company
- legal_name
- business_activity
- address
- commune
- city
- sii_environment: certification | production
- certificate_ref
- certificate_owner_rut
- certificate_expires_at
- is_enabled
- created_at
- updated_at

Tabla/colección dte_caf_range:

- id
- tenant_id
- dte_type
- caf_xml_ref
- folio_from
- folio_to
- next_folio
- valid_until
- status: active | exhausted | expired | revoked
- created_at
- updated_at

Tabla/colección dte_document:

- id
- tenant_id
- sale_id
- dte_type
- folio
- receiver_rut
- receiver_name
- issue_date
- net_amount
- iva_amount
- total_amount
- xml_unsigned_ref
- xml_signed_ref
- pdf_ref
- sii_track_id
- sii_status
- internal_status
- error_code
- error_message
- created_at
- updated_at

Tabla/colección dte_event_log:

- id
- tenant_id
- dte_document_id
- event_type
- request_ref
- response_ref
- status_before
- status_after
- error_detail
- created_by
- created_at

## 13. Seguridad y operación multi-tenant

Principios obligatorios:

- Nunca exponer certificado digital ni contraseña al frontend.
- Nunca dejar certificados reales en Postman.
- Cifrar certificados en reposo.
- Idealmente usar vault o KMS.
- Separar físicamente o lógicamente los archivos por tenant.
- Registrar auditoría de cada emisión y consulta.
- Controlar quién puede emitir, anular o reenviar documentos.
- Mantener logs sin datos sensibles.
- Implementar rotación y vencimiento de certificados.
- Validar que el usuario autenticado pertenece al tenant antes de emitir.
- No permitir que un tenant consulte documentos de otro tenant.
- Usar colas para emisión y reintentos, especialmente en producción.

## 14. Roadmap recomendado

Fase 0 — Investigación técnica
- Revisar documentación oficial SII.
- Confirmar ambiente de certificación.
- Obtener certificado de prueba o certificado válido autorizado.
- Preparar set de prueba.
- Confirmar tipos DTE iniciales: factura electrónica 33, factura exenta 34, nota crédito 61.

Fase 1 — POC Postman
- Importar colección.
- Configurar ambiente de certificación.
- Obtener semilla.
- Firmar semilla por script externo o adapter mínimo.
- Obtener token.
- Subir XML firmado de prueba.
- Consultar estado.
- Documentar errores reales.

Fase 2 — Adapter mínimo
- Implementar endpoints seed, sign-seed, token.
- Implementar generación XML preliminar.
- Implementar firma XML.
- Implementar upload DTE.
- Guardar TRACKID.
- Consultar estado.

Fase 3 — Integración ERP
- Conectar ventas reales.
- Asignar folio.
- Emitir desde backend.
- Mostrar estado en UI.
- Generar PDF.
- Enviar por email/portal.
- Auditar eventos.

Fase 4 — Certificación y producción
- Completar set de pruebas SII.
- Gestionar certificados por tenant.
- Habilitar producción por empresa.
- Monitorear rechazos.
- Implementar soporte operativo.

## 15. Estructura sugerida del repositorio GitHub público

Nombre sugerido:
neges-sii-dte-postman-poc

Estructura:

```text
neges-sii-dte-postman-poc/
├─ README.md
├─ postman/
│  ├─ Neges-SII-DTE-POC.postman_collection.json
│  ├─ SII-Certificacion.postman_environment.json
│  ├─ SII-Produccion.postman_environment.json
│  └─ Neges-Local-Adapter.postman_environment.json
├─ docs/
│  ├─ guia-integracion-sii-dte.md
│  └─ diagrams/
│     └─ erp-multitenant-sii.png
├─ examples/
│  ├─ unsigned/
│  │  └─ README.md
│  ├─ signed/
│  │  └─ README.md
│  └─ responses/
│     └─ README.md
└─ .gitignore
```

Reglas del repo:

- No subir certificados reales.
- No subir contraseñas.
- No subir XML reales de clientes.
- No subir tokens SII.
- Usar archivos de ejemplo anonimizados.
- Mantener ambientes Postman con valores placeholder.

Comandos sugeridos si se crea manualmente el repo en GitHub:

```bash
git init
git add .
git commit -m "Add SII DTE Postman POC collection"
git branch -M main
git remote add origin https://github.com/tannynogales/neges-sii-dte-postman-poc.git
git push -u origin main
```

## 16. Advertencias importantes

- Esta guía no reemplaza la certificación formal ante SII.
- Los endpoints pueden requerir ajustes finos de ambiente, headers y SOAP body según el estado real del SII.
- El flujo de firma debe ser implementado cuidadosamente por backend.
- La gestión de CAF/folios es crítica: un error puede generar folios duplicados o documentos tributarios inválidos.
- Para producción, usar colas, reintentos, locking de folios y monitoreo.
- La POC debe probarse con datos de certificación antes de usar cualquier RUT real.

## 17. Fuentes oficiales y referencias

- SII — ¿Qué es factura electrónica?
  https://www.sii.cl/factura_electronica/que_es_fact_elect.htm

- SII — Sistema de Facturación Propio o de Mercado
  https://www.sii.cl/factura_electronica/factura_mercado/menu_certificacion.html

- SII — Sistema de Facturación Gratuito del SII
  https://www.sii.cl/factura_electronica/factura_sii.htm

- SII — Instructivo técnico / automatización de procesos
  https://www.sii.cl/factura_electronica/factura_mercado/instructivo.htm

- SII — Manual Autenticación Automática con Certificado Digital
  https://www.sii.cl/factura_electronica/factura_mercado/autenticacion.pdf

- SII — Envío Automático de DTE
  https://www.sii.cl/factura_electronica/factura_mercado/envio.pdf

- SII — Descripción formato documentos electrónicos
  https://www.sii.cl/factura_electronica/descripcion_formato.htm

- SII — Preguntas frecuentes: DTE autorizados en sistema propio/de mercado
  https://www.sii.cl/preguntas_frecuentes/factura_electronica/001_003_6625.htm

## 18. Próxima decisión

Para avanzar desde POC a implementación real, la decisión clave es si el Adapter DTE será:

A) Un módulo dentro del backend principal Strapi/Node.
B) Un microservicio separado, por ejemplo Node/NestJS, más aislado y especializado.

Recomendación inicial: partir como módulo o microservicio pequeño separado del core ERP. Esto reduce riesgo, permite auditar mejor certificados/firma y facilita evolucionar el motor DTE sin contaminar el dominio principal del ERP.