# Inicia tu proyecto

Una [Agent Skill](https://agentskills.io/specification) que convierte una idea de software en los Markdown que necesita un agente de código para empezar. Sirve para proyectos nuevos y para retomar un prototipo que ya tiene archivos.

El repositorio incluye dos skills:

| Skill | Para qué proyectos |
| --- | --- |
| [`inicia-tu-proyecto`](skills/inicia-tu-proyecto/) | Webs, aplicaciones, juegos, CLI o automatizaciones. |
| [`inicia-tu-proyecto-datos`](skills/inicia-tu-proyecto-datos/) | Proyectos de datos en Python o R: obtener datos (dataset, web scraping o API), limpiarlos, analizarlos y publicar sus visualizaciones. Genera además `datos.md` y propone la estructura del repositorio. Mira el [ejemplo de precios de laptops](examples/precios-laptops.md). |

Para instalar la de datos, usa el mismo comando cambiando el nombre: `--skill inicia-tu-proyecto-datos`. El resto de esta guía describe `inicia-tu-proyecto`; la de datos se usa igual.

## Instalación rápida

Desde la raíz de tu proyecto, con Node.js y npm disponibles, ejecuta:

```sh
npx skills add santiagozevallosq/inicia-tu-proyecto --skill inicia-tu-proyecto
```

Selecciona tu agente cuando lo pida el [instalador](https://github.com/vercel-labs/skills). La skill contiene instrucciones en Markdown y no requiere claves ni dependencias de ejecución.

### Instalación manual

Descarga o clona este repositorio. Copia la carpeta completa [`skills/inicia-tu-proyecto/`](skills/inicia-tu-proyecto/) al directorio correspondiente dentro de **tu proyecto**. Conserva `SKILL.md` y `references/` juntos.

| Agente | Carpeta de destino |
| --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/inicia-tu-proyecto/` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/inicia-tu-proyecto/` |
| [Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/inicia-tu-proyecto/` |
| [OpenCode](https://opencode.ai/docs/skills/) | `.opencode/skills/inicia-tu-proyecto/` |

## Uso

Abre una sesión en tu proyecto. En Codex puedes invocarla con `$inicia-tu-proyecto`; en Claude Code, con `/inicia-tu-proyecto`. También puedes pedirle al agente que use la skill por su nombre.

> Usa inicia-tu-proyecto. Quiero crear una landing page para mi estudio de diseño, con un formulario de contacto que valide el correo y el largo del mensaje. Ayúdame a definir las reglas y preparar los archivos de arranque.

Puedes adjuntar bocetos, datos de ejemplo o código existente. Si falta una regla que cambia el resultado, la skill te pide aclararla. Cuando tiene suficiente información, prepara estos archivos en tu proyecto:

| Archivo | Para qué sirve |
| --- | --- |
| `especificacion.md` | Define qué se construye, el alcance y cómo comprobar el resultado. |
| `AGENTS.md` | Da contexto y reglas de trabajo al agente. |
| `CLAUDE.md` | Carga las mismas reglas en Claude Code. |
| `memory.md` | Registra decisiones, avances comprobados y el próximo paso. |

El primer uso deja el proyecto listo para revisar el plan y construir por partes. Mira el [ejemplo de una landing page con formulario de contacto](examples/landing.md) para ver cómo una regla se traduce en pruebas concretas.

## Contribuciones

Si encuentras un problema, abre un issue con el agente que usaste, una idea de entrada que se pueda reproducir y el resultado que esperabas. Las mejoras a los ejemplos y a las instrucciones son bienvenidas.

## Licencia

[MIT](LICENSE).
