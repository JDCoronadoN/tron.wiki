# Matriz de Trazabilidad - TRON

| Requisito | Caso de Uso | Caso de Prueba | Función/Clase | Resultado Esperado |
|-----------|-------------|----------------|---------------|-------------------|
| **RF-001** | UC-01 | TC-001 | `show_logo_scene()` | Logo aparece, transición a menú |
| **RF-003** | UC-03 | TC-003 | `PlayerController.handle_input()` | Moto responde a controles |
| **RF-004** | UC-04 | TC-004 | `LightTrail.collision_check()` | Colisión detecta eliminación |
| **RF-007** | UC-07 | TC-007 | `GameManager.game_loop()` | Partida completa funcional |
| **RF-008** | UC-08 | TC-008 | `AIController.calculate_behavior()` | IA muestra comportamiento diferenciado |
| **RNF-001** | UC-15 | TC-015 | `PerformanceMonitor.check_fps()` | FPS ≥60 en 95% del tiempo |
| **RNF-003** | UC-17 | TC-017 | `UXMetrics.first_win_time()` | Victoria inicial <5 minutos |