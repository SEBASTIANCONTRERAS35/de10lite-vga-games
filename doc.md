# Proyecto de Videojuegos Retro en FPGA DE10-Lite

**Diseño Digital VLSI: Proyecto Final**

---

## Tabla de Contenidos

1. [Arquitectura del Sistema](#1-arquitectura-del-sistema)
2. [Calendario del Proyecto](#2-calendario-del-proyecto-6-semanas)
3. [Checkpoints y Reuniones](#3-checkpoints-y-reuniones)
4. [Notas Importantes](#4-notas-importantes)

---

## 1. ARQUITECTURA DEL SISTEMA

### 1.1 Visión General del Sistema

El proyecto implementa dos videojuegos retro jugables en la FPGA DE10-Lite con salida VGA 640×480. La arquitectura sigue un diseño modular jerárquico con tres capas principales:

**Capa de Hardware/Interface** → **Capa de Motor Gráfico** → **Capa de Lógica de Juegos**

### 1.2 Diagrama de Bloques Principal

```
┌─────────────────────────────────────────────────────────────┐
│                    MÓDULO TOP (top_level)                    │
│                                                               │
│  ┌──────────────┐    ┌──────────────┐    ┌───────────────┐ │
│  │   CLK_DIV    │───→│  VGA_SYNC    │───→│  VGA_OUTPUT   │ │
│  │  (25 MHz)    │    │  GENERATOR   │    │  (RGB 4-bit)  │ │
│  └──────────────┘    └──────────────┘    └───────────────┘ │
│                                                               │
│  ┌──────────────┐    ┌──────────────┐    ┌───────────────┐ │
│  │   DEBOUNCE   │───→│ GAME_SELECT  │───→│   GAME_FSM    │ │
│  │   (Buttons)  │    │    (MUX)     │    │  (Active Game)│ │
│  └──────────────┘    └──────────────┘    └───────────────┘ │
│                            │                      │          │
│  ┌──────────────┐         │                      │          │
│  │  PWM_SOUND   │←────────┴──────────────────────┘          │
│  │   MODULE     │                                            │
│  └──────────────┘                                            │
│                                                               │
│  ┌──────────────┐    ┌──────────────┐                       │
│  │ 7-SEG SCORE  │    │  COLLISION   │                       │
│  │   DISPLAY    │    │   DETECTOR   │                       │
│  └──────────────┘    └──────────────┘                       │
└─────────────────────────────────────────────────────────────┘
```

### 1.3 Módulos Principales

#### A. Motor de Visualización VGA

##### **CLK_DIVIDER**
- **Entrada:** CLK 50 MHz (DE10-Lite)
- **Salida:** CLK_VGA 25 MHz (pixel clock para 640×480@60Hz)
- **Función:** Divisor de frecuencia para timing VGA

##### **VGA_SYNC_GENERATOR**
- Genera señales H_SYNC y V_SYNC
- Contadores para posición X (0-799) y Y (0-524)
- Define zona visible (640×480)
- Señales de blanking (H_BLANK, V_BLANK)
- Frame trigger para actualización de lógica

##### **PIXEL_RENDERER**
- Mapea objetos de juego a píxeles en pantalla
- Buffer de frame o generación directa
- Multiplexor de capas: Fondo → Objetos → HUD
- Salida RGB (4 bits por canal = 12 bits total)

##### **HUD_DISPLAY**
- Renderiza puntaje, vidas, nivel
- Generador de caracteres (ROM de fuentes)
- Área reservada (ej: primeras 40 líneas)

#### B. Control de Entrada

##### **DEBOUNCE_MODULE** (para cada botón)
- Anti-rebote por contador/timer
- Tiempo estabilización: ~20ms
- Detectores de flanco (rising/falling edge)
- Salidas: btn_pressed, btn_released

##### **INPUT_CONTROLLER**
- Mapeo de 5 botones: UP, DOWN, LEFT, RIGHT, A(ROTATE)
- Registro de estado actual
- Interface estandarizada para módulos de juego

#### C. Lógica de Juegos (2 juegos)

##### **GAME_SELECTOR_FSM**

```
Estados:
┌─────────┐     ┌─────────┐     ┌─────────┐
│  MENU   │────→│ GAME_1  │────→│ GAME_2  │
└─────────┘     └─────────┘     └─────────┘
     ↑              │                │
     └──────────────┴────────────────┘
```

##### **JUEGO 1: SNAKE (ejemplo)**

**Submódulos:**
- **Snake_FSM:** INIT → PLAYING → GAME_OVER
- **Snake_Body:** Array de posiciones (X,Y)
- **Food_Generator:** LFSR para posición aleatoria
- **Collision_Checker:** Auto-colisión, paredes, comida
- **Score_Counter:** Incremento por comida

**Actualización:** Cada N ticks (velocidad ajustable)

##### **JUEGO 2: PONG (ejemplo)**

**Submódulos:**
- **Pong_FSM:** INIT → PLAYING → POINT_SCORED → GAME_OVER
- **Paddle_Controller:** Movimiento jugador/IA
- **Ball_Physics:** Posición, velocidad, rebotes
- **Collision_Checker:** Paddle, paredes
- **Score_Manager:** Jugador 1 y 2

#### D. Sistema de Colisiones

##### **COLLISION_DETECTOR** (genérico)
- **Entrada:** Coordenadas de objetos (X, Y, ancho, alto)
- **Método:** Overlapping bounding boxes
- **Salida:** Señales de colisión booleanas
- **Implementación:** Comparadores combinacionales

#### E. Sistema de Audio PWM

##### **PWM_SOUND_GENERATOR**

**6+ eventos sonoros:**
1. Inicio de juego
2. Movimiento/acción
3. Colisión válida
4. Colisión perdida
5. Punto/nivel completado
6. Game Over

- Divisor de frecuencia para tonos
- Duración controlada por contador
- Salida: 1-bit PWM al pin de audio

##### **SOUND_EVENT_TRIGGER**
- Interface entre lógica de juego y generador PWM
- Queue/multiplexor de eventos simultáneos

#### F. Display de Puntaje (7-Segmentos)

##### **SEVEN_SEG_DECODER**
- 4 displays para puntaje
- Multiplexado temporal (scan rate ~200Hz)
- Decodificador BCD a 7-segmentos
- Muestra: puntos, vidas, nivel

#### G. Características de Nivel

##### **Opción 1: MENU_ANIMATOR**
- Transición animada entre menú y juegos
- Efectos: fade, slide, sprite animation
- State machine para secuencia de animación

##### **Opción 2: AI_OPPONENT** (para Pong)
- Seguimiento simple de pelota
- Velocidad/error ajustable para dificultad
- State machine: TRACK → MOVE → STOP

### 1.4 Interfaces entre Módulos

#### Clock Domain
- **CLK_50MHz:** Lógica principal, FSMs, contadores
- **CLK_25MHz:** VGA pixel clock
- **Sincronización:** señal VSYNC como "frame tick"

#### Señales de Control Principales

```vhdl
-- Desde Input a Games
btn_up, btn_down, btn_left, btn_right, btn_a : std_logic;

-- Desde VGA Sync a todos
h_pos, v_pos : integer range 0 to 1023;
video_on : std_logic;
frame_tick : std_logic;

-- Desde Game a Renderer
game_objects : array of (x, y, width, height, color);
current_score, lives : integer;

-- Desde Game a Sound
sound_event : std_logic_vector(2 downto 0);
sound_trigger : std_logic;
```

### 1.5 Gestión de Recursos FPGA

#### Memoria
- ROM para fuentes de caracteres (~2KB)
- ROM para sprites (opcional, ~4-8KB)
- RAM para frame buffer (opcional: 640×480×4bits = 150KB) o generación directa
- Registros para estado de juego (<1KB)

#### Lógica
- FSMs: ~500 LEs estimados
- VGA Generator: ~200 LEs
- Renders: ~1000-2000 LEs
- Colisiones: ~300 LEs
- **Total estimado:** ~3000-4000 LEs (DE10-Lite tiene 49,760 LEs)

### 1.6 Estrategia de Timing

1. **Dominio VGA:** 25 MHz, timing crítico para sincronismos
2. **Dominio Lógica:** 50 MHz, actualización en VSYNC
3. **Separación:** Lógica de juego NO cambia durante scanline activo
4. **Buffers:** Double-buffering si se usa RAM de frame

---

## 2. CALENDARIO DEL PROYECTO (6 Semanas)

### SEMANA 1: Propuesta y Arquitectura Base
**Fecha sugerida:** 20-26 Octubre 2025

#### Objetivos:
- ✅ Selección definitiva de los 2 juegos
- ✅ Diagrama de bloques completo del sistema
- ✅ Especificación de interfaces entre módulos
- ✅ División de trabajo entre integrantes del equipo

#### Entregables internos:
- Documento de arquitectura (este documento)
- Lista de módulos VHDL a implementar
- Asignación de responsabilidades

#### División de trabajo (3 personas):

### **Persona 1: VGA & Graphics Lead** (~35-40 pts)
**Módulos principales:** `clk_divider.vhd`, `vga_sync_generator.vhd`, `pixel_renderer.vhd`, `hud_display.vhd`, `seven_seg_decoder.vhd`

**Timeline semanal:**
- **Semana 1:** Diseño de arquitectura VGA, especificación de interfaces, testbenches iniciales
- **Semana 2:** CLK_DIVIDER + VGA_SYNC_GENERATOR + test pattern básico en hardware
- **Semana 3:** PIXEL_RENDERER completo + HUD_DISPLAY con fuentes de caracteres
- **Semana 4:** SEVEN_SEG_DECODER + optimización de rendimiento gráfico
- **Semana 5:** Refinamiento visual, efectos de transición, ayuda en debugging de integración
- **Semana 6:** Testing visual completo, documentación de subsistema gráfico

**Puntos:** VGA display engine (20 pts) + arquitectura (~10 pts) + demo (~10 pts)

---

### **Persona 2: Game Logic & Input Lead** (~35-40 pts)
**Módulos principales:** `debounce.vhd`, `input_controller.vhd`, `game_snake.vhd` o `game_breakout.vhd`, `collision_detector.vhd`, `pwm_sound_generator.vhd`

**Timeline semanal:**
- **Semana 1:** Diseño de FSM del Juego A, especificación de colisiones, mock-ups
- **Semana 2:** DEBOUNCE_MODULE + INPUT_CONTROLLER + testbenches de entrada
- **Semana 3:** Juego A completo (FSM + lógica + colisiones) - milestone crítico
- **Semana 4:** PWM_SOUND_GENERATOR con 6 eventos sonoros distintos
- **Semana 5:** Refinamiento de jugabilidad, balanceo de dificultad, pulido de audio
- **Semana 6:** Testing exhaustivo de Juego A, documentación de controles y mecánicas

**Puntos:** Base functionality (10 pts) + arquitectura (~10 pts) + audio (~5 pts) + demo (~10 pts)

---

### **Persona 3: Game Integration & Systems Lead** (~35-40 pts)
**Módulos principales:** `game_selector_fsm.vhd`, `game_pong.vhd` o `game_tetris.vhd`, `top_level.vhd`, `DE10_Lite.qsf`

**Timeline semanal:**
- **Semana 1:** Diseño de FSM del Juego B, diseño del menú, especificación de feature avanzado
- **Semana 2:** Esqueleto de `top_level.vhd`, configuración inicial de Quartus, asignación de pines
- **Semana 3:** GAME_SELECTOR_FSM + menú básico funcional, ayuda en debugging de Juego A
- **Semana 4:** Juego B completo (FSM + lógica + colisiones) - milestone crítico
- **Semana 5:** Feature avanzado (menú animado O modo 2P/AI), integración final de todos los módulos
- **Semana 6:** Testing de integración, análisis de timing en TimeQuest, debugging final

**Puntos:** Base functionality (10 pts) + advanced feature (10 pts) + arquitectura (~10 pts) + demo (~10 pts)

---

### **Trabajo Colaborativo (todas las semanas):**

**Semana 1 (Todos):** Definición de interfaces, especificación de señales, creación de tipos VHDL compartidos

**Semana 2 (Todos):** Integración temprana en `top_level.vhd` (P3 coordina), testing de módulos base

**Semana 3 (P1+P2):** Integración de Juego A con sistema gráfico, debugging visual
**Semana 3 (P3):** Preparación de infraestructura para Juego B

**Semana 4 (P2+P3):** Integración de audio con ambos juegos, testing de cambio de juegos
**Semana 4 (P1):** Optimización de rendimiento gráfico

**Semana 5 (Todos):** Integración completa, testing exhaustivo, verificación de timing

**Semana 6 (Todos):** Preparación de demo (video), redacción de reporte técnico (distribuir secciones), manual de usuario

---

### **Interfaces Críticas:**
- **P1 → P2/P3:** Señales VGA (`h_pos`, `v_pos`, `video_on`, `frame_tick`)
- **P2 → P3:** Entradas debounced (`btn_up`, `btn_down`, `btn_left`, `btn_right`, `btn_a`)
- **P2 → P1/P3:** Módulo `collision_detector` (compartido entre juegos)
- **P2/P3 → P1:** Objetos del juego (`game_objects`, `current_score`, `lives`)
- **P3 → P1/P2:** Señal de juego activo (`current_game: std_logic_vector(1 downto 0)`)

---

### **Reuniones de Sincronización:**
- **Lunes:** Planning semanal, revisión de interfaces, asignación de tareas de integración
- **Jueves:** Revisión de avances, resolución de conflictos de interfaces, debugging colaborativo
- **Domingos:** Testing conjunto en hardware, verificación de milestones

---

### SEMANA 2: Motor Base y Módulos Comunes
**Fecha sugerida:** 27 Octubre - 2 Noviembre 2025

#### Objetivos:
- ✅ Implementar y verificar motor VGA (640×480@60Hz)
- ✅ Módulos de debounce funcionales
- ✅ Timers/divisores de reloj
- ✅ Primera prueba en hardware: patrón de test en VGA

#### Tareas específicas:
- **Día 1-2:** CLK_DIVIDER (50→25MHz), VGA_SYNC_GENERATOR
- **Día 3-4:** DEBOUNCE_MODULE (los 5 botones), testbench
- **Día 5-7:** PIXEL_RENDERER básico (colores sólidos, grilla)
- **Hardware test:** Mostrar colores de prueba, verificar sincronismos

#### 🎯 Hito: VGA funcionando con patrón de prueba en pantalla

---

### SEMANA 3: Juego A - Implementación Completa
**Fecha sugerida:** 3-9 Noviembre 2025

#### Objetivos:
- ✅ Implementar lógica completa del Juego A (ej: Snake)
- ✅ Sistema de colisiones funcional
- ✅ HUD con puntaje/vidas
- ✅ Integración con controles

#### Tareas específicas:
- **Día 1-2:** FSM del juego (INIT, PLAYING, GAME_OVER)
- **Día 3-4:** Lógica de movimiento y actualización
- **Día 5:** COLLISION_DETECTOR específico del juego
- **Día 6:** HUD_DISPLAY (puntaje en pantalla)
- **Día 7:** Testing completo, ajuste de velocidad

#### 🎯 Hito: Juego A completamente jugable en hardware

---

### SEMANA 4: Juego B y Refinamiento
**Fecha sugerida:** 10-16 Noviembre 2025

#### Objetivos:
- ✅ Implementar mecánica central del Juego B (ej: Pong)
- ✅ Sistema de selección de juegos
- ✅ Display 7-segmentos para puntaje
- ✅ Refinamiento del motor gráfico

#### Tareas específicas:
- **Día 1-3:** Lógica del Juego B, colisiones
- **Día 4:** GAME_SELECTOR_FSM (menú básico)
- **Día 5:** SEVEN_SEG_DECODER y conexión
- **Día 6-7:** Optimización de renders, corrección de bugs

#### 🎯 Hito: Dos juegos funcionales, conmutables

---

### SEMANA 5: Características de Nivel y Optimización
**Fecha sugerida:** 17-23 Noviembre 2025

#### Objetivos:
- ✅ Implementar característica de nivel elegida (menú animado o modo 2P/IA)
- ✅ Sistema de sonido PWM (6 eventos)
- ✅ Optimización de recursos y timing
- ✅ Debugging exhaustivo

#### Tareas específicas:
- **Día 1-3:** PWM_SOUND_GENERATOR + 6 sonidos
- **Día 4-5:** MENU_ANIMATOR o AI_OPPONENT
- **Día 6:** Análisis de timing (Quartus TimeQuest)
- **Día 7:** Optimización: reducir uso de LEs si necesario

#### 🎯 Hito: Sistema completo con todas las características

---

### SEMANA 6: Integración Final y Entregables
**Fecha sugerida:** 24-30 Noviembre 2025

#### Objetivos:
- ✅ Integración y testing final
- ✅ Grabación de video demo
- ✅ Redacción de reporte técnico
- ✅ Manual de usuario
- ✅ Limpieza y documentación del código

#### Tareas específicas:

**Día 1-2:** Testing exhaustivo, corrección de bugs finales

**Día 3:** Grabación de video demo (≤5 min)
- Intro del proyecto
- Demostración Juego A (inicio → juego → fin)
- Demostración Juego B (inicio → juego → fin)
- Características especiales

**Día 4-5:** Redacción del reporte técnico
- Arquitectura y diagramas
- Verificación y testing
- Uso de recursos FPGA
- Limitaciones y trabajo futuro

**Día 6:** Manual de usuario (1-2 páginas)
- Controles de cada juego
- Reglas y objetivos
- Puntuación

**Día 7:** Limpieza final
- Comentarios en código VHDL
- Organización del proyecto Quartus
- Verificación de entregables

#### 📦 Entregables finales:
1. ✅ Proyecto Quartus completo (.qpf, .qsf, archivos VHDL)
2. ✅ Manual de controles y reglas (1-2 páginas PDF)
3. ✅ Video demo (≤5 min, formato MP4)
4. ✅ Reporte técnico completo (15-20 páginas)

#### 📅 Fecha límite de entrega: 30 Noviembre 2025

---

## 3. CHECKPOINTS Y REUNIONES

### Reuniones de equipo recomendadas:
- **Lunes de cada semana:** Planning y asignación de tareas
- **Jueves de cada semana:** Revisión de avances y debugging
- **Domingo Semana 3:** Demo interna Juego A
- **Domingo Semana 4:** Demo interna Juego B
- **Miércoles Semana 6:** Revisión final pre-entrega

### Sesiones de asesoría con profesor:
- **Semana 2:** Revisión de arquitectura VGA
- **Semana 4:** Revisión de lógica de juegos
- **Semana 6:** Preparación para evaluación

---

## 4. NOTAS IMPORTANTES

### Documentación continua:
- Cada módulo debe tener comentarios claros en VHDL
- Mantener bitácora de decisiones de diseño
- Documentar problemas encontrados y soluciones

### Preparación para evaluación:
- ⚠️ **Todos los integrantes deben conocer TODO el proyecto**
- Preparar explicaciones de metodología usada
- Relación con teoría del curso
- Justificación de decisiones de diseño

### Backup y control de versiones:
- Commits frecuentes (Git recomendado)
- Backup del proyecto Quartus cada 2 días
- Versiones funcionales etiquetadas (v1.0-VGA, v2.0-Game1, etc.)

### Juegos recomendados:
Se recomienda empezar con juegos de colisiones simples:
- **Snake:** Ideal para aprender grillas y arrays
- **Pong:** Perfecto para física básica y rebotes
- **Tetris:** Más complejo, requiere rotación de piezas
- **Breakout:** Combina elementos de Pong con destrucción de bloques

### Recursos permitidos:
- Librerías estándar IEEE permitidas
- Documentar cualquier biblioteca externa usada
- Consultar documentación de DE10-Lite
- Revisar ejemplos de VGA en la web (con atribución)

---

## 5. RÚBRICA DE EVALUACIÓN (110 pts)

| Criterio | Puntos |
|----------|--------|
| Arquitectura y estilo (modularidad, FSMs, sincronismo) | 30 |
| Motor de visualización (VGA/LCD correcto, HUD/texto) | 20 |
| Funcionalidad base (dos juegos completos y jugables) | 20 |
| Demo y reporte (claridad, reproducibilidad, evidencia) | 30 |
| Nivel técnico (Característica de nivel integrada) | 10 |
| **TOTAL** | **110** |

---

## 6. RECURSOS Y REFERENCIAS

### Documentación DE10-Lite:
- Manual de usuario DE10-Lite
- Pin assignments y constraints
- Ejemplos de proyectos básicos

### Especificaciones VGA:
- Timing 640×480@60Hz
- Señales de sincronismo (H_SYNC, V_SYNC)
- Especificación de blanking intervals

### Herramientas:
- Intel Quartus Prime Lite
- ModelSim para simulación
- TimeQuest Timing Analyzer

### Ejemplos útiles:
- VGA controller básico en VHDL
- Debounce circuits
- PWM generators
- 7-segment decoders

---

**¡Éxito en el proyecto! 🎮🚀**

---

*Documento generado para el proyecto final de Diseño Digital VLSI*  
*Fecha de creación: 20 de Octubre de 2025*