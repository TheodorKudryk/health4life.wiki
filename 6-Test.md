# Test

## TDD
Under projektets gång kommer gruppen arbeta med test driven development, TDD. 
Ideén med denna metod är att i slutändan producera en vattentät kod. De olika kraven för projektet kommer delas upp i mindre delfunktioner, testerna kommer göras efter varje ny funktion i projektet. 

**Steg för varje test som skrivs:**
1. Skriv test som misslyckas
2. Skriv test som går igenom
3. Förbättra testet så mycket det går
![](https://github.com/TheodorKudryk/health4life/blob/main/Wiki-files/tdd.png)


## Agile testing
I detta projekt arbetar gruppen med scrum-projektmedtod. Scrum är en agil metod, därför bör även testerna följa det agila mönstret. Tanken med agil testning är att inte spendera för mycket tid på att skriva test, istället skriva bättre test. Ett test bör ses som ett moment i projektets utveckling och bör även hanteras som en egen use case. Istället för att hitta buggar att lösa bör man förhindra de i kodutvecklingen. En viktig del i agil testning är också samarbete och det faktum att alla bär ansvar för tester och att de är tillräckligt omfattande. 

## Generell metod
Den team-medlemmen som skriver en funktion kommer även ha huvudansvar för att skriva test för respektive kod-del. Diskussion både om hur tester bör genomföras, hur de har genomförst samt ifall man fastnat är mycket önskvärt. Test för olika delar av koden kommer finnas som use case i project backlog. 
Tanken är att skriva automatiserade tester så långt det är möjligt. Skapar testet mer problem än det löser uppmanas medlemmen testa det manuellt istället. 

## Testa logik
För funktioner i projektet som hanterar ren logik kommer ramverket Jest användas för javascript, JUnit för Java. Denna enhetstestning kan antingen skrivas innan, medan eller efter funktionen skrivs. Rekomenderat skrivs den före eller medans för att följa TDD. 
Javascript har flexibla variabeltyper vilket kan skapa svårigheter för att genomföra sådana typer av test. Detta kan däremot förebyggas genom användning av attribut i HTML-element. Detta är ett exempel av många på hur man förebygger svagheter i ett javascript projekt utanför ett enhetstest.

## Testa HTML
För HTML testning rekommenderas ramverket selenium webdrivers som installeras för valfri webdriver. Selenium-test bör skrivas samtidigt som filen som bör testas. Detta för att ta en komponent på en sida i taget. Testet kan självklart skrivas efteråt med, men det är inte rekommenderat. 
Med selenium kan element på en HTML sida hittas samt event och values skickas till HTML-element. Ibland finns det preventiva åtgärder för ökad säkerhet mot att komma åt, till exempel, inloggningshantering genom google. Dessa delar kommer behöva hanteras utanför de automatiserade testerna. 

## Mall Test User Case
![](https://github.com/TheodorKudryk/health4life/blob/main/Wiki-files/testUC2.png)