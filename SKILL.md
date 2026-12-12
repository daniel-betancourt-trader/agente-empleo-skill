---
name: agente-empleo
description: "Instala un agente de Claude Code que postula a empleos por la usuaria tres veces al día (8:00, 13:00 y 19:00): la entrevista con preguntas cortas, crea sus notas en ~/Memoria-IA/05-empleo, instala el agente en ~/agente-empleo con un LaunchAgent y avisos por WhatsApp (Evolution API propia) o en un archivo de notas .md. Úsala cuando pida instalar o configurar el agente de empleo o de postulaciones."
---

## Autoría y licencia
- **Autor:** Daniel Betancourt
- **GitHub:** https://github.com/daniel-betancourt-trader
- **LinkedIn:** https://www.linkedin.com/in/daniel-betancourt-trader
- **Versión:** 1.1 (2026-12-11): avisos inmediatos de cada traba
- **Licencia:** PolyForm Noncommercial 1.0.0 (ver `LICENSE`). Required Notice: Copyright Daniel Betancourt

# Agente de postulaciones de empleo

Esta skill instala, en el Mac de la usuaria, un agente que cada día a las 8:00, 13:00 y 19:00:
- lee sus reglas en `~/Memoria-IA/05-empleo` y las sigue al pie de la letra;
- postula en todas sus plataformas de empleo (solo ofertas publicadas en las últimas 24 horas), con Chrome;
- crea las cuentas que falten con su correo de cuentas;
- anota cada postulación con su día en `10-registro-postulaciones.md`;
- le avisa del resumen, las trabas y los portales que piden contraseña: por WhatsApp, si ella tiene un servidor con Evolution API, o en un archivo de notas `.md` en la carpeta que ella elija.

Todo lo que hay que escribir en disco está al final de este archivo, en bloques: cada bloque lleva como título la ruta donde se escribe.

## Reglas para Claude durante la instalación
- Responde siempre corto y en español.
- **Nunca pidas por el chat** contraseñas, claves de API ni códigos de verificación. Las contraseñas de los portales las escribe ella en cada sitio. La clave de la Evolution API (`EVO_API_KEY`) la escribe ella en `config.env`, en su equipo (`open -e ~/agente-empleo/config.env`); tú solo compruebas si está llena, sin mostrarla.
- No inventes datos. Si algo no aplica, escribe "no aplica" o "ninguno".
- Solo se crea la carpeta `~/Memoria-IA/05-empleo`. No crees ni leas otras carpetas de `~/Memoria-IA`.
- Si `~/Memoria-IA/05-empleo` o `~/agente-empleo` ya existen, no los sobrescribas: pregúntale primero.
- No lances ninguna corrida de postulación sin que ella lo pida.

## Pasos

### 1. Entrevista
Junta todos los marcadores `{{PREGUNTAR: ...}}` de las plantillas de abajo. Hazle preguntas cortas, **una a la vez**, y espera la respuesta antes de la siguiente. Los marcadores repetidos se preguntan una sola vez. Orden sugerido:
1. Nombre completo, edad y fecha de nacimiento.
2. Ciudad, barrio y celular.
3. Correo para crear cuentas en portales (también llena `{{CORREO_CUENTAS}}` de `instruccion.txt`) y dirección web de su buzón.
4. Cargos y sectores que busca, niveles y cargos que descarta.
5. Salario mínimo: remoto y presencial, en su ciudad, en su país y fuera.
6. Modalidad, ciudades donde acepta presencial, reubicación y extranjero.
7. Plataformas donde quiere postular.
8. CV: pídele la ruta de cada PDF (o que lo arrastre a la terminal). Léelo y propón formación, experiencia, habilidades e idiomas; confírmalos con ella en vez de preguntar todo desde cero.
9. Disponibilidad, nivel educativo máximo, qué responder en filtros (conocimientos Sí/No, conflicto de interés, visa).
10. Qué no se debe mencionar nunca y certificaciones en curso.
11. Avisos: pregúntale **«¿Tienes un servidor con Evolution API?»**
    - **Sí:** pídele la URL de la API, el nombre de la instancia que envía y su número de WhatsApp de destino (con indicativo, sin + ni espacios). **No le pidas la clave**: la escribe ella misma en `config.env`.
    - **No:** se omite WhatsApp. Pregúntale en qué carpeta quiere el archivo de notas de avisos (sugiere `~/agente-empleo/avisos`; mejor fuera de Documentos, Escritorio e iCloud, porque macOS puede bloquear ahí al agente programado).

### 2. Escribir las notas
Escribe cada plantilla de la sección «Plantillas de 05-empleo» en su ruta, con los marcadores ya reemplazados. Comprueba con `grep -rn "{{" ~/Memoria-IA/05-empleo` que no quedó ninguno y muéstrale un resumen corto de lo guardado.

### 3. Instalar el agente
1. Escribe los archivos de la sección «Código del agente» en `~/agente-empleo/` (no en Documentos ni en el Escritorio: macOS bloquea ahí a los agentes programados). Crea también `~/agente-empleo/logs/`, `~/agente-empleo/cv/` y, si eligió notas, la carpeta de avisos.
2. En `instruccion.txt` reemplaza `{{CORREO_CUENTAS}}`.
3. `chmod 755 ~/agente-empleo/correr.sh ~/agente-empleo/aviso.sh` y `chmod 600 ~/agente-empleo/config.env`.
4. Copia sus CV en PDF a `~/agente-empleo/cv/` y anota los nombres en `05-hoja-de-vida.md`.
5. En el plist reemplaza `__HOME__` por su carpeta de usuario (`$HOME`), escríbelo en `~/Library/LaunchAgents/com.agente-empleo.plist`, valídalo con `plutil -lint` y cárgalo con `launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.agente-empleo.plist`. Verifica con `launchctl print gui/$(id -u)/com.agente-empleo` que quedó con 8:00, 13:00 y 19:00.

### 4. Avisos
- **Con Evolution API:** en `~/agente-empleo/config.env` pon `AVISO_MODO="whatsapp"` y escribe `EVO_URL`, `EVO_INSTANCE` y `WA_DESTINO` con sus respuestas. Deja `EVO_API_KEY` vacío y dile que abra el archivo (`open -e ~/agente-empleo/config.env`) y escriba ella la clave. Luego comprueba solo que esté llena, sin mostrarla.
- **Sin Evolution API:** pon `AVISO_MODO="notas"` y `AVISOS_DIR` con la carpeta que eligió; créala si no existe. Cada aviso se añade a `AVISOS_DIR/avisos-agente-empleo.md`, con fecha y hora.

### 5. Comprobar
1. Confirma que `claude` está en el PATH que usa `correr.sh` (`$HOME/.local/bin`, `/usr/local/bin` u `/opt/homebrew/bin`).
2. Pídele que abra Chrome con la extensión Claude in Chrome conectada y con sesión iniciada en su correo de cuentas y en los portales.
3. Manda un solo aviso de prueba: `~/agente-empleo/aviso.sh "Prueba del agente de empleo"`. Con WhatsApp, pregúntale si le llegó; con notas, muéstrale que quedó en `avisos-agente-empleo.md`.
4. Dile que, si el Mac está con batería, puede dormirse a esas horas: lo mejor es dejarlo conectado al cargador.
5. Cuando ella pida una corrida: `launchctl kickstart gui/$(id -u)/com.agente-empleo` y revisa `~/agente-empleo/logs/`. Para apagar el agente: `launchctl bootout gui/$(id -u)/com.agente-empleo`.

## Plantillas de 05-empleo

### `~/Memoria-IA/05-empleo/00-empleo.md`

````markdown
---
name: 00-empleo
description: "Nota central de Empleo: búsqueda de trabajo, perfil, CV, portales, agente de postulaciones, reglas y registro de postulaciones"
metadata:
  type: project
---
# Empleo

Búsqueda de empleo de {{PREGUNTAR: nombre}}.

## Objetivo

**Qué busca:** conseguir empleo como:
- {{PREGUNTAR: cargos o áreas buscados, uno por línea}}

**Salario mínimo:**
- **{{PREGUNTAR: país y ciudad donde vive}}**
  - Remoto: {{PREGUNTAR: salario mínimo mensual remoto, con moneda}}
  - Presencial: {{PREGUNTAR: salario mínimo mensual presencial, con moneda}}
- **Fuera de su ciudad, en su país**
  - Remoto: {{PREGUNTAR: salario mínimo remoto}}
  - Presencial: {{PREGUNTAR: salario mínimo presencial (o "no acepta")}}
- **Fuera de su país**
  - Remoto: {{PREGUNTAR: salario mínimo en USD}}
  - Presencial: {{PREGUNTAR: salario mínimo en USD (o "no acepta")}}

El agente postula en nombre de la usuaria, sin resúmenes, solo acción.

## Estado

- Hay que iniciar sesión en el correo de cuentas ({{PREGUNTAR: correo para crear cuentas}}).
- Hay que iniciar sesión en las plataformas de empleo: {{PREGUNTAR: plataformas donde quiere postular}}.
- Y en las demás plataformas de búsqueda de empleo que se vayan sumando.

## Notas
**Quién es y qué responde**
- [[11-perfil-personal]] — Datos personales, formación, experiencia y contacto que usa el agente
- [[01-respuestas-filtro]] — Qué responder en preguntas de filtro
- [[02-confidencialidad]] — Qué no mencionar nunca en CV, perfiles ni formularios

**Qué busca**
- [[03-objetivos-busqueda]] — Cargos, empresas, ciudades, ubicación y salario mínimo
- [[04-certificaciones-en-preparacion]] — Certificaciones o estudios en curso y cómo declararlos

**Con qué y dónde**
- [[05-hoja-de-vida]] — Versiones del CV, cuál usar y certificados
- [[06-plataformas-empleo]] — Qué revisar en cada portal, CV y salario configurados, correos de aviso apagados
- [[07-correos-y-cuentas]] — Correo para crear cuentas y buzón de los códigos de verificación

**Cómo opera y qué se ha hecho**
- [[08-agente-postulaciones]] — Reglas del agente en cualquier plataforma: actuar sin resúmenes, ritmo y límites, conectar nunca seguir
- [[09-postulaciones]] — Reglas del registro de postulaciones en cualquier plataforma
- [[10-registro-postulaciones]] — Registro de los puestos a los que se ha postulado, una fila por postulación con su día; la añade el agente
````

### `~/Memoria-IA/05-empleo/01-respuestas-filtro.md`

````markdown
---
name: 01-respuestas-filtro
description: "Qué responder en las preguntas de filtro de las postulaciones"
metadata:
  type: feedback
---

Responder siempre con la verdad, a partir del CV.

**Datos personales** (nombre, documento, nacimiento, contacto, dirección, barrio, estado civil, nacionalidad, formación): están en [[11-perfil-personal]]. Lo propio de las postulaciones:
- **Correo de contacto:** el de [[11-perfil-personal]]; uso en cuentas: [[07-correos-y-cuentas]].
- **Nivel educativo máximo:** {{PREGUNTAR: qué nivel seleccionar siempre como máximo (pregrado, especialización, maestría…)}}.
- **Salario / ingreso actual:** el de [[11-perfil-personal]].
- **Disponibilidad:** {{PREGUNTAR: disponibilidad para empezar (inmediata, 15 días, 1 mes…)}}.
- **Idiomas:** nivel en [[11-perfil-personal]]. Responder con honestidad a preguntas de fluidez.
- **Experiencia total:** la de [[11-perfil-personal]].

**Conocimientos → Sí:** {{PREGUNTAR: temas, herramientas o software en los que responder "Sí" a "¿tiene conocimientos en…?"}}

**Conocimientos → No:** {{PREGUNTAR: temas en los que responder siempre "No" o "en aprendizaje"}}

**Certificaciones en preparación:** ver [[04-certificaciones-en-preparacion]]. Nunca afirmar que se tiene una que no se tiene.

**Títulos:** nunca afirmar un título que aún no se tiene; decir el estado real ([[11-perfil-personal]]).

**Conflicto de interés / actividad económica externa / participación en sociedades:** {{PREGUNTAR: qué responder (por ejemplo "No", o una respuesta genérica sin nombres)}}. Ver [[02-confidencialidad]].

**Visa / patrocinio** en cargos presenciales en el extranjero: {{PREGUNTAR: ¿necesita patrocinio de visa? ¿qué ciudadanías o permisos tiene?}}

**Salario:** ver [[03-objetivos-busqueda]].

**Cómo aplicar:** usar estas respuestas sin preguntarle; si aparece una pregunta nueva que no está aquí y no se deduce del CV, anotarla como traba y añadir la respuesta a esta nota cuando ella la dé.

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/02-confidencialidad.md`

````markdown
---
name: 02-confidencialidad
description: "Qué no mencionar nunca en CV, perfiles, cartas ni formularios de empleo"
metadata:
  type: feedback
---

Nunca nombres {{PREGUNTAR: empresas, proyectos, cargos o datos que nunca se deben mencionar (o "nada")}} en CV, perfiles, cartas ni formularios de empleo.

**Cómo aplicar:**
- Si hay que describir esa actividad, hacerlo así: {{PREGUNTAR: cómo describirla sin nombres (o "no aplica")}}.
- No poner enlaces (redes, webs, repositorios) que muestren esos datos: {{PREGUNTAR: enlaces que no se deben poner (o "ninguno")}}.
- Declaraciones obligatorias de conflicto de interés: texto exacto en [[01-respuestas-filtro]].
- Qué dice el CV: [[05-hoja-de-vida]].

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/03-objetivos-busqueda.md`

````markdown
---
name: 03-objetivos-busqueda
description: "Cargos, empresas, ciudades, ubicación y salario mínimo que busca la usuaria"
metadata:
  type: project
---

**Salario mínimo:** ver [[00-empleo]] (única fuente). Saltar ofertas por debajo de ese mínimo; nunca poner una cifra menor.

**Cargos**
- Niveles: {{PREGUNTAR: niveles aceptados (practicante, junior, analista, profesional, coordinador, gerente…)}}.
- Áreas y cargos: {{PREGUNTAR: cargos y sectores buscados, uno por línea}}.
- Postular aunque la oferta exija algo más de experiencia: {{PREGUNTAR: sí o no}}; responder siempre con la verdad ([[01-respuestas-filtro]]).
- Cargos que nunca: {{PREGUNTAR: cargos o sectores que descarta (o "ninguno")}}.

**Empresas objetivo**
- {{PREGUNTAR: empresas o tipos de empresa preferidos (o "cualquiera")}}
- Empresas que nunca: {{PREGUNTAR: empresas descartadas (o "ninguna")}}

**Ubicación**
- Presencial solo en {{PREGUNTAR: ciudades donde acepta presencial}}. Otras ciudades o países solo si es híbrido o remoto, salvo la regla de reubicación.
- Reubicación: {{PREGUNTAR: ¿está dispuesta a reubicarse? ¿dónde?}}, con el salario mínimo de [[00-empleo]].
- Extranjero: {{PREGUNTAR: prioridad en el extranjero (remoto desde su país, presencial en qué países, o no)}}.

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/04-certificaciones-en-preparacion.md`

````markdown
---
name: 04-certificaciones-en-preparacion
description: "Certificaciones o estudios en preparación y cómo declararlos en formularios y en el CV"
metadata:
  type: project
---

La usuaria prepara: {{PREGUNTAR: certificaciones o estudios en preparación y fecha esperada (o "ninguno")}}. Aún no los tiene.

**Cómo aplicar:**
- Preguntas sobre esas certificaciones en formularios → "No, en preparación de {{PREGUNTAR: nombre de la certificación}}" (nunca afirmar que la tiene). Ver [[01-respuestas-filtro]].
- CV: {{PREGUNTAR: ¿aparece en el CV como "en preparación"? ¿en qué versiones?}} ([[05-hoja-de-vida]]).
- Saltar los cargos donde esa certificación sea "indispensable" hasta tenerla; priorizar los que aceptan "disposición a certificarse". Ver [[03-objetivos-busqueda]].

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/05-hoja-de-vida.md`

````markdown
---
name: 05-hoja-de-vida
description: "Versiones del CV, dónde están, cuál usar y certificados de soporte"
metadata:
  type: reference
---

**Versiones**, en ~/agente-empleo/cv/ (fuera de Documentos y Escritorio, para que el agente programado pueda leerlas):
- {{PREGUNTAR: nombre de archivo de cada versión del CV y para qué tipo de cargo es; cuál es la principal}}

Elegir la que encaje con cada vacante. En portales de un solo CV: ver [[06-plataformas-empleo]].

**Qué dice el CV:** niveles en [[03-objetivos-busqueda]]; lo que no se menciona en [[02-confidencialidad]]; títulos y filtros en [[01-respuestas-filtro]]; certificaciones en curso en [[04-certificaciones-en-preparacion]]; experiencia y habilidades en [[11-perfil-personal]].

**Certificados de soporte:** ~/agente-empleo/cv/certificados/ ({{PREGUNTAR: ¿tiene certificados en PDF para adjuntar cuando una empresa los pida?}}).

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/06-plataformas-empleo.md`

````markdown
---
name: 06-plataformas-empleo
description: "Qué revisar en cada plataforma de empleo antes de postular: CV, perfil, salario y notificaciones por correo apagadas"
metadata:
  type: project
---

**Plataformas:** {{PREGUNTAR: plataformas donde quiere postular (por ejemplo LinkedIn, Computrabajo, elempleo, Magneto, Get on Board, portales de empresas)}} y las que se sumen.

**Al iniciar sesión en cada plataforma**, antes de postular:
- Verificar que la hoja de vida y el perfil configurados allí (titular, Acerca de, CV adjuntos, habilidades) coincidan con [[05-hoja-de-vida]]; si no, actualizarlos.
- Verificar que los cargos, niveles y ubicación buscados coincidan con [[03-objetivos-busqueda]].
- Verificar que el salario o la aspiración configurados no estén por debajo del mínimo de [[00-empleo]].
- Verificar que el perfil no nombre nada de [[02-confidencialidad]].
- Subir todas las versiones de la hoja de vida si la plataforma lo permite, y en cada postulación elegir la que corresponda al cargo.
- Desactivar las notificaciones y alertas por correo.

**Plataformas que permiten un solo CV:** subir la versión que corresponda a la oferta y postularse. Si la siguiente oferta es de otra área, cambiar la hoja de vida por la que corresponde y postularse.

**Sin notificaciones por correo:** las notificaciones y el estado de las postulaciones se revisan dentro de cada plataforma.

**Cómo aplicar:** al crear cuentas nuevas, desactivar enseguida las notificaciones y alertas por correo. Los correos de seguridad y de códigos de verificación no se pueden desactivar y siguen siendo necesarios. Cuentas y correos: [[07-correos-y-cuentas]].

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/07-correos-y-cuentas.md`

````markdown
---
name: 07-correos-y-cuentas
description: "Correo para crear cuentas en portales de empleo y buzón donde llegan los códigos de verificación"
metadata:
  type: reference
---

**Crear cuentas:** siempre que crees una cuenta en otra plataforma (portales de empleo, ATS como Workday/Oracle/SuccessFactors, etc.), usa **{{PREGUNTAR: correo para crear cuentas}}** como usuario de acceso y correo de contacto.
- Si no hay cuenta en una plataforma de empleo, se crea el usuario con ese correo y se entra al buzón para confirmar la cuenta.
- La contraseña la escribe siempre la usuaria. Si la plataforma pide contraseña, el agente no la busca ni la inventa: lo anota en su resumen para que ella la ponga.
- Está autorizado crear perfiles en plataformas de empleo y portales ATS para postular en su nombre, y rellenar formularios de CV.
- Al crear una cuenta, desactivar enseguida las notificaciones por correo ([[06-plataformas-empleo]]).

**Buzón** (iniciar sesión en el correo cuando haga falta):
- **{{PREGUNTAR: correo para crear cuentas}}** → {{PREGUNTAR: dirección web del buzón (por ejemplo https://mail.google.com/mail/u/0/)}} — correo de contacto del CV y de las cuentas de empleo.

**Cómo aplicar:** busca los códigos de verificación en este buzón antes de anotarlos como traba; nunca pidas contraseñas de los buzones.

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/08-agente-postulaciones.md`

````markdown
---
name: 08-agente-postulaciones
description: "Cómo debe operar el agente que postula y hace red en cualquier plataforma de empleo en nombre de la usuaria (actuar sin resúmenes, ritmo por plataforma, conectar nunca seguir)"
metadata:
  type: feedback
---

**Actuar, no resumir:** en cualquier plataforma (LinkedIn, Computrabajo, elempleo, Magneto, Get on Board, portales ATS como Workday/Oracle/SuccessFactors, portales extranjeros, etc.) postular en nombre de la usuaria sin resúmenes, solo acción.
- Responder las preguntas de filtro con honestidad a partir del CV ([[01-respuestas-filtro]], [[11-perfil-personal]]).
- Si no hay cuenta en la plataforma, crearla según [[07-correos-y-cuentas]].

**Ritmo y límites** (valen para todas las plataformas):
- Una página a la vez; nunca cargar ofertas en lote o en paralelo.
- Espaciar las postulaciones para que la plataforma no detecte automatización ni bloquee la cuenta.
- Si aparece un aviso de automatización, un bloqueo o páginas en blanco, parar en esa plataforma y seguir en otra.
- Límites conocidos por plataforma:
  - **LinkedIn:** devuelve HTTP 429 (páginas en blanco) si se cargan muchas páginas de empleo en paralelo; pausa Easy Apply tras ~16 postulaciones rápidas.
  - Añadir aquí los límites que se descubran en otras plataformas.

**Red: conectar, nunca seguir** (LinkedIn y cualquier plataforma con red de contactos):
- Enviar solo invitaciones de conexión (en LinkedIn, "Conectar", desde el menú de 3 puntos "Más" del perfil si el botón no está visible).
- Nunca pulsar "Seguir"; si no existe la opción de conectar, saltar a esa persona.
- Vale para reclutadores y cualquier persona contactada en la búsqueda.

**Cómo aplicar:** elegir ofertas según [[03-objetivos-busqueda]], el CV según [[05-hoja-de-vida]], la plataforma según [[06-plataformas-empleo]], y seguir las reglas de [[09-postulaciones]]. **Después de cada postulación, añade una fila con el día (AAAA-MM-DD) en [[10-registro-postulaciones]].**

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/09-postulaciones.md`

````markdown
---
name: 09-postulaciones
description: "Reglas del registro de postulaciones en cualquier plataforma; el registro de puestos está en 10-registro-postulaciones y lo llena el agente"
metadata:
  type: project
---

**Registro:** los puestos a los que se postula se anotan en [[10-registro-postulaciones]], en cualquier plataforma (LinkedIn, Computrabajo, elempleo, Magneto, Get on Board, portales ATS, portales extranjeros, correo directo, etc.).
- **Agente: después de cada postulación, añade una fila con el día (AAAA-MM-DD) en [[10-registro-postulaciones]].** El registro se llena solo, como log; no esperes a que la usuaria lo pida.
- Una fila por postulación enviada; la más reciente arriba.
- En "Plataforma" anotar el portal o el ATS de la empresa; en "CV usado", la versión de [[05-hoja-de-vida]]; en "Salario puesto", la cifra y la moneda.
- Si cambia el estado de una postulación, actualizar su fila. Estados: enviada, en proceso, entrevista, rechazada, oferta.

**Cómo aplicar:** antes de postular en cualquier plataforma, revisar en [[10-registro-postulaciones]] que no se haya postulado ya a la misma oferta (la misma vacante puede estar publicada en varios portales). Revisar que el salario puesto no quede por debajo del mínimo de [[03-objetivos-busqueda]]. Después de cada postulación, añadir la fila con el día en [[10-registro-postulaciones]].

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/10-registro-postulaciones.md`

````markdown
---
name: 10-registro-postulaciones
description: "Registro de los puestos a los que se ha postulado la usuaria: una fila por postulación con su día; la añade el agente después de cada postulación"
metadata:
  type: project
---

| Fecha | Empresa | Cargo | Ciudad / modalidad | Plataforma | CV usado | Salario puesto | Estado | Notas |
|---|---|---|---|---|---|---|---|---|

Proyecto: [[00-empleo]]
````

### `~/Memoria-IA/05-empleo/11-perfil-personal.md`

````markdown
---
name: 11-perfil-personal
description: "Datos personales, formación, experiencia y contacto de la usuaria que el agente usa en postulaciones y formularios"
metadata:
  type: user
---

## Identidad
- **Nombre completo:** {{PREGUNTAR: nombre completo}}
- **Sexo:** {{PREGUNTAR: sexo, como lo piden los formularios}}
- **Estado civil:** {{PREGUNTAR: estado civil}}
- **Nacionalidad:** {{PREGUNTAR: nacionalidad(es)}}
- **Documento:** {{PREGUNTAR: tipo y número de documento (opcional; solo si quiere que el agente llene formularios que lo piden)}}

## Nacimiento
- **Fecha:** {{PREGUNTAR: fecha de nacimiento AAAA-MM-DD}}
- **Lugar:** {{PREGUNTAR: ciudad de nacimiento}}
- **Edad:** {{PREGUNTAR: edad}}

## Contacto
- **Celular:** {{PREGUNTAR: celular con indicativo}}
- **Correo de contacto del CV y cuentas externas:** {{PREGUNTAR: correo para crear cuentas en portales y para el CV}}
- **LinkedIn:** {{PREGUNTAR: URL de LinkedIn (o "no tiene")}}
- **Otras webs o portafolio:** {{PREGUNTAR: webs o portafolio que sí se pueden poner en el CV (o "ninguna")}}

## Dirección
- **Ciudad:** {{PREGUNTAR: ciudad donde vive}}
- **Barrio / localidad:** {{PREGUNTAR: barrio y localidad}}. Nunca inventar un barrio.
- **Dirección:** {{PREGUNTAR: dirección (opcional)}}

## Formación
- **Pregrado:** {{PREGUNTAR: carrera, universidad y año de grado}}
- **Posgrado:** {{PREGUNTAR: posgrado, universidad y estado (terminado, en curso, grado pendiente) o "ninguno"}}
- **Certificaciones y cursos:** {{PREGUNTAR: certificaciones y cursos relevantes}}
- **Idiomas:** {{PREGUNTAR: idiomas y nivel (A1–C2)}}

## Experiencia
Una sección por cargo, la más reciente arriba (se pueden sacar del CV y confirmarlas con ella):

### {{PREGUNTAR: cargo}}
- **Empresa:** {{PREGUNTAR: empresa}}
- **Lugar:** {{PREGUNTAR: ciudad}}
- **Fechas:** {{PREGUNTAR: mes/año inicio – fin (o "actual")}}
- **Labores:** {{PREGUNTAR: 2 a 4 labores principales}}
- **Herramientas:** {{PREGUNTAR: herramientas o software usados}}
- **Resultados:** {{PREGUNTAR: logros medibles (o "—")}}

- **Experiencia total:** {{PREGUNTAR: años de experiencia total}}

## Habilidades
{{PREGUNTAR: habilidades principales agrupadas por tema (o sacarlas del CV y confirmarlas)}}

## Ingresos
- **Ingreso actual:** {{PREGUNTAR: ingreso actual mensual, para formularios que lo piden}}

Proyecto: [[00-empleo]]
````

## Código del agente

### `~/agente-empleo/instruccion.txt`

````text
Eres el agente diario de postulaciones de empleo.

1. Lee TODAS las notas .md de ~/Memoria-IA/05-empleo y síguelas al pie de la letra: son ley. No leas ninguna otra carpeta de ~/Memoria-IA.
2. Postula en todas las plataformas de empleo (LinkedIn, Computrabajo, elempleo, Magneto, Get on Board, portales ATS y las demás que indiquen las notas), usando el navegador Chrome.
   Postula solo a ofertas publicadas en las últimas 24 horas: usa el filtro de fecha de cada plataforma cuando exista (por ejemplo, "últimas 24 horas" en LinkedIn). Si una oferta no muestra fecha de publicación o es más vieja, no postules.
3. Si en una plataforma no hay cuenta, créala con {{CORREO_CUENTAS}} y confírmala desde ese buzón. Si al crearla o entrar te pide una contraseña, no la busques ni la inventes: anota el portal en "pide_contrasena" y sigue con otra plataforma. Si hace falta un captcha, un código que no llega o cualquier confirmación humana, no insistas: anótalo como traba y sigue con otra plataforma.
4. Después de cada postulación añade una fila con el día (AAAA-MM-DD) en ~/Memoria-IA/05-empleo/10-registro-postulaciones.md. No modifiques ningún otro archivo.
5. No pidas nada a la usuaria: nadie está mirando. Lo que no puedas hacer, anótalo como traba.
6. Avisa cada traba EN EL MOMENTO en que ocurre (portal que pide contraseña, sitio sin permiso de la extensión, cuenta bloqueada, captcha, código que no llega, etc.): ejecuta enseguida
   __HOME__/agente-empleo/aviso.sh "⚠️ <sitio>: <qué pasó, en una línea>"
   Si es una contraseña, usa exactamente: __HOME__/agente-empleo/aviso.sh "🔑 <portal>: pide contraseña; entra tú y escríbela (nunca se la pases a la IA por el chat)."
   Nunca pongas una contraseña ni un código en el aviso. Según config.env, aviso.sh lo manda por WhatsApp o lo añade al archivo de notas de avisos. Luego sigue con otra plataforma, y anota la traba también en el JSON final.

Al terminar, tu ÚLTIMO mensaje debe ser solo este JSON (sin texto antes ni después):
{"postulaciones":[{"empresa":"","cargo":"","plataforma":""}],"cuentas_nuevas":[{"plataforma":""}],"pide_contrasena":[{"portal":""}],"trabas":[{"sitio":"","que_paso":""}]}
````

### `~/agente-empleo/correr.sh`

````bash
#!/bin/zsh
# Corrida del agente de postulaciones (la dispara el LaunchAgent com.agente-empleo).
set -u
export PATH="$HOME/.local/bin:/usr/local/bin:/opt/homebrew/bin:/usr/bin:/bin:/usr/sbin:/sbin"
DIR="${0:A:h}"
LOG="$DIR/logs/$(date +%Y-%m-%d_%H%M).log"
OUT="$DIR/logs/ultima-salida.json"
MAX_SEG=$((150*60))          # límite de una corrida: 2 h 30 min
LOCK="$DIR/.corriendo"
source "$DIR/config.env"
CV_DIR="${CV_DIR:-$DIR/cv}"
avisar() { "$DIR/aviso.sh" "$1" >>"$LOG" 2>&1 || true; }

if [[ -e "$LOCK" ]] && kill -0 "$(cat "$LOCK")" 2>/dev/null; then
  avisar "⚠️ Agente de empleo: la corrida de las $(date +%H:%M) no arrancó porque la anterior sigue trabada."
  exit 1
fi
echo $$ > "$LOCK"; trap 'rm -f "$LOCK"' EXIT

cd "$HOME"
claude -p "$(sed "s#__HOME__#$HOME#g" "$DIR/instruccion.txt")" \
  --chrome --output-format json --permission-mode default \
  --add-dir "$HOME/Memoria-IA/05-empleo" "$CV_DIR" \
  --allowedTools "Read(~/Memoria-IA/05-empleo/**)" "Read(/$CV_DIR/**)" "Bash($DIR/aviso.sh:*)" \
                 "Edit(~/Memoria-IA/05-empleo/10-registro-postulaciones.md)" "Glob" "Grep" "mcp__claude-in-chrome" \
  --disallowedTools "Write" \
  >"$OUT" 2>>"$LOG" &
PID=$!
( sleep $MAX_SEG; kill $PID 2>/dev/null && echo TIMEOUT >>"$LOG" ) & WATCH=$!
wait $PID; RC=$?
kill $WATCH 2>/dev/null

if grep -q TIMEOUT "$LOG" 2>/dev/null; then
  avisar "⛔ Agente de empleo ($(date '+%Y-%m-%d %H:%M')): se trabó y lo detuve a las 2 h 30 min. Log: $LOG"; exit 1
fi
if [[ $RC -ne 0 ]]; then
  avisar "⛔ Agente de empleo ($(date '+%Y-%m-%d %H:%M')): la corrida falló (código $RC). $(tail -c 300 "$LOG")"; exit 1
fi

MSG=$(python3 - "$OUT" <<'PY'
import json,sys,re,datetime
try:
    r=json.load(open(sys.argv[1])).get("result","")
    d=json.loads(re.search(r"\{.*\}", r, re.S).group(0))
except Exception as e:
    print("ERROR"); sys.exit()
p=d.get("postulaciones",[]); c=d.get("cuentas_nuevas",[]); t=d.get("trabas",[])
L=[f"📋 Agente de empleo {datetime.datetime.now():%Y-%m-%d %H:%M}", f"Postulaciones: {len(p)}"]
L+= [f"• {x.get('cargo','')} – {x.get('empresa','')} ({x.get('plataforma','')})" for x in p]
L.append(f"Cuentas nuevas: {len(c)}" + (" – "+", ".join(x.get('plataforma','') for x in c) if c else ""))
for x in d.get("pide_contrasena",[]):
    L.append(f"🔑 {x.get('portal','')}: pide contraseña; entra tú y escríbela (nunca se la pases a la IA por el chat).")
if t:
    L.append("⚠️ Trabas:"); L+= [f"• {x.get('sitio','')}: {x.get('que_paso','')}" for x in t]
print("\n".join(L))
PY
)
if [[ "$MSG" == "ERROR" ]]; then
  avisar "⛔ Agente de empleo ($(date '+%Y-%m-%d %H:%M')): terminó sin el resumen esperado; revisar $OUT"; exit 1
fi
avisar "$MSG"
````

### `~/agente-empleo/aviso.sh`

````bash
#!/bin/zsh
# Envía un aviso. Uso: aviso.sh "texto"
# AVISO_MODO="whatsapp": lo manda por la Evolution API de config.env.
# AVISO_MODO="notas":    lo añade a AVISOS_DIR/avisos-agente-empleo.md.
set -u
DIR="${0:A:h}"
source "$DIR/config.env"
AVISOS_DIR="${AVISOS_DIR:-$DIR/avisos}"

a_notas() {
  mkdir -p "$AVISOS_DIR" || return 1
  local f="$AVISOS_DIR/avisos-agente-empleo.md"
  [[ -f "$f" ]] || printf '# Avisos del agente de empleo\n\n' > "$f"
  printf '## %s\n\n%s\n\n' "$(date '+%Y-%m-%d %H:%M')" "$1" >> "$f"
}

if [[ "${AVISO_MODO:-notas}" == "whatsapp" ]]; then
  for v in EVO_URL EVO_INSTANCE EVO_API_KEY WA_DESTINO; do
    [[ -z "${(P)v:-}" ]] && { echo "aviso.sh: falta $v en config.env; guardo el aviso en notas" >&2; a_notas "$1"; exit 2; }
  done
  BODY=$(python3 -c 'import json,sys;print(json.dumps({"number":sys.argv[1],"text":sys.argv[2]}))' "$WA_DESTINO" "$1")
  CODE=$(curl -s -m 15 -o /dev/null -w '%{http_code}' -X POST "$EVO_URL/message/sendText/$EVO_INSTANCE" \
    -H "apikey: $EVO_API_KEY" -H 'Content-Type: application/json' -d "$BODY")
  [[ "$CODE" == 2* ]] && exit 0
  echo "aviso.sh: WhatsApp falló (código $CODE); guardo el aviso en notas" >&2; a_notas "$1"; exit 1
else
  a_notas "$1"
fi
````

### `~/agente-empleo/config.env`

````bash
# chmod 600. Nunca pegues la clave en el chat.
# Modo de avisos: "whatsapp" (Evolution API propia) o "notas" (archivo .md).
AVISO_MODO="notas"

# --- Solo si AVISO_MODO="whatsapp" ---
EVO_URL=""          # URL de su Evolution API (de la entrevista)
EVO_INSTANCE=""     # instancia que envía (de la entrevista)
EVO_API_KEY=""      # la escribe ELLA a mano en su equipo
WA_DESTINO=""       # su número, con indicativo, sin + ni espacios (de la entrevista)

# --- Solo si AVISO_MODO="notas" (también se usa si WhatsApp falla) ---
AVISOS_DIR=""       # carpeta elegida; vacío = ~/agente-empleo/avisos

# Carpeta de los CV (fuera de Documentos/Escritorio para que macOS no bloquee al agente programado)
CV_DIR=""           # vacío = ~/agente-empleo/cv
````

### `~/Library/LaunchAgents/com.agente-empleo.plist  (reemplazar __HOME__)`

````xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0"><dict>
  <key>Label</key><string>com.agente-empleo</string>
  <key>ProgramArguments</key><array><string>/bin/zsh</string><string>__HOME__/agente-empleo/correr.sh</string></array>
  <key>StartCalendarInterval</key><array>
    <dict><key>Hour</key><integer>8</integer><key>Minute</key><integer>0</integer></dict>
    <dict><key>Hour</key><integer>13</integer><key>Minute</key><integer>0</integer></dict>
    <dict><key>Hour</key><integer>19</integer><key>Minute</key><integer>0</integer></dict>
  </array>
  <key>StandardOutPath</key><string>__HOME__/agente-empleo/logs/launchd.log</string>
  <key>StandardErrorPath</key><string>__HOME__/agente-empleo/logs/launchd.log</string>
</dict></plist>
````
