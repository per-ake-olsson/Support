# Key2Pass Windows – användarmanual

**Eureka Consulting AB**  
**Svenskt original – version 2.0 (6 december 2026)**

> **Viktigt innan du börjar:** Key2Pass genererar starka lösenord när du behöver dem, utan att lösenorden behöver lagras eller kommas ihåg. Uppgifterna som behövs för att återskapa lösenorden skyddas i ett lokalt krypterat valv.
>
> Förvara alltid valvets lösenfras och dina säkerhetskopior på ett säkert ställe. Om du förlorar tillgången till valvet och saknar en användbar säkerhetskopia kan du även förlora möjligheten att återskapa dina lösenord.
>
> **Gör alltid en aktuell säkerhetskopia innan du genomför en större programuppdatering eller ändrar valvets säkerhetsinställningar.**

## Syfte

Key2Pass hjälper dig att skapa och använda starka lösenord utan att du behöver komma ihåg själva lösenorden. I stället använder du ett **alias**, ett namn som du själv väljer och associerar med exempelvis en webbplats, en tjänst eller ett användarkonto.

Key2Pass genererar lösenordet lokalt när du behöver det. Så länge de lösenordsbestämmande uppgifterna är oförändrade kan samma lösenord återskapas.

Windows-versionen är huvudplattformen. Här skapar och redigerar du alias, hanterar inloggnings-ID, genererar lösenord och säkerhetskopierar ditt valv. Med **Premium** kan du även skapa krypterade synkfiler för överföring till andra Windows-installationer och till Key2Pass för iPhone och iPad.

Den här manualen gäller **Windows-versionen**, inte iOS-versionen.

## Innehåll

1. [Innan du börjar](#innan-du-börjar)
2. [Installation](#installation)
3. [Första starten och valvet](#första-starten-och-valvet)
4. [Uppdatering från en tidigare version](#uppdatering-från-en-tidigare-version)
5. [Huvudfönstret och systemfältet](#huvudfönstret-och-systemfältet)
6. [Skapa nya alias](#skapa-nya-alias)
7. [Redigera och ta bort alias](#redigera-och-ta-bort-alias)
8. [Generera lösenord – daglig användning](#generera-lösenord--daglig-användning)
9. [Hantera inloggnings-ID](#hantera-inloggnings-id)
10. [Basic och Premium](#basic-och-premium)
11. [Synkronisering mellan installationer](#synkronisering-mellan-installationer)
12. [Säkerhetskopiering och återställning](#säkerhetskopiering-och-återställning)
13. [Inställningar och Om Key2Pass](#inställningar-och-om-key2pass)
14. [Felsökning](#felsökning)
15. [Säkerhet och integritet](#säkerhet-och-integritet)
16. [Uppdatering och support](#uppdatering-och-support)

## Innan du börjar

Du behöver en Windows-dator där Key2Pass kan installeras från Microsoft Store.

Key2Pass genererar lösenord lokalt och behöver ingen internetanslutning för den dagliga lösenordsgenereringen. Internetanslutning kan däremot behövas för installation, programuppdateringar, licensköp och kontroll av Microsoft Store-rättigheter.

### Grundläggande begrepp

| Begrepp | Betydelse |
|---|---|
| Alias | Ett namn som du själv väljer för att identifiera ett lösenord. |
| PIN-kod | En fyrsiffrig kod som används som en del av underlaget för lösenordsgenereringen. |
| Domän | En valfri uppgift som också kan påverka det genererade lösenordet. |
| Lösenordspolicy | Regler för lösenordets längd och vilka typer av tecken som får användas. |
| Inloggnings-ID | Ett sparat användarnamn eller motsvarande inloggningsuppgift. |
| Valv | Den lokala krypterade lagringen av dina alias och övriga skyddade uppgifter. |
| Valvets lösenfras | Den lösenfras som skyddar åtkomsten till valvet. |
| Synkfil | En krypterad fil för överföring av alias och inloggnings-ID mellan Key2Pass-installationer. |
| Säkerhetskopia | En fil avsedd för återställning av ett Windows-valv. |

**Valvets lösenfras, lösenordet för en säkerhetskopia och lösenfrasen för en synkfil har olika syften.** Förväxla inte dessa med de lösenord som Key2Pass genererar för dina inloggningar.

### Testa Key2Pass innan du börjar använda programmet

Grundversionen **Basic** är gratis. Du kan därför installera och prova Key2Pass innan du köper Premium.

På Key2Pass supportsida finns även nedladdningsbart testmaterial som hjälper dig att bekanta dig med programmet.

Använd gärna testuppgifter och öva på lösenordsgenerering, säkerhetskopiering och återställning innan du börjar använda Key2Pass för viktiga inloggningar.

## Installation

1. Öppna **Microsoft Store** på Windows-datorn.
2. Sök efter **Key2Pass** och kontrollera att du har valt rätt app från **Eureka Consulting AB**.
3. Välj **Hämta** eller **Installera**. Grundversionen Basic är gratis.
4. Starta Key2Pass via Windows Start-meny när installationen är klar.
5. Följ programmets instruktioner för att skapa eller öppna ditt valv.

Installations- och licensdialogernas utseende kan variera med Windows- och Store-version.

Key2Pass är avsett att kunna köras i bakgrunden och vara tillgängligt via systemfältet och globala snabbtangenter.

Du kan hantera programmets automatiska start tillsammans med Windows under Windows inställningar för autostart.

## Första starten och valvet

Key2Pass använder ett lokalt krypterat valv för att skydda de uppgifter som behövs för att återskapa dina lösenord.

1. Följ programmets instruktioner för att skapa ett nytt valv vid första starten.
2. Välj en stark lösenfras och bekräfta den.
3. Förvara lösenfrasen på ett säkert ställe, skilt från datorn.
4. Kontrollera att valvet kan öppnas.
5. Kontrollera att licensnivån är **Basic** om du inte redan har en giltig Premium-rättighet.

Key2Pass kan använda Windows skyddade lagring för att komma ihåg valvets lösenfras och därmed underlätta öppningen av valvet vid senare programstarter.

**Att programmet kommer ihåg lösenfrasen innebär inte att du själv kan glömma bort den.** Du kan behöva ange den vid exempelvis manuell öppning av valvet, ändring av säkerhetsinställningar eller återställning från en säkerhetskopia.

### Öppna/skapa valv och Stäng valv

I huvudfönstret finns följande funktioner:

- **Öppna/skapa valv:** Öppnar ett befintligt valv eller skapar ett nytt om inget valv finns. Du kan behöva ange valvets lösenfras.
- **Stäng valv:** Stänger det öppna valvet. Funktioner som behöver tillgång till valvets innehåll blir då otillgängliga tills valvet öppnas igen.

Att stänga valvet innebär inte att dina sparade uppgifter raderas.

### Om du glömmer valvets lösenfras

Det finns ingen central tjänst som kan återställa din lösenfras.

Om valvet fortfarande kan öppnas med hjälp av Windows skyddade lagring bör du säkerställa att du har en fungerande möjlighet att säkerhetskopiera och återställa dina uppgifter innan du ändrar eller tar bort något.

Kontakta supporten om du är osäker på hur du ska gå vidare.

## Uppdatering från en tidigare version

Key2Pass använder en gemensam säkerhetsplattform, Key2Vault, för hantering av det krypterade valvet.

Om du uppdaterar från en äldre version av Key2Pass kan dina befintliga uppgifter behöva överföras till det nya valvet.

### Innan du uppdaterar

1. Starta din befintliga version av Key2Pass.
2. Skapa en aktuell säkerhetskopia med den befintliga versionens exportfunktion.
3. Kontrollera att du har tillgång till säkerhetskopians lösenord och valvets lösenfras.
4. Förvara säkerhetskopian på en säker plats.
5. Installera den nya versionen utan att först avinstallera den befintliga.

### Överföring till det nya valvet

Följ programmets instruktioner om det behöver överföra dina befintliga uppgifter till det nya valvet.

Programmet kontrollerar att överförda uppgifter kan läsas och att de befintliga lösenorden kan återskapas innan det nya valvet aktiveras.

Överföringen kan ta en stund. Låt programmet slutföra arbetet och stäng inte av datorn medan överföringen pågår.

**Övergången till det nya valvet ska inte förändra dina befintliga genererade lösenord.** Du behöver alltså inte byta lösenord hos de tjänster där du redan använder Key2Pass enbart på grund av programuppdateringen.

Kontrollera gärna några av dina befintliga alias efter uppdateringen. Skapa därefter en ny säkerhetskopia med funktionen **Säkerhetskopiera valv**.

Behåll även säkerhetskopian från den tidigare programversionen.

## Huvudfönstret och systemfältet

Key2Pass är utformat för att kunna användas utan att huvudfönstret behöver vara öppet hela tiden.

När programmet körs visas en nyckelikon i Windows systemfält, normalt i närheten av klockan. Om ikonen inte syns kan den finnas bland Windows dolda systemfältsikoner.

Högerklicka på Key2Pass-ikonen för att öppna programmets snabbmeny.

### Huvudfönstret

Välj **Öppna Key2Pass** för att visa huvudfönstret.

Här finns information om bland annat:

- Valvets aktuella status.
- Antal alias.
- Antal inloggnings-ID.
- Aktuella KDF-parametrar för valvet.
- Aktuell licensnivå.
- Meddelanden om genomförda åtgärder och eventuella fel.

Från huvudfönstret kan du bland annat:

- Öppna och stänga valvet.
- Skapa, redigera och använda alias.
- Hantera inloggnings-ID.
- Skapa och importera synkfiler.
- Säkerhetskopiera och återställa valvet.

Vissa funktioner är endast tillgängliga när valvet är öppet. Synkexport kräver dessutom Premium.

### Avsluta Key2Pass

Högerklicka på Key2Pass-ikonen i systemfältet och välj **Avsluta** om du vill avsluta programmet helt.

Du kan därefter starta Key2Pass igen via Windows Start-meny.

Att endast dölja huvudfönstret innebär inte att programmet avslutas.

## Skapa nya alias

Ett alias identifierar ett lösenord som Key2Pass kan generera åt dig.

Du kan exempelvis använda ett alias för din e-post, en webbshop eller någon annan tjänst där du behöver ett lösenord.

Aliasnamnet är **skiftlägeskänsligt**. Det innebär att exempelvis `MinButik` och `minbutik` inte är samma alias.

### Skapa ett alias från huvudfönstret

1. Öppna Key2Pass huvudfönster.
2. Kontrollera att valvet är öppet.
3. Klicka på **Nytt alias**.
4. Ange önskat aliasnamn.
5. Ange en fyrsiffrig PIN-kod.
6. Ange vid behov en domän.
7. Välj lösenordspolicy enligt tjänstens lösenordskrav.
8. Klicka på **Spara**.

### Skapa ett alias med snabbtangent

1. Tryck på **Ctrl+Shift+P** för att öppna aliasfönstret.
2. Skriv önskat aliasnamn.
3. Högerklicka i aliasfönstret och välj **Nytt alias**.
4. Fyll i uppgifterna och välj lösenordspolicy.
5. Klicka på **Spara**.

### Lösenordspolicy

Du kan anpassa lösenordet efter de krav som ställs av den tjänst där det ska användas.

| Inställning | Betydelse |
|---|---|
| Längd | Antal tecken i det genererade lösenordet. |
| Gemener | Tillåter små bokstäver. |
| Versaler | Tillåter stora bokstäver. |
| Siffror | Tillåter numeriska tecken. |
| Symboler | Tillåter specialtecken. |
| Kräv varje vald grupp | Kräver att lösenordet innehåller tecken från varje vald teckengrupp. |

Välj ett så långt och komplext lösenord som tjänsten tillåter.

Du kan även markera ett alias som **Känsligt alias**.

### PIN-kod och domän

PIN-koden och den eventuella domänen är delar av underlaget för lösenordsgenereringen.

Du behöver inte ange PIN-koden varje gång du genererar lösenordet. Key2Pass hanterar de sparade uppgifter som behövs för att återskapa det.

PIN-koden är inte samma sak som valvets lösenfras och ska inte betraktas som ett självständigt skydd för valvet.

## Redigera och ta bort alias

Du kan ändra lösenordsbestämmande uppgifter för ett befintligt alias, exempelvis PIN-kod, domän och lösenordspolicy.

### Redigera från huvudfönstret

1. Öppna huvudfönstret.
2. Markera önskat alias i listan.
3. Klicka på **Redigera alias**.
4. Gör önskade ändringar.
5. Klicka på **Spara** eller välj **Avbryt** om du inte vill genomföra ändringarna.

### Redigera med snabbtangent

1. Tryck på **Ctrl+Shift+P**.
2. Skriv namnet på det befintliga aliaset.
3. Högerklicka i aliasfönstret och välj **Redigera alias**.
4. Gör önskade ändringar och spara.

Om du lämnar PIN-fältet tomt vid redigering behålls aliasets tidigare PIN-kod.

### Viktigt vid redigering

**När du sparar ett befintligt alias kan det genererade lösenordet förändras.**

Detta gäller även äldre alias som uppdateras till den aktuella lösenordsgenereringen när de sparas.

Redigera därför inte ett fungerande alias och välj **Spara** enbart för att titta på dess inställningar. Använd **Avbryt** om du inte avser att genomföra någon ändring.

Om du ändrar ett alias som används för en befintlig inloggning behöver du vid behov även ändra lösenordet hos den aktuella tjänsten.

Key2Pass ändrar inte automatiskt lösenord hos externa tjänster.

### Byta lösenord hos en tjänst

Om du behöver byta lösenord hos en tjänst kan du exempelvis ändra aliasets PIN-kod, domän eller lösenordspolicy.

1. Kontrollera att du fortfarande kan logga in hos tjänsten med ditt nuvarande lösenord.
2. Skapa en aktuell säkerhetskopia.
3. Öppna tjänstens funktion för lösenordsbyte.
4. Redigera aliaset i Key2Pass och spara ändringen.
5. Generera det nya lösenordet och använd det hos tjänsten.
6. Kontrollera att du kan logga in med det nya lösenordet.

Om du även använder Key2Pass på andra enheter bör du uppdatera dessa med en ny synkfil.

### Ta bort alias

Öppna aliaset för redigering och välj **Ta bort**. Bekräfta borttagningen när programmet frågar.

**Ta inte bort ett alias som du fortfarande behöver för en inloggning.** Att senare skapa ett nytt alias med samma namn är inte någon garanti för att det tidigare lösenordet kan återskapas.

## Generera lösenord – daglig användning

Den normala användningen av Key2Pass sker via en global snabbtangent. Du behöver inte öppna huvudfönstret för varje inloggning.

### Generera lösenord med snabbtangent

1. Placera markören i det fält där lösenordet ska skrivas.
2. Tryck på **Ctrl+Shift+P**.
3. Skriv namnet på det alias som hör till inloggningen.
4. Tryck på **Enter** för att generera lösenordet.
5. Återvänd vid behov till inloggningsfältet.
6. Tryck på **Ctrl+V** för att klistra in lösenordet.

Du kan även högerklicka i aliasfönstret och välja **Generera lösenord**.

Om aliaset inte hittas, kontrollera stavningen och att du använder rätt kombination av stora och små bokstäver.

### Generera lösenord från huvudfönstret

1. Öppna Key2Pass huvudfönster.
2. Markera önskat alias.
3. Klicka på **Generera lösenord**.
4. Klistra in lösenordet i den aktuella tjänstens lösenordsfält med **Ctrl+V**.

### Urklipp

Det genererade lösenordet kopieras till Windows urklipp.

Under **Inställningar** kan du välja hur länge lösenordet ska vara tillgängligt i urklipp innan Key2Pass försöker rensa det.

Tänk på att andra program, Windows urklippshistorik och eventuella funktioner för synkronisering av urklipp kan hantera kopierade uppgifter separat.

Undvik därför att använda urklippshistorik eller synkronisering av urklipp för känsliga lösenord.

## Hantera inloggnings-ID

Key2Pass kan lagra upp till fem inloggnings-ID, exempelvis användarnamn eller e-postadresser som du ofta använder vid inloggning.

Du hanterar dessa från huvudfönstret.

Inloggnings-ID är ett hjälpmedel för snabbare inmatning. Du behöver själv hålla reda på vilket inloggnings-ID som ska användas för respektive tjänst.

### Snabbtangenter

| Snabbtangent | Funktion |
|---|---|
| Ctrl+Shift+1 | Kopiera inloggnings-ID 1 |
| Ctrl+Shift+2 | Kopiera inloggnings-ID 2 |
| Ctrl+Shift+3 | Kopiera inloggnings-ID 3 |
| Ctrl+Shift+4 | Kopiera inloggnings-ID 4 |
| Ctrl+Shift+5 | Kopiera inloggnings-ID 5 |

Du kan även använda **Ctrl+Alt+NumPad1** till **Ctrl+Alt+NumPad5** på ett numeriskt tangentbord.

När du har kopierat ett inloggnings-ID använder du **Ctrl+V** för att klistra in det i inloggningsfältet.

## Basic och Premium

Key2Pass finns i två licensnivåer.

| Funktion | Basic | Premium |
|---|---|---|
| Generera lösenord | Ja | Ja |
| Skapa och redigera alias | Ja | Ja |
| Antal alias enligt licensen | 10 | Ingen licensbaserad antalsgräns |
| Hantera inloggnings-ID | Upp till 5 | Upp till 5 |
| Säkerhetskopiera valv | Ja | Ja |
| Återställa valv | Ja | Ja |
| Verifiera säkerhetskopia | Ja | Ja |
| Synkimport | Ja, inom licensens begränsningar | Ja |
| Synkexport | Nej | Ja |

Basic är gratis och kan användas utan att du köper Premium.

Premium är avsett för dig som behöver fler alias eller vill kunna överföra dina uppgifter till andra Key2Pass-installationer, inklusive iPhone och iPad.

### Köpa Premium

Du kan initiera köp av Premium från programmets licensfunktion under **Inställningar** eller **Om Key2Pass**.

Microsoft Store visar aktuellt pris och betalningsinformation innan köpet genomförs.

Kontrollera efter köpet att Key2Pass visar licensnivån **Premium**.

### Licens och säkerhetskopior

En säkerhetskopia av valvet är inte ett bevis på att du har köpt Premium.

Om du återställer ett valv som tidigare har använts med Premium kontrolleras licensrättigheten separat.

En Basic-installation kan återställa ett valv från en Premium-installation, men Basic-licensens begränsningar gäller fortfarande. Alla återställda alias behöver därför inte vara tillgängliga för lösenordsgenerering förrän en giltig Premium-rättighet finns.

### Licensvillkor

Key2Pass för Windows distribueras via Microsoft Store och omfattas av Microsofts Standard Application License Terms (SALT) tillsammans med de kompletterande licensvillkor från Eureka Consulting AB som anges i Microsoft Store.

## Synkronisering mellan installationer

Key2Pass använder krypterade synkfiler för överföring av alias och inloggnings-ID mellan installationer.

Synkroniseringen sker manuellt. Key2Pass använder inte någon central molntjänst för att automatiskt hålla dina installationer uppdaterade.

En synkfil har filändelsen `.k2s`.

### Synkexport – kräver Premium

1. Öppna huvudfönstret på den Windows-installation som innehåller de uppgifter du vill överföra.
2. Kontrollera att valvet är öppet och att licensnivån är Premium.
3. Klicka på **Synk-export**.
4. Välj var synkfilen ska sparas och ange önskat filnamn.
5. Ange och bekräfta en stark lösenfras för synkfilen.
6. Vänta tills exporten är slutförd.
7. Notera vid behov avsändarens fingeravtryck.

Överför därefter filen till den installation där den ska importeras.

Du kan själv välja hur filen överförs, exempelvis via ett USB-minne eller en filöverföringstjänst som du litar på.

**Förvara synkfilens lösenfras säkert.** Det finns ingen funktion för att återställa en bortglömd lösenfras för synkfilen.

### Synkimport till Windows

Synkimport till Windows används för att föra samman uppgifter från olika Key2Pass-installationer.

1. Öppna huvudfönstret på den mottagande Windows-installationen.
2. Kontrollera att valvet är öppet.
3. Klicka på **Synk-import**.
4. Välj den synkfil som ska importeras.
5. Ange synkfilens lösenfras.
6. Hantera eventuella frågor om avsändarens identitet eller tidigare importer.
7. Vänta tills importen är slutförd.
8. Läs programmets meddelande om resultatet.

### Hur alias hanteras vid synkimport till Windows

Synkimport ersätter inte hela det mottagande Windows-valvet.

| Situation | Resultat |
|---|---|
| Ett alias finns endast i det mottagande valvet | Aliaset behålls. |
| Ett alias finns endast i synkfilen | Aliaset importeras, förutsatt att importen kan genomföras inom licensens begränsningar. |
| Samma aliasnamn finns på båda platserna och genererar samma lösenord | Det befintliga lokala aliaset behålls. |
| Samma aliasnamn finns på båda platserna men genererar olika lösenord | Det befintliga lokala aliaset behålls och konflikten rapporteras. |

Det är det faktiskt genererade lösenordet som avgör om två alias med samma namn står i konflikt.

En synkimport ska inte automatiskt ändra lösenordet för ett befintligt lokalt alias.

### Hantera en aliaskonflikt

Om programmet rapporterar att ett alias i synkfilen genererar ett annat lösenord än motsvarande lokala alias behöver du själv avgöra vilket lösenord som ska användas.

Kontrollera vilken version av aliaset som motsvarar det aktuella lösenordet hos tjänsten.

Om du vill ersätta det lokala aliaset med den importerade versionen behöver du först säkerhetskopiera valvet och därefter hantera det lokala aliaset innan du genomför en ny import.

Ta inte bort det lokala aliaset innan du har säkerställt att du kan återställa det vid behov.

### Hur inloggnings-ID hanteras

Inloggnings-ID överförs till motsvarande positioner i den mottagande installationen.

Ett inloggnings-ID som innehåller ett värde i synkfilen ersätter värdet på motsvarande position i mottagaren.

En tom position i synkfilen raderar däremot inte ett befintligt lokalt inloggnings-ID.

### Synkronisering med iPhone och iPad

Key2Pass för iOS används för att generera lösenord och använda de uppgifter som har skapats i Windows-versionen.

1. Skapa en synkfil i Key2Pass Windows.
2. Överför filen till din iPhone eller iPad.
3. Öppna Key2Pass på iOS-enheten.
4. Följ instruktionerna för synkimport i iOS-versionen.
5. Ange synkfilens lösenfras och hantera eventuella säkerhetsbekräftelser.
6. Kontrollera att dina alias kan användas på iOS-enheten.

**Synkimport till iOS fungerar annorlunda än synkimport till Windows.**

Vid en lyckad import till iOS ersätts den tidigare importerade uppsättningen alias och inloggnings-ID med innehållet i den nya synkfilen.

Windows-versionen är huvudplattformen där du skapar och redigerar dina alias. När du ändrar uppgifterna i Windows behöver du skapa och importera en ny synkfil för att uppdatera iOS-enheten.

### Betrodda synkavsändare

Key2Pass använder avsändarens fingeravtryck för att hjälpa dig kontrollera vilken installation en synkfil kommer från.

När du importerar en fil från en tidigare okänd avsändare kan programmet be dig godkänna avsändaren.

Jämför fingeravtrycket med det som visas i den avsändande installationen innan du godkänner avsändaren.

Godkänn inte en okänd avsändare enbart för att kunna slutföra importen.

### Importera en tidigare använd synkfil

Key2Pass kan uppmärksamma dig på att en synkfil har importerats tidigare.

Det kan vara legitimt att vilja importera en tidigare synkfil igen. Läs i så fall programmets säkerhetsmeddelande och bekräfta endast återimporten om du vet att filen är den du avser att använda.

En återimport innebär inte att Windows automatiskt ersätter lokala alias som står i konflikt med synkfilen.

## Säkerhetskopiering och återställning

Gör regelbundet säkerhetskopior av ditt Key2Pass-valv.

En säkerhetskopia skyddar dig mot exempelvis datorhaveri, oavsiktlig borttagning av uppgifter eller problem i samband med en programuppdatering.

**Både Basic och Premium kan säkerhetskopiera och återställa valvet.**

### Säkerhetskopiera valv

1. Öppna Key2Pass huvudfönster.
2. Kontrollera att valvet är öppet.
3. Klicka på **Säkerhetskopiera valv**.
4. Välj var säkerhetskopian ska sparas.
5. Ange ett filnamn.
6. Välj och bekräfta ett starkt lösenord för säkerhetskopian.
7. Vänta tills programmet har slutfört och verifierat säkerhetskopian.
8. Kontrollera programmets meddelande om resultatet.

Säkerhetskopian sparas i en fil med filändelsen `.k2pb`.

Lösenordet för säkerhetskopian måste skilja sig från valvets lösenfras.

### Säkerhetskopians två skyddslager

Key2Pass säkerhetskopierar valvet med två krypteringslager.

Det inre lagret utgörs av det krypterade valvet. Det yttre lagret skyddas av det lösenord som du väljer när du skapar säkerhetskopian.

För att återställa säkerhetskopian behöver du därför ha tillgång till:

- Lösenordet som du valde för säkerhetskopian.
- Den lösenfras som valvet hade när säkerhetskopian skapades.

**Spara båda uppgifterna på ett säkert ställe.**

Om du senare byter valvets lösenfras fortsätter tidigare säkerhetskopior att vara skyddade av den lösenfras som gällde när respektive säkerhetskopia skapades.

### Verifiera säkerhetskopia

Under **Inställningar** finns funktionen **Verifiera säkerhetskopia**.

Använd den för att kontrollera att en säkerhetskopia kan läsas och att dess innehåll stöds för återställning.

1. Öppna **Inställningar**.
2. Välj **Verifiera säkerhetskopia**.
3. Välj den säkerhetskopia som ska kontrolleras.
4. Ange de lösenord eller lösenfraser som programmet begär.
5. Läs resultatet av verifieringen.

Verifieringen ändrar inte ditt aktuella valv.

**En lyckad verifiering bekräftar inte att säkerhetskopian innehåller dina senaste ändringar.** Kontrollera därför även när säkerhetskopian skapades och att den motsvarar det innehåll du vill kunna återställa.

### Återställ valv

Använd denna funktion om du vill återställa ett tidigare säkerhetskopierat valv, exempelvis efter ett datorbyte eller om du har förlorat tillgången till dina aktuella uppgifter.

1. Starta Key2Pass och öppna valvet.
2. Säkerhetskopiera det aktuella valvet om det innehåller uppgifter som du vill behålla.
3. Klicka på **Återställ valv** i huvudfönstret.
4. Välj den säkerhetskopia som ska återställas.
5. Ange säkerhetskopians lösenord.
6. Ange vid behov den lösenfras som det säkerhetskopierade valvet hade när säkerhetskopian skapades.
7. Vänta medan programmet förbereder och verifierar innehållet.
8. Läs sammanställningen och bekräftelsen noga.
9. Bekräfta återställningen om du vill ersätta det aktuella valvet.
10. Kontrollera efter återställningen att valvet kan öppnas och att dina alias och inloggnings-ID finns tillgängliga.

**Viktigt:** Återställning ersätter det aktuella valvet. Den slår inte samman innehållet med det befintliga valvet.

Efter en lyckad återställning tas det tidigare valvet normalt bort automatiskt. Du kan därför inte räkna med att kunna ångra återställningen utan en separat säkerhetskopia.

Stäng inte av datorn medan återställningen pågår.

### Återställning från äldre säkerhetskopior

Key2Pass har även stöd för återställning från kompatibla äldre portabla säkerhetskopior i JSON-format.

Använd funktionen **Återställ valv** och välj den äldre säkerhetskopian.

Beroende på säkerhetskopians format kan du behöva ange dess lösenord och välja en ny lösenfras för det återställda valvet.

Äldre säkerhetskopieringsformat innehåller inte alltid samma möjligheter att verifiera ursprung och fullständighet som det aktuella säkerhetskopieringsformatet.

Läs därför programmets information om den äldre säkerhetskopian innan du godkänner återställningen.

### Om återställningen misslyckas

Läs programmets felmeddelande och följ eventuella återställningsanvisningar.

Om programmet anger att manuell återställning krävs ska du:

- Behålla alla valvfiler.
- Behålla både tidigare och nya lösenfraser.
- Behålla samtliga säkerhetskopior.
- Kontakta supporten innan du försöker radera eller ersätta några filer.

### Skillnaden mellan säkerhetskopia och synkfil

| | Säkerhetskopia | Synkfil |
|---|---|---|
| Filändelse | `.k2pb` | `.k2s` |
| Huvudsakligt syfte | Återställning av Windows-valv | Överföring mellan installationer |
| Skapas med Basic | Ja | Nej |
| Skapas med Premium | Ja | Ja |
| Kan användas för synkimport till iOS | Nej | Ja |
| Ersätter befintligt Windows-valv vid import | Ja | Nej |

**Använd säkerhetskopior för att skydda ditt valv och synkfiler för att överföra uppgifter mellan installationer.**

### Förvara säkerhetskopior säkert

Förvara gärna flera säkerhetskopior från olika tidpunkter.

Spara minst en aktuell säkerhetskopia på en annan fysisk enhet eller annan säker lagringsplats än den dator där Key2Pass används.

Kontrollera regelbundet att säkerhetskopiorna går att läsa och att du fortfarande har tillgång till nödvändiga lösenord och lösenfraser.

## Inställningar och Om Key2Pass

Högerklicka på Key2Pass-ikonen i systemfältet och välj **Inställningar**.

Här kan du bland annat hantera:

- Hur länge genererade lösenord är tillgängliga i urklipp.
- Standardinställning för lösenordsgenerering.
- Programmets språk.
- Visuellt tema och hög kontrast.
- Licensinformation och uppgradering till Premium.
- Valvets säkerhetsinställningar.
- Verifiering av säkerhetskopior.

### Valvkryptering

Under **Inställningar → Vault-kryptering** finns funktioner för att hantera valvets säkerhet.

#### Byt lösenfras

Med **Byt lösenfras** kan du ändra lösenfrasen för ditt befintliga valv.

Programmet begär den nuvarande lösenfrasen samt den nya lösenfrasen med bekräftelse.

Ett byte av valvets lösenfras ska inte förändra de lösenord som genereras från dina alias.

Tidigare säkerhetskopior fortsätter däremot att vara skyddade av den lösenfras som gällde när de skapades.

#### Rotera KDF

KDF är en förkortning av *Key Derivation Function*, den funktion som används för att härleda kryptografiska nycklar från en lösenfras.

Med **Rotera KDF** kan du förnya valvets parametrar för nyckelhärledning.

Programmet begär valvets lösenfras och en bekräftelse innan åtgärden genomförs.

De aktuella KDF-parametrarna visas i huvudfönstret. Mer resurskrävande parametrar kan öka motståndskraften mot försök att gissa valvets lösenfras, men kan även göra öppningen av valvet långsammare.

KDF-rotation ska inte förändra de lösenord som genereras från dina alias.

> **Viktigt:** Skapa en aktuell säkerhetskopia och kontrollera att den kan återställas innan du byter valvets lösenfras eller genomför KDF-rotation. Om en sådan åtgärd misslyckas eller avbryts kan valvet i undantagsfall bli oåtkomligt. Stäng inte av datorn medan åtgärden pågår.

### Synkroniseringens säkerhetsinställningar

Du kan visa installationens synkfingeravtryck för att hjälpa mottagaren av en synkfil att kontrollera avsändarens identitet.

Du kan även återställa listan över betrodda synkavsändare.

Efter en sådan återställning behöver tidigare godkända avsändare godkännas på nytt.

Att återställa betrodda avsändare är en säkerhetsåtgärd, inte en metod för att kringgå ett importfel eller en aliaskonflikt.

### Om Key2Pass

Högerklicka på Key2Pass-ikonen och välj **Om Key2Pass**.

Här hittar du information om programmet, aktuell version och licensnivå samt vägar till support och eventuellt Premium-köp.

Kontrollera alltid licensstatus i själva programmet efter ett köp eller en återinstallation.

## Felsökning

| Problem | Kontrollera först |
|---|---|
| Key2Pass-ikonen visas inte | Att programmet är startat och att ikonen inte finns bland Windows dolda systemfältsikoner. |
| Ctrl+Shift+P fungerar inte | Att Key2Pass körs och att snabbtangenten inte används av något annat program. |
| Ett alias hittas inte | Stavning, stora och små bokstäver samt att rätt valv är öppet. |
| Ett alias kan inte användas | Valvstatus, licensnivå och om aliaset är tillgängligt för lösenordsgenerering. |
| Ett genererat lösenord fungerar inte | Att rätt alias används och om aliaset nyligen har redigerats eller ersatts. |
| Lösenordet kan inte klistras in | Att tiden för urklipp inte har löpt ut och att rätt inmatningsfält är valt. |
| Valvet kan inte öppnas | Att rätt lösenfras används. Radera inte valvfilerna. |
| Det går inte att skapa fler alias | Om licensgränsen för Basic har uppnåtts. |
| Synk-export är inaktiverad | Att valvet är öppet och att licensnivån verkligen är Premium. |
| Synkimport misslyckas | Rätt synkfil, korrekt lösenfras, licensbegränsningar och programmets felmeddelande. |
| Synkimport rapporterar aliaskonflikter | Att alias med samma namn inte genererar olika lösenord. |
| Avsändaren av en synkfil kan inte verifieras | Jämför fingeravtrycket med den avsändande installationen. |
| iOS kan inte importera en synkfil | Att filen är avsedd för synkimport, att rätt lösenfras används och att avsändaren hanteras korrekt. |
| Premium visas inte efter köp | Microsoft Store-konto och programmets kontroll av licensrättigheten. |
| Säkerhetskopian kan inte verifieras | Rätt fil, säkerhetskopians lösenord och eventuell ursprunglig valvlösenfras. |
| Återställning misslyckas | Läs felmeddelandet. Behåll valvfiler, säkerhetskopior och lösenfraser. |
| Programmet anger att manuell återställning krävs | Avbryt egna reparationsförsök och kontakta supporten. |

### Om ett lösenord inte längre fungerar

Om ett tidigare fungerande lösenord inte längre accepteras av en tjänst bör du först kontrollera att du använder rätt alias.

Kontrollera även om aliaset nyligen har redigerats, om ett annat valv har återställts eller om du använder en annan Key2Pass-installation än tidigare.

Ändra inte aliasets PIN-kod, domän eller lösenordspolicy i ett försök att återskapa ett tidigare lösenord utan att först ha säkerhetskopierat dina aktuella uppgifter.

### Om programmet behöver återställning

Om Key2Pass rapporterar att valvet eller en tidigare synkåtgärd behöver återställas ska du följa programmets anvisningar.

Radera inte valvfiler och avinstallera inte programmet som ett första försök att lösa problemet.

Vid kvarstående problem: notera programversion, Windows-version, vad du gjorde och exakt felmeddelande.

**Skicka aldrig valvets lösenfras, säkerhetskopiors lösenord, synkfilers lösenfraser, PIN-koder eller genererade lösenord till supporten.**

## Säkerhet och integritet

Key2Pass är utformat för lokal lösenordsgenerering.

De lösenord som används för dina inloggningar genereras när du behöver dem. De lagras inte som en traditionell lista över färdiga lösenord i Key2Pass-valvet.

Valvet innehåller i stället de uppgifter som behövs för att kunna återskapa lösenorden.

### Rekommendationer för säker användning

- Använd en stark och unik lösenfras för valvet.
- Förvara lösenfrasen på ett säkert ställe, skilt från datorn.
- Använd långa genererade lösenord där tjänsten tillåter det.
- Välj unika alias för olika inloggningar.
- Dela inte PIN-koder eller andra lösenordsbestämmande uppgifter med obehöriga.
- Ändra inte fungerande alias utan ett konkret behov.
- Stäng valvet när du inte vill att dess funktioner ska vara tillgängliga.
- Lås Windows när du lämnar datorn.
- Var försiktig med urklippshistorik och synkronisering av urklipp.
- Säkerhetskopiera valvet regelbundet.
- Kontrollera avsändarens fingeravtryck när du importerar synkfiler.
- Använd flerfaktorsautentisering hos de tjänster som erbjuder detta.
- Håll Windows och Key2Pass uppdaterade.

Key2Pass kan inte skydda dig mot alla risker på en dator som har infekterats av skadlig programvara eller där obehöriga har tillgång till din Windows-session.

### Lokal lagring och kommunikation

Key2Pass behöver inte skicka dina alias eller genererade lösenord till någon central tjänst för att kunna generera lösenord.

Du bestämmer själv om och hur du överför säkerhetskopior och synkfiler till andra lagringsplatser eller enheter.

Microsoft Store och Windows kan behandla information enligt sina respektive villkor och integritetspolicyer, exempelvis i samband med installation, uppdatering och licenshantering.

Mer information finns i Key2Pass separata integritetspolicy på supportsidan.

## Uppdatering och support

Microsoft Store kan erbjuda uppdateringar av Key2Pass.

Gör en aktuell säkerhetskopia före större programuppdateringar och kontrollera att du har tillgång till nödvändiga lösenord och lösenfraser.

Installera normalt den nya versionen utan att först avinstallera den befintliga.

### Avinstallation

Om du inte längre vill använda Key2Pass kan du avinstallera programmet via Windows inställningar för installerade appar.

**Avinstallation eller återställning av appens lokala data kan innebära att du förlorar tillgången till ditt valv.**

Säkerhetskopiera därför alltid valvet innan du avinstallerar programmet om du vill kunna använda dina alias igen vid ett senare tillfälle.

Säkerhetskopior och synkfiler som du själv har sparat på andra lagringsplatser behöver hanteras separat.

### Support

För frågor, felrapporter och synpunkter: **[contact@eureka.nu](mailto:contact@eureka.nu)**.

Ange gärna programversion, Windows-version och en kort beskrivning av problemet, men aldrig hemliga uppgifter.

### Dokument och länkar

- [Key2Pass – svensk supportsida för Windows](https://per-ake-olsson.github.io/Support/Key2Pass/Win/Swe/)
- [Key2Pass – svensk supportsida för iPhone och iPad](https://per-ake-olsson.github.io/Support/Key2Pass/iOS/Swe/)
- [Key2-plattformens supportsida](https://per-ake-olsson.github.io/Support/)

På Key2Pass supportsidor finns aktuella användarmanualer, integritetspolicyer och nedladdningsbart testmaterial.
