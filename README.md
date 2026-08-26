# Sonrisas — Clínica Dental

Landing page de una sola página, en HTML estático. Su único objetivo es que el
visitante pida cita.

## Estructura

Un solo archivo, `index.html`, sin dependencias externas: nada de CDN, nada de
`npm install`, ninguna fuente descargada. Se abre con doble clic y funciona.

- **CSS**: variables de color en `:root`, con tema claro y oscuro completos.
- **Tipografía**: pilas de fuentes del sistema (serif de alto contraste para
  titulares, grotesca para texto).
- **Gráficos**: la curva de la arcada dental bajo el hero es SVG; las marcas de
  medición sobre ella se generan en JavaScript.

## Despliegue

Sitio estático sin proceso de build. En Vercel se importa el repositorio y se
deja el framework en «Other»; no hace falta ni comando de build ni directorio de
salida, porque `index.html` está en la raíz.

## Pendiente antes de un dominio real

Los datos de contacto son de ejemplo. Están marcados en el HTML con
`<!-- REEMPLAZAR -->`:

- Teléfono y número de WhatsApp (constante `WHATSAPP` en el script)
- Dirección, correo y horario
- Número de registro sanitario del pie
- Ciudad del hero

El formulario **no envía nada a ningún servidor**: al enviarlo muestra un
resumen y abre WhatsApp con la cita ya redactada. El punto de integración para
conectar un backend o un servicio tipo Formspree es la función
`enviarReserva()`.

Las páginas de Privacidad y Aviso legal aún no existen; ambos enlaces apuntan al
pie. Hacen falta de verdad por la casilla de consentimiento de datos.
