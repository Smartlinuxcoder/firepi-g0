# FirePi-G0

![pcb](images/pic.png)

Small, minimal stm32g0/c0 devboard.

I oftentimes need a small devboard to attach some sensors to, and this packs a fair amount of performance in a really small form factor.

### Features
- **Microcontroller**: STM32G030F6P6TR (can be switched with any STM32G0/C0 in a TSSOP-20 package)
- **Lighting**:
  - 1× User Green 0603 LED (Connected to PB7)
- **IO**: 2x11P 2.54mm headers
- **Power**:
  - LDO to 3v3@600mA
  - USB-C input
- **Programming**: SWDIO, SWCLK, NRST pins broken out

## Schematic
![alt text](images/image1.png)

## Pcb
![alt text](images/image2.png)


## File tree
 
```
firepi-g0/
├── pcb/
│   ├── firepi g0.eprj     # EasyEDA Pro project
│   ├── schematic.pdf      # Schematic PDF export
│   └── pcb.pdf            # PCB layout PDF export
├── production/
│   └── gerbers.zip        # pre-exported Gerber files
├── images/
│   ├── pic.png
│   ├── image1.png
│   └── image2.png
├── bom.csv                # Bill of Materials (formatted for LCSC)
└── readme.md              # This file!
```
 
---
 

## Order your own
 
This repo contains the pre-exported files so you can go straight to ordering it.
Otherwise, feel free to edit the Easyeda Pro project inside the pcb/ folder.
 

### Fast order
 
1. Grab the Gerbers from [`production/gerbers.zip`](production/gerbers.zip)
2. Upload the zip to your PCB fab


### Getting the Components
 
1. Open [`bom.csv`](bom.csv)
2. Go to [lcsc.com](https://lcsc.com) → *BOM Tool* → upload `bom.csv`
3. Order it
> To program it, you also need an ST-LINK programmer, it's 5$ on AliExpress
 
### Notes

- Some components are 0402s, a hot plate/hot air gun is recommended
- You may change the MCU, the pcb is compatible with all STM32G0 and STM32C0 models in the TSSOP-20 form factor

---
 
## Bill of Materials & Cost
 
| Item | Source | Cost |
|---|---|---|
| PCB (5x)+ Stencil | JLCPCB | $20,02 |
| SMT components | LCSC | $16.79 |
| ST-LINK programmer | AliExpress | $5.00 |
| **Total (approx.)** | | **$41.81** |
  
---
 
## Programming
 
The STM32 is programmed via the exposed pins on the board, Pin 9 and Pin 10 on the left side, and Pin 6 on the right side.
 
### Programming pads
 
| Pad | Pin |
|---|---|
| `SWDIO` | 9 left side |
| `SWCLK` | 10 left side |
| `NRST` | 6 right side |
| `3V3` | 4 right side |
| `GND` | 5 right side |
  
---
 
## License
This project is licensed under GNU GPL V3