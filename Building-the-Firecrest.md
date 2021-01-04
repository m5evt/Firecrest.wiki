
# Sourcing components and boards

The bill of materials for each of the boards can be found [here](https://github.com/m5evt/Firecrest/tree/master/hardware/firecrest_rf/bom), [here](https://github.com/m5evt/Firecrest/tree/master/hardware/firecrest_synth/bom) and [here](https://github.com/m5evt/Firecrest/tree/master/hardware/firecrest_ui/bom).

It is recommended that the UI board should be built first. Note when sourcing some components, some are marked as "do not substitute". These are mostly related to the switch mode supply (3.6 V supply to RX) and RX phase network resistors and capacitors. These components could be substituted, but performance may be degraded. These components have been picked for things like low ESR (power supply caps) or small component tolerance to ensure good phase matching on the IQ RX section. For the RX IQ section other designs get around this by making both phase and amplitude variable. However, there was not enough board space for 2 variable resistors.

1 mm thick FR4 PCBs were used for the build to keep the board stack size down. There is a bit of flex in the boards as a result of this, but it hasn't caused any issues. Again, to keep the board stack down special connectors were sourced from Samtec:

* SLW-108-01-G-S Farnell #1668100
* TLW-108-05-G-S Farnell #1668502
* TLW-106-05-G-S Farnell #1668497	
* SLW-106-01-G-S Farnell #1668097

These connectors join the UI and RF boards together. The connect the RF and Synth board together, wire leads are soldered to the vias on each board.

# UI board

The UI board schematic is split into sections. The power supplies should be built first and the 8 V, 5 V 3.6 V and 3.3 V supplies should be checked with a voltmeter. Next the ATMEGA324 micro controller should be added. Next, the OLED screen. However, first the OLED module needs modification.

## Modifying the OLED display

An [Adafuit](https://www.adafruit.com/product/661) Monochrome 128x32 SPI OLED graphic display was chosen for this design. In hindsight, there are modules using the same SSD1306 driver IC at a fraction of a cost on Ebay. These would have resulted in a reasonable BoM cost reduction. However, these have a different PCB footprint and changing to this now would require a re-design of the UI PCB to change the OLED connector location.

During early testing with this module it was noticed that it contributed a significant additional noise to the receiver. This was found to be the onboard OLED module switch mode power supply. A modification to the module completely eliminated this noise. However, early attempts to fix this resulted in some blown up OLED modules with over voltage to the OLED. Hence, the 8 V regulator on the UI board for the OLED. These blown OLED displays were fixed by ordering some of the cheap Ebay modules and swapping the OLED module onto the Adafruit PCB (this was done with a heatgun on the ribbon cable solder connection). Since installing the regulator, this problem has completely disappeared.

To modify, the internal switching regulator is disabled on the SSD1306 and a stabilised 8 V supply is provided. First, the regulator must be removed, then the resistor changed to be a 500 k ohm resistor, then a flying lead put on the capacitor C6 (on on the capacitor leg shown in the diagram). The schematic for the module can be cross checked [here]( https://cdn-learn.adafruit.com/assets/assets/000/036/507/original/lcds___displays_schem.png?1476387070). Page 26 of the SSD1306 datasheet also describes the resistor value selection.

![](https://raw.githubusercontent.com/wiki/m5evt/Firecrest/images/oled_mod.jpg)

## Programming the UI board

It is recommended to use [low profile (FA 1023033)](https://uk.farnell.com/harwin/d01-9953242/socket-sil-w-wrap-32way/dp/1023033) IC socket pins for the AVR programming header. This allows the PCB to be installed in a case without fouling against a panel. Flying leads are connected to the header when programming is required.

![](https://raw.githubusercontent.com/wiki/m5evt/Firecrest/images/programming.jpg)

An Atmel AVR ISP MKII programmer is used and the following photo shows the orientation of the programming header. There are likely lots of compatable clones on Ebay for cheaper versions of the AVR ISP MKII but none of these have been tested. To program, gcc-avr is used. From a Linux command line type "make program" in the git cloned folder [firmware](https://github.com/m5evt/Firecrest/tree/master/firmware). The UI board must be powered to do this.

![](https://raw.githubusercontent.com/wiki/m5evt/Firecrest/images/IMG_20210101_195153.jpg)

## Remaining UI components

The remaining UI components can be added. The SWR bridge should consist of 2 T37-43 inductors with 8 turns on each core. Teflon coated wire has been used to pass through the middle of the core, but this is probably not critical.

![](https://raw.githubusercontent.com/wiki/m5evt/Firecrest/images/swr.jpg)


# Synth board

Care may need to be taken with the SI5351A synthesiser. I have suffered I2C address issues described [here](https://nt7s.com/2014/05/si5351a-investigations-part-5/). However, I purchased these around 5 or 6 years ago, so I imagine the I2C address has maybe stabilised to a known, reliable value now? I beleive the value uses in the firmware is the more common value. If not, un-comment section i2c.h "//For the old batch of chips".

## Modifying the synth board

If the gerbers from [here](https://github.com/m5evt/Firecrest/tree/master/hardware/gerbers) are used for an order, the following modifications must be made to the synth board. If creating gerbers from the kicad files [here](https://github.com/m5evt/Firecrest/tree/master/hardware/firecrest_synth), these mods are not necessary.

![](https://raw.githubusercontent.com/wiki/m5evt/Firecrest/images/IMG_20210101_201442.jpg)

You can see the modified synth board in the following image:

![](https://raw.githubusercontent.com/wiki/m5evt/Firecrest/images/under.jpg)

# RF board

| Menu number   | Description | Rotary Encoder Left |Rotary Encoder Right | Further info |
| 1  | RIT  | -RIT freq | +RIT freq | |
| 2  | Volume  | - volume | + volume | Press encoder once more to return to default screen |


Band specific transmitter LPF values:

|Band | Cb*_1 | Cb*_2 | Cb*_3 | Cb*_4 | L2/L6 | L3/L5 |
|-----|------|-------|-------|--------|-------|-------|
| 40m | 330p | 680p | 330p | 68p | T30-2 | T30-2 |
| 30m | 220p | 560p | 220p | 47p | T30-2 | T30-2 |
| 20m | 150p | 330p | 150p | 33p | T30-6 | T30-6 |

Suggested sources for TX capacitors:

|Value | Mouser |
|------|--------------------|
| 330p | 77-vj0805d331kxpaj |
| 680p | 77-vj0805d681kxbaj |
| 68p | 581-08052u680jat2a |
| 220p | 609-251r15s221jv4e |
| 560p | 77-vj0805d561kxbaj |
| 47p | 80-cbr06c470j5g |
| 150p | 609-251r15s151jv4e |
| 33p | 609-251r15s330jv4e |


Band specific receiver BPF values:

|Band | Cb*_5 | Cb*_6 | Cb*_7 | Cb*_8 | L2/L6 | L3/L5 |
|-----|------|-------|-------|--------|-------|-------|
| 40m | 300p | 5.6p | 300p | 33p | T30-2 | T30-2 |
| 30m | 180p | 5.6p | 150p | 47p | T30-2 | T30-2 |
| 20m | 120p | 4.7p | 100p | 33p | T30-6 | T30-6 |

