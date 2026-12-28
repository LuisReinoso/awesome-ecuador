# Awesome Ecuador [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Una lista curada de comunidades, proyectos open source, empresas, eventos y recursos del ecosistema tecnológico de Ecuador.

Inspirada en el formato [awesome-list](https://github.com/sindresorhus/awesome). Si conoces algo que debería estar aquí, envía un PR. Revisa [CONTRIBUTING.md](CONTRIBUTING.md).

## Contenido

- [Comunidades](#comunidades)
- [Eventos y Conferencias](#eventos-y-conferencias)
- [Gobierno Abierto, Datos Abiertos y Transparencia](#gobierno-abierto-datos-abiertos-y-transparencia)
- [Periodismo y Auditoría Ciudadana](#periodismo-y-auditoría-ciudadana)
  - [Datos y portales oficiales](#datos-y-portales-oficiales)
  - [Organizaciones y medios](#organizaciones-y-medios)
  - [Herramientas globales](#herramientas-globales)
  - [Código abierto](#código-abierto)
- [Proyectos Open Source](#proyectos-open-source)
  - [Facturación Electrónica / SRI](#facturación-electrónica--sri)
  - [Datos Abiertos, Gobierno y Transparencia](#datos-abiertos-gobierno-y-transparencia)
  - [Gobierno Electrónico](#gobierno-electrónico)
  - [MCP / AI Agents](#mcp--ai-agents)
  - [Comercio y Turismo](#comercio-y-turismo)
  - [Educación](#educacion)
  - [Civic Tech y Seguridad](#civic-tech-y-seguridad)
  - [COVID-19 / Datos y Visualización](#covid-19--datos-y-visualización)
  - [Comunidad y Colecciones](#comunidad-y-colecciones)
- [Aprendizaje](#aprendizaje)

## Comunidades

- [GDG Quito](https://gdg.community.dev/gdg-quito/) - Google Developer Group de Quito, charlas y meetups sobre tecnologías de Google.
- [GDG Guayaquil](https://gdg.community.dev/gdg-guayaquil/) - Google Developer Group de Guayaquil.
- [Python Ecuador](https://www.meetup.com/es/python-ecuador/) - Comunidad de Python con reuniones en Quito, Cuenca y otras ciudades. Telegram: `@pythonecuador`.
- [EcuadorJUG](https://www.meetup.com/ecuadorjug/) - Java User Group Ecuador, charlas bimensuales sobre Java/JVM.
- [Drupal Ecuador](https://groups.drupal.org/ecuador) - Nexo de los grupos locales de Drupal en el país.
- [Quito Lambda](https://www.meetup.com/Quito-Lambda-Meetup/) - La comunidad de programación funcional más grande de Ecuador, apoyada por Stack Builders. Encuentros el último miércoles de cada mes.
- [AI Tinkerers Quito](https://quito.aitinkerers.org/) - Meetup de builders de IA hands-on (demos en vivo, sin slides), parte de la red global AI Tinkerers y organizado por Tribu IA.
- [AWS Student Builder Group ULEAM](https://www.meetup.com/aws-sbg-at-universidad-laica-eloy-alfaro-de-manabi/) - Comunidad estudiantil de Manta sobre tecnologías de AWS. Organizó la SpookyThon 2026.
- [Club de IA ULEAM](https://iauleam.club/) - Club de inteligencia artificial de la ULEAM, en Manta.

## Eventos y Conferencias

- [Ecuador Tech Week](https://www.ecuadortechweek.ec/) - El festival de tecnología descentralizado más grande de Ecuador, con sede principal en Guayaquil (2025: 88 eventos, 8000+ asistentes).
- DevFest Ecuador - Conferencia de developers organizada por la red GDG, 700+ asistentes, foco en IA/ML, nube y desarrollo móvil.
- SALA (Summit of AI in Latin America) - Cumbre regional de IA en la USFQ (Quito), con foco en modelos en español y portugués.
- Future Festival Ecuador - Conferencia de innovación en Guayaquil (Hilton Colón).

## Gobierno Abierto, Datos Abiertos y Transparencia

- [Datos Abiertos Ecuador](https://www.datosabiertos.gob.ec/) - Portal oficial del gobierno: 1500+ datasets de 98+ instituciones.
- [Open Knowledge Foundation Ecuador (OKF Ecuador)](https://ec.okfn.org/) - Nodo ecuatoriano de la red global Open Knowledge Foundation, promueve datos y conocimiento abierto.
- [Asamblea Abierta](https://luisreinoso.dev/asamblea-abierta/) ([código](https://github.com/LuisReinoso/asamblea-abierta)) - Plataforma de transparencia legislativa: transcribe, diariza e identifica oradores en las sesiones de la Asamblea Nacional usando modelos de IA 100% locales (Whisper, pyannote, PaddleOCR), sin APIs de pago.
- [Minka](https://minka.gob.ec/) - Instancia oficial de GitLab del gobierno ecuatoriano (MINTEL): forja de código abierto donde ministerios y entidades públicas publican su software (FirmaEC, Quipux, gob.ec, entre otros).
- [Contrataciones Abiertas Ecuador](https://datosabiertos.compraspublicas.gob.ec/PLATAFORMA) - Plataforma oficial del SERCOP: todos los procesos de contratación pública desde 2015 en el estándar OCDS, con API y descarga masiva.
- [Observatorio de Contratación Pública](https://www.contratostransparentes.ec/) - Fundación Ciudadanía y Desarrollo: banderas rojas e índices de riesgo de la contratación pública con datos del SERCOP.
- [Portal Nacional de Transparencia](https://transparencia.dpe.gob.ec/) - Defensoría del Pueblo: publicaciones LOTAIP mensuales de cada entidad y estadísticas de solicitudes de acceso a la información.

## Periodismo y Auditoría Ciudadana

Fuentes, organizaciones y herramientas para que periodistas y ciudadanía revisen cómo se gasta y se decide en el sector público ecuatoriano.

### Datos y portales oficiales

- [API de proyectos de ley (Asamblea Nacional)](https://leyes.asambleanacional.gob.ec/apiconsulta/api/getProjectsByFilter?parPresentationDateFrom=2026-01-01&parPresentationDateTo=2026-12-31&parProcedure=&parDescription=&parFase=Todas&parCommission=0&parProposer=&parUnified=false) - Consulta en JSON, sin clave, de proyectos de ley por fecha, fase, comisión y proponente. El enlace muestra los de 2026. Sin documentación oficial conocida.
- [Buscador de la Corte Constitucional](https://buscador.corteconstitucional.gob.ec/) - Buscador de sentencias, causas y dictámenes de la Corte Constitucional del Ecuador.
- [Consulta de compañías (Superintendencia de Compañías)](https://appscvsgen.supercias.gob.ec/consultaCompanias/societario/busquedaCompanias.jsf) - Portal de información para consultar compañías por número de expediente, RUC o nombre.
- [Consulta de procesos judiciales (Función Judicial)](https://procesosjudiciales.funcionjudicial.gob.ec/) - Consulta externa de procesos judiciales de la Función Judicial.
- [Datasets del SRI](https://www.sri.gob.ec/datasets) - Datos abiertos del Servicio de Rentas Internas: catastro del RUC por provincia, listado de empresas fantasmas y recaudación por impuesto, provincia y actividad económica, entre otros.
- [Declaraciones patrimoniales juradas (Contraloría)](https://www.contraloria.gob.ec/Consultas/DeclaracionesJuradas) - Consulta de declaraciones patrimoniales juradas por cédula, nombres o entidad.
- [Ejecución Presupuestaria del PGE](https://www.economicoproductivo.gob.ec/ejecucion-presupuestaria/) - Tablero de ejecución del Presupuesto General del Estado con notas metodológicas y metadatos en el catálogo ANDA del INEC (antes en finanzas.gob.ec).
- [Informes de auditoría aprobados (Contraloría)](https://www.contraloria.gob.ec/Consultas/InformesAprobados) - Consulta de los informes de auditoría aprobados por la Contraloría General del Estado, por delegación provincial.
- [Proyectos de Ley (Asamblea Nacional)](https://proyectosdeley.asambleanacional.gob.ec/report) - Sistema de consulta de proyectos de ley con filtros de búsqueda y exportación a CSV y Excel.
- [Rendición de Cuentas: Consulta Ciudadana (CPCCS)](https://systempro.cpccs.gob.ec/rendicion/) - Consulta de los informes de rendición de cuentas de instituciones y autoridades, y del catastro de instituciones obligadas.
- [SOCE: Búsqueda de procesos de contratación](https://www.compraspublicas.gob.ec/ProcesoContratacion/compras/PC/buscarProceso.cpe) - Buscador público del Sistema Oficial de Contratación Pública por palabra clave, entidad contratante, tipo de contratación, tipo de compra y estado.
- [Votaciones del Pleno (Asamblea Nacional)](https://colabora.asambleanacional.gob.ec/s/3HWYXRqyW4sx8dk) - Archivo descargable (ZIP de 334 MB) con las votaciones del Pleno organizadas por año, mes y sesión.

### Organizaciones y medios

- [Código Vidrio](https://www.codigovidrio.com/code/) - Medio digital de periodismo de investigación con series sobre Odebrecht, corrupción durante el Covid-19 y desinformación.
- [Ecuador Chequea](https://ecuadorchequea.com/) - Medio de verificación de datos que chequea el discurso público y los contenidos virales, y publica investigaciones como "Alcaldes y prefectos bajo la lupa".
- [Fundación Ciudadanía y Desarrollo](https://www.ciudadaniaydesarrollo.org/) - Contacto nacional de Transparencia Internacional en Ecuador. Publica informes y guías, entre ellas una para exigir una mejor gestión a los gobiernos locales.
- [Fundamedios](https://fundamedios.org.ec/) - Defiende la libertad de expresión y de prensa con alertas sobre agresiones a periodistas, investigaciones y monitoreo de medios.
- [GK](https://gk.city/) - Medio independiente de periodismo de profundidad que cubre derechos humanos, género, medioambiente y transparencia.
- [La Barra Espaciadora](https://labarraespaciadora.com/) - Medio digital de crónicas y reportajes que ha investigado a autoridades seccionales al frente de empresas y sus saltos patrimoniales.
- [Observatorio Legislativo](https://observatoriolegislativo.ec/) - Iniciativa de Fundación Ciudadanía y Desarrollo que sigue a la Asamblea Nacional con perfiles de asambleístas, cifras, análisis del voto, informes y verificación de datos.
- [Participación Ciudadana](https://www.participacionciudadana.org/web/) - Organización que monitorea la publicidad oficial, el cumplimiento de la LOTAIP, la transparencia fiscal, la industria extractiva (Observatorio EITI) y el fondo de promoción electoral.
- [Periodistas Sin Cadenas](https://periodistassincadenas.org/) - Organización sin fines de lucro que promueve el periodismo de investigación, coordina una red de periodistas y defiende la libertad de expresión.
- [Plan V](https://planv.com.ec/) - Medio de investigación periodística con historias a profundidad y análisis de la actualidad ecuatoriana.

### Herramientas globales

- [ICIJ Offshore Leaks Database](https://offshoreleaks.icij.org/) - Base de entidades offshore, accionistas e intermediarios de Panama Papers, Paradise Papers, Pandora Papers y otras filtraciones, con resultados vinculados a Ecuador.
- [OCP Data Registry: Ecuador](https://data.open-contracting.org/es/publication/110) - Ficha de Open Contracting Partnership con los datos OCDS del SERCOP desde enero de 2015, descargables en JSON, CSV y Excel bajo licencia CC BY 3.0 EC.
- [OpenSanctions: Ecuador](https://www.opensanctions.org/countries/ec/) - 1401 entidades vinculadas a Ecuador, entre ellas 1096 personas expuestas políticamente, sancionados y personas buscadas.
- [VerDat: Ecuador](https://verdat.com/paises/ecuador) - Siete fuentes oficiales de Ecuador (SERCOP, SRI, Superintendencia de Compañías, INEC y votaciones del Pleno, entre otras) en tablas con opción de descarga en CSV, dentro de una plataforma de 17 países.

### Código abierto

- [agente-analista-sql-local](https://github.com/Eduardo12Pacheco/agente-analista-sql-local) - Agente con LLM local que responde preguntas en español sobre compras públicas del SERCOP (OCDS 2021) generando SQL de solo lectura sobre DuckDB. MIT.
- [botica](https://github.com/DiegoFranciscoG/botica) - Compras de 804 medicinas por hospitales públicos con datos del SERCOP, lista de lo que no han vuelto a comprar y pedido de información listo para enviar. MIT.
- [control-electoral](https://github.com/JGabriel1194/control-electoral) - Conteo paralelo de actas por JRV para las seccionales de 2026: app para veedores, validación, resultados y reparto de escaños. Sin licencia declarada.
- [coopradar](https://github.com/anthonylopez-dev/coopradar) - Indicadores mensuales de riesgo de 242 cooperativas de ahorro y crédito con datos de la SEPS (2015-2026), comparación entre pares y estrés de solvencia. MIT.
- [corriente](https://github.com/DiegoFranciscoG/corriente) - Avisos de cortes de luz programados de las distribuidoras, convertidos en datos con mapa y CSV. Cobertura todavía parcial. MIT.
- [cpc-mini](https://github.com/DiegoFranciscoG/cpc-mini) - Clasificador de descripciones de compras públicas a códigos CPC, entrenado con datos OCDS del SERCOP y ejecutable en CPU. MIT.
- [cuidadatos](https://github.com/LuisReinoso/cuidadatos) - Revisa antes de publicar que un proyecto de datos cívicos no exponga datos personales: cédulas y RUC de personas naturales, nombres junto a RUC enmascarados, aviso de privacidad (LOPDP art. 12), rastreadores e historial de git. Acción de GitHub y lista de verificación. MIT.
- [Ecuador Abierto](https://github.com/davo20019/ecuadorabierto) - Web, API y servidor MCP con compras públicas del SERCOP, presupuesto del MEF y el catálogo de datosabiertos.gob.ec. MIT.
- [ecuador-procurement-networks](https://github.com/carluiredro/ecuador-procurement-networks) - Código y datos procesados de un artículo sobre riesgo de corrupción y oferta única en las redes de contratación pública subnacional (46.279 contratos, 2015-2021).
- [Evaluador de transparencia LOTAIP](https://github.com/Mousse-x/Proyecto-titulacion) - Evalúa la transparencia LOTAIP de universidades públicas según la Resolución 053-DPE-CGAJ-2024, con datos del Portal Nacional de Transparencia. Sin licencia declarada.
- [Kingfisher Collect](https://github.com/open-contracting/kingfisher-collect) - Descargador de datos OCDS de Open Contracting Partnership, con spiders para la API y la descarga masiva del SERCOP. Python, BSD-3.
- [LUPA](https://github.com/DiegoFranciscoG/lupa) - Observatorio de 2,25 millones de procesos del SERCOP (2015-2026): precio comparado por ítem, fichas de entidades y empresas, señales de riesgo y consola SQL en el navegador. MIT.
- [Observatorio de títulos públicos](https://github.com/jp1309/ecuador-deuda-dashboard) - Tablero diario de bonos del Estado, CETES y Notas del Tesoro con datos de las bolsas de valores de Quito y Guayaquil. Sin licencia declarada.
- [SECCIONAL](https://github.com/Posli/SECCIONAL) - Digitalización local de actas de escrutinio del CNE con OCR y lectura de dígitos manuscritos, validación por reglas y revisión humana. Sin licencia declarada.
- [Veedor](https://github.com/DweskZ/veedor) - Radar de riesgo sobre los datos OCDS del SERCOP con 10 indicadores basados en reglas, un expediente por proceso y agentes LLM que reúnen evidencia. Demo en veedor.ruraytech.com. MIT.

## Proyectos Open Source

### Facturación Electrónica / SRI

- [open-api-facturacion-sri](https://github.com/AngeloBarzolaVillamar/open-api-facturacion-sri) - API REST open source en NestJS para facturación electrónica Ecuador SRI. Facturas, NC, ND, retenciones, guías de remisión. Firma XAdES-BES, multi-tenant, BullMQ, Docker.
- [f-sri](https://github.com/XaviMontero/f-sri) - Sistema de facturación electrónica libre y open-source para Ecuador con integración completa al SRI. Genera PDFs, firma digital y API RESTful.
- [facturaec](https://github.com/pabloveintimilla/facturaec) - Librería PHP para manejar facturas electrónicas del Ecuador (SRI).
- [Open-SRI](https://github.com/nulldoomer/Open-SRI) - SDK open-source multi-lenguaje para facturación electrónica del SRI: generación XML, firma digital, envío y autorización.
- [SRI-Xades-Signer](https://github.com/Juanja1306/SRI-Xades-Signer) - Librería Python para generar firmas digitales XML (XAdES-BES) compatibles con el SRI.
- [SriYa](https://github.com/JJQuispillo/SriYa) - API open-source de facturación electrónica SRI en .NET, self-hosted (XML, firma digital, integración SRI).
- [sri-cli](https://github.com/luismanuu/sri-cli) - CLI + MCP server para facturación electrónica SRI Ecuador: emitir y validar facturas desde terminal o agentes de IA.
- [firma-sri](https://github.com/fiscalbase/firma-sri) - Firma y verifica comprobantes electrónicos del SRI con un certificado .p12 (XAdES-BES). TypeScript, Apache-2.0.
- [go_ec_sri_invoice_signer](https://github.com/nelsonmarro/go_ec_sri_invoice_signer) - Implementación en Go del firmador de facturas electrónicas (XAdES-BES) para Ecuador.
- [facturacionec](https://github.com/jonacastroeras/facturacionec) - Facturación open source para Ecuador.
- [odoo-ecuador](https://github.com/odoo-ecuador/odoo-ecuador) - Localización ecuatoriana para Odoo (ERP open source), con módulos de facturación, contabilidad y finanzas adaptados a Ecuador.
- [sri-mcp](https://github.com/smooth-coder/sri-mcp) - Servidor MCP para descargar documentos del SRI Ecuador.
- [mcp-sri](https://github.com/mcphub-ec/mcp-sri) - Servidor MCP para emisión directa de facturas electrónicas al SRI con firma XAdES-BES.
- [cobra-mcp](https://github.com/Motivandollc/cobra-mcp) - Servidor MCP de facturación electrónica del SRI. Emite facturas, notas de venta y retenciones.
- [SriInvoiceProcessing](https://github.com/Wason1797/SriInvoiceProcessing) - Herramienta Python para extraer datos relevantes de facturas del SRI.
- [tax-calculator](https://github.com/mario-m2/tax-calculator) - Plugin WordPress para cálculo de impuestos en Ecuador.
- [sribot](https://github.com/cesardlinx/sribot) - Bot web para hacer devolución de impuestos en el SRI Ecuador.
- [validator-ec](https://github.com/fiscalbase/validator-ec) - Valida cédulas, RUC y códigos postales ecuatorianos con las reglas que publica el SRI. TypeScript, sin dependencias, Apache-2.0.
- [ViaSRI](https://github.com/egorky/ViaSRI) - Integración ERPNext ↔ SRI Ecuador: automatización de facturación electrónica y cumplimiento tributario.
- [autotaxflow](https://github.com/alicelabs-llc/autotaxflow) - Motor automatizado de flujo tributario para Ecuador: integración SRI, generación de proformas, automatización de cumplimiento.
- [ecu_ir_model](https://github.com/kevinplc191924/ecu_ir_model) - Calculadora automatizada de Impuesto a la Renta (IR) para Ecuador, en Python.
- [odoo-ice-module](https://github.com/bistropay/odoo-ice-module) - Módulo Odoo para cálculo de ICE, reporte SRI Form 105 e integración EDI para cervecerías artesanales en Ecuador.
- [WHMCSEcuadorTAXIDValidator](https://github.com/linkeia/WHMCSEcuadorTAXIDValidator) - Módulo WHMCS para validación de cédulas y RUC ecuatorianos.
- [customs-bi-project](https://github.com/JCentt/customs-bi-project) - Solución de Business Intelligence para el Servicio Nacional de Aduana del Ecuador.

### Datos Abiertos, Gobierno y Transparencia

- [enighur-2025-analisis](https://github.com/LuisReinoso/enighur-2025-analisis) - Análisis reproducible de microdatos ENIGHUR 2024-2025 (INEC). Desmonta el mito del ingreso promedio: 65,8% de hogares gana menos que la media de $1.135, mediana real $838. Python, datos CC BY 4.0, sitio con gráficos.
- [EcuDataMCP](https://github.com/DweskZ/EcuDataMCP) - Servidor MCP para que IAs (Claude, ChatGPT, Gemini, Cursor) consulten datos abiertos de Ecuador. Unifica CKAN (1,581 datasets de 98+ instituciones), trámites de gob.ec y 18 categorías temáticas. 11 tools: búsqueda, preview de CSVs, consulta de trámites (RUC, pasaporte, cédula), sin API key. Docker, Python, MIT.
- [osint-api](https://github.com/daxrpm/osint-api) - API para investigar datos abiertos en Ecuador.
- [data-explorer-ecuador](https://github.com/odmoreno/data-explorer-ecuador) - Exploración de iniciativas de parlamento abierto en Ecuador usando tecnología.
- [ecuador-administrative-divisions](https://github.com/open-admin-data/ecuador-administrative-divisions) - Divisiones administrativas de Ecuador: 24 provincias, 221 cantones, 1042 parroquias — datos abiertos.
- [ecuadorian-legal-codes](https://github.com/alicelabs-llc/ecuadorian-legal-codes) - Legislación ecuatoriana en JSON legible por máquina: COIP, COGEP, CC, CT, CRE, CNJ (3,847+ artículos). Ideal para RAG legal, compliance, NLP y fine-tuning de LLMs. MIT.
- [Ojo al Gasto](https://luisreinoso.dev/ojo-al-gasto/) ([código](https://github.com/LuisReinoso/ojo-al-gasto)) - Control ciudadano de las compras públicas municipales: cruza datos del SERCOP y la LOTAIP, genera alertas con base legal y preguntas para las entidades. Python, MIT.
- [Ojo al Lote](https://luisreinoso.dev/ojo-al-lote/) ([código](https://github.com/LuisReinoso/ojo-al-lote)) - Antes de comprar un lote en Quito, compara el área anunciada con el catastro y el PUGS 2024 del Municipio: fraccionamiento, lote mínimo, zonas de riesgo y documentos que pedir. Sitio estático, sin datos personales. MIT.
- [rag-registro-oficial-ec](https://github.com/marcosbenjamin44/rag-registro-oficial-ec) - Preguntas en español sobre 1.162 ediciones del Registro Oficial con modelos locales, citas de fuente y abstención; incluye conjunto de evaluación. MIT.
- [vehicle-catalog-ec](https://github.com/CharlieCardenasToledo/vehicle-catalog-ec) - API estática y gratuita del catálogo de vehículos de Ecuador, con datos abiertos del SRI. MIT.
- [voto-territorial-ecuador](https://github.com/Michaeljo112/voto-territorial-ecuador) - Datos y código reproducible sobre territorio, condiciones socioeconómicas y voto a nivel parroquial (INEC 2022, CNE 2025). MIT.
- [ecuador-law](https://github.com/lexifina/ecuador-law) - Legislación ecuatoriana como historial git, con un commit por versión vigente tomada del Registro Oficial, con API y MCP. Aportes en CC0.
- [Montecristi.lean](https://github.com/dsanchezp18/montecristi-lean) - Formalización en Lean 4 de normas ecuatorianas (Constitución, Código del Trabajo, COOTAD, COIP, COGEP y más): cada artículo con su texto literal, una regla que calcula lo que dice y teoremas comprobados por Lean. MIT.
- [ecuador-law-caselaw](https://github.com/lexifina/ecuador-law-caselaw) - Sentencias de la Corte Constitucional del Ecuador como historial git, una por commit fechado el día de la decisión. Aportes en CC0.
- [ecuador-opendata-downloaders](https://github.com/Jangamarca89/ecuador-opendata-downloaders) - Descargadores en Python para INEC, SERCOP (OCDS), SNGR y datosabiertos.gob.ec, con descargas reanudables y verificación. MIT.
- [morlaco](https://github.com/NezuSas/morlaco) - Datos abiertos diarios de servicios públicos de Cuenca: recolección de basura, cortes de agua y luz, farmacias de turno y feed GTFS de buses. Código MIT.

### Gobierno Electrónico

Software público desarrollado por MINTEL y otras entidades del Estado ecuatoriano, alojado en [Minka](https://minka.gob.ec/), la forja de código abierto del gobierno.

- [CTI - cti-app](https://minka.gob.ec/mintel/ge/cti/cti-app) - Nueva versión del Sistema de Contratación de Tecnologías de la Información del Estado ecuatoriano (en desarrollo).
- [FirmaEC - firmadigital-api](https://minka.gob.ec/mintel/ge/firmaec/firmadigital-api) - Servicio que conecta el firmador standalone de FirmaEC con los sistemas requirentes.
- [FirmaEC - firmadigital-libreria](https://minka.gob.ec/mintel/ge/firmaec/firmadigital-libreria) - Librería core de firma digital: firma, verifica documentos y valida certificados emitidos por Entidades Certificadoras del Ecuador. GNU AGPL v3.
- [FirmaEC - firmadigital-servicio](https://minka.gob.ec/mintel/ge/firmaec/firmadigital-servicio) - Servicio que comunica FirmaEC con el sistema requirente para la firma digital de documentos.
- [gob.ec (gobec)](https://minka.gob.ec/mintel/ge/rutr/gobec) - Módulo Drupal base de la plataforma gob.ec: gestiona trámites, instituciones y regulaciones del Ecuador.
- [gobec_forms](https://minka.gob.ec/mintel/ge/rutr/gobec_forms) - Módulo de digitalización de formularios y trámites de la plataforma Gob.ec.
- [Quipux - quipux-app](https://minka.gob.ec/mintel/ge/quipux/quipux-app) - Sistema core de gestión documental usado por instituciones públicas ecuatorianas. GNU AGPL v3.

### MCP / AI Agents

- [mcp-contifico](https://github.com/mcphub-ec/mcp-contifico) - Servidor MCP para integrar agentes IA con el ERP Contífico. Gestión de inventario, clientes y facturación.
- [mcp-computrabajo](https://github.com/georgegiosue/mcp-computrabajo) - Servidor MCP para acceder a listados de empleo de Computrabajo en Latinoamérica (incluye Ecuador).
- [deley-ecuador-legal-plugin](https://github.com/admin-deley/deley-ecuador-legal-plugin) - Plugin para Claude Code con normativa, jurisprudencia y case briefs ecuatorianos.

### Comercio y Turismo

- [TunguMarket](https://github.com/kiramman-mp3/TunguMarket) - Plataforma unificada y multiplataforma de comercio electrónico y marketplace para Ecuador.
- [etvx](https://github.com/georod/etvx) - Explorador de viajes y turismo de Ecuador.
- [Ecuador-Travel-Journal](https://github.com/erickariasec/Ecuador-Travel-Journal) - App React + Vite con los mejores lugares para visitar en Ecuador.

### Educación

- [goscraper.edu.ec](https://github.com/Club-de-Software-EPN/goscraper.edu.ec) - CLI para extraer información de páginas web de instituciones de educación superior del Ecuador.
- [Dashboard-Higher-Education-Ecuador](https://github.com/RobertoZevallos/Dashboard-Higher-Education-Ecuador) - Dashboard con datos y recomendaciones para stakeholders universitarios en Ecuador.
- [educational-institutions-DB](https://github.com/BarbDMC/educational-institutions-DB) - Buscador de la oferta universitaria en Ecuador para estudiantes.
- [financial-education-ecuador](https://github.com/mairaramon/financial-education-ecuador) - Proyecto de investigación sobre la influencia de la educación financiera en Ecuador.

### Civic Tech y Seguridad

- [Pulso](https://github.com/StevSant/buildathon_openai) - PWA mobile-first de seguridad ciudadana para Ecuador: reporte de incidentes urbanos con IA (foto y audio), verificación automática.

### COVID-19 / Datos y Visualización

- [covid19-monitor](https://github.com/juanmnl/covid19-monitor) - Dataviz accesible y tracker de COVID-19 en Ecuador.
- [COVID19_EC](https://github.com/pablora19/COVID19_EC) - Datos oficiales en CSV de los reportes de COVID-19 en Ecuador.
- [Ecuador-Covid19](https://github.com/juanmnl/Ecuador-Covid19) - Listado de iniciativas y recursos tecnológicos para enfrentar la crisis del Covid-19 en Ecuador.
- [covid19EC](https://github.com/loreabad6/covid19EC) - Dataviz de datos Covid en Ecuador.
- [covid-ec](https://github.com/anthonymanotoa/covid-ec) - Análisis de datos de la evolución del Covid en Ecuador.
- [COVID19-Ecuador](https://github.com/capa2ooo/COVID19-Ecuador) - Data analysis de la evolución y propagación del coronavirus en Ecuador.
- [ec-covid19](https://github.com/byron7cueva/ec-covid19) - Monorepo con información oficial del COE Nacional Ecuador.

### Comunidad y Colecciones

- [floss-ecuador](https://github.com/pythonecuador/floss-ecuador) - Colección sobre Software Libre y Open Source del Ecuador.
- [made-in-ecuador](https://github.com/IonicaBizau/made-in-ecuador) - Lista de proyectos open source hechos en Ecuador, organizados por lenguaje.
- [pythonecuador/pythonecuador.github.io](https://github.com/pythonecuador/pythonecuador.github.io) - Sitio web de la comunidad de Python del Ecuador.

## Aprendizaje

*(sección por completar — PRs bienvenidos: bootcamps, cursos, universidades con programas de CS/software relevantes)*

## Licencia

[CC0](LICENSE) - Dominio público. Copia, adapta, usa como quieras.
