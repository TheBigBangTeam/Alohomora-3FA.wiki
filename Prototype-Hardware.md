## Prototype Schematic

![Schematic](https://github.com/TheBigBangTeam/Alohomora-3FA/blob/master/hardware/schematics_docs/Alohomora-3FA_Schematic_Fritzing_bb.png)

## Prototype Images
![0](https://github.com/TheBigBangTeam/Alohomora-3FA/blob/master/hardware/schematics_docs/prototype%20images/0.JPG)
![1](https://github.com/TheBigBangTeam/Alohomora-3FA/blob/master/hardware/schematics_docs/prototype%20images/1.JPG)
![2](https://github.com/TheBigBangTeam/Alohomora-3FA/blob/master/hardware/schematics_docs/prototype%20images/2.JPG)
***

### Italian
Nelle immagini si può vedere un test pratico(un prototipo) del nostro progetto. Questa configurazione hardaware è stata messa insieme con materiali a nostra disposizione. in un caso reale sarebbe stato ottimale utilizzare un Arduino Mega con modulo wifi (Il codice Arduino attuale non è compatibile). 
Nel nostro caso è stato utilizzato il seguente hardware:

* Arduino Nano (non originale)
* NodeMCU v2
* Servomotore da modellismo (stock Axial scx-10)
* Mifare RC522 rfid reader
* Tastiera a membrana 4x4

Nel nostro caso il prototipo è stato costruito all'interno di una scatola per motivi accademici. La stessa configurazione può essere applicata ad un caso reale, regolando la corsa del servo per agire correttamente sulla maniglia del nostro varco.
Un'ottimo uso sarebbe quello di sostituire il servo con un attuatore elettrico ed associarlo ad un varco a serratura elettrica.

_Note_
* Modificare le credenziali wifi con le proprie nel file **wifi-credential.lua** 
* I servo motori da modellismo non hanno una corsa di 180° ma di 120°. Considerare questo fattore nella taratura


### English