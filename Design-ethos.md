Design of a radio such as this often comes down to personal preferences. I don't like lots of cables. I like everything to be integrated in an enclosure. Being in the mountains in the UK often means getting wet. A waterproof enclosure that everything can be housed in and forgotten about was considered important. The sacrifice for this approach is a little extra mass. But a well-protected radio is guaranteed.

Initially, a 1010 Peli was considered, but it was concluded that to fit a battery, key and radio in to this size enclosure would too challenging for a first attempt. It was decided to use a [https://peliproducts.co.uk/1020-micro-case](1020) Peli case.

Low current drain of the receiver was considered important. Perhaps this requirement is overtaken by modern, compact, high energy batteries. Nonetheless, a current drain of less than 30 mA was achieved.

An efficient class E design of transmitter was sought. Many designs were prototyped (including the original NC2030 transmitter power amplifier). However the KD1JV design of amplifier strikes an excellent balance of component count vs performance.

Built in SWR meter was chosen as a result of field experience showing that antennas cannot always be erected as desired. This can result in a poor VSWR. The built in SWR meter gives confidence that the antenna system should be performing as expected and has not been compromised (by water ingress or being too close to the ground).

Full CW audio announcement and no display was considered. However, an OLED display was settled upon for the final design.

To achieve a compact design 0603 resistors and capacitors were used. The exception was 0803 capacitors in the TX low pass filters. With a compact design through hole components such as variable capacitors for the RX band pass filter take up space on both the top and bottom side of the PCB. It must also be noted, to keep cost down, a 2 layer PCB design was chosen.

In an earlier prototype the phase network had no adjustment. However, it was decided to move to amplitude adjustment and use the stock KK7B resistor values (per EMRFD). The phase network response can be simulated using the excellent spreadsheet referenced [here](http://qrp-popcorn.blogspot.com/2015/11/that-90-degree-phase-shift.html).

A switch-mode power supply is used to provide the 3.3 V supply. The original NC2030 used a similar approach. Switch mode power supplies can add noise. However, with careful PCB design, careful component selection and a bit of luck this can be designed such that it is not a problem. The device used in this design was chosen for a fixed switching frequency and harmonics that are not on CW frequencies. However, experience has shown that although these claim to be fixed frequency, temperature, component values etc. can cause drift. However, testing on 30m and 40m has shown no additional noise as a result of the switcher. The [TI design tool](https://www.ti.com/design-resources/design-tools-simulation/webench-power-designer.html) is excellent for designing switch mode supplies like the one used in this design. It provides PCB layout and specific components.

