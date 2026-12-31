# CAPEST — sitio web

Archivo único `index.html` (sin build). Estructura y convenciones tomadas de la plantilla de la raíz del repositorio.

## Pendiente antes de publicar
- Logo y 3 fotografías ya integrados (`assets/`). Falta una foto real para cualquier otra sección que se quiera ilustrar.
- El icono de favicon (`assets/favicon.png`) es un recorte automático del símbolo; conviene exportarlo del archivo vectorial.
- Dominio: configurado como `capest.cl` (canonical, og:image, sitemap, robots, JSON-LD). Solo `capest.cl` y `www.capest.cl` son indexables; el resto de los dominios (como el de Easypanel) llevan `noindex` automáticamente (ver `nginx.conf`).
- Completar `CAPEST_CONFIG` (final del archivo) solo con datos confirmados: correo, dirección, horarios, comunas, resolución sanitaria, certificaciones, años de experiencia, garantías, precios, redes, testimonios, servicios adicionales, respuestas de FAQ sobre seguridad/reingreso/productos.
- `webhookUrl` (n8n/CRM), `gaId`, `metaPixelId`, `turnstileSiteKey` cuando existan.
- Textos legales: política de privacidad y términos (modales provisorios).
- Confirmar que Roedores y los textos de riesgo por plaga estén aprobados por CAPEST.

## Datos reales incorporados (documentos de la empresa, dic. 2026)
Razón social CAPEST SpA (Control Animal Pest SpA); correo pbravo.capest@gmail.com; 10 años de experiencia; autorizada por la SEREMI de Salud; autorización del SAG para control de aves; afiliación a una mutualidad; servicios: desinsectación, desratización, control de aves, sanitización de baños, planes mensuales y trimestrales; programa para condominios; respuestas de la FAQ tomadas del informativo para clientes.
Por confirmar con el dueño: publicar la afirmación "hasta un 90%" de efectividad (FAQ, no incluida en datos estructurados); publicar el nombre de Patricio Bravo y su cargo; autorización para mostrar nombres de clientes (la carta menciona varios; no se publican); número de resolución sanitaria; garantías; horarios; dirección; comunas atendidas.
