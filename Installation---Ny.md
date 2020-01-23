Her redigere jeg et stykke tid.. Skal lige lære formatering m.m.
/Henrik :-)


***
# Python
Hent Python3 (3.7!) fra: [www.python.org](http://www.python.org)
Version 3.7 - 64-bit eller 32-bit - Alt efter Windows version

Under installation vær sikker på at vælge: 
* Add Python to PATH
(for at kunne køre python.exe fra hvilket som helst placering på commando prompt’en)
* Disable Path Length
(for ikke at få fejl ved lange bibilioteks mapper/undermapper)

# Git
Download Git fra: [https://git-scm.com/download/win](https://git-scm.com/download/win)
Hent evt [notepad++](https://notepad-plus-plus.org/downloads/) inden. (dette er dog ikke nødvendigt..)

Genstart computeren pga PATH ændring

# VSCode

Hent og installer vscode fra: https://code.visualstudio.com/Download
* Vælg alle flueben under installationen. (åben fra bibliotek m.m.)

Genstart computeren endnu engang efter installattionen.


***


### Tjek systemvariabler, tilføj også script i roaming.

* Win key->Skriv "varia" og vælg "Redigere Systemvariabler"->Klik på "Miljøvariabler" 
kontroller PATH og indsæt "
* * C:\Users\Henrik H. Jensen\AppData\Local\Programs\Python\Python38\
* * C:\Users\Henrik H. Jensen\AppData\Local\Programs\Python\Python38\Scripts

* Indsæt herefter ny:
* * C:\Users\Henrik H. Jensen\AppData\Roaming\Programs\Python\Python38\
* * C:\Users\Henrik H. Jensen\AppData\Roaming\Programs\Python\Python38\Scripts

Genstart computeren endnu engang 
_(der er en nemmere måde, men den har jeg ikke pt :-) )_


### VSCode opsætning

Åben VSCode og lad den starte op..
Gå til "Marketplace" og installer Python Tilføjelsen.

I terminal vinduet skrives følgende kommando:
* ”pip3 install pygame PyQt5 PyQtWebEngine requests”

### Arbejdsmappe
Lav en ny mappe på skrivebord kaldet ”py”
(højreklik → ny → mappe)

* Start commandoprompt (win tast → skriv ”cmd” → tryk ”enter”)
* c:\users\Brugernavn>"cd Desktop"
* c:\users\Brugernavn>"cd py"
* c:\users\Brugernavn>"git clone https://github.com/cp-helsinge/2020-attack.git"

Luk vinduet, åben mappen på skrivebordet, højreklik i mappen og vælg "Åben i vscode"