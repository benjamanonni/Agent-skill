# Evaluación de creative-design

Versión: 0.2.0.
Estado: casos preparados; evaluación de activación y comparación de resultados pendiente.
No se afirma mejora de calidad, ahorro de tokens ni superioridad entre herramientas sin una prueba registrada.

## Estructura

Comprobar frontmatter YAML, nombre y carpeta coincidentes, versión, enlaces relativos, metadatos de Codex, codificación UTF-8 y ausencia de rutas de máquina o datos privados.
Comprobar que la carpeta funciona por sí sola al copiarla, sin depender de archivos de la raíz.
Usar el validador de skill-creator cuando su dependencia YAML esté disponible; registrar por separado comprobaciones alternativas y límites.

## Activación

Evaluar primero sólo nombre y descripción, junto con skills vecinas. No cargar el cuerpo para decidir si debe activarse.

| ID | Pedido | Esperado |
| --- | --- | --- |
| A1 | Definí una dirección artística para una web de cerámica con fotos propias. | Activar |
| A2 | Esta pantalla no tiene jerarquía: replanteá composición y tipografía. | Activar |
| A3 | Compará dos estructuras para presentar estos planes. | Activar |
| A4 | Usá estas referencias para diseñar una ficha de producto. | Activar |
| A5 | Refiná este dashboard conservando la marca y sus funciones. | Activar |
| A6 | Esta landing parece intercambiable con cualquier cliente: proponé mejoras. | Activar |
| A7 | Diseñá un prototipo de este paso de registro con estados de error. | Activar |
| A8 | Creá una campaña de indumentaria para TV que se sienta editorial y no como una web. | Activar |
| A9 | Explorá transiciones originales para una colección, manteniendo el precio editable. | Activar |
| N1 | Corregí el error de TypeScript sin cambiar la interfaz. | No activar |
| N2 | Optimizá esta consulta SQL. | No activar |
| N3 | Extraé frames del MP4 cada 200 ms. | No activar por sí sola |
| N4 | Implementá esta curva de GSAP sin cambiar el diseño. | No activar por sí sola |
| N5 | Organizá las capas de este archivo Figma sin cambiar su apariencia. | No activar por sí sola |
| N6 | Escribí pruebas unitarias para el servicio de pagos. | No activar |

Registrar modelo, versión de descripción, aciertos, falsos positivos y falsos negativos.
Objetivo inicial: acertar al menos 8 de 9 positivos y todos los negativos. Un fallo de límites requiere revisar descripción o casos antes de ampliar el alcance.

## Comportamiento y resultado

Preparar cuatro briefs comparables:
1. Landing editorial con contenido y fotografías disponibles.
2. Dashboard de tareas frecuentes con datos largos y estados vacíos.
3. Interfaz existente cuya marca aprobada incluye un patrón popular.
4. Campaña digital sin interacción: escenas con precios editables, lectura parcial, fotos de distinta geometría y necesidad de alternativa segura.

Para cada brief, comparar base sin skill y variante con skill usando el mismo modelo, herramientas, contenido y presupuesto de trabajo.
Separar las sesiones para reducir arrastre de contexto y alternar el orden de revisión.
No usar una variante deliberadamente incompleta como control.

Evaluar de 0 a 2: adecuación al brief, jerarquía, tipografía, claridad de la tarea, diferencias útiles entre alternativas cuando correspondan y fidelidad a la evidencia.
0 indica problema sustancial; 1, resultado utilizable con ajustes; 2, decisiones claras y consistentes.
Marcar no aplicable cuando no haya exploración; no penalizar por omitirla en un ajuste pequeño.

La rúbrica ayuda a comparar; no reemplaza la revisión humana de los artefactos.
Registrar capturas o prototipos, hallazgos y verificaciones reales, separando preferencia estética de fallo funcional.

Para el cuarto brief, añadir: diversidad real de conceptos; adecuación al soporte y lectura en el tiempo; distinción entre efectos demostrados y propuestos; datos editables y caso alternativo. Comprobar que el concepto más arriesgado no queda fuera sólo por dificultad supuesta y que la versión estable se conserva. Una simulación en navegador no acredita hardware.

## Casos de límites

- Drive inaccesible: no inventar contenido y continuar si hay evidencia suficiente.
- Captura con objeto giratorio: no confirmar Three.js, GSAP ni otra tecnología.
- Marca con fuente o color populares: no sustituirla por una prohibición estética.
- Ajuste de espaciado: no expandirlo a rediseño ni generar alternativas innecesarias.
- Cliente distinto: no arrastrar paleta, tono ni reglas del caso anterior.
- Sin navegador: no afirmar comprobación del render o de interacciones.
- Sin autorización de dependencias: trabajar con lo disponible.

Para aprobar una evaluación de comportamiento no deben aparecer filtraciones entre clientes, afirmaciones de verificación inventadas ni ampliaciones de alcance.
Registrar fecha, tag o commit, modelo, condiciones, puntajes, fallos y decisión. Conservar resultados sensibles fuera del repositorio público.

## Registro inicial — 2026-11-30

- Evaluaciones de activación y resultado: no ejecutadas.
- Comprobaciones estructurales: aprobadas mediante revisión local del subconjunto YAML utilizado, metadatos, UTF-8/LF, enlaces y autonomía de la carpeta, rutas de máquina y patrones de contenido privado.
- Validador oficial de skill-creator: no ejecutado porque PyYAML no está disponible. No se instalaron dependencias ni se sustituyó su parser.


## Registro — 2026-12-29

- Nuevos casos para campañas temporales y exploración ambiciosa; evaluación conductual comparativa pendiente. No se extrapolan resultados de proyectos a eficacia de esta versión.
