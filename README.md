# Agent-skill

> **English overview:** A versioned library of reusable agent skills for software engineering and digital design. Includes a creative-design skill, supporting references, licensing, and documented evaluation scenarios. Behavioral evaluation is pending; no measured quality or productivity gains are claimed.

Biblioteca personal de Agent Skills para ingeniería de software y diseño digital.
GitHub es la fuente principal. Las skills son autocontenidas y no dependen de una computadora concreta.

## Disponible

| Skill | Versión | Uso |
| --- | --- | --- |
| [creative-design](skills/creative-design/SKILL.md) | 0.2.0 (main) | Dirección artística, UX/UI, campañas temporales y exploración con referencias |

## Obtener una versión

Se necesita Git. Las skills actuales no requieren instalar paquetes ni ejecutar scripts.

```sh
git clone https://github.com/benjamanonni/Agent-skill.git
cd Agent-skill
git switch --detach v0.1.0
```

El tag identifica una versión reproducible. El ejemplo instala la versión etiquetada 0.1.0; para evaluar la revisión 0.2.0 de `main`, usar su commit exacto hasta que se publique un nuevo tag.

## Instalar e invocar

1. Elegí el alcance y comprobá el directorio que reconoce tu agente.
2. Copiá la carpeta completa `skills/creative-design`, incluidas sus referencias.
3. En Codex actual, el destino por proyecto es `.agents/skills/creative-design`, dentro del proyecto receptor. El destino personal es `~/.agents/skills/creative-design`.
4. Si el destino ya existe, comparalo antes de reemplazarlo. Evitá copias con el mismo nombre en varios alcances.
5. Invocá: `Usá $creative-design para explorar la composición de esta pantalla respetando su identidad existente.`

Codex también puede seleccionarla automáticamente cuando la tarea coincide con su descripción.
Si no aparece tras instalar o actualizar, reiniciá Codex.
Otros agentes pueden usar ubicaciones diferentes; el formato base sigue siendo Agent Skills.

Clonar esta biblioteca en una carpeta de trabajo no instala las skills.
Los metadatos de `agents/openai.yaml` son un adaptador opcional para Codex.
Para distribuir varias skills como una unidad, podremos añadir un plugin sin cambiar la fuente estándar.

## Actualizar o volver a una versión

- En el clon de la biblioteca, comprobá `git status --short`. Conservá o resolvé tus modificaciones antes de cambiar de versión.
- Ejecutá `git fetch --tags origin` y elegí un tag publicado con `git switch --detach TAG`.
- Compará la carpeta instalada con la versión nueva. Guardá las adaptaciones locales y reemplazá únicamente la skill seleccionada; no combines archivos obsoletos.
- Registrá el tag o commit utilizado en la documentación del proyecto receptor. Para volver atrás, repetí el procedimiento con el tag anterior.

No hay sincronización automática con `main` ni actualización de otras skills por instalar una.

## Contexto y conocimiento

Las reglas reutilizables viven aquí. Identidad, contenido, tokens, stack y decisiones aprobadas pertenecen al proyecto receptor, en su documentación existente. Mantener AGENTS.md como índice de instrucciones y alcance del proyecto, sin copiar el cuerpo completo de una skill; cargar únicamente referencias relevantes.

VISUAL es una fuente externa opcional: el usuario proporciona su ubicación o un conector autorizado.
Esta biblioteca pública incluye criterios propios y referencias públicas, no sus videos, informes completos, enlaces de acceso ni información de clientes.
La skill funciona sin acceso a Drive y declara cualquier limitación de evidencia.

## Mantener la biblioteca

Cada nueva skill ocupa `skills/nombre-de-skill/` y contiene al menos `SKILL.md`.
Añadí referencias o scripts sólo cuando resuelvan una necesidad real.
El nombre de la carpeta debe coincidir con `name`; usá rutas relativas y mantené la skill autocontenida.

Las versiones publicadas usan tags `vMAJOR.MINOR.PATCH`. Cada skill declara su versión en `metadata.version`.
Una modificación actualiza su versión, el [historial](CHANGELOG.md) y sus [casos de evaluación](evals/creative-design.md).
Los tags publicados no se reutilizan. Versionar no implica que las evaluaciones de comportamiento estén aprobadas: su estado se registra por separado.

## Fuentes y licencia

Formato: [Agent Skills](https://agentskills.io/specification).
Descubrimiento y distribución: [documentación oficial de Codex](https://learn.chatgpt.com/docs/build-skills).
Patrones estudiados y licencias de referencia: [research.md](skills/creative-design/references/research.md).

Contenido propio bajo [MIT](LICENSE). No se incorporan scripts, assets ni fragmentos de skills de terceros.
