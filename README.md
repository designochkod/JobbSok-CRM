# Jobbsök CRM
En webbaserad CRM-app för att samla och följa upp jobbansökningar. Appen körs i webbläsaren och sparar data lokalt med IndexedDB. Den är byggd som en fristående HTML-fil.

![Bild av Jobbsök CRM](jobbsokcrm1.png)
![Bild av Jobbsök CRM](jobbsokcrm2.png)
![Bild av Jobbsök CRM](jobbsokcrm3.png)

## Funktioner
- Hantera jobb med titel, arbetsgivare, stad, publiceringsdatum, ansökningsdatum, kontaktperson, e-post, annonslänk och källa.
- Se en kompakt tabell med jobbtitel, publiceringsdatum, ansökningsdatum, status, kontaktperson, anteckningar och åtgärder.
- Visa övriga jobbdetaljer via åtgärden **Detaljer**.
- Följ upp ansökningar genom att klicka på ansökningsdatumet. Uppföljningsvyn innehåller status, åtgärdsdatum, nästa uppföljningsdatum och anteckningar.
- Markera ansökningsdatumet när det gått 10 arbetsdagar, måndag–fredag, från ansökningsdatumet. Svenska helgdagar, inklusive rörliga helgdagar som påsk och midsommar, räknas inte som arbetsdagar.
- Hantera flera separata dataset och växla mellan dem.
- Importera en eller flera JSON-filer, eller slå samman filer till ett dataset.
- Exportera dataset som JSON.
- Skapa återställningspunkter och återställa en vald punkt.
- Skapa automatiskt en återställningspunkt innan befintliga data ersätts vid import.
- Få varningar om möjliga dubbletter och validering av JSON-data vid import.
- Använda en mörk layout med en popover-meny som är tillgänglig på olika skärmstorlekar.
- Navigera med tangentbord och använda gränssnittet med skärmläsare. Uppföljningsmarkeringar förmedlas inte enbart med färg.

## Statusar
Appens tillgängliga ansökningsstatusar är:
- Utkast
- Skickad
- Intervju
- Erbjudande
- Avslag
- Avslutad

Uppföljningsåtgärden har dessa alternativ:
- Mejlat + Inväntar återkoppling
- Fick inte jobbet
- Intervju bokad
- Annat

### Kör lokalt
1. Klona eller ladda ner repot.
2. Öppna HTML-filen i en modern webbläsare.
3. Lägg till jobb och hantera dem i appen.

Appen behöver ingen server eller installation av paket för att köras. IndexedDB kräver normalt att sidan öppnas från en säker kontext eller en lokal webbserver. Om direktöppning via `file://` inte fungerar, starta en enkel lokal webbserver och öppna appen via `http://localhost`.

### Lägg till och granska jobb
Fyll i de uppgifter du har om tjänsten. Uppgifter som inte visas i tabellen finns under **Detaljer**. Ansökningsdatumet används för att beräkna när uppföljningsmarkeringen ska visas.

### Följ upp en ansökan
Klicka på ansökningsdatumets kolumn för att öppna uppföljningsvyn. Välj en åtgärd och fyll vid behov i åtgärdsdatum, nästa uppföljningsdatum och anteckningar.

När gränsen på 10 arbetsdagar har passerats visas en orange markering tillsammans med text eller ikon, så att informationen även går att uppfatta utan färgseende.

### Hantera dataset och JSON-filer
Öppna menyn via knappen i sidhuvudet för att nå appens åtgärder. Där kan du hantera dataset, importera och exportera JSON samt skapa eller återställa återställningspunkter.

Vid import valideras JSON-innehållet. Appen kan varna om poster verkar vara dubbletter. Innan en import ersätter befintliga data skapas en återställningspunkt och du får bekräfta ersättningen. Spara regelbundet en JSON-export på en annan plats om du vill ha en separat kopia av dina data.

## Lagring och säkerhet
Jobbdata sparas lokalt i webbläsarens IndexedDB. Appen använder inte IndexedDB som en synkronisering mellan enheter; dataset är knutna till den aktuella webbläsarens lagring. Rensning av webbplatsdata eller byte av webbläsare kan innebära att lokala data inte längre finns tillgängliga. Exportera därför data regelbundet om du vill kunna flytta eller återställa dem.

JSON-filer kan innehålla personuppgifter, till exempel kontaktpersoners namn och e-postadresser. Förvara exporter på en plats du litar på och dela dem endast med avsedda mottagare. Importera bara JSON-filer du litar på.

## Tillgänglighet
Gränssnittet är utformat med tillgänglighet i åtanke:
- Semantiska kontroller och formulärfält med etiketter.
- Tangentbordskompatibel navigering och interaktion.
- Stöd för skärmläsare genom beskrivande namn och statusinformation.
- Popover-meny som kan användas utan mus.
- Uppföljningsstatus kommuniceras med text eller ikon tillsammans med orange färg.

## Teknik
- HTML
- CSS, inklusive CSS-nästling med `&`
- JavaScript ES6+
- IndexedDB för lokal lagring
- Popover API för menyn

## Webbläsare
Använd en aktuell webbläsare med stöd för IndexedDB och Popover API. Funktioner och tillgänglighetsbeteende kan variera mellan webbläsare och skärmläsare.
