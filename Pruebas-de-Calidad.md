Estrategia de Pruebas de Software Implementada
------------------------------------------------------------------------------------------------------------------------------------------------
1. Pruebas Unitarias

Se ejecutaron pruebas unitarias a nivel de método y función sobre los componentes desarrollados por cada integrante del equipo, con el objetivo de validar la correctitud funcional de la lógica interna de forma aislada, minimizando dependencias externas.

+ Las pruebas unitarias abarcaron, según corresponda al módulo implementado:

+ Lógica de movimiento de entidades del juego.

+ Algoritmos de detección de colisiones.

+ Gestión y transición de estados del sistema.

+ Cálculo del puntaje y validación de reglas del juego.

+ Procesamiento de eventos generados por las acciones del jugador.

+ Estas pruebas permitieron identificar errores lógicos tempranos antes de la integración.
------------------------------------------------------------------------------------------------------------------------------------------------
2. Pruebas de Caja Blanca

Se aplicaron pruebas de caja blanca basadas en el análisis del flujo de control del código, aprovechando el conocimiento del desarrollador sobre la estructura interna del sistema.

Durante esta etapa se verificó:

+ La correcta evaluación de las expresiones condicionales (if / else).

+ El comportamiento esperado de los bucles de ejecución principales del juego.

+ La ejecución de los caminos lógicos críticos del sistema.

+ El manejo consistente de los estados del juego (INITIAL, PLAYING, GAME_OVER).

Cada desarrollador aseguró que los caminos de ejecución relevantes de su módulo sean recorridos al menos una vez, garantizando una cobertura lógica mínima.
------------------------------------------------------------------------------------------------------------------------------------------------
3. Pruebas de Manejo de Errores y Excepciones

+ Se realizaron pruebas orientadas a validar la robustez y tolerancia a fallos del sistema, verificando que los componentes desarrollados:

+ Gestionen correctamente valores inválidos o condiciones inesperadas.

+ Controlen adecuadamente las excepciones generadas durante la ejecución.

+ Eviten la propagación de errores críticos que puedan provocar la detención del juego o estados inconsistentes.
------------------------------------------------------------------------------------------------------------------------------------------------
4. Pruebas de Integración Básica

Se ejecutaron pruebas de integración de bajo nivel para verificar la correcta interacción entre los módulos desarrollados y los componentes existentes del sistema.

+ Estas pruebas permitieron confirmar que:

+ Las interfaces entre módulos son compatibles.

+ No existen conflictos con el código desarrollado por otros integrantes del equipo.

+ El sistema compila y se ejecuta correctamente previo al registro de cambios en el repositorio Git.
------------------------------------------------------------------------------------------------------------------------------------------------
5. Pruebas Funcionales Manuales

Se realizaron pruebas funcionales manuales mediante la ejecución directa del videojuego, con el fin de validar el comportamiento observable del sistema en condiciones normales de uso.

Durante estas pruebas se evaluó:

+ La correcta ejecución de las funcionalidades implementadas.

+ La respuesta del sistema ante las entradas del jugador.

+ La estabilidad general del juego durante sesiones de ejecución controladas.

+ Estas pruebas complementaron las pruebas técnicas, proporcionando una validación final del comportamiento del sistema.

Conclusión Técnica

La aplicación de esta estrategia de pruebas permitió detectar defectos tempranos, asegurar la coherencia lógica del sistema y garantizar un nivel aceptable de calidad del software, acorde a las exigencias del proyecto académico y a los principios de aseguramiento de la calidad.