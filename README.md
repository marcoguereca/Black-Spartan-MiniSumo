# Black Spartan · Mark 3

A compact mini sumo chassis with a sloped front plate, a separate motor support and a dedicated sensor base. The two SolidWorks assemblies show the enclosed body and the alternative Ares configuration.

**[Guía en español](wiki/Home.md) · [SolidWorks archive](mechanical/Black-Spartan-3-SolidWorks.zip) · [STL parts](mechanical/stl) · [Armor DXF](mechanical/armor.DXF)**

<p align="center"><img src="wiki/images/black-spartan.png" width="42%" alt="Black Spartan with its enclosed chassis and front plate"> <img src="wiki/images/ares.png" width="42%" alt="Saved CAD view of the Ares variant with components separated"></p>

## From Ashura to Black Spartan

The mechanical layout separates the lower base, upper base and cover. The [PCB2 design](hardware/pcb2) retains the ESP32-C3 and TB6612FNG pairing and adds input protection components. The battery short seen in Ashura is absent from this layout.

**Design review.** The board has five pending connections and three courtyard overlaps. The [check results](hardware/pcb2/checks.csv) are included for inspection. No firmware was confirmed for Mark 3 and the PCB is not released for fabrication.

**Marco Güereca** · [Mark 2 Ashura](https://github.com/marcoguereca/Ashura-MiniSumo) · [Mark 4 Tankman](https://github.com/marcoguereca/Tankman-MegaSumo)
