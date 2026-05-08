# Neges · SII DTE Postman POC

Colección Postman y guía técnica para una POC de integración entre un ERP SaaS multi-tenant y el Servicio de Impuestos Internos de Chile (SII) para emisión de Documentos Tributarios Electrónicos (DTE).

> Estado: POC técnica. No usar en producción sin certificación formal, validación tributaria, seguridad de certificados y pruebas completas en ambiente SII.

## Qué incluye

- Colección Postman para:
  - Obtener semilla (`CrSeed.getSeed`).
  - Obtener token desde semilla firmada (`GetTokenFromSeed.getToken`).
  - Subir `EnvioDTE` firmado (`DTEUpload`).
  - Consultar estado de envío (`QueryEstUp`).
  - Consultar estado del DTE (`QueryEstDte`, `QueryEstDteAv`).
  - Probar endpoints de un adapter backend multi-tenant.
- Ambientes Postman:
  - Certificación.
  - Producción.
  - Adapter local Neges.
- Guía técnica en Markdown.
- Diagramas Mermaid.

## Estructura

```text
postman/
  Neges-SII-DTE-POC.postman_collection.json
  SII-Certificacion.postman_environment.json
  SII-Produccion.postman_environment.json
  Neges-Local-Adapter.postman_environment.json

docs/
  guia-integracion-sii-dte.md
  diagrams/
    architecture.mmd
    emission-sequence.mmd
    states.mmd

examples/
  unsigned/
  signed/
  responses/
```

## Orden recomendado para usar Postman

1. Importar la colección.
2. Importar el ambiente `SII-Certificacion`.
3. Completar variables del tenant:
   - `rut_company`
   - `dv_company`
   - `rut_sender`
   - `dv_sender`
   - `tenant_slug`
   - datos del receptor y del DTE
4. Ejecutar `01 · Obtener semilla · CrSeed.getSeed`.
5. Firmar `seed_unsigned_xml` fuera de Postman o vía adapter.
6. Guardar el resultado en `signed_seed_xml`.
7. Ejecutar `02 · Obtener token · GetTokenFromSeed.getToken`.
8. Subir el XML `EnvioDTE` firmado mediante `DTEUpload`.
9. Consultar estado con `QueryEstUp` y luego con `QueryEstDte`.

## Endpoints principales

### SII

| Uso | Método | Endpoint |
|---|---:|---|
| Obtener semilla | POST | `{{sii_base_url}}/DTEWS/CrSeed.jws` |
| Obtener token | POST | `{{sii_base_url}}/DTEWS/GetTokenFromSeed.jws` |
| Upload DTE | POST | `{{sii_base_url}}/cgi_dte/UPL/DTEUpload` |
| Estado envío | POST | `{{sii_base_url}}/DTEWS/QueryEstUp.jws` |
| Estado DTE | POST | `{{sii_base_url}}/DTEWS/QueryEstDte.jws` |
| Estado DTE avanzado | POST | `{{sii_base_url}}/DTEWS/services/QueryEstDteAv` |

### Adapter backend multi-tenant propuesto

| Uso | Método | Endpoint |
|---|---:|---|
| Health | GET | `{{adapter_base_url}}/api/dte/health` |
| Configurar tenant | POST | `{{adapter_base_url}}/api/dte/tenants/{{tenant_slug}}/config` |
| Obtener semilla | POST | `{{adapter_base_url}}/api/dte/sii/seed` |
| Firmar semilla | POST | `{{adapter_base_url}}/api/dte/sii/sign-seed` |
| Obtener token | POST | `{{adapter_base_url}}/api/dte/sii/token` |
| Preview XML | POST | `{{adapter_base_url}}/api/dte/documents/preview` |
| Emitir DTE | POST | `{{adapter_base_url}}/api/dte/documents/emit` |
| Consultar documento | GET | `{{adapter_base_url}}/api/dte/documents/{{internal_dte_id}}` |
| Refrescar estado | POST | `{{adapter_base_url}}/api/dte/documents/{{internal_dte_id}}/refresh-status` |

## Seguridad

No subir nunca:

- Certificados reales.
- Passwords de certificados.
- XML reales de clientes.
- Tokens SII.
- CAF reales asociados a empresas productivas.
- Datos tributarios sensibles no anonimizados.

## Fuentes oficiales

- https://www.sii.cl/factura_electronica/que_es_fact_elect.htm
- https://www.sii.cl/factura_electronica/factura_mercado/menu_certificacion.html
- https://www.sii.cl/factura_electronica/factura_mercado/instructivo.htm
- https://www.sii.cl/factura_electronica/factura_mercado/autenticacion.pdf
- https://www.sii.cl/factura_electronica/factura_mercado/envio.pdf
