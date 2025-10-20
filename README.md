# FPGA Retro Arcade

Retro arcade games implemented on FPGA DE10-Lite with VGA output (640×480@60Hz).

## Features

- 🎮 Two fully playable retro games
- 📺 VGA display with 12-bit color (640×480@60Hz)
- 🎵 PWM audio with 6+ sound effects
- 🎯 7-segment score display
- 🕹️ 5-button control interface
- 🎨 Animated menu system

## Hardware Requirements

- Intel DE10-Lite FPGA board (MAX 10)
- VGA monitor
- VGA cable
- USB cable for programming

## Controls

- **UP/DOWN/LEFT/RIGHT**: Movement
- **Button A**: Action/Rotate

## Project Structure

```
top_level
├── CLK_DIVIDER (50MHz → 25MHz)
├── VGA_SYNC_GENERATOR
├── PIXEL_RENDERER
├── GAME_SELECTOR_FSM
├── COLLISION_DETECTOR
├── PWM_SOUND_GENERATOR
└── Game modules
```

## Development

**Compile:**
```bash
quartus_sh --flow compile top_level
```

**Program FPGA:**
```bash
quartus_pgm -m jtag -o "p;output_files/top_level.sof"
```

**Simulate:**
```bash
vsim work.<testbench_name>
```

## Architecture

The system uses a modular three-layer architecture:

**Hardware Interface** → **Graphics Engine** → **Game Logic**

- Clock domains: 50MHz (logic) and 25MHz (VGA)
- Synchronization via VSYNC frame tick
- Direct pixel generation (no frame buffer)
- Generic collision detection system

## Technical Specifications

- **Logic Elements**: ~3000-4000 LEs (of 49,760 available)
- **Memory**: ~10KB ROM (fonts/sprites), <1KB registers
- **VGA Timing**: 25MHz pixel clock, standard 640×480@60Hz
- **Audio**: 1-bit PWM output
- **Display**: 4-digit 7-segment score display

## License

Academic project for VLSI Digital Design course.
