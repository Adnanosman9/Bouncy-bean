<img width="941" height="508" alt="Screenshot 2026-12-17 232649" src="https://github.com/user-attachments/assets/1ed42bcb-33bf-4340-96bd-bf3092ab4101" />

## Bouncy Bean

### This is a simple keyboard in normal layout

This has 44 keyys. 

## Summary of specs

* Brain - It has a pico as braim as it has enough pins for a large keyboard
* Firmware - It uses QMK firmware built with QMK MSYS
* Keys - It has 44 keys

## Layout

This keyboard is built in a normal QWERTY layout and it has 44 keys. 

The layout was built using [Keyboard Laoyt Editor](https://www.keyboard-layout-editor.com/#/)

<img width="4096" height="1323" alt="image" src="https://github.com/user-attachments/assets/8fa11b3b-fc21-4069-81f5-088c5d2dc42f" />


Sketches for this layout are built using [swillkb](http://builder.swillkb.com/)

## The board

The board schematic and PCB is made in KiCAD 10.

Tried to keep all files minimalistic and easy to understand.

### Schematic

<img width="1204" height="838" alt="image" src="https://github.com/user-attachments/assets/402d49c7-5525-40a0-a2fb-6d5df988b71c" />

The schematic has all the details you need to understand it.

I tried to keep all the things minimalistic and not messy

<img width="814" height="884" alt="Screenshot 2026-12-17 151115" src="https://github.com/user-attachments/assets/3642b595-2e7f-49ff-b6a6-2505186ba2cf" />


### PCB

The board is made in PCB editor of KiCAD

The layout is arranged using Kb placer plugin.

<img width="962" height="448" alt="Screenshot 2026-12-17 232802" src="https://github.com/user-attachments/assets/74d5b6e2-93f4-4edb-b2a3-c2f05d7b955f" />

<img width="864" height="413" alt="image" src="https://github.com/user-attachments/assets/b1e8970a-4cc9-4d8f-9fd2-85542b3028aa" />


## The enclosure

The case to hold the keyboard is built using Fusion 360

This keyboard uses a sandwich mount mechanism.

The wall of the case is 5mm (2mm inner edge and 3mm outer edge)

It has 3 parts

* Case
* Switch layer: The layer that holds the PCB hanging with switches attached
* Top layer: The layer that holds the switch layer attached with the case.


<img width="941" height="508" alt="Screenshot 2026-12-17 232649" src="https://github.com/user-attachments/assets/66e4647d-02a6-4109-b37c-7dddb07c547a" />


### Case

<img width="500" height="354" alt="Screenshot 2026-12-17 222724" src="https://github.com/user-attachments/assets/1701b30c-26d3-4dd0-87a0-eac650dccbea" />

### Switch layyer

<img width="773" height="348" alt="Screenshot 2026-12-17 222633" src="https://github.com/user-attachments/assets/43c637fb-41cd-4577-90e3-290c122505c7" />

### Top layer 

<img width="1513" height="936" alt="image" src="https://github.com/user-attachments/assets/e7ccd14f-e0bf-416f-9e43-21a5f1bf72a7" />

## Note before making it

Make the switch layer with any transparent element like acrylic or glass cause the lights are under this layer. 

Use transparent switches cause the lights are beloew the switches. 

## Keyboard Bill of Materials


| Type | Product | Reason | Link | Number | Price (in USD) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| MCU | Raspberry Pi Pico | This is the main head | [RoboticsBD](https://store.roboticsbd.com/raspberry-pi/1599-raspberry-pi-pico-robotics-bangladesh.html) | 1 | $7 |
| Switches | 3 PIN RK 35 PCS BOX SWITCH | Main switch of the keyboard | [Vibe Gaming](https://vibegaming.com.bd/product/royal-kludge-coffee-3-pin-rk-35-pcs-box-switch/) | 2 (one box has 35 switches and I need 44) | $24 |
| LEDs | SK6812 MINI-E | Light source under the keys | [Daraz](https://www.daraz.com.bd/products/100pcs-sk6812-mini-e-rgb-similar-with-ws2812b-sk6812-3228-pixel-led-chip-individually-addressable-full-color-dc5v-i331770321.html) | 1 packet (open pieces are not available) | $15 |
| Diodes | 1N4148 SMD - SOD 123 | For column and row connection | [Daraz](https://www.daraz.com.bd/products/100pcs-schottky-diodes-smd-diode-0805-sod-123-1n5819-1n4007-1n4148-sod123-sod-323-1206-1n4148ws-1n5819ws-b5819ws-sod323-i1613397264-s12729157906.html) | 1 | $3 |
| Capacitors | 100nF C0805 | Decoupling capacitor | [Daraz](https://www.daraz.com.bd/products/-i1576941323-s12652482828.html) | 1 packet | $4 |
| Bulk Capacitor | 100uF C0805 | Bulk capacitor | [LCSC](https://www.lcsc.com/product-detail/C141660.html) | 1 | $0.39 |
| Level shifter | 74AHCT1G125 | To glow the LEDs | [LCSC](https://www.lcsc.com/product-detail/C151417.html) | 1 (minimum 5 pieces) | $1.82 |
| Resistor | 330Ω SMD 0805 | For LEDs | [LCSC](https://www.lcsc.com/product-detail/C19701189.html) | 1 | $0.53 |
| Screws | M2x12 mm | To hold all the printed parts together | [BDTronics](https://www.bdtronics.com/m2-carbon-steel-phillips-ultra-thin-flat-head-screw.html) | 4 (minimum 10 pieces order) | $1.00 |
| PCB | JLCPCB | To hold the keys | [JLCPCB](https://jlcpcb.com/) | 1 | $44 |
| Physical parts | Locally printed | Main case | - | Case, Top, and switch layer | $10 (expected) |
| **Total** | | | | | **$110.74** |



# Tool summery and inspiration

This keyboard is a hobby project inspired by the unique and pretty design of 60% keyboards. 

Tools I have used
- [KiCAD](https://www.kicad.org/)
- [Fusion 360](https://www.autodesk.com/products/fusion-360/overview)
- [Keyboard Laoyt Editor](https://www.keyboard-layout-editor.com/#/)
- [swillkb](http://builder.swillkb.com/)
