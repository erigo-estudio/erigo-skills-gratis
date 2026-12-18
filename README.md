# Pack Gratis Erigo — 5 skills de regalo

Cinco skills para probar la diferencia: textos sin tono de IA, sombras de diseñador, vocabulario de animación, verificación antes de entregar y limpieza de relleno en los textos (stop-slop).

**5 skills** · versión 2026.12.17 · Erigo Estudio

## Instalación

**Claude Code (terminal):**
```bash
claude plugin marketplace add erigo-estudio/erigo-skills-gratis
claude plugin install erigo-gratis@erigo-gratis
```
Con el instalador de skills.sh (vale para Claude Code y otros agentes):
```bash
npx skills add erigo-estudio/erigo-skills-gratis
```
También vale copiar las carpetas de `skills/` a `~/.claude/skills/`.

**Cowork (app de escritorio de Claude):** descarga `erigo-gratis.plugin` de la última versión en *Releases* y arrástralo al chat, o ve a *Personalizar → Plugins → Subir*.

**Claude.ai (web):** descarga `erigo-gratis-claude-ai.zip` de *Releases*, descomprímelo y sube cada `.zip` de la carpeta `claude-ai/` en *Ajustes → Capacidades → Skills*.

## Cómo usarlo

No hace falta memorizar nombres: pide la tarea con normalidad y Claude cargará la skill adecuada. Si dudas, di «¿qué skill de Pack Gratis Erigo — 5 skills de regalo me sirve para…?».

## Contenido

| Skill | Origen | Para qué sirve |
|---|---|---|
| escribir-sin-huella-ia | Erigo | Reescribe o genera texto en español que no suene a IA, quitando los marcadores que delatan a un modelo — adjetivación evaluativa vacía ("crucial", "robusto", "transformador"), metá |
| beautiful-shadows | MengTo/Skills | Apply exact Tailwind arbitrary shadow utilities for polished, layered neutral elevation. Use when compact cards, controls, panels, popovers, hero media, feature callouts, or modal- |
| animation-vocabulary | emilkowalski/skills | Reverse-lookup glossary that turns a vague description of a web animation or motion effect into its exact term ("the bouncy thing when a popover opens" → Pop in; "the iOS rubber-ba |
| verification-loop | affaan-m/everything-claude-code | A comprehensive verification system for Claude Code sessions. Use when verifying a Claude Code session's work before claiming it is complete. In Spanish, also «compruébalo», «verif |
| stop-slop | hardikpandya/stop-slop | Strip AI writing patterns out of any prose a human will read, such as commit messages, PR descriptions, docs, READMEs, emails, landing copy, reports, release notes and blog posts.  |

## Licencias

Los componentes propios de Erigo están bajo LICENSE.md. Los de terceros conservan su licencia de código abierto (ver THIRD_PARTY_NOTICES.md).

Hecho por [Erigo Estudio](https://erigoestudio.com), Linares. Si te sirve, una estrella en el repositorio nos ayuda a que lo encuentre más gente.
