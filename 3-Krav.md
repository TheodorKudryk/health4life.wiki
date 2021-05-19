
# Krav
Kunna demonstrera hur många steg en användare gått under ett specifikt dygn samt lutningen personen rört sig. Genom denna information skall webappen även kunna omvandla denna information till kcal förbrukad. Eventuellt även kunna förmedla till användaren hur många steg hen bör ta för att komma upp i önskat kcal förbrukning för sin vikt och ålder. Webapplikationen kommer även att hålla koll på användarens puls, detta för att kunna analysera de moment där användaren anstränger sig och efter det anpassa antalet kcal som förbrukas. Användaren skall även kunna meddela om träning detta sker manuellt då våra sensorer tyvärr inte kan se vad för sorts träning som användaren utför.
För att ta fram våra krav samt en prioriteringslista så har vi använt oss utav MoSCoW modellen där bokstäverna står för M - Must have S - Should have C - Could have W - Won't have. 

***
## MoSCoWs delar

###  M
- räkna steg
- Simpel kaloriberäkning baserat på steg
- skapa en profil åt användaren med mål
- skapa en steg emulerande server
- vänlista
- Inloggningsida
- skapa och bjuda folk till event
- webapplikation och databas har en stabilanslutning mellan varandra utan någon större fördröjning

### S
- utöka kaloriberäkning baserat på profildata(vikt, aktivitetsnivå, mål m.m.) och steg
- Skapa en puls emulerande server
- acceptera och avböja vänförfrågningar
-

***

### Användningsfallsmodell(Funktionella krav)
* kunna skapa en profil
* kunna lägga till poäng i poängsystem
* kunna lägga till ens vikt i kg
* kunna lägga till ens puls
* kunna ställa in poängmål och viktenhet
![](https://github.com/TheodorKudryk/health4life/blob/main/Wiki-files/Use%20case%20update.jpeg)

### Icke-funktionella krav

* Kapacitet för 200 användare
* Användardatan är krypterad så att informationen inte läcker ut till oönskade individer.
* låg fördröjning mellan emulator och hemsida.