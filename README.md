<p align="center">
  <img src="assets/icon.png" width="112" alt="Icono de SlipTrain">
</p>

<h1 align="center">SlipTrain</h1>

<p align="center"><strong>Duerme en el tren. SlipTrain te despierta antes de tu parada.</strong></p>

<p align="center">
  Android 8.0 o posterior · Metro, Cercanías y autobuses de Madrid · Versión 0.9.4, en prueba cerrada
</p>

---

SlipTrain es una app Android nativa que te avisa antes de llegar a tu parada en Metro, Cercanías o autobús en Madrid. Se pensó para quien se queda dormido en el transporte. Eliges el destino, guardas tus trayectos de cada día, y la app sigue el viaje con el GPS y los horarios. Te despierta a tiempo, también antes de cada transbordo.

> **Este repositorio es el escaparate público del proyecto.** El código fuente es privado. Aquí se presentan la app, sus funciones y su autoría.

## Capturas

| Inicio | Rutas a pie | Ruta paso a paso |
|:---:|:---:|:---:|
| <img src="screenshots/1-home.png" width="250" alt="Inicio con la próxima salida y Viaje ahora"> | <img src="screenshots/2-walk.png" width="250" alt="Rutas a Sol, la recomendada empieza andando hasta Metro"> | <img src="screenshots/3-route.png" width="250" alt="Ruta con cada tramo, dónde suena el aviso y dónde bajar"> |
| **Alarmas** | **Tarjeta de transporte** | **Ajustes** |
| <img src="screenshots/4-alarms.png" width="250" alt="Lista de alarmas recurrentes con el botón Nueva alarma"> | <img src="screenshots/5-card.png" width="250" alt="Abono leído por NFC con los días que quedan"> | <img src="screenshots/6-settings.png" width="250" alt="Ajustes de avisos, sonido y privacidad"> |

<sub>Capturas del emulador con datos de prueba.</sub>

## Qué hace

- **Viaje ahora.** Solo eliges el destino; el GPS detecta desde dónde sales. Propone rutas desde la parada más cercana y también **andando** hasta la estación de Metro o Cercanías más próxima, con el paseo incluido en el tiempo.
- **Aviso antes de tu parada.** Por defecto suena una parada antes, o unos minutos antes en los tramos largos. En los transbordos también avisa, para que no te pases el cambio. En el autobús te recuerda pulsar el timbre a tiempo.
- **Alarmas recurrentes.** Guardas tu ida y vuelta con sus días, y SlipTrain empieza a seguir el viaje solo, sin tocar nada. Cada alarma tiene su tono, volumen, vibración y recordatorio de salida.
- **Metro, Cercanías y autobuses en un solo buscador.** Incluye los autobuses de la EMT (búhos incluidos) y los interurbanos del Consorcio. Cada línea aparece con su color oficial.
- **Horarios en tiempo real de Cercanías.** Cuando Renfe publica retrasos o cancelaciones, las rutas y el aviso los tienen en cuenta.
- **Tarjeta Transporte Público por NFC.** Acerca la tarjeta al móvil para ver el abono cargado, los días que le quedan y la zona. Te avisa en la última semana antes de que caduque.
- **Pensada para funcionar con la pantalla apagada.** Si el aviso no puede funcionar (notificaciones, ubicación precisa, alarmas exactas), la app lo dice y te lleva paso a paso al ajuste.

## Cómo está hecha

- Java nativo para Android, con la interfaz construida en código a partir de un prototipo propio en Figma.
- Planificador de rutas propio sobre la red de Metro, Cercanías y autobuses, construida con los datos abiertos GTFS de los operadores.
- Tiempo real de Cercanías con GTFS-RT de Renfe.
- Seguimiento del viaje combinando GPS y tiempos estimados, para funcionar también bajo tierra.
- Sin servidor propio, sin cuentas y sin base de datos: todo se calcula y se guarda en el móvil.
- Más de 170 pruebas automáticas.

## Privacidad

No hay cuentas, publicidad ni analítica. Tu ubicación se procesa solo en el móvil y nunca se envía a ningún servidor. Las consultas de horarios a los operadores no incluyen tus coordenadas.

La tarjeta de transporte se lee con el servicio de lectura del Consorcio Regional de Transportes de Madrid, como hace su app oficial. Para ello se envían el número de la tarjeta y sus respuestas cifradas.

Política de privacidad completa: [yori-martinez.github.io/SlipTrain-showcase/privacidad](https://yori-martinez.github.io/SlipTrain-showcase/privacidad/).

## Datos y agradecimientos

- Renfe Operadora: horarios de Cercanías y tiempo real, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Datos transformados; Renfe no respalda esta app.
- Consorcio Regional de Transportes de Madrid: GTFS de Metro y de autobuses interurbanos, según su [licencia de uso](https://www.crtm.es/licencia-de-uso). [Powered by CRTM](https://www.crtm.es/).
- EMT Madrid: [GTFS de EMT Madrid](https://datos.emtmadrid.es/dataset/gtfs-de-emtmadrid).
- La lectura de la tarjeta se basa en la investigación de [luu176](https://github.com/luu176) publicada en [luu176/CRTM](https://github.com/luu176/CRTM) (MIT). SlipTrain es una implementación propia y no copia su código.
- La estructura de la respuesta del abono se tomó de la descripción publicada por [xBaank](https://github.com/xBaank) en [MadridTransporte](https://github.com/xBaank/MadridTransporte-front), sin copiar su código.

SlipTrain es un proyecto independiente. No está afiliado al Consorcio Regional de Transportes de Madrid, a Metro de Madrid, a Renfe ni a la EMT, ni cuenta con su respaldo. Los nombres de líneas y sus colores se usan solo para identificar el servicio.

## Autoría y licencia

© 2026 Zahir Yori Martinez Carrasco. Todos los derechos reservados.

SlipTrain, su nombre, su icono, su diseño, sus textos y estas capturas son obra del autor. Este repositorio no concede ninguna licencia de uso, copia ni distribución; detalles en [LICENSE](LICENSE). El código fuente no es público.

Para contactar con el autor, usa su perfil de GitHub: [Yori-Martinez](https://github.com/Yori-Martinez).
