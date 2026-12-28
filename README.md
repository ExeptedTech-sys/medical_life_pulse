# Medical Life Pulse — publicación y lanzamiento

Sitio estático en español para https://medicallifepulse.lat/. No necesita npm, compilación, base de datos ni servidor de aplicaciones. Código HTML, CSS y JavaScript propios. El ZIP contiene todos los archivos en la raíz, incluidas las imágenes y archivos ocultos.

## Antes de publicar

- Confirmar atención 24/7, municipios y disponibilidad real de los seis servicios (especialmente terapia intensiva, neonatal y aéreo), permisos y documentación. La web describe los especializados como coordinación sujeta a valoración y disponibilidad, no como flota propia. No se afirma contar con acreditaciones no aportadas.
- La marca escrita es Medical Life Pulse; se utilizó el símbolo del logo enviado sin el texto «Pulser». Se usaron tres fotos reales y se excluyó la publicidad de Puebla y el número anterior. Se difuminaron identificadores visibles en las fotos principales.
- Teléfono nacional: 56 5753 4862; llamada internacional: +52 56 5753 4862; WhatsApp: https://wa.me/5215657534862 (formato mexicano indicado por la ayuda de WhatsApp y número aportado). Probar ambos desde un teléfono real y verificar que WhatsApp abra la cuenta correcta. No se hizo una llamada ni se envió un mensaje real.
- Aviso de privacidad y términos son borradores operativos. Completar la razón social/nombre legal, domicilio del responsable, canales y procedimientos ARCO, plazos, transferencias y demás requisitos aplicables con el responsable del negocio antes de activar la medición o publicar. Revisar requisitos sanitarios y publicitarios aplicables. No se añadieron datos legales ficticios.

## Repositorio y dominio

1. Extrae el ZIP. Sube el contenido de la raíz a un repositorio GitHub, rama main. Deben quedar `index.html`, `CNAME`, `robots.txt`, `sitemap.xml`, `.nojekyll` y `assets/` en la raíz. No subas el ZIP como único archivo. Conserva `.nojekyll`.
2. El sitio es compatible con GitHub Pages, pero sus términos restringen usar Pages gratis para operar negocios en línea o sitios dirigidos principalmente a facilitar transacciones comerciales. Para esta campaña de captación, se recomienda guardar el código en GitHub y desplegarlo en un alojamiento estático que permita uso comercial (p. ej. un plan comercial apropiado o tu hosting de pago). Si utilizas GitHub Pages, comprueba primero que tu uso cumple sus términos: https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits
3. En caso de usar Pages conforme a sus términos: verifica el dominio en tu cuenta GitHub (Settings > Pages > Add a domain, registro TXT que GitHub te indique). En el repositorio, Settings > Pages > Deploy from a branch > main / (root), y Custom domain: `medicallifepulse.lat`. El CNAME ya está incluido.
4. En el proveedor DNS, únicamente para GitHub Pages, usa estos registros A para @:

   | Tipo | Nombre | Valor |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | CNAME | www | TU-USUARIO.github.io |

   Reemplaza TU-USUARIO por tu usuario u organización de GitHub, no por el nombre del repositorio. Quita registros A/AAAA que entren en conflicto, sin tocar MX/TXT de correo. Si eliges otro alojamiento, usa los DNS que te proporcione ese alojamiento, no esta tabla. Activa Enforce HTTPS cuando esté disponible. Guía: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site
5. Comprueba que HTTPS funciona en dominio raíz y www, que redirige al dominio canónico y que todas las páginas devuelven 200. Prueba en iPhone Safari, Android Chrome, Mac Safari y PC Edge/Chrome. No iniciar Ads antes de comprobar HTTPS y contacto.

## SEO y Search Console

- 8 URLs indexables: inicio, 6 páginas de servicio y página de precio. Cada URL tiene título, descripción, encabezado H1 y canonical propios. JSON-LD Organization / WebSite / WebPage / Service / BreadcrumbList según página. Sin dirección, coordenadas, estrellas ni reseñas inventadas; no se afirma elegibilidad para resultados enriquecidos.
- Añade propiedad de dominio `medicallifepulse.lat` en https://search.google.com/search-console/ y verifica TXT DNS. Envía `https://medicallifepulse.lat/sitemap.xml`. Inspecciona el inicio y páginas de urgencias y traslados, solicita indexación.
- Si eres elegible, crea/verifica un Perfil de Empresa de Google con el nombre real, teléfono y área de servicio; oculta domicilio si no atiendes clientes allí. No publiques ubicaciones ficticias. Consigue reseñas auténticas y menciones legítimas.
- El SEO no garantiza primer lugar ni indexación el mismo día. No hay relleno de palabras clave ni páginas repetitivas por municipio. Consulta la guía: https://developers.google.com/search/docs/fundamentals/seo-starter-guide

## Google Ads: campaña de búsqueda inicial

Objetivo: solicitudes de ambulancia y cotizaciones. URL final del anuncio general: https://medicallifepulse.lat/ . Usa enlaces directos a las páginas de urgencias, traslados y precio para grupos relevantes. Habilita etiquetado automático. Evita Display y socios de búsqueda inicialmente si quieres controlar tráfico. Ubicación Estado de México, opción presencia (personas presentes o habitualmente presentes); idioma español; horarios en que se contestan llamadas. No usar audiencias de remarketing relacionadas con salud, Customer Match ni datos de pacientes. No prometer tiempos de llegada ni disponibilidad garantizada.

Estrategia solicitada: Maximizar clics, CPC máx. $70 MXN. Un total de $500 a un CPC medio de $70 equivale a ~7 clics; a $25, ~20 clics; a $15, ~33 clics. Son escenarios, no pronósticos ni precios de mercado. Considera empezar con un límite menor si el planificador de palabras clave y las subastas lo permiten, y ajustarlo a consultas y contactos. No confundir saldo de $500 con presupuesto diario de $500: el presupuesto medio diario puede gastar hasta el doble en algunos días. Si $500 es tope total, usa presupuesto total con fechas si está disponible para tu campaña, o controla saldo/gasto y pausa. No se ha creado ni activado ninguna campaña.

### Palabras clave iniciales (exacta y frase)
Grupo urgencias/privadas:
- [ambulancias privadas estado de mexico]
- [ambulancia privada edo mex]
- "ambulancias particulares estado de mexico"
- "ambulancia privada cerca de mi"
- "ambulancia de urgencias"
- "ambulancia rapida"

Grupo traslados:
- [traslado en ambulancia estado de mexico]
- "traslado de pacientes en ambulancia"
- "ambulancia particular para traslado"
- "traslado interhospitalario"
- "precio ambulancia privada"

Negativas iniciales (revisar términos de búsqueda; concordancia de frase donde convenga): empleo, vacantes, cursos, capacitación, juguete, dibujo, imágenes, venta de ambulancias, renta de vehículo sin servicio, ambulancia gratis. No añadir negativas genéricas que bloqueen consultas legítimas.

### Anuncio adaptable de búsqueda (propuestas)
Títulos (<=30 caracteres):
- Ambulancias Privadas Edomex
- Ambulancia Particular 24/7
- Llama al 56 5753 4862
- Traslados Médicos Edomex
- Cotiza por WhatsApp
- Ambulancias para Urgencias
- Medical Life Pulse
- Consulta Disponibilidad

Descripciones (<=90 caracteres):
- Ambulancias privadas en Edomex. Consulta disponibilidad por teléfono o WhatsApp.
- Coordina traslados médicos y urgencias. Solicita una cotización personalizada.
- Central de atención 24/7. Servicio sujeto a ubicación y disponibilidad de unidad.

Recursos: llamada con +525657534862, enlaces a Urgencias, Traslados, Precio, Eventos. Configura seguimiento de llamadas desde anuncios si Google lo ofrece para tu cuenta. Las políticas de Ads y verificación de anunciante dependen de la cuenta y del servicio; no se puede garantizar aprobación. https://support.google.com/adspolicy/answer/16701855?hl=es

## Activar medición (GTM)

La web utiliza el contenedor de Google Tag Manager proporcionado para esta empresa: `GTM-PPTPRPW4`, configurado en `assets/config.js`. La etiqueta se carga de forma asíncrona únicamente tras aceptar la medición. No insertes un segundo fragmento GTM en los HTML: el cargador existente ya lo incorpora en todas las páginas.

Crea en GTM dos activadores Evento personalizado, de coincidencia exacta: `mlp_call_click`, `mlp_whatsapp_click`. Cada evento lleva solo `contact_placement` (ubicación del botón, no datos del usuario). Crea las acciones de conversión de Google Ads para clic en teléfono y clic en WhatsApp y configura las etiquetas de conversión con sus IDs y labels reales; añade Conversion Linker y configura el consentimiento de acuerdo con tu implementación y requisitos legales. El código bloquea la carga hasta consentimiento de medición; ad_user_data y ad_personalization se mantienen denied. No agregues etiquetas de remarketing ni envíes URL con datos sensibles, mensajes, teléfonos del visitante o datos clínicos. Prueba con Preview/Tag Assistant antes de publicar el contenedor. Los eventos son clics, no llamadas contestadas ni cotizaciones concretadas. Mide contactos reales por separado y evita contar conversiones duplicadas. Si necesitas medir llamadas desde la web como llamadas efectivas, configura la opción específica de Google Ads cuando sea elegible. https://support.google.com/google-ads/answer/6331304

## Pruebas realizadas

- 11 HTML: un H1 por página, metadatos, JSON-LD parseable, enlaces y anclas internos, archivos existentes; 8 URLs en sitemap XML; formatos de contacto consistentes.
- Chromium, 320/390/768/1024/1440/1920 px: sin desbordamiento horizontal. Las 11 páginas se verificaron a 390 y 1440 px. Menú móvil, Escape, FAQ, consentimiento y dos eventos simulados: correctos, sin errores JavaScript detectados. Las pruebas se realizaron con recursos locales incorporados en memoria porque el entorno bloqueó la navegación HTTP/file. No es una prueba del servidor publicado.
- CSS responsive, imágenes WebP, srcset para la imagen principal, carga diferida de fotos secundarias, fuentes del sistema, animaciones breves y soporte de movimiento reducido; no hay bibliotecas pesadas. La puntuación Lighthouse/Core Web Vitals real depende del hosting, red y etiquetas. Safari/WebKit nativo no estaba disponible. Verificar en producción.
