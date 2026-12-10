# Integritetspolicy för Key2Pass iOS

Denna kompletterande integritetsinformation beskriver **Key2Pass-specifik hantering av lösenord, alias, inloggnings-ID och lokalt lagrade uppgifter på iPhone och iPad**. Eureka Consulting AB:s generella personuppgiftspolicy beskriver bland annat hur personuppgifter hanteras vid kontakt och support, vilka rättigheter du har och hur du kontaktar oss i integritetsfrågor.

**1. Lokal lösenordsgenerering**  
Key2Pass genererar lösenord lokalt på din enhet utifrån de alias och tillhörande uppgifter som du har skapat i Key2Pass för Windows och överfört till din iPhone eller iPad. Lösenorden genereras när du behöver dem och lagras inte som färdiga lösenord i Key2Pass-valvet. Lösenordsgenereringen kräver ingen internetanslutning eller extern molntjänst. Eureka Consulting AB samlar inte in dina alias, inloggnings-ID eller genererade lösenord genom denna funktion.

**2. Lokal lagring och skydd**  
Key2Pass använder ett lokalt krypterat valv baserat på säkerhetsplattformen Key2Vault. Valvet skyddar dina importerade alias, lösenordsbestämmande uppgifter, inloggnings-ID och andra uppgifter som behövs för appens funktion. Appen använder enhetens skyddade lagring för att hantera åtkomsten till valvet. Programinställningar och eventuell lokal diagnostikinformation kan också lagras på enheten. De uppgifter du importerar kan innehålla personuppgifter eller annan känslig information. Skydda därför din iPhone eller iPad mot obehörig åtkomst. Eureka Consulting AB har inte tillgång till innehållet i ditt valv.

**3. Synkronisering och säkerhetskopiering**  
Alias och inloggnings-ID överförs till din iPhone eller iPad med hjälp av krypterade synkfiler som skapas i Key2Pass för Windows. Synkexport från Windows kräver Premium. Överföringen sker manuellt och Key2Pass använder ingen central synkroniseringstjänst. Synkfingeravtrycket används för att kontrollera avsändaridentiteten vid import av synkfiler som stöder denna funktion. En lyckad synkimport ersätter tidigare importerade alias och inloggnings-ID med innehållet i den nya synkfilen. Säkerhetskopiering av dina ursprungliga uppgifter sker i Windows. Vid behov kan det lokala valvet på din iPhone eller iPad återskapas med hjälp av en synkexport från Windows. Du hanterar själv synkfiler, tillhörande överföringslösenfraser samt hur filerna överförs, förvaras och raderas.

**4. Urklipp och hantering av känsliga uppgifter**  
När du genererar ett lösenord eller kopierar ett inloggnings-ID överförs uppgiften till enhetens urklipp för att kunna klistras in i en annan applikation. Key2Pass har funktionalitet för automatisk rensning av urklipp. iOS, iPadOS och andra applikationer kan dock hantera kopierade uppgifter separat, exempelvis genom Apples funktioner för delning av urklipp mellan enheter. Du bör därför vara försiktig med sådana funktioner när du hanterar känsliga uppgifter.

**5. Lagring och radering**  
Dina importerade uppgifter hanteras lokalt på din enhet. Du ansvarar själv för att hantera och vid behov radera dessa uppgifter. Avinstallation eller återställning av appens lokala data kan innebära att du förlorar tillgången till valvet. Uppgifter i enhetens skyddade lagring kan ha en separat livscykel. Synkfiler som du har sparat i appen Filer eller på andra lagringsplatser behöver hanteras och raderas separat. Eureka Consulting AB förvarar inga centrala säkerhetskopior av ditt valv.

**6. Andra tjänsters behandling av uppgifter**  
Key2Pass för iPhone och iPad är gratis och erbjuder inga köp eller upplåsningar via App Store. Apple, iOS, iPadOS och App Store kan behandla uppgifter enligt respektive tjänsts villkor och integritetsinformation, exempelvis i samband med installation och programuppdateringar. Om du väljer att använda externa lagrings- eller filöverföringstjänster för dina synkfiler gäller även dessa tjänsters villkor och integritetsinformation.

**7. Generell personuppgiftspolicy**  
För behandling av personuppgifter i samband med support, kontakt med Eureka Consulting AB och dina rättigheter hänvisar vi till den generella policyn:

> [Personuppgiftspolicy för Eureka Consulting AB](https://www.eureka.nu/personuppgiftspolicy)
