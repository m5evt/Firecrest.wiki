# UI board

To be written...

## Programming the UI board

# Synth board

To be written...

## Modifying the UI board

# RF board

To be written...

# Modifying the OLED display

An [Adafuit](https://www.adafruit.com/product/661) Monochrome 128x32 SPI OLED graphic display was chosen for this design. In hindsight, there are modules using the same SSD1306 driver IC at a fraction of a cost on Ebay. These would have resulted in a reasonable BoM cost reduction. However, these have a different PCB footprint and changing to this now would require a re-design of the UI PCB to change the OLED connector location.

During early testing with this module it was noticed that it contributed a significant additional noise to the receiver. This was found to be the onboard OLED module switch mode power supply. A modification to the module completely eliminated this noise. However, early attempts to fix this resulted in some blown up OLED modules with over voltage to the OLED. Hence, the 8 V regulator on the UI board for the OLED. These blown OLED displays were fixed by ordering some of the cheap Ebay modules and swapping the OLED module onto the Adafruit PCB (this was done with a heatgun on the ribbon cable solder connection). Since installing the regulator, this problem has completely disappeared.

