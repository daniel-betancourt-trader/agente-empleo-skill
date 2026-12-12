# 🤖 Agente de empleo · Skill para Claude Code

[![Licencia: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/licencia-PolyForm%20Noncommercial%201.0.0-blue.svg)](LICENSE)
![Versión](https://img.shields.io/badge/versión-1.1-green.svg)
![Plataforma](https://img.shields.io/badge/plataforma-macOS-lightgrey.svg)
![Claude Code](https://img.shields.io/badge/hecho%20con-Claude%20Code-orange.svg)

Una skill de **Claude Code** que instala en tu Mac un agente que **busca ofertas de empleo publicadas en las últimas 24 horas y postula por ti**, tres veces al día, siguiendo tus propias reglas.

---

## ✨ Qué hace

| | |
|---|---|
| 🔎 **Busca** | Solo ofertas publicadas en las últimas 24 horas, con el filtro de fecha de cada plataforma. |
| 📝 **Postula** | En LinkedIn, Computrabajo, elempleo, Magneto, Get on Board, portales ATS (Workday, Oracle, SuccessFactors…) y las que agregues. |
| 👤 **Crea cuentas** | Si falta una cuenta en un portal, la crea con tu correo de empleo y la confirma desde tu buzón. |
| 🗂️ **Registra** | Anota cada postulación con su día en una tabla, y revisa que no postules dos veces a la misma oferta. |
| ⏰ **Se programa solo** | Corre a las 8:00, 13:00 y 19:00 con un LaunchAgent de macOS. |
| ⚡ **Avisos inmediatos** | Cada traba (contraseña pedida, sitio sin permiso, captcha, cuenta bloqueada…) te llega en el momento en que pasa, para que la resuelvas en tiempo real. |
| 🔔 **Te avisa** | Resumen, trabas y portales que piden contraseña: por WhatsApp (con tu propia Evolution API) o en un archivo de notas `.md`. |
| 🔒 **Respeta tus límites** | Nunca pide ni escribe contraseñas: esas las pones tú. Va a un ritmo lento para no bloquear tus cuentas. |

---

## 📋 Requisitos

- 🍎 **macOS**
- 💻 **[Claude Code](https://claude.com/claude-code)** instalado y con sesión iniciada
- 🌐 **Google Chrome** con la extensión **Claude in Chrome** conectada
- 📄 Tu **hoja de vida en PDF** (una o varias versiones)
- 📱 *Opcional:* un servidor con **Evolution API** para recibir los avisos por WhatsApp

---

## 🚀 Instalación

1. **Descarga la skill** en tu carpeta de skills de Claude Code:

   ```bash
   mkdir -p ~/.claude/skills/agente-empleo
   curl -L https://raw.githubusercontent.com/daniel-betancourt-trader/agente-empleo-skill/main/SKILL.md -o ~/.claude/skills/agente-empleo/SKILL.md
   ```

2. **Abre Claude Code** en la terminal:

   ```bash
   claude
   ```

3. **Pídele la instalación**, por ejemplo: *«Instala el agente de empleo»*.

4. **Responde la entrevista** (ver abajo). Claude escribe tus notas e instala el agente.

5. **Deja Chrome abierto** con sesión iniciada en tu correo y en los portales, y el Mac conectado al cargador a las horas de las corridas.

Para apagar el agente:

```bash
launchctl bootout gui/$(id -u)/com.agente-empleo
```

---

## 💬 Cómo funciona la entrevista

Claude te hace **preguntas cortas, una a la vez**, y con tus respuestas llena las plantillas:

- 🙋 **Quién eres:** nombre, edad, ciudad, contacto y correo para crear cuentas.
- 🎯 **Qué buscas:** cargos, sectores, niveles, salario mínimo, modalidad, ciudades y reubicación.
- 🌍 **Dónde:** las plataformas en las que quieres postular.
- 📄 **Tu CV:** lo lee y te propone formación, experiencia y habilidades para que solo las confirmes.
- ✅ **Filtros:** qué responder en las preguntas de filtro y qué no mencionar nunca.
- 🔔 **Avisos:** *«¿Tienes un servidor con Evolution API?»* Si dices que sí, te pide la URL, la instancia y tu número, y **la clave la escribes tú** en tu equipo. Si dices que no, los avisos se guardan en un archivo de notas en la carpeta que elijas.

> 🔐 Claude **nunca te pide contraseñas, claves ni códigos por el chat**.

---

## 🗂️ Qué crea en tu Mac

```text
~/Memoria-IA/05-empleo/                 # tus reglas (las lee el agente en cada corrida)
├── 00-empleo.md                        # nota central: objetivo y salario mínimo
├── 01-respuestas-filtro.md             # qué responder en los filtros
├── 02-confidencialidad.md              # lo que nunca se menciona
├── 03-objetivos-busqueda.md            # cargos, empresas y ubicación
├── 04-certificaciones-en-preparacion.md
├── 05-hoja-de-vida.md                  # versiones del CV
├── 06-plataformas-empleo.md
├── 07-correos-y-cuentas.md
├── 08-agente-postulaciones.md          # ritmo, límites y "conectar, nunca seguir"
├── 09-postulaciones.md                 # reglas del registro
├── 10-registro-postulaciones.md        # 📊 tabla con cada postulación
└── 11-perfil-personal.md

~/agente-empleo/
├── correr.sh                           # lanza Claude Code en modo headless
├── aviso.sh                            # WhatsApp o archivo de notas
├── instruccion.txt                     # la instrucción fija del agente
├── config.env                          # tu configuración (chmod 600)
├── cv/                                 # tus CV en PDF
└── logs/

~/Library/LaunchAgents/com.agente-empleo.plist   # 8:00, 13:00 y 19:00
```

---

## 👨‍💻 Autor

**Daniel Betancourt**

[![GitHub](https://img.shields.io/badge/GitHub-daniel--betancourt--trader-181717?logo=github)](https://github.com/daniel-betancourt-trader)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-daniel--betancourt--trader-0A66C2?logo=linkedin)](https://www.linkedin.com/in/daniel-betancourt-trader)

---

## 📜 Licencia

[PolyForm Noncommercial 1.0.0](LICENSE): Copyright Daniel Betancourt.

| | |
|---|---|
| ✅ **Permitido** | Uso personal, para tu propia búsqueda de empleo; estudio, pruebas y modificaciones sin fines comerciales. |
| ❌ **No permitido** | Uso comercial: venderlo, ofrecerlo como servicio pago o usarlo para lucrarse. |
