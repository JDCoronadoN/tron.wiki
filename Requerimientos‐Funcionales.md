# Requisitos Funcionales (RF) - TRON

| Número | Nombre | Descripción | Tipo | Fuente | Prioridad | Criterio de Aceptación | Dependencias | Estado |
|--------|---------|-------------|------|--------|-----------|------------------------|--------------|--------|
| **RF-001** | Cinemática Inicial | Sistema debe mostrar logo con transición al menú principal | Requisito | Doc. TRON p.5-7 | ALTA | Al iniciar el juego, aparece logo con glow y sonido, transición a menú con cualquier tecla | Ninguna | Pendiente |
| **RF-002** | Menú Principal | Interfaz con opciones: Jugar, Opciones, Licencia, Salir | Requisito | Doc. TRON p.5-6 | ALTA | Menú muestra 4 opciones claras, selección lleva a funcionalidad correspondiente | RF-001 | Pendiente |
| **RF-003** | Controles Básicos | Movimiento moto con WASD/mando, acelerar/frenar | Requisito | Doc. TRON p.8-12 | ALTA | Jugador controla moto en todas direcciones, aceleración y freno funcionan correctamente | RF-002 | Pendiente |
| **RF-004** | Sistema Estela Luz | Crear estela que elimina al contacto, toggle activación | Requisito | Doc. TRON p.12-13 | ALTA | Estela visible, colisión elimina jugador/rival, toggle activa/desactiva estela | RF-003 | Pendiente |
| **RF-005** | Cámara 3ra Persona | Vista trasera elevada ajustable con mouse/joystick | Requisito | Doc. TRON p.8 | ALTA | Cámara sigue moto desde ángulo trasero/elevado, rotación controlada por usuario | RF-003 | Pendiente |
| **RF-006** | Puntuación Básica | Sistema de puntos: victoria + bonos por eliminaciones | Requisito | Doc. TRON p.13 | Media | Victoria asigna 1 punto, bonos por eliminaciones/supervivencia >X segundos | RF-004 | Pendiente |
| **RF-007** | Loop Jugabilidad | Spawn en arena, encerrar rivales, último en pie gana | Requisito | Doc. TRON p.13 | ALTA | Partida inicia con jugadores en arena, colisión con estela elimina, gana último superviviente | RF-003, RF-004 | Pendiente |
| **RF-008** | IA Enemigos Básica | Comportamiento que evoluciona (evitar → predecir) | Requisito | Doc. TRON p.13 | ALTA | Enemigos muestran comportamiento diferenciado por nivel | RF-007 | Pendiente |
| **RF-009** | Trampas Entorno | Escaleras espirales, rampas múltiples niveles | Requisito | Doc. TRON p.13 | Media | Elementos de entorno afectan movimiento y estrategia | RF-007 | Pendiente |
| **RF-010** | Habilidades Arcade | Corta-rastro (+velocidad) y toggle estela avanzado | Requisito | Doc. TRON p.14 | Baja | Modo Arcade incluye habilidades especiales funcionales | RF-004 | Pendiente |
| **RF-011** | Estados Juego | Flujo completo: inicio → menú → juego → pausa → salir | Requisito | Doc. TRON p.14 | ALTA | Transiciones correctas entre todos los estados definidos | RF-002 | Pendiente |
| **RF-012** | HUD In-Game | Contador rivales vivos + velocidad en esquinas | Requisito | Doc. TRON p.17 | ALTA | Información visible y actualizada en tiempo real durante partida | RF-007 | Pendiente |
| **RF-013** | Sistema Logros | Desbloqueo por: último en pie, cero giros, encierro perfecto, etc. | Requisito | Doc. TRON p.22-23 | Media | Logros se desbloquean automáticamente al cumplir condiciones específicas | RF-007 | Pendiente |
| **RF-014** | Gestión Assets 3D | Carga y renderizado de modelos: motos, arena, personajes | Requisito | Doc. TRON p.24-35 | ALTA | Assets se cargan sin errores, renderizan correctamente con estilo neon definido | Ninguna | Pendiente |