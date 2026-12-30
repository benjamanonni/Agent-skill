# Revisión, aceptación y aprendizaje

Consultar al validar prototipos, integrar o cerrar una etapa. En auditorías sin permiso de edición, entregar hallazgos y alternativas; no cambiar código.

## Revisar tres dimensiones independientes

1. Dirección creativa: ¿responde al brief y al sector sin una composición intercambiable? ¿Qué elemento o relación propia se recuerda? Comparar competidores y referencias con contenido equivalente; una estética popular no es por sí misma un defecto.
2. UX y calidad visual: claridad de oferta y acción, escala y alineación, lectura, foco, contraste, estados, imágenes, textos largos y adaptación. No confundir preferencia con error.
3. Ingeniería y aceptación: recorrido real, accesibilidad, errores, recursos, rendimiento, compatibilidad y resultados/feedback del cliente. No inferir conversión de estética ni aceptación de notas del agente.

## Evidencia proporcional al alcance

- Abrir render real y comprobar tamaños representativos y transiciones entre ellos. Para una landing completa, cubrir móvil estrecho (~320–390), tablet y desktop según audiencia, además de anchos donde el contenido quiebre. Probar teclado, zoom, interacción táctil y reducción de movimiento cuando aplique.
- Revisar el scroll completo y los estados intermedios si hay movimiento. Un panorama de página no prueba interacción ni fluidez. Verificar seguimiento del dedo, cambios de estado, interrupciones, vuelta atrás y que nada quede oculto.
- Ejecutar los tests, build y mediciones pertinentes al cambio sin repetir suites innecesarias. Para preproducción comprobar recorrido principal, fallbacks y casos negativos. Si un formulario no tiene backend comprobado, indicarlo; no simular éxito.
- Capturar antes/después bajo condiciones equivalentes, guardar revisiones, resultados y limitaciones. Diferenciar hipótesis, laboratorio, navegador emulado, dispositivo físico y validación comercial.

## Decidir

Priorizar bloqueos funcionales, accesibilidad y problemas que contradicen el brief; no rediseñar sólo para subir una nota. Registrar qué se conserva y cuándo una dirección aprobada debe reconsiderarse: feedback explícito, evidencia nueva o cambio de requisitos. Para ajustes autorizados, corregir problemas concretos y repetir la prueba afectada.

## Convertir correcciones en conocimiento

Registrar corrección o elección, motivo confirmado (o inferencia a validar), alcance y prueba que detectaría la repetición.
- Una decisión del cliente queda en su proyecto; una preferencia personal no se vuelve obligación para otros.
- Si una regla ya existe, comprobar por qué no se aplicó antes de duplicarla; si contradice una nueva decisión, presentar el conflicto.
- Proponer la regla más pequeña que evite la repetición, con excepción cuando proceda. Si puede automatizarse, ofrecer una comprobación reproducible, sin añadir dependencias por defecto.
- Obtener autorización antes de escribir reglas compartidas. Registrar aprendizajes sensibles sólo en el repositorio o documentación apropiados, nunca en la biblioteca pública.

Para evaluar la eficacia de la metodología, comparar el mismo brief y condiciones con la versión previa, obtener valoración humana y registrar evidencia. Una auditoría automática o una mejora anecdótica no permite cuantificar eficacia general.
