# pimoco Hardware

## License

These hardware designs are licensed under [CERN Open Hardware License Version 2 - Strongly Reciprocal](./License)


## Latest version

The latest pimoco hardware is a stripboard with three Trinamic TMC5160 breakout boards, a 10 MHz crystal oscillator and a LM2576-based 5V/3A voltage regulator to feed the Raspberry Pi via GPIO pins. It is designed to fit atop a Raspberry Pi 4 with an additional riser header to clear the heatsinks below.

![Stripboard with crystal oscillator and voltage regulator - top view](./images/stripboard-osc-regulator-top.jpg)

![Stripboard with crystal oscillator and voltage regulator - bottom view](./images/stripboard-osc-regulator-bottom.jpg)


## Bill of materials

| Vendor item    | Digikey item | Name                                | Quantity     |
|----------------|--------------|-------------------------------------|-------------:|
| TMC5160-BOB    | 1460-1250-ND | BREAKOUTBOARD WITH TMC5160          |            3 |
| EEU-FC1J151    | P10344-ND    | CAP ALUM 150UF 20% 63V RADIAL       |            3 |
| DLS1XS5AK40X   | 626-1561-ND  | CONN D-SUB RCPT 9POS R/A SLDR       |            3 |
| PJ-037AH       | CP-037AH-ND  | CONN PWR JACK 2X5.5MM SOLDER        |            1 |
| 4527           | 36-4527-ND   | FUSE HLDR CARTRIDGE 250V 5A PCB     |            1 |
| 0217005.HXP    | F2395-ND     | FUSE GLASS 5A 250VAC 5X20MM         |            1 |
| 100SP1T2B4M6QE | EG2362-ND    | SWITCH TOGGLE SPDT 5A 120V          |            1 |
| SB540          | SB540FSCT-ND | DIODE SCHOTTKY 40V 5A DO201AD       |            1 |
| PPTC202LFBN-RC | S6104-ND     | CONN HDR 40POS 0.1 TIN PCB          |            1 | 
|                |              | 4-pin crystal oscillator 10 MHz     |            1 |
|                |              | LM2576-5.0                          |            1 |
|                |              | Heatsink for LM2576-5.0             |            1 |
|                |              | Capacitor 100 uf 50V                |            1 |
|                |              | Capacitor 1000 uf 50V               |            1 |
|                |              | Inductivity 100 uh 3A               |            1 |
|                |              | Schottky diode 1N 5822              |            1 |
|                |              | Raspberry Pi GPIO header riser      |            1 |
|                |              | Stripboard                          |            1 |
|                |              | GY-GPS6Mv2 Neo6M GPS breakout board | (optional) 1 |

I sourced the initial items from Digikey because they had availability. Since then, I have added additional items from my drawers and local suppliers. Creating one BOM which you can one-click order from a vendor is on my list.

pimoco is designed to work with a Raspberry Pi 4. Get the 8 GB model just in case you want to run live stacking later.


## New Wiring (candidate for addressing #32, to be validated)

| Device connection                       | Function            |Header|Pin| Function            | Device connection                      |
|----------------------------------------:|--------------------:|-----:|--:|---------------------|----------------------------------------|
| TMC5160, Osc VCC & GPS VCC_IO           | 3.3v Power          |     1|  2| 5v Power            | 5v regulator circuit out, after 100 uh |
| TMC5160 dev 2,3 SDI                     | GPIO  2 SPI3 MOSI   |     3|  4| 5v Power            | N.c.                                   |
| TMC5160 dev 2,3 SCK                     | GPIO  3 SPI3 SCLK   |     5|  6| Ground              | TMC5160, Osc GND & GPS GND             |
| Optional DS18B20 temp sensor            | 1-wire              |     7|  8| GPIO 14 UART0 TX    | Optional GPS Rx                        |
| N.c.                                    | Ground              |     9| 10| GPIO 15 Uart0 RX    | Optional GPX Tx                        |
| N.c.                                    | GPIO 17             |    11| 12| GPIO 18 SPI1 CE0    | N.c.                                   |
| TMC5160 device 0 DIAG0                  | GPIO 27             |    13| 14| Ground              | N.c.                                   |
| TMC5160 device 1 DIAG0                  | GPIO 22             |    15| 16| GPIO 23             | TMC5160 device 2 DIAG0                 |
| N.c.                                    | 3v3 Power           |    17| 18| GPIO 24 SPI3 CE1    | Optional TMC5160 device 3 CSN          |
| TMC5160 device 0,1 SDI                  | GPIO 10 SPI0 MOSI   |    19| 20| Ground              | N.c.                                   |
| TMC5160 device 0,1 SDO                  | GPIO  9 SPI0 MISO   |    21| 22| GPIO 25             | Optional TMC5160 device 3 DIAG0        |
| TMC5160 device 0,1 SCK                  | GPIO 11 SPI0 SCLK   |    23| 24| GPIO  8 SPI0 CE0    | TMC5160 device 0 CSN                   |
| N.c.                                    | Ground              |    25| 26| GPIO  7 SPI0 CE1    | TMC5160 device 1 CSN                   |
| TMC5160 device 2 CSN                    | GPIO  0 SPI3 CE0    |    27| 28| GPIO  1 SPI3 MISO   | TMC5160 device 2,3 SDO                 |
| N.c.                                    | GPIO  5             |    29| 30| Ground              | N.c.                                   |
| N.c.                                    | GPIO  6             |    31| 32| GPIO 12 PWM0 4(alt0)| Optional dew heater MOSFET 0           |
| Optional dew heater MOSFET 1            | GPIO 13 PWM1 4(alt0)|    33| 34| GPIO 16             | N.c.                                   |
| N.c.                                    | GPIO 19             |    35| 36| GPIO 16             | N.c.                                   |
| N.c.                                    | GPIO 26             |    37| 38| GPIO 20             | N.c.                                   |
| N.c.                                    | Ground              |    39| 40| GPIO 21             | N.c.                                   | 

N.c. = Not connected

Connect the crystal oscillator output to TMC5160 device 0,1,2 CLK16. Nominally, the part which I ordered is a 5V device, because the TMC5160 datasheet mentions a TTL level clock. However, running it at 5V causes the TMC to malfunction. I've found it to work fine at 3.3V.  

Build the 5V/3A regulator circuit as per p.1 of the [LM2576-5.0 datasheet](https://www.ti.com/lit/ds/symlink/lm2576.pdf)


## Old Wiring (before SPI mode issue #32)

| Device connection                       | Function            |Header|Pin| Function            | Device connection                      |
|----------------------------------------:|--------------------:|-----:|--:|---------------------|----------------------------------------|
| TMC5160 dev 0,1,2, Osc VCC & GPS VCC_IO | 3.3v Power          |     1|  2| 5v Power            | 5v regulator circuit out, after 100 uh |
| N.c.                                    | GPIO  2 I2C1 SDA    |     3|  4| 5v Power            | N.c.                                   |
| N.c.                                    | GPIO  3 I2C1 SCL    |     5|  6| Ground              | TMC5160 dev 0,1,2, Osc GND & GPS GND   |
| N.c.                                    | GPCLK0              |     7|  8| GPIO 14 UART0 TX    | GPS Rx                                 |
| N.c.                                    | Ground              |     9| 10| GPIO 15 Uart0 RX    | GPX Tx                                 |
| TMC5160 device 1 CSN                    | GPIO 17 SPI1 CE1    |    11| 12| GPIO 18 SPI1 CE0    | TMC5160 device 0 CSN                   |
| TMC5160 device 0 DIAG0                  | GPIO 27             |    13| 14| Ground              | N.c.                                   |
| TMC5160 device 1 DIAG0                  | GPIO 22             |    15| 16| GPIO 23             | TMC5160 device 2 DIAG0                 |
| N.c.                                    | 3v3 Power           |    17| 18| GPIO 24             | N.c.                                   |
| N.c.                                    | GPIO 10 SPI0 MOSI   |    19| 20| Ground              | N.c.                                   |
| N.c.                                    | GPIO  9 SPI0 MISO   |    21| 22| GPIO 25             | N.c.                                   |
| N.c.                                    | GPIO 11 SPI0 SCLK   |    23| 24| GPIO  8 SPI0 CE0    | N.c.                                   |
| N.c.                                    | Ground              |    25| 26| GPIO  7 SPI0 CE1    | N.c.                                   |
| N.c.                                    | GPIO  0 EEPROM SDA  |    27| 28| GPIO  1 EEPROM SCL  | N.c.                                   |
| N.c.                                    | GPIO  5             |    29| 30| Ground              | N.c.                                   |
| N.c.                                    | GPIO  6             |    31| 32| GPIO 12 PWM0 4(alt0)| N.c.                                   |
| N.c.                                    | GPIO 13 PWM1 4(alt0)|    33| 34| GPIO 16             | N.c.                                   |
| TMC5160 devices 0,1,2 SDO               | GPIO 19 SPI1 MISO   |    35| 36| GPIO 16 SPI1 CE2    | TMC5160 device 2 CSN                   |
| N.c.                                    | GPIO 26             |    37| 38| GPIO 20 SPI1 MOSI   | TMC5160 devices 0,1,2 SDI              |
| N.c.                                    | Ground              |    39| 40| GPIO 21 SPI1 SCLK   | TMC5160 devices 0,1,2 SCK              | 

N.c. = Not connected

Connect the crystal oscillator output to TMC5160 device 0,1,2 CLK16. Nominally, the part which I ordered is a 5V device, because the TMC5160 datasheet mentions a TTL level clock. However, running it at 5V causes the TMC to malfunction. I've found it to work fine at 3.3V.  

Build the 5V/3A regulator circuit as per p.1 of the [LM2576-5.0 datasheet](https://www.ti.com/lit/ds/symlink/lm2576.pdf)


## Datasheets

* [Trinamic TMC5160 stepper controller](https://www.trinamic.com/fileadmin/assets/Products/ICs_Documents/TMC5160A_Datasheet_Rev1.14.pdf)
* [Trinamic TMC5160-BOB breakout board](https://www.trinamic.com/fileadmin/assets/Products/Eval_Documents/TMC5160-BOB_datasheet_rev1.10.pdf)
* [Raspberry Pi 4 SOC BCM2711](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2711/rpi_DATA_2711_1p0.pdf)
* [Raspberry Pi GPIO](https://www.raspberrypi.org/documentation/hardware/raspberrypi/gpio/README.md)
* [Raspberry Pi SPI](https://www.raspberrypi.org/documentation/hardware/raspberrypi/spi/README.md)
* [LM2576-5.0 voltage regulator](https://www.ti.com/lit/ds/symlink/lm2576.pdf)
* [10 Mhz crystal oscillator](https://cdn-reichelt.de/documents/datenblatt/B400/DS_AQO14.pdf)


## Evolution

First stripboard, still using Raspberry Pi GPCLK0 for stepper controller clock

![First stripboard](./images/first-stripboard.jpg)


First breadboard

![First breadboard](./images/first-breadboard.jpg)
