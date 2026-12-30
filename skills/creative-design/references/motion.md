# Movimiento y microinteracciones

Consultar si la dirección depende de movimiento, reveal, scroll, transiciones, gestos o estados dinámicos. Complementa, no reemplaza, la ingeniería especializada.

## Propósito y escala

Distinguir expresión narrativa ocasional (marketing, campañas, arte) de feedback funcional repetido (controles). Definir qué información revela la acción, qué relación explica o qué emoción sirve al concepto. Si la tarea no mejora con movimiento, conservarla instantánea o estática. No obligar a cada sitio a tener un scroll moment ni convertir recursos de moda en prohibiciones.

Para una experiencia narrativa, explorar una frase que describa su momento distintivo. Comparar montaje, cambios de escala, tipografía, máscaras, profundidad, recorrido, continuidad entre escenas y medios auténticos. Puede haber varios momentos si la narrativa lo necesita. Evitar repetir reveals uniformes o efectos que compitan con contenido y acciones.

## Del concepto al comportamiento

- Describir disparador, estado inicial, estados clave, transiciones, permanencia legible, cierre y reversibilidad. Para scroll, mapear progreso y comprobar ida/vuelta, saltos y final de escenas.
- Coordinar qué lidera, qué sigue, qué permanece quieto; para controles, elegir timing y easing según propósito, frecuencia, interacción y contexto, no según un valor universal.
- Probar encuadre y composición de desktop y móvil por separado cuando los medios lo requieran. No ocultar información importante ni secuestrar el scroll. Ofrecer alternativa estática o reducida, sin hover obligatorio y respetando teclado y tacto.

## Viabilidad posterior a la idea

Preferir CSS y capacidades nativas si resuelven la intención; evaluar WAAPI, Motion, GSAP, canvas, SVG o WebGL cuando exista justificación técnica. No instalar dependencias ni modificar motores sin autorización. Reutilizar un motor de scroll o animación existente en lugar de duplicarlo; evitar bucles competidores y trabajo innecesario por frame. Medir layout, paint, memoria y recursos relevantes; usar transform/opacity cuando corresponda, sin afirmaciones absolutas sobre aceleración.

No descartar un concepto por complejidad supuesta en exploración. En laboratorio, clasificar el efecto como demostrado, viable condicionado o no comprobado y proponer una alternativa segura. Usar assets autorizados, optimizados y datos editables cuando sean requeridos.

## Evidencia

Ver la animación en ejecución o secuencia, incluidos estados intermedios, interrupción, reversa, scroll rápido, móvil y movimiento reducido. En scroll continuo tomar muestras en 0/25/50/75/100% más los intervalos donde cambian escenas; ajustar al contenido, no confundir capturas con una prueba de fluidez. Probar dispositivo físico representativo antes de afirmar rendimiento real; conservar poster/fallback y registrar límites.

Fuentes opcionales y metodología de consulta: [research.md](research.md). En proyectos con requisitos temporales, ver [exploration.md](exploration.md).
