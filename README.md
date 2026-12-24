# Santo Rosario

App para rezar el Santo Rosario de la Virgen María, cuenta por cuenta.

- Elige sola los misterios del día (Gozosos, Dolorosos, Gloriosos o Luminosos).
- Cita bíblica y meditación de cada misterio que cambian cada día.
- Frase del día, intención personal y progreso guardado en el dispositivo.
- Dos modos en la pantalla de inicio: Rosario general y Nuestro Rosario, con una intención antes de cada misterio y un don del Espíritu Santo por día.
- Opcionales: Oración de Fátima, jaculatorias, Letanías y Oración a San Miguel Arcángel.

Para usarla, abre `index.html` en el navegador o publica el repositorio con GitHub Pages.

## Reflexiones nuevas cada semana

`reflexiones.json` guarda las reflexiones por fecha. La app lo descarga al abrir y, si no hay internet o no hay entrada para el día, usa las reflexiones que trae incorporadas. Una tarea programada agrega cada domingo las reflexiones de la semana siguiente, sin repetir ninguna anterior.

## Imágenes nuevas cada semana

`escenas.json` guarda los 20 dibujos animados de la semana: `{"semana":"AAAA-MM-DD","goz":[5],"lum":[5],"dol":[5],"glo":[5],"historial":[...]}`. Cada dibujo es el contenido interior de un SVG de 320×180. Si el archivo no existe o un dibujo no es válido, la app usa el que trae incorporado. La misma tarea de los domingos los renueva para los dos rosarios.
