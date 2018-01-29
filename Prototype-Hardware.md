## Prototype Schematic

![Schematic](https://github.com/TheBigBangTeam/Alohomora-3FA/blob/master/hardware/schematics_docs/Alohomora-3FA_Schematic_Fritzing_bb.png)

## Prototype Images
![0](https://github.com/TheBigBangTeam/Alohomora-3FA/blob/master/hardware/schematics_docs/prototype%20images/0.JPG)
![1](https://github.com/TheBigBangTeam/Alohomora-3FA/blob/master/hardware/schematics_docs/prototype%20images/1.JPG)
![2](https://github.com/TheBigBangTeam/Alohomora-3FA/blob/master/hardware/schematics_docs/prototype%20images/2.JPG)
***

### Italian
Nelle immagini si può vedere un test pratico (un prototipo) del nostro progetto. Questa configurazione hardware è stata creata con materiali a nostra disposizione.<br /> 
Per il prototipo è stato utilizzato il seguente hardware:

* Arduino Nano (non originale)
* NodeMCU v2
* Servomotore da modellismo (stock Axial scx-10)
* Mifare RC522 rfid reader
* Tastiera a membrana 4x4

Il prototipo è stato costruito all'interno di una scatola per motivi accademici.<br />
Questa configurazione può essere utilizzata anche in un caso reale, regolando la corsa del servo per agire correttamente sulla maniglia del varco, oppure sostituendo il servo con un attuatore elettrico ed associarlo ad un varco a serratura elettrica. Precisazione: in un caso reale sarebbe necessario utilizzare un Arduino Mega con modulo wifi (ATTENZIONE: il codice attuale di Arduino non sarà compatibile).

_File_

I file da caricare in Arduino (situati nella cartella **/hardware/arduino**) sono:
* **alohomora.ino**

I file da caricare in NodeMCU (situati nella cartella **/hardware/nodemcu**) sono:
* **init.lua** 
* **application.lua**
* **wifi-credential.lua**
* **keypad.lua**

I file con schemi, disegni, diagrammi e documentazioni possono essere trovati in **/hardware/schematics_doc**

_Note_
* Modificare le credenziali wifi con le proprie nel file **wifi-credential.lua** 
* I servo motori da modellismo non hanno una corsa di 180° ma di 120°. Considerare questo fattore nella taratura


### English