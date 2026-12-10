# Key2Pass iOS – användarmanual för iPhone och iPad

**Eureka Consulting AB**  
**Svenskt original – version 2.0 (7 december 2026)**

> **Viktigt innan du börjar:** Key2Pass för iPhone och iPad är gratis, men behöver uppgifter som överförs från Key2Pass för Windows med en krypterad synkfil. **Synkexport i Windows kräver Premium.**
>
> Key2Pass genererar starka lösenord när du behöver dem, utan att lösenorden behöver lagras eller kommas ihåg. Uppgifterna som behövs för att återskapa lösenorden skyddas i ett lokalt krypterat valv.
>
> Windows-versionen är huvudplattformen där du skapar och underhåller dina alias. **En ny synkimport till iPhone eller iPad ersätter tidigare importerade alias och inloggnings-ID.**
>
> Förvara alltid en aktuell säkerhetskopia av ditt Windows-valv på ett säkert ställe.

## Syfte

Key2Pass hjälper dig att använda starka lösenord utan att du behöver komma ihåg själva lösenorden. I stället använder du ett **alias**, ett namn som du själv väljer och associerar med exempelvis en webbplats, en tjänst eller ett användarkonto.

Key2Pass genererar lösenordet lokalt när du behöver det. Så länge de lösenordsbestämmande uppgifterna är oförändrade kan samma lösenord återskapas på Windows, iPhone och iPad.

Windows-versionen är huvudplattformen. Här skapar och redigerar du alias, hanterar inloggnings-ID och säkerhetskopierar ditt valv.

Key2Pass för iPhone och iPad är ett komplement till Windows-versionen. Appen används för att generera lösenord och kopiera inloggnings-ID utifrån uppgifter som du har överfört från Windows.

Den här manualen gäller **Key2Pass för iPhone och iPad**. För installation i Windows, aliashantering, Premium-köp, synkexport och säkerhetskopiering, se [**Windows-manualen**](https://per-ake-olsson.github.io/Support/Key2Pass/Win/Swe/downloads/Key2Pass_manual_Swe).

## Innehåll

1. [Innan du börjar](#innan-du-börjar)
2. [Installation](#installation)
3. [Första starten och synkimport](#första-starten-och-synkimport)
4. [Uppdatering från en tidigare version](#uppdatering-från-en-tidigare-version)
5. [Generera lösenord – daglig användning](#generera-lösenord--daglig-användning)
6. [Använda inloggnings-ID](#använda-inloggnings-id)
7. [Synkronisering med Windows](#synkronisering-med-windows)
8. [Inställningar och Om Key2Pass](#inställningar-och-om-key2pass)
9. [Säkerhetskopiering och återställning](#säkerhetskopiering-och-återställning)
10. [Felsökning](#felsökning)
11. [Säkerhet och integritet](#säkerhet-och-integritet)
12. [Uppdatering och support](#uppdatering-och-support)

## Innan du börjar

Du behöver en kompatibel iPhone eller iPad med Key2Pass installerat.

För att använda dina egna alias behöver du även Key2Pass för Windows med **Premium**, samt en krypterad synkfil som du själv överför till din iPhone eller iPad.

**Key2Pass för iPhone och iPad kräver inget eget Premium-köp.**

Efter en lyckad synkimport behöver du inte ha Windows-datorn igång eller vara ansluten till internet för att generera lösenord.

### Grundläggande begrepp

| Begrepp | Betydelse |
|---|---|
| Alias | Ett namn som identifierar ett lösenord. Alias skapas och redigeras i Windows. |
| Inloggnings-ID | Ett sparat användarnamn, en e-postadress eller motsvarande inloggningsuppgift. |
| Valv | Den lokala krypterade lagringen av dina alias och övriga skyddade uppgifter. |
| Synkfil | En krypterad fil för överföring av alias och inloggnings-ID från Windows. |
| Överföringslösenfras | Den lösenfras som du väljer när synkfilen skapas i Windows och som behövs vid import. |
| Synkfingeravtryck | En identifierare som används för att kontrollera synkfilens avsändare. |
| Urklipp | En tillfällig lagringsplats i iOS eller iPadOS för uppgifter som du kopierar och klistrar in. |

Överföringslösenfrasen för synkfilen är inte samma sak som de lösenord som Key2Pass genererar för dina inloggningar. Den behöver inte heller vara samma lösenfras som skyddar Windows-valvet.

### Förbered på Windows-datorn

1. Installera och starta Key2Pass för Windows.
2. Skapa de alias som du vill använda.
3. Registrera vid behov de inloggnings-ID som du vill kunna kopiera på din iPhone eller iPad.
4. Kontrollera att lösenordsgenereringen fungerar i Windows.
5. Kontrollera att licensnivån är **Premium**.
6. Välj **Synk-export** i huvudfönstret och skapa en krypterad synkfil (`.k2s`).
7. Ange och bekräfta en stark överföringslösenfras för synkfilen.
8. Notera vid behov Windows-installationens synkfingeravtryck.
9. Överför synkfilen till din iPhone eller iPad, exempelvis till appen **Filer**.

Förvara överföringslösenfrasen separat från synkfilen.

Mer information om hur du skapar alias, köper Premium och genomför synkexport finns i Windows-manualen.

### Testa Key2Pass innan du börjar använda appen

På Key2Pass supportsida finns nedladdningsbart testmaterial som gör det möjligt att prova lösenordsgenerering och användning av inloggnings-ID utan att först skapa en egen synkfil i Windows.

1. Ladda ner testmaterialet från supportsidan.
2. Öppna ZIP-filen och spara synkfilen och testunderlaget på lämplig plats i appen **Filer**.
3. Importera synkfilen enligt instruktionerna i nästa avsnitt.
4. Använd den överföringslösenfras som anges i testunderlaget.
5. Kontrollera att de genererade lösenorden överensstämmer med testunderlaget.

**Observera:** Om du redan använder Key2Pass på din iPhone eller iPad kommer en lyckad import av testmaterialet att ersätta dina tidigare importerade alias och inloggnings-ID.

Säkerställ därför att du har tillgång till en aktuell synkfil med dina egna uppgifter innan du importerar testmaterialet.

Testdata är endast avsedda för testning och ska inte användas för verkliga inloggningar.

## Installation

1. Öppna **App Store** på din iPhone eller iPad.
2. Sök efter **Key2Pass** och kontrollera att du har valt rätt app från **Eureka Consulting AB**.
3. Välj **Hämta** och installera appen.
4. Starta Key2Pass när installationen är klar.
5. Gör din krypterade synkfil tillgänglig på enheten, exempelvis i appen **Filer**.
6. Fortsätt med synkimport enligt nästa avsnitt.

Appens utseende och systemdialoger kan variera mellan olika enheter och versioner av iOS och iPadOS.

## Första starten och synkimport

Key2Pass använder ett lokalt krypterat valv baserat på säkerhetsplattformen Key2Vault.

Vid en ny installation behöver du importera de uppgifter som ska användas för lösenordsgenereringen.

Till skillnad från Windows-versionen behöver du inte själv välja och komma ihåg en separat lösenfras för det lokala iOS-valvet. Appen hanterar valvets skydd med hjälp av enhetens skyddade lagring.

Du behöver däremot ange den överföringslösenfras som användes när synkfilen skapades i Windows.

### Importera synkexport från Windows

1. Öppna **Inställningar** via kugghjulsikonen i Key2Pass.
2. Välj **Importera synkexport från Windows**.
3. Leta upp och välj den synkfil som du har överfört till enheten.
4. Ange synkfilens överföringslösenfras.
5. Om du vill kontrollera den inmatade lösenfrasen kan du använda ögonikonen i inmatningsfältet.
6. Bekräfta lösenfrasen.
7. Om appen visar ett synkfingeravtryck för en ny eller ändrad avsändare, kontrollera avsändarens identitet innan du godkänner importen.
8. Läs och bekräfta eventuella ytterligare frågor om importen.
9. Vänta tills appen har verifierat och importerat synkfilen.
10. Återgå till huvudvyn och prova att generera ett lösenord för ett av dina alias.

Stäng inte appen medan importen pågår.

Kontrollera gärna att några av de importerade aliasen genererar samma lösenord som motsvarande alias i Windows.

### Kontrollera synkfingeravtrycket

Synkfingeravtrycket används för att kontrollera avsändaridentiteten för synkfiler som stöder denna funktion.

Det är inte ett biometriskt fingeravtryck och har ingen koppling till Touch ID eller Face ID.

Om Key2Pass frågar om du vill godkänna en avsändare:

1. Kontrollera vilket synkfingeravtryck som visas i importdialogen.
2. Jämför det med avsändarens synkfingeravtryck i Key2Pass för Windows.
3. Godkänn endast om fingeravtrycken överensstämmer och du känner igen avsändaren.

Jämför helst fingeravtrycken via en separat betrodd kanal.

### Om importen inte går igenom

Kontrollera att du har valt rätt synkfil och angett rätt överföringslösenfras.

Kontrollera även att synkfilen är komplett och att eventuella frågor om avsändarens identitet har hanterats korrekt.

Om problemet kvarstår kan du skapa en ny synkexport från Windows och försöka igen.

Radera inte appens lokala data och återställ inte förtroendet för synkavsändare enbart för att kringgå ett importfel.

## Uppdatering från en tidigare version

Key2Pass använder numera säkerhetsplattformen Key2Vault för hantering av det lokala krypterade valvet.

Om du uppdaterar från en äldre version av Key2Pass kan dina tidigare importerade uppgifter fortfarande finnas i den äldre lokala databasen.

### Innan du uppdaterar

1. Kontrollera att du har tillgång till din Key2Pass-installation i Windows.
2. Säkerställ att Windows-valvet innehåller dina aktuella alias och inloggnings-ID.
3. Skapa en aktuell säkerhetskopia av Windows-valvet.
4. Uppdatera Key2Pass för Windows om det behövs.
5. Skapa en ny synkexport från Windows.
6. Överför synkfilen till din iPhone eller iPad.
7. Installera den nya iOS-versionen utan att först avinstallera den befintliga appen.

### Byt till det nya valvet

När Key2Pass upptäcker att du använder en äldre lokal databas kan appen erbjuda dig att byta till det nya valvet.

Du kan välja att genomföra övergången direkt eller välja **Senare** och tills vidare fortsätta använda den tidigare databasen.

Om du väljer att genomföra övergången:

1. Välj **Byt till det nya valvet**.
2. Välj den aktuella synkexporten från Windows.
3. Ange synkfilens överföringslösenfras.
4. Följ appens instruktioner och bekräfta övergången.
5. Vänta tills det nya valvet har importerats, öppnats och verifierats.

Den tidigare lokala databasen raderas automatiskt efter att det nya valvet har öppnats och verifierats. Om raderingen inte kan slutföras kan appen visa ytterligare instruktioner.

Om du väljer **Senare** kan du genomföra övergången vid ett senare tillfälle under **Inställningar**.

### Kontrollera resultatet

**Övergången till det nya valvet ska inte i sig förändra dina befintliga genererade lösenord.**

Det nya valvet baseras på de uppgifter som finns i den importerade synkexporten från Windows.

Om uppgifterna i Windows har ändrats sedan din tidigare iOS-import kommer den nya importen att återspegla dessa ändringar.

Kontrollera gärna några av dina befintliga alias efter övergången.

Windows förblir huvudplattformen för framtida synkronisering, säkerhetskopiering och återställning.

## Generera lösenord – daglig användning

Key2Pass genererar lösenord lokalt på din iPhone eller iPad utifrån de alias och tillhörande uppgifter som har importerats från Windows.

Du behöver inte ange aliasets PIN-kod, domän eller lösenordspolicy när du genererar ett lösenord. Appen använder de importerade uppgifter som behövs för att återskapa lösenordet.

### Generera lösenord genom att ange ett alias

1. Öppna Key2Pass.
2. Skriv namnet på det alias som hör till den aktuella inloggningen.
3. Tryck på **Generera lösenord**.
4. Key2Pass genererar lösenordet och kopierar det till enhetens urklipp.
5. Växla till den app eller webbplats där du ska logga in.
6. Klistra in lösenordet i det aktuella lösenordsfältet.

Aliasnamnet är **skiftlägeskänsligt**. Det innebär att exempelvis `MinButik` och `minbutik` inte är samma alias.

Om aliaset inte hittas, kontrollera stavningen och att du använder rätt kombination av stora och små bokstäver.

### Visa och välja alias

Du kan använda ögonikonen vid aliasfältet för att växla mellan dold och synlig aliasvisning.

När aliasvisningen är aktiverad kan du även välja ett alias från listan över importerade alias.

1. Tryck på ögonikonen för att aktivera aliasvisningen.
2. Öppna listan **Välj ett alias**.
3. Välj önskat alias.
4. Tryck på **Generera lösenord**.
5. Växla till den aktuella inloggningen och klistra in lösenordet.

Använd dold aliasvisning om du inte vill att aliasnamnet ska vara synligt för personer i din omgivning.

### Urklipp

Det genererade lösenordet kopieras till enhetens urklipp och är tillgängligt under en begränsad tid.

Under **Inställningar** kan du välja hur länge lösenordet ska vara tillgängligt innan Key2Pass försöker rensa urklippet.

Om lösenordet inte längre finns i urklippet behöver du generera det igen.

iOS, iPadOS och andra applikationer kan hantera kopierade uppgifter separat, exempelvis genom Apples funktioner för delning av urklipp mellan enheter.

Tänk på att automatisk rensning av urklippet inte kan garantera att uppgifter som redan har kopierats vidare till andra appar eller enheter också raderas.

### Ändra ett lösenord

Key2Pass för iPhone och iPad har ingen funktion för att skapa, redigera eller ta bort alias.

Om du behöver ändra ett lösenord:

1. Genomför ändringen av aliaset i Key2Pass för Windows.
2. Ändra vid behov lösenordet hos den aktuella tjänsten.
3. Kontrollera att det nya lösenordet fungerar.
4. Skapa en ny synkexport från Windows.
5. Importera synkfilen på din iPhone eller iPad.

Key2Pass ändrar inte automatiskt lösenord hos externa tjänster.

## Använda inloggnings-ID

Key2Pass kan hantera upp till fem inloggnings-ID, exempelvis användarnamn eller e-postadresser som du ofta använder vid inloggning.

Dessa registreras i Windows och överförs till din iPhone eller iPad tillsammans med dina alias.

De importerade inloggnings-ID som finns tillgängliga visas i appens huvudvy.

### Kopiera ett inloggnings-ID

1. Öppna Key2Pass.
2. Välj det inloggnings-ID som du vill använda.
3. Inloggnings-ID kopieras till enhetens urklipp.
4. Växla till den aktuella appen eller webbplatsen.
5. Klistra in uppgiften i fältet för användarnamn eller motsvarande.

Du kan därefter återgå till Key2Pass och generera lösenordet för den aktuella inloggningen.

Inloggnings-ID är ett hjälpmedel för snabbare inmatning. Du behöver själv hålla reda på vilket inloggnings-ID som ska användas för respektive tjänst.

### Ändra inloggnings-ID

Om du vill lägga till, ändra eller ta bort ett inloggnings-ID gör du detta i Windows-versionen.

Skapa därefter en ny synkexport och importera den på din iPhone eller iPad.

## Synkronisering med Windows

Key2Pass använder krypterade synkfiler för överföring av alias och inloggnings-ID från Windows till iPhone och iPad.

Synkroniseringen sker manuellt. Key2Pass använder inte någon central molntjänst för att automatiskt hålla dina installationer uppdaterade.

### När behöver du skapa en ny synkfil?

Skapa och importera en ny synkfil när du exempelvis har:

- Skapat nya alias i Windows.
- Ändrat befintliga alias.
- Tagit bort alias.
- Lagt till, ändrat eller tagit bort inloggnings-ID.
- Återställt Windows-valvet från en säkerhetskopia och vill uppdatera dina iOS-enheter.

Om du använder både iPhone och iPad behöver du importera den nya synkfilen på respektive enhet.

### Uppdatera dina importerade uppgifter

1. Skapa en aktuell synkexport i Key2Pass för Windows.
2. Överför synkfilen till din iPhone eller iPad.
3. Öppna **Inställningar** i Key2Pass.
4. Välj **Importera synkexport från Windows**.
5. Välj synkfilen och ange överföringslösenfrasen.
6. Hantera eventuella frågor om avsändarens identitet eller tidigare importer.
7. Bekräfta att de lokala uppgifterna ska ersättas.
8. Vänta tills importen är slutförd och verifierad.

### Hur uppgifterna hanteras vid synkimport

Till skillnad från synkimport mellan två Windows-installationer används synkimport till iOS för att ersätta den tidigare importerade uppsättningen av alias och inloggnings-ID.

| Situation | Resultat efter en lyckad synkimport till iOS |
|---|---|
| Ett nytt alias finns i synkfilen | Aliaset blir tillgängligt på enheten. |
| Ett befintligt alias har ändrats i Windows | Aliasets importerade uppgifter ersätts med de nya uppgifterna. |
| Ett tidigare importerat alias saknas i den nya synkfilen | Aliaset tas bort från den lokala uppsättningen. |
| Ett inloggnings-ID har ändrats i Windows | Det nya värdet blir tillgängligt på enheten. |
| Ett inloggnings-ID har tagits bort i Windows | Det tidigare importerade värdet tas bort. |

Den lokala uppsättningen av alias och inloggnings-ID återspeglar därmed innehållet i den senast framgångsrikt importerade synkfilen.

Inaktiva alias är inte avsedda att användas för lösenordsgenerering på iOS.

### Importera en tidigare använd synkfil

Om du väljer en synkfil som tidigare har importerats kan Key2Pass uppmärksamma dig på detta och begära ett uttryckligt godkännande innan importen fortsätter.

Det kan exempelvis vara aktuellt om du först har importerat testmaterial och därefter vill återgå till dina egna uppgifter med en tidigare använd synkfil.

Kontrollera att du verkligen vill återgå till uppgifterna i den valda synkfilen innan du godkänner importen.

### Äldre exportfiler

Det nya valvet använder synkexporter från Windows för import och återställning.

Portabla databaser från äldre versioner av Key2Pass och Windows-valvets säkerhetskopior kan inte importeras direkt till det nya iOS-valvet.

Om du har en äldre säkerhetskopia behöver du först återställa uppgifterna i en lämplig Windows-installation och därefter skapa en ny synkexport.

Använd i första hand en aktuell synkexport från den aktuella Windows-versionen.

### Skillnader mellan Windows och iOS

| Funktion | Windows | iPhone och iPad |
|---|---|---|
| Generera lösenord | Ja | Ja |
| Använda inloggnings-ID | Ja | Ja |
| Skapa och redigera alias | Ja | Nej |
| Ta bort enskilda alias | Ja | Nej |
| Registrera och redigera inloggnings-ID | Ja | Nej |
| Synkimport | Ja | Ja |
| Synkexport | Ja, med Premium | Nej |
| Säkerhetskopiera valvet med Key2Pass | Ja | Nej |
| Återställa lokala uppgifter från en synkfil | Se Windows-manualen | Ja |
| Separat Premium-köp | Ja | Nej |

Windows är huvudplattformen för underhåll av dina uppgifter. iPhone och iPad används för lösenordsgenerering och användning av importerade inloggnings-ID.

## Inställningar och Om Key2Pass

Öppna **Inställningar** via kugghjulsikonen i huvudvyn.

Här finns inställningar och funktioner för bland annat:

- Appens språk.
- Import av synkexport från Windows.
- Urklipps-timeout.
- Information om det lokala valvet.
- Hantering av betrodda synkavsändare.
- Information om Key2Pass.

Vilka funktioner som visas kan bero på appens aktuella lagringsstatus.

### Appens språk

Key2Pass kan användas med svenska eller engelska som språk för appens menyer, knappar och meddelanden.

Språkvalet påverkar inte de lösenord som genereras.

### Urklipps-timeout

Med inställningen **Urklipps-timeout (sekunder)** väljer du hur länge ett genererat lösenord ska vara tillgängligt i urklippet.

Välj en tid som är tillräcklig för att du ska hinna växla till den aktuella inloggningen och klistra in lösenordet.

En kortare tid minskar normalt den tid som lösenordet är tillgängligt i urklippet.

### Återställa förtroendet för synkavsändare

Key2Pass kan komma ihåg tidigare godkända synkavsändare.

Under Inställningar finns en funktion för att återställa förtroendet för synkavsändare när det behövs.

Det kan exempelvis vara aktuellt om du har bytt Windows-installation och vill etablera ett nytt förtroende för avsändaren.

Efter en återställning kan du behöva godkänna avsändarens identitet på nytt vid nästa synkimport.

**Återställ inte förtroendet enbart för att kringgå en säkerhetsvarning.** Kontrollera alltid varför en tidigare godkänd avsändares identitet har förändrats.

### Om Key2Pass

Under **Om Key2Pass** hittar du information om appen.

Använd versionsinformationen när du kontaktar supporten.

## Säkerhetskopiering och återställning

Key2Pass för iPhone och iPad är inte huvudplattformen för säkerhetskopiering av dina alias och inloggnings-ID.

Eftersom dessa uppgifter skapas och underhålls i Windows behöver du normalt inte skapa en separat Key2Pass-säkerhetskopia på din iPhone eller iPad.

### Säkerhetskopiera i Windows

Använd funktionen **Säkerhetskopiera valv** i Key2Pass för Windows för att skapa säkerhetskopior av ditt Windows-valv.

Förvara säkerhetskopior och tillhörande lösenord och lösenfraser på ett säkert ställe.

En synkfil är avsedd för överföring av uppgifter mellan installationer och ersätter inte en fullständig säkerhetskopia av Windows-valvet.

### Återställ på en ny iPhone eller iPad

Om du byter enhet eller behöver installera Key2Pass på nytt kan du återskapa dina lokala uppgifter med en synkexport från Windows.

1. Installera Key2Pass på den nya enheten.
2. Skapa vid behov en aktuell synkexport från Windows.
3. Överför synkfilen till enheten.
4. Öppna **Inställningar** i Key2Pass.
5. Importera synkfilen och ange överföringslösenfrasen.
6. Kontrollera att dina alias och inloggnings-ID är tillgängliga.
7. Prova att generera några av dina befintliga lösenord.

Du behöver inte överföra det gamla iOS-valvet för att kunna återskapa uppgifterna på den nya enheten.

### Om det lokala valvet inte kan öppnas

Om Key2Pass inte kan öppna eller verifiera det lokala valvet kan lösenordsgenereringen tillfälligt bli otillgänglig.

Appen kan då visa instruktioner för återställning under **Inställningar**.

Börja med att:

1. Kontrollera att din iPhone eller iPad är upplåst.
2. Öppna **Inställningar** i Key2Pass.
3. Välj **Försök öppna det befintliga valvet igen**, om funktionen visas.
4. Vänta tills appen har kontrollerat valvet.

Om valvet fortfarande inte kan öppnas kan du behöva återskapa det från en synkexport från Windows.

Följ då appens instruktioner för att återskapa valvet och välj en aktuell synkfil.

Kontrollera att lösenordsgenereringen fungerar när återställningen är klar.

### Viktigt vid återställning

Avinstallera inte appen och radera inte dess lokala data som första åtgärd vid ett lagrings- eller importproblem.

Säkerställ först att du har tillgång till dina aktuella uppgifter i Windows och en fungerande synkexport.

Om du är osäker på hur du ska gå vidare, kontakta supporten.

## Felsökning

| Problem | Kontrollera först |
|---|---|
| Inga alias är tillgängliga | Att en synkfil från Windows har importerats och verifierats. |
| Aliaset hittas inte | Stavningen, stora och små bokstäver samt att aliaset finns i den importerade synkfilen. |
| Ett lösenord skiljer sig från lösenordet i Windows | Att du använder rätt alias och har importerat en aktuell synkfil från rätt Windows-installation. |
| Ett nytt alias från Windows saknas | Skapa och importera en aktuell synkexport. |
| Ett borttaget alias finns fortfarande kvar | Kontrollera att en ny synkfil har importerats efter borttagningen i Windows. |
| Inloggnings-ID saknas eller är inaktuella | Kontrollera uppgifterna i Windows och importera en ny synkfil. |
| Lösenordet går inte att klistra in | Generera lösenordet igen och kontrollera inställningen för urklipps-timeout. |
| Synkfilen hittas inte | Kontrollera var filen har sparats i appen Filer. |
| Synkimport misslyckas | Kontrollera synkfilen, överföringslösenfrasen och eventuella säkerhetsmeddelanden. |
| Avsändarens fingeravtryck har ändrats | Kontrollera avsändarens identitet i Windows innan du godkänner importen. |
| En tidigare importerad synkfil uppmärksammas | Kontrollera att du verkligen vill återgå till uppgifterna i den valda filen. |
| En äldre portabel databas kan inte importeras | Återställ vid behov uppgifterna i Windows och skapa en aktuell synkexport. |
| Lösenordsgenereringen är pausad | Följ instruktionerna för att öppna eller återskapa valvet under Inställningar. |
| Synkimport eller återställning tar tid | Låt appen slutföra arbetet innan du försöker igen. |

Om ett lösenord inte fungerar hos den aktuella tjänsten bör du först kontrollera motsvarande alias i Windows.

Ändra inte ett fungerande alias i Windows enbart för att försöka lösa ett problem med synkimport till iOS.

Om problemet kvarstår, notera appversion, enhetsmodell, iOS-/iPadOS-version, vad du gjorde och vilket felmeddelande som visades.

Skicka **aldrig** PIN-koder, valvpassfraser, överföringslösenfraser, genererade lösenord eller andra känsliga uppgifter till supporten.

## Säkerhet och integritet

- Key2Pass genererar lösenord lokalt på din iPhone eller iPad och behöver ingen extern molntjänst för lösenordsgenereringen.
- Genererade lösenord lagras inte som färdiga lösenord i Key2Pass-valvet.
- De importerade uppgifterna skyddas i ett lokalt krypterat valv.
- Använd en säker enhetskod och håll din iPhone eller iPad uppdaterad.
- Skydda dina synkfiler och tillhörande överföringslösenfraser.
- Kontrollera avsändarens synkfingeravtryck när appen begär det.
- Godkänn inte okända eller oväntade synkavsändare.
- Var försiktig med funktioner som delar urklipp mellan olika enheter.
- Undvik att klistra in känsliga lösenord i anteckningar, meddelanden eller andra dokument.
- Använd flerfaktorsautentisering där det är möjligt.
- Förvara aktuella säkerhetskopior av Windows-valvet på ett säkert ställe.

Key2Pass samlar inte in dina alias, inloggnings-ID eller genererade lösenord genom lösenordsgenereringen.

Apple, App Store och andra tjänster som du väljer att använda kan behandla uppgifter enligt respektive tjänsts villkor och integritetsinformation.

Mer information finns i [**integritetspolicyn för Key2Pass iOS**](https://per-ake-olsson.github.io/Support/Key2Pass/iOS/Swe/downloads/Key2Pass_integritetspolicy_Swe).

## Uppdatering och support

Appuppdateringar erbjuds via App Store.

Inför större programuppdateringar bör du säkerställa att du har en aktuell säkerhetskopia av Windows-valvet och tillgång till en fungerande synkexport.

Installera normalt den nya versionen utan att först avinstallera den befintliga appen.

### Avinstallation

Om du inte längre vill använda Key2Pass kan du radera appen från din iPhone eller iPad.

**Avinstallation eller radering av appens lokala data kan innebära att du förlorar tillgången till det lokala valvet.**

Säkerställ därför att du har tillgång till dina uppgifter i Windows innan du avinstallerar appen, om du vill kunna använda Key2Pass igen vid ett senare tillfälle.

Synkfiler och annat material som du själv har sparat i appen Filer eller på andra lagringsplatser behöver hanteras och raderas separat.

### Support

För frågor, felrapporter och synpunkter: **[contact@eureka.nu](mailto:contact@eureka.nu)**.

Ange gärna programversion, enhetsmodell, iOS-/iPadOS-version och en kort beskrivning av problemet, men aldrig hemliga uppgifter.

### Dokument och länkar

- [Key2Pass – svensk supportsida för iPhone och iPad](https://per-ake-olsson.github.io/Support/Key2Pass/iOS/Swe/)
- [Key2Pass – Windows-användarmanual](https://per-ake-olsson.github.io/Support/Key2Pass/Win/Swe/downloads/Key2Pass_manual_Swe)
- [Key2Pass – svensk supportsida för Windows](https://per-ake-olsson.github.io/Support/Key2Pass/Win/Swe/)
- [Integritetspolicy för Key2Pass iOS](https://per-ake-olsson.github.io/Support/Key2Pass/iOS/Swe/downloads/Key2Pass_integritetspolicy_Swe)
- [Key2-plattformens supportsida](https://per-ake-olsson.github.io/Support/)

På Key2Pass supportsidor finns aktuella användarmanualer, integritetspolicyer och nedladdningsbart testmaterial.
