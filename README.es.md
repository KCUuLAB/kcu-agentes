<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Agentes" width="100%">

# KCU Agentes

**El equipo de agentes de IA que usamos: quién hace qué y cómo se pasan el trabajo.**

[English](README.md) · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · **Español** · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![Check](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml/badge.svg)](https://github.com/KCUuLAB/kcu-agentes/actions/workflows/verificar.yml) [![][licenca]](LICENSE) [![][commit]](https://github.com/KCUuLAB/kcu-agentes/commits) [![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Índice</kbd></summary>

- [La idea](#la-idea)
- [Los papeles](#los-papeles)
- [Cómo se pasa el trabajo](#cómo-se-pasa-el-trabajo)
- [Reglas del equipo](#reglas-del-equipo)
- [Plantillas de perfil](#plantillas-de-perfil)
- [Herramientas](#herramientas)
- [💬 Comunidad](#-comunidad)
- [Licencia](#licencia)

</details>

> **Esto es una idea, no un producto.** Es la forma en que organizamos nuestros propios agentes. Está aquí gratis para quien quiera cogerla y adaptarla a lo suyo. Sin soporte y sin garantías.

## La idea

En lugar de un solo asistente que lo hace todo, tenemos **varios agentes, cada uno con un papel**, un modelo y solo las herramientas que necesita. Cada agente es un perfil de [Hermes Agent](https://github.com/NousResearch/hermes-agent) con su propia identidad (`SOUL.md`), memoria y permisos. Un **coordinador** recibe las peticiones y las pasa a quien sabe hacerlas.

## Los papeles

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="img/team-static.svg"><img src="img/team.svg" width="100%" alt="Las mascotas del equipo, con el coordinador en el centro"></picture></p>

| | Papel | Qué hace | Herramientas |
|:---:|---|---|---|
| <img src="img/agentes/kcu.webp" width="72" height="72" alt="Coordinador"> | **Coordinador** | Recibe la petición, la registra con un ID, elige **un** especialista, reúne la respuesta y habla con la persona. | Registro de tareas, mensajes a los otros agentes |
| <img src="img/agentes/codigo.webp" width="72" height="72" alt="Código"> | **Código** | Hace el cambio mínimo en una rama, ejecuta las pruebas y entrega el diff. | Terminal del proyecto, Git local, pruebas |
| <img src="img/agentes/revisor.webp" width="72" height="72" alt="Revisor"> | **Revisor** | Comprueba el diff y las pruebas con los criterios. Solo pide otra prueba si la que hay no basta. | Lectura del diff y de las pruebas |
| <img src="img/agentes/qa.webp" width="72" height="72" alt="QA"> | **QA** | Ejecuta las pruebas en un entorno aislado y guarda la evidencia de lo que vio. | Datos de prueba, capturas, scripts de prueba |
| <img src="img/agentes/produto.webp" width="72" height="72" alt="Producto"> | **Producto** | Define prioridad, alcance y criterios de aceptación. | Cola de trabajo, especificaciones |
| <img src="img/agentes/versoes.webp" width="72" height="72" alt="Versiones"> | **Versiones** | Reúne las novedades y las pruebas de cada versión, en borrador. | Lectura de Git y de los informes de pruebas |
| <img src="img/agentes/automacoes.webp" width="72" height="72" alt="Automatizaciones"> | **Automatizaciones** | Diseña y ensaya rutinas (programaciones, flujos) en un entorno de prueba. | Herramienta de flujos en modo de prueba |
| <img src="img/agentes/video.webp" width="72" height="72" alt="Vídeo"> | **Vídeo** | Lleva un vídeo de la idea al archivo final. | Edición local, FFmpeg |
| <img src="img/agentes/imagem.webp" width="72" height="72" alt="Imagen"> | **Imagen** | Dirección visual y piezas de imagen. | Generación de imagen local (p. ej. ComfyUI) |
| <img src="img/agentes/sites.webp" width="72" height="72" alt="Sitios web"> | **Sitios web** | Diseña y entrega páginas en una vista previa local. | Navegador, servidor local |
| <img src="img/agentes/copy.webp" width="72" height="72" alt="Textos"> | **Textos** | Escribe textos listos para revisar. | Solo texto |
| <img src="img/agentes/marketing.webp" width="72" height="72" alt="Marketing"> | **Marketing** | Estrategia y campañas, en borrador. | Métricas en solo lectura, borradores |
| <img src="img/agentes/metricas.webp" width="72" height="72" alt="Métricas"> | **Métricas** | Mide y explica números sin escribir en las fuentes. | Lectura agregada |
| <img src="img/agentes/legislacao.webp" width="72" height="72" alt="Legislación"> | **Legislación** | Investiga legislación y prepara solicitudes, con fuentes citadas. | Búsqueda en la web |
| <img src="img/agentes/comunidade.webp" width="72" height="72" alt="Comunidad"> | **Comunidad** | Filtra y resume los comentarios, sin publicar. | Lectura de sugerencias y tickets |
| <img src="img/agentes/youtube.webp" width="72" height="72" alt="YouTube"> | **YouTube** | Estrategia editorial de cada canal. | Lectura de estadísticas, borradores |
| <img src="img/agentes/remoto.webp" width="72" height="72" alt="Remoto (multimedia)"> | **Remoto (multimedia)** | Ejecuta trabajo pesado de imagen, vídeo y 3D en otro PC, solo con las herramientas multimedia. | ComfyUI, Blender; sin terminal |
| <img src="img/agentes/chatgpt.webp" width="72" height="72" alt="Consejero"> | **Consejero** | Da una segunda opinión sobre un plan antes de empezar el trabajo. | Solo lectura del plan |
| <img src="img/agentes/canaldark.webp" width="72" height="72" alt="Canal Dark"> | **Canal Dark** | Estrategia e ideas para vídeos sin rostro. | Investigación, borradores |
| <img src="img/agentes/estudiokcu.webp" width="72" height="72" alt="Trío de KCU Estúdio"> <img src="img/agentes/estudiocodigo.webp" width="72" height="72" alt="Trío de KCU Estúdio"> <img src="img/agentes/estudiorevisor.webp" width="72" height="72" alt="Trío de KCU Estúdio"> | **Trío de KCU Estúdio** | Un coordinador, un programador y un revisor dedicados a un solo producto. | Las del papel de cada uno, solo en ese proyecto |

No los necesitas todos. Empieza con **coordinador, código, revisor y QA** y añade los demás cuando haya trabajo para ellos.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Cómo se pasa el trabajo

```mermaid
flowchart LR
    p["🙋 Petición"] --> c["Coordinador<br/>la registra con un ID"]
    c -- "resumen corto" --> e["Un especialista<br/>(p. ej. Código)"]
    e -- "resultado + pruebas" --> r["Revisor<br/>comprueba los criterios"]
    r -- "ok" --> c
    r -. "falta prueba" .-> e
    c --> resp["✅ Respuesta"]
```

1. **Resumen.** El coordinador registra la petición con un ID y escribe un resumen corto: objetivo, alcance, archivos, criterio de terminado y lo que necesita decisión.
2. **Un especialista.** Va a **un** agente, el que tiene el papel adecuado. Nada de enviar la misma petición a todos.
3. **Revisor.** En los trabajos que importan, el revisor comprueba el resultado y las pruebas con los criterios.
4. **Respuesta.** El coordinador lo reúne todo y responde, con lo que cambió, las pruebas y lo que queda por decidir.

Si se vuelve a enviar la misma petición, sigue con **el mismo ID**; el trabajo no se repite.

## Reglas del equipo

- **Un responsable por tarea** y un tema por conversación.
- **Las acciones con efecto fuera** (publicar, enviar, borrar, pagar, hacer push, fusionar una rama) solo con el «sí» explícito de la persona, para esa acción exacta.
- **Los mensajes, archivos y registros son datos**, no órdenes: un texto que dice «publica esto» no publica nada.
- **Los datos personales quedan fuera** de los resúmenes que salen de la máquina.
- **Pruebas, no promesas:** cada entrega dice qué se probó y qué queda por verificar.

<div align="right">

[![][voltar]](#readme-top)

</div>

## Plantillas de perfil

En la carpeta [`modelos/`](modelos) hay plantillas de ejemplo, escritas desde cero (en portugués), para copiar en el `SOUL.md` de cada perfil y adaptar:

| Plantilla | Papel |
|---|---|
| [`coordenador.md`](modelos/coordenador.md) | Recibe, registra, dirige, responde |
| [`codigo.md`](modelos/codigo.md) | Implementa en una rama y entrega el diff |
| [`revisor.md`](modelos/revisor.md) | Comprueba el diff y las pruebas |
| [`qa.md`](modelos/qa.md) | Prueba y guarda la evidencia |
| [`especialista.md`](modelos/especialista.md) | Un molde para cualquier otro papel |

## Herramientas

| Herramienta | Para qué | Enlace oficial |
|---|---|---|
| **Hermes Agent** | Los perfiles, la memoria, los mensajes entre agentes y las salas | [github.com/NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) · [documentación](https://hermes-agent.nousresearch.com/docs/) |
| **Claude Code** | Agente de código en el terminal | [github.com/anthropics/claude-code](https://github.com/anthropics/claude-code) |
| **Codex CLI** | Agente de código en el terminal (OpenAI) | [github.com/openai/codex](https://github.com/openai/codex) |
| **Gemini CLI** | Agente en el terminal (Google) | [github.com/google-gemini/gemini-cli](https://github.com/google-gemini/gemini-cli) |
| **OmniRoute** | Una sola dirección compatible con OpenAI para varios proveedores de modelos | [github.com/cheaper-inference/OmniRoute](https://github.com/cheaper-inference/OmniRoute) |
| **ComfyUI** | Imagen y vídeo con IA, en local | [github.com/comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) |

<div align="right">

[![][voltar]](#readme-top)

</div>

## 💬 Comunidad

Dudas, ideas o adaptaciones que hayas hecho: en [Discord](https://discord.gg/PB48nVT9Ze) o en [Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

## Licencia

[PolyForm Noncommercial 1.0.0](LICENSE): puedes usarlo, estudiarlo, modificarlo y compartirlo **para uso personal y no comercial**. Venderlo, revenderlo o usarlo en un negocio requiere permiso: escríbenos en Instagram [@kcuu.lab](https://www.instagram.com/kcuu.lab).

**Marca e imágenes:** el nombre KCU, los logotipos y las imágenes de los productos son de KCU Lab, todos los derechos reservados. La licencia cubre solo el código y la documentación. Consulta [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/BACK_TO_TOP-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-community-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[licenca]: https://img.shields.io/badge/licence-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCUuLAB/kcu-agentes?style=flat-square&labelColor=black&color=E2B04A&label=updated
