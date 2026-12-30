# Fundamentos y sistema visual

Consultar al consolidar una dirección aprobada, diseñar un componente funcional, resolver un problema concreto de coherencia o evaluar un sistema existente. En exploración abierta, estos recursos son preguntas y referencias, no recetas.

## Seleccionar según el medio

| Fuente oficial | Principios que conviene estudiar | Contexto |
| --- | --- | --- |
| [Apple HIG: Layout](https://developer.apple.com/design/human-interface-guidelines/layout) | Agrupación, jerarquía, alineación, adaptabilidad, divulgación progresiva | Interfaces, mobile, lectura |
| [Material 3: Layout](https://m3.material.io/foundations/layout/canonical-examples/overview) y [Android adaptive layouts](https://developer.android.com/develop/adaptive-apps/guides/canonical-layouts) | Reorganizar paneles y flujos ante cambios de espacio | Aplicaciones y vistas adaptativas |
| [Fluent 2](https://fluent2.microsoft.design/layout) | Proximidad, escala espacial, ritmo y organización | Productividad, formularios y consistencia |
| [IBM Carbon](https://carbondesignsystem.com/building-blocks/foundations/spacing/overview) | Densidad, espaciado y tokens | Herramientas empresariales y datos |
| [Atlassian](https://atlassian.design/foundations/spacing/) | Escalas y tokens para experiencias amplias | Herramientas colaborativas |
| [Ant Design](https://ant.design/docs/spec/layout/) | Retículas adaptativas y distribución de paneles | Interfaces administrativas |

No importar su estética, componentes, valores exactos o convenciones de plataforma sin justificarlo. Una cuadrícula de 24 columnas, una escala de 4 u 8 px o una fuente específica no son normas universales. Consultar el original y su contexto cuando una decisión concreta lo requiera.

## Durante la exploración

Usar hipótesis de composición, escala, tipografía y color con libertad. Comparar cómo cambia la lectura y la personalidad. Mantener accesibilidad, identidad acordada y funciones; no convertir una hipótesis en token obligatorio. Señalar incertidumbres técnicas, resolverlas en la fase de viabilidad.

## Después de la aprobación

Crear o actualizar DESIGN.md (o fuente equivalente existente) con:
- Tesis, identidad, audiencia, función de cada página y decisiones aprobadas.
- Jerarquía tipográfica, roles de color y contraste, grupos, ritmo espacial, contenedores y comportamiento responsive.
- Estados de componentes, feedback, foco, errores, navegación, interacción táctil y movimiento reducido.
- Tratamiento de medios, composición óptica y excepciones expresivas intencionales.
- Evidencia de la versión de referencia y decisiones aún abiertas.

Extraer tokens semánticos y estilos compartidos desde el resultado aprobado; evitar duplicar sistemas de tokens o fijar números que no aportan coherencia. Mantener excepciones documentadas para composición editorial, medios o experiencias temporales. Priorizar soluciones nativas y componentes existentes; no incorporar un framework porque una guía lo use.

## Revisión

Comprobar relaciones visuales, lectura y controles con contenido real o representativo, textos largos, tamaños intermedios, zoom y teclado cuando aplique. No juzgar una landing por las reglas de un dashboard ni una TV por las reglas de una web. La documentación debe mantener el diseño aprobado, no convertirlo en una plantilla para clientes distintos.
