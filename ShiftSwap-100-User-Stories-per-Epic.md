# ShiftSwap – User Stories per Epic

**Grupp:** 9 · KYH – DSO26  
**Kurs:** Agila metoder och kravhantering  
**Version:** 2.0 – granskningsunderlag  
**Omfattning:** 100 User Stories, 25 per Epic

## Utgångspunkt

ShiftSwap är en skalbar lösning för regelstyrda, automatiserade arbetspassbyten. Den primära målgruppen är offentliga verksamheter med schemalagd personal, exempelvis kommuner, regioner och statliga verksamheter. Ett passbyte ska kunna genomföras utan manuell handläggning när berörda medarbetare har accepterat bytet och samtliga tillämpliga krav är uppfyllda. Berörda scheman och avdelningar ska uppdateras och medarbetarna ska kunna få notifikationer via valda enheter och kanaler.

Detta underlag innehåller produktkrav, inte arbetsuppgifter för gruppens Figma-projekt. Kraven är kandidater för granskning, inte beslutade funktioner. Vissa avser den tänkta framtida appen snarare än den första prototypen. Nya funktioner utöver produktvisionen är förslag som gruppen kan välja bort.

| Epic | Område | Antal |
| --- | --- | ---: |
| EP-01 | Passbyten och matchning | 25 |
| EP-02 | Schemaläggning och regelverk | 25 |
| EP-03 | Administration och säkerhet | 25 |
| EP-04 | Användarupplevelse och kommunikation | 25 |
| **Totalt** | | **100** |

## Granskning i gruppen

- Bedöm om varje story är relevant för målgruppen, tydlig, självständig, värdeskapande och testbar.
- Behåll, omformulera, dela upp, slå samman eller stryk krav. Underkategorierna är endast ett stöd för diskussionen.
- Prioritera godkända krav med MoSCoW. Välj vilka som ska demonstreras i prototypen och vilka som hör till framtida utveckling.
- Estimera gemensamt med Planning Poker och komplettera utvalda krav med acceptanskriterier.
- ID-numren är nya och Epic-baserade; de motsvarar inte direkt numren i det tidigare underlaget med 200 User Stories.

---

## EP-01 – Passbyten och matchning

**Syfte:** Medarbetare ska självständigt kunna hitta, föreslå och genomföra passbyten utan manuell mellanhand.

### Skapa bytesförslag

#### EP-01-US-01 – Publicera arbetspass för byte
Som medarbetare vill jag kunna publicera ett av mina arbetspass för byte så att jag kan hitta en kollega som vill byta med mig.

#### EP-01-US-02 – Ange önskad bytesperiod
Som medarbetare vill jag kunna ange vilka datum jag kan arbeta i stället så att jag får bytesförslag som passar min planering.

#### EP-01-US-03 – Ange önskad passtyp
Som medarbetare vill jag kunna ange om jag föredrar dag-, kvälls- eller nattpass så att jag kan hitta arbetstider som passar min situation.

#### EP-01-US-04 – Förhandsgranska bytesförslag
Som medarbetare vill jag kunna granska mitt bytesförslag före publicering så att jag kan rätta felaktiga uppgifter innan kollegor ser det.

#### EP-01-US-05 – Ange giltighetstid
Som medarbetare vill jag kunna ange när mitt bytesförslag ska upphöra att gälla inom verksamhetens tillåtna tidsgränser så att jag inte får erbjudanden för sent.

### Hitta och matcha arbetspass

#### EP-01-US-06 – Visa möjliga passbyten
Som medarbetare vill jag kunna se öppna bytesförslag som jag är behörig att delta i så att jag kan hitta relevanta alternativ.

#### EP-01-US-07 – Automatisk matchning
Som medarbetare vill jag få automatiska matchningsförslag utifrån mitt schema och mina önskemål så att jag slipper kontakta varje kollega individuellt.

#### EP-01-US-08 – Förklara matchningsförslag
Som medarbetare vill jag kunna se varför ett visst pass rekommenderas så att jag kan bedöma om förslaget passar mig.

#### EP-01-US-09 – Matcha mellan tillåtna avdelningar
Som medarbetare med flera arbetsplaceringar vill jag kunna få matchningar över tillåtna avdelningsgränser så att jag får fler möjligheter att byta pass.

#### EP-01-US-10 – Föreslå alternativ vid utebliven matchning
Som medarbetare vill jag kunna få förslag på alternativa pass när ingen exakt matchning finns så att jag kan överväga andra lösningar.

### Acceptera och avböja

#### EP-01-US-11 – Acceptera bytesförslag
Som medarbetare vill jag kunna acceptera ett öppet bytesförslag direkt i appen så att jag kan komma överens med en kollega utan en administrativ mellanhand.

#### EP-01-US-12 – Avböja ett riktat bytesförslag
Som medarbetare vill jag kunna avböja ett bytesförslag som riktats till mig så att kollegan vet att jag inte kan delta i bytet.

#### EP-01-US-13 – Lämna motförslag
Som medarbetare vill jag kunna föreslå ett annat eget pass i utbyte så att jag kan hitta en överenskommelse när det ursprungliga alternativet inte passar.

#### EP-01-US-14 – Avböja motförslag
Som medarbetare vill jag kunna avböja ett motförslag utan att mitt ursprungliga erbjudande stängs så att jag kan fortsätta söka andra bytesalternativ.

#### EP-01-US-15 – Bekräfta ändrade villkor
Som medarbetare vill jag kunna bekräfta den slutliga versionen av en ändrad bytesöverenskommelse så att inget byte genomförs på villkor jag inte har accepterat.

### Hantera pågående bytesförslag

#### EP-01-US-16 – Spara bytesutkast
Som medarbetare vill jag kunna spara ett ofärdigt bytesförslag så att jag kan fortsätta med det vid ett senare tillfälle.

#### EP-01-US-17 – Ändra öppet bytesförslag
Som medarbetare vill jag kunna ändra ett publicerat förslag som ännu inte accepterats så att jag kan hålla mina önskemål aktuella.

#### EP-01-US-18 – Återkalla bytesförslag
Som medarbetare vill jag kunna dra tillbaka ett öppet bytesförslag så att ett byte inte genomförs när mitt behov har förändrats.

#### EP-01-US-19 – Visa egna bytesförslag
Som medarbetare vill jag kunna se mina öppna bytesförslag samlade på ett ställe så att jag kan följa upp och hantera dem.

#### EP-01-US-20 – Avsluta förfallna erbjudanden automatiskt
Som medarbetare vill jag att mina bytesförslag automatiskt stängs när giltighetstiden löpt ut så att ingen kan acceptera ett inaktuellt erbjudande.

### Genomföra och bekräfta byten

#### EP-01-US-21 – Visa vad som byts
Som medarbetare vill jag kunna se vilket pass jag lämnar och vilket jag får före min slutliga bekräftelse så att jag kan fatta ett informerat beslut.

#### EP-01-US-22 – Genomföra regelrätt passbyte automatiskt
Som medarbetare vill jag att ett gemensamt accepterat passbyte genomförs automatiskt när alla kontroller godkänts så att jag slipper vänta på manuell handläggning.

#### EP-01-US-23 – Förhindra dubbelacceptans
Som medarbetare vill jag få besked om ett erbjudande redan har accepterats av någon annan så att jag inte räknar med ett pass som inte längre är tillgängligt.

#### EP-01-US-24 – Avbryta före genomförande
Som medarbetare vill jag kunna avbryta en ännu inte genomförd bytesöverenskommelse inom tillåtna villkor så att jag kan hantera ett förändrat behov.

#### EP-01-US-25 – Få kvittens på genomfört byte
Som medarbetare vill jag kunna se en kvittens med tidpunkt och referens efter ett genomfört passbyte så att jag kan verifiera att överenskommelsen registrerats.

---

## EP-02 – Schemaläggning och regelverk

**Syfte:** Passbyten ska kunna kontrolleras automatiskt mot aktuella scheman, tillgänglighet, tillämpliga arbetstidsregler och andra fastställda bytesvillkor.

### Arbetsschema och passinformation

#### EP-02-US-01 – Visa aktuellt arbetsschema
Som medarbetare vill jag kunna se mitt aktuella arbetsschema så att jag kan planera min arbetstid och min fritid.

#### EP-02-US-02 – Välja schemaperiod
Som medarbetare vill jag kunna välja vilken tidsperiod mitt schema visar så att jag kan planera både närliggande och framtida pass.

#### EP-02-US-03 – Visa passdetaljer
Som medarbetare vill jag kunna se ett arbetspass starttid, sluttid, arbetsplats och arbetsfunktion så att jag kan bedöma vad passet innebär.

#### EP-02-US-04 – Visa nattpass över datumgräns
Som medarbetare vill jag kunna se hela tidsintervallet för nattpass som sträcker sig över två datum så att jag undviker missförstånd om arbetstiden.

#### EP-02-US-05 – Visa schemalagd ledighet och raster
Som medarbetare vill jag kunna se planerad ledighet och registrerade raster i schemat så att jag får en tydlig bild av min tjänstgöring.

### Tillgänglighet och schemakonflikter

#### EP-02-US-06 – Ange tillgänglighet
Som medarbetare vill jag kunna ange vilka tider jag är tillgänglig för passbyten så att jag inte får matchningsförslag när jag inte kan arbeta.

#### EP-02-US-07 – Kontrollera schemakrockar
Som medarbetare vill jag att överlappande arbetspass kontrolleras automatiskt före ett byte så att jag inte blir schemalagd på två platser samtidigt.

#### EP-02-US-08 – Kontrollera registrerad frånvaro
Som medarbetare vill jag att ett föreslaget byte kontrolleras mot min registrerade frånvaro så att jag inte åtar mig arbete under en period då jag inte är tillgänglig.

#### EP-02-US-09 – Kontrollera förflyttningstid
Som medarbetare med flera arbetsplatser vill jag att nödvändig förflyttningstid mellan pass kontrolleras när verksamheten kräver det så att mitt schema blir praktiskt genomförbart.

#### EP-02-US-10 – Visa konsekvenser för schemat
Som medarbetare vill jag kunna se hur mitt schema skulle förändras om ett byte genomförs så att jag kan bedöma effekten på mina övriga arbetspass.

### Arbetstidsregler och vila

#### EP-02-US-11 – Kontrollera dygnsvila
Som medarbetare vill jag att passbyten kontrolleras mot tillämpliga krav på dygnsvila så att mitt schema inte strider mot de viloregler som gäller för mig.

#### EP-02-US-12 – Kontrollera veckovila
Som medarbetare vill jag att det nya schemat kontrolleras mot tillämpliga krav på veckovila så att jag får den återhämtning som krävs.

#### EP-02-US-13 – Kontrollera sammanlagd arbetstid
Som verksamhetsansvarig vill jag att sammanlagd arbetstid kontrolleras över relevant beräkningsperiod så att passbyten inte medför otillåtna arbetstidsutfall.

#### EP-02-US-14 – Kontrollera nattarbete
Som verksamhetsansvarig vill jag att byten som medför nattarbete kontrolleras mot tillämpliga begränsningar så att otillåtna arbetstider kan förhindras.

#### EP-02-US-15 – Kontrollera individuella arbetstidsvillkor
Som personalansvarig vill jag att registrerade individuella arbetstidsbegränsningar beaktas automatiskt så att passbyten respekterar berörda medarbetares villkor.

### Regelstyrning och automatiska beslut

#### EP-02-US-16 – Tillämpa rätt kollektivavtalsregler
Som regeladministratör vill jag kunna koppla tillämpliga avtalsregler till respektive personalgrupp så att automatiska kontroller utgår från rätt regelverk.

#### EP-02-US-17 – Ange lokala bytesvillkor
Som verksamhetsansvarig vill jag kunna ange vilka passkombinationer som får bytas inom verksamheten så att automatiseringen följer lokala förutsättningar.

#### EP-02-US-18 – Ange minsta framförhållning
Som bemanningsansvarig vill jag kunna definiera hur nära inpå passets start ett byte får genomföras så att verksamheten hinner anpassa sig till förändringen.

#### EP-02-US-19 – Förklara stoppat passbyte
Som medarbetare vill jag få en begriplig motivering när en regel hindrar ett byte så att jag kan förstå utfallet och söka ett tillåtet alternativ.

#### EP-02-US-20 – Kontrollera regler före genomförande
Som verksamhetsansvarig vill jag att samtliga tillämpliga kontroller körs på nytt precis före genomförandet så att ett tidigare giltigt erbjudande inte genomförs när förutsättningarna har förändrats.

### Schemauppdatering och datakvalitet

#### EP-02-US-21 – Uppdatera båda medarbetarnas scheman
Som schemaansvarig vill jag att båda medarbetarnas scheman uppdateras automatiskt som en sammanhållen ändring så att inte endast ena sidan av bytet registreras.

#### EP-02-US-22 – Visa aktuell bemanningsöversikt
Som avdelningsansvarig vill jag kunna se den uppdaterade personalfördelningen efter ett passbyte så att jag kan planera verksamheten utifrån rätt schemauppgifter.

#### EP-02-US-23 – Stoppa byte vid inaktuellt underlag
Som verksamhetsansvarig vill jag att automatiska passbyten stoppas när nödvändiga schemauppgifter inte kan verifieras så att felaktiga beslut undviks.

#### EP-02-US-24 – Ansluta befintligt schemaläggningssystem
Som systemförvaltare vill jag kunna ansluta ett kompatibelt schemaläggningssystem så att arbetspass och bekräftade ändringar kan hållas aktuella utan dubbelregistrering.

#### EP-02-US-25 – Korrigera felaktig schemauppdatering
Som schemaansvarig vill jag kunna initiera en spårbar korrigering av ett felaktigt genomfört byte så att schemat återställs utan att tidigare händelser döljs.

---
## EP-03 – Administration och säkerhet

**Syfte:** Verksamheten ska kunna administrera användare och regler, säkerställa bemanning och skydda information utan att införa manuell handläggning av regelrätta passbyten.

### Användarkonton och åtkomst

#### EP-03-US-01 – Logga in med arbetskonto
Som medarbetare vill jag kunna logga in med mitt arbetskonto så att jag får säker åtkomst till rätt verksamhets arbetspass.

#### EP-03-US-02 – Logga ut
Som medarbetare vill jag kunna logga ut från appen så att mina uppgifter inte är tillgängliga för andra som använder samma enhet.

#### EP-03-US-03 – Återfå kontoåtkomst
Som medarbetare vill jag kunna återfå åtkomst till mitt konto genom verksamhetens godkända återställningsprocess så att jag kan fortsätta hantera mina pass.

#### EP-03-US-04 – Avsluta session på förlorad enhet
Som medarbetare vill jag kunna avsluta en aktiv session på en annan enhet så att jag kan skydda mitt konto om enheten försvinner.

#### EP-03-US-05 – Avveckla arbetskonto
Som behörighetsadministratör vill jag kunna återkalla åtkomsten när en anställning upphör så att tidigare medarbetare inte längre kan nå verksamhetens information.

### Organisation och behörigheter

#### EP-03-US-06 – Hantera organisatoriska enheter
Som verksamhetsadministratör vill jag kunna konfigurera avdelningar och arbetsplatser inom organisationen så att arbetspass kopplas till rätt verksamhet.

#### EP-03-US-07 – Tilldela användarroller
Som behörighetsadministratör vill jag kunna tilldela roller med definierade behörigheter så att varje användare får tillgång till de funktioner som krävs för arbetet.

#### EP-03-US-08 – Begränsa åtkomst per avdelning
Som behörighetsadministratör vill jag kunna avgränsa användares åtkomst till deras tillåtna organisatoriska enheter så att obehörig insyn förhindras.

#### EP-03-US-09 – Hantera flera arbetsplaceringar
Som personaladministratör vill jag kunna koppla en medarbetare till flera tillåtna arbetsplatser så att personer med delad tjänstgöring kan använda appen på rätt sätt.

#### EP-03-US-10 – Återanvända organisationsinställningar
Som verksamhetsadministratör vill jag kunna tillämpa gemensamma grundinställningar på flera avdelningar så att konfigurationen kan hanteras effektivt även i större organisationer.

### Bemanning och kompetens

#### EP-03-US-11 – Kontrollera minimibemanning
Som bemanningsansvarig vill jag att bemanningsnivån kontrolleras automatiskt före varje passbyte så att fastställda minimikrav upprätthålls.

#### EP-03-US-12 – Kontrollera kompetenskrav
Som verksamhetsansvarig vill jag att medarbetarens registrerade kompetens kontrolleras mot passets krav så att arbetet utförs av personal med rätt kompetens.

#### EP-03-US-13 – Kontrollera giltiga yrkesbehörigheter
Som verksamhetsansvarig vill jag att tidsbegränsade yrkesbehörigheter kontrolleras för datumet då passet utförs så att utgångna behörigheter inte accepteras.

#### EP-03-US-14 – Kontrollera kompetenssammansättning
Som bemanningsansvarig vill jag att teamets samlade kompetens kontrolleras efter ett föreslaget byte så att kritiska arbetsfunktioner inte blir obemannade.

#### EP-03-US-15 – Styra byten mellan avdelningar
Som verksamhetsansvarig vill jag kunna ange vilka organisatoriska enheter som får utbyta personal så att automatiska passbyten håller sig inom verksamhetens fastställda gränser.

### Integritet och informationssäkerhet

#### EP-03-US-16 – Begränsa synliga schemauppgifter
Som medarbetare vill jag kunna erbjuda ett pass för byte utan att hela mitt schema exponeras så att jag kan värna min integritet gentemot kollegor.

#### EP-03-US-17 – Skydda privata frånvaroskäl
Som medarbetare vill jag att systemet hanterar frånvarorelaterade bytesbegränsningar utan att avslöja orsaken för kollegor så att känsliga uppgifter skyddas.

#### EP-03-US-18 – Se egna personuppgifter
Som medarbetare vill jag kunna se vilka personuppgifter tjänsten använder så att jag kan identifiera eventuella fel och förstå hur mina uppgifter behandlas.

#### EP-03-US-19 – Skydda information vid överföring
Som informationssäkerhetsansvarig vill jag att person- och schemauppgifter skyddas under överföring så att risken för obehörig åtkomst minskar.

#### EP-03-US-20 – Hantera bevarande och gallring
Som informationsförvaltningsansvarig vill jag kunna tillämpa verksamhetens beslutade bevarande- och gallringsregler så att information hanteras enligt fastställda krav.

### Historik, spårbarhet och uppföljning

#### EP-03-US-21 – Visa egen byteshistorik
Som medarbetare vill jag kunna se mina tidigare genomförda passbyten så att jag kan följa upp förändringar i min arbetstid.

#### EP-03-US-22 – Granska automatiska beslut
Som behörig verksamhetsansvarig vill jag kunna se vilka kontroller och regelversioner som låg till grund för ett passbytesbeslut så att jag kan utreda eventuella avvikelser.

#### EP-03-US-23 – Logga ändringar av regelverk
Som regeladministratör vill jag kunna se vem som ändrade en regel och när ändringen gjordes så att förändringar i automatiska beslut kan följas upp.

#### EP-03-US-24 – Skydda händelsehistorik
Som informationssäkerhetsansvarig vill jag att obehöriga användare förhindras från att ändra relevanta händelseloggar så att granskningsunderlaget förblir tillförlitligt.

#### EP-03-US-25 – Följa upp passbyten
Som verksamhetsansvarig vill jag kunna se aggregerad statistik över genomförda och stoppade passbyten per vald period så att jag kan identifiera förbättringsbehov i verksamheten.

---

## EP-04 – Användarupplevelse och kommunikation

**Syfte:** Appens gränssnitt ska vara begripligt och tillgängligt, samtidigt som relevanta händelser kommuniceras automatiskt till rätt medarbetare och avdelningar.

### Startsida och navigation

#### EP-04-US-01 – Visa personlig startsida
Som medarbetare vill jag kunna se mitt nästa arbetspass och aktuella bytesärenden på startsidan så att jag snabbt får en överblick över det som berör mig.

#### EP-04-US-02 – Navigera mellan huvudfunktioner
Som medarbetare vill jag enkelt kunna växla mellan schema, passbyten och notifikationer så att jag hittar rätt funktion utan onödiga steg.

#### EP-04-US-03 – Visa aktuell bytesstatus
Som medarbetare vill jag kunna se en tydlig status på ett bytesärende så att jag kan skilja öppna, pågående, genomförda och stoppade byten åt.

#### EP-04-US-04 – Hantera användarprofil
Som medarbetare vill jag kunna se min arbetsrelaterade profil och ändra tillåtna personliga inställningar så att appen fungerar utifrån mina behov.

#### EP-04-US-05 – Växla arbetsplatskontext
Som medarbetare med flera placeringar vill jag kunna välja vilken arbetsplats jag för tillfället arbetar med i appen så att jag inte hanterar pass i fel verksamhet.

### Sökning och filtrering

#### EP-04-US-06 – Filtrera efter datum
Som medarbetare vill jag kunna filtrera bytesförslag efter datum så att jag hittar pass som passar min kalender.

#### EP-04-US-07 – Filtrera efter arbetsplats
Som medarbetare vill jag kunna filtrera bytesförslag efter tillåtna arbetsplatser så att jag snabbt hittar pass på en lämplig plats.

#### EP-04-US-08 – Filtrera efter passtyp
Som medarbetare vill jag kunna filtrera erbjudanden efter dag-, kvälls- eller nattpass så att jag hittar arbetstider som passar mig.

#### EP-04-US-09 – Sortera bytesförslag
Som medarbetare vill jag kunna sortera bytesförslag efter passens starttid så att jag kan uppmärksamma de mest tidskritiska alternativen.

#### EP-04-US-10 – Spara sökfilter
Som medarbetare vill jag kunna spara återkommande sökfilter så att jag slipper ställa in samma sökning varje gång.

### Notifikationer om passbyten

#### EP-04-US-11 – Avisera matchande bytesförslag
Som medarbetare vill jag få en notifikation när ett nytt bytesförslag matchar mina önskemål så att jag kan ta ställning till erbjudandet i tid.

#### EP-04-US-12 – Avisera accepterat bytesförslag
Som medarbetare vill jag få en notifikation när en kollega accepterar mitt förslag så att jag kan följa bytesärendets utveckling.

#### EP-04-US-13 – Avisera ändrat eller återkallat förslag
Som medarbetare vill jag få besked när ett bytesförslag som jag deltar i ändras eller återkallas så att jag inte planerar utifrån inaktuella uppgifter.

#### EP-04-US-14 – Avisera genomfört passbyte
Som medarbetare vill jag få en notifikation när mitt passbyte är genomfört och schemat uppdaterat så att jag kan utgå från den nya arbetstiden.

#### EP-04-US-15 – Avisera stoppat passbyte
Som medarbetare vill jag få besked när ett överenskommet passbyte stoppas av en automatisk kontroll så att jag vet att mitt ursprungliga pass fortfarande gäller.

### Notifieringsenheter och avdelningskommunikation

#### EP-04-US-16 – Välja flera notifieringsenheter
Som medarbetare vill jag kunna välja vilka av mina registrerade enheter som ska ta emot notifikationer så att jag kan få information där jag behöver den.

#### EP-04-US-17 – Välja notifieringskanaler
Som medarbetare vill jag kunna välja bland verksamhetens tillåtna kommunikationskanaler så att jag får meddelanden på ett sätt som passar mig.

#### EP-04-US-18 – Anpassa valfria notifikationer
Som medarbetare vill jag kunna ställa in vilka valfria händelser som ska generera notifikationer så att jag kan begränsa mängden mindre relevant information.

#### EP-04-US-19 – Informera berörda avdelningar automatiskt
Som avdelningsansvarig vill jag få automatiska uppdateringar om passbyten som påverkar min avdelning så att jag kan hålla verksamheten informerad utan att godkänna varje byte.

#### EP-04-US-20 – Konfigurera avdelningarnas informationsmottagare
Som verksamhetsansvarig vill jag kunna ange vilka funktioner som ska få automatiska uppdateringar så att relevant information når rätt mottagare.

### Tillgänglighet och användbarhet

#### EP-04-US-21 – Använda mobil och dator
Som medarbetare vill jag kunna hantera passbyten från både mobil och dator så att jag kan använda tjänsten på den enhet jag har tillgång till.

#### EP-04-US-22 – Använda tangentbordsnavigation
Som medarbetare vill jag kunna navigera i appens centrala funktioner med tangentbord så att jag kan hantera passbyten utan mus.

#### EP-04-US-23 – Använda skärmläsare
Som medarbetare som använder skärmläsare vill jag kunna få relevant passinformation och formulär upplästa i begriplig ordning så att jag självständigt kan hantera mina passbyten.

#### EP-04-US-24 – Visa status utan färgberoende
Som medarbetare vill jag kunna identifiera ett bytesärendes status med text eller symboler utöver färg så att jag kan förstå informationen även om jag har svårt att uppfatta färgskillnader.

#### EP-04-US-25 – Visa begripliga felmeddelanden
Som medarbetare vill jag kunna se vad som behöver rättas när en åtgärd i appen inte kan genomföras så att jag kan fortsätta utan onödiga försök.

---

## Att diskutera före fastställande

- Ska passbyten endast vara direkta byten mellan två medarbetare, eller även omfatta riktade erbjudanden, motförslag och byten mellan avdelningar?
- Vilka arbetstids-, kompetens- och bemanningsregler behöver demonstreras i prototypen? Exakta regler och eventuella undantag behöver fastställas för vald verksamhetskontext.
- Vilka användarroller, notifieringsenheter och kommunikationskanaler ska ingå i den första versionen?
- Ska prototypen illustrera integration med en befintlig schemakälla eller utgå från ett fiktivt schema?

Skalbarhet, prestanda, driftsäkerhet och tillgänglighet behöver vid fortsatt kravarbete även konkretiseras som mätbara kvalitetskrav. Dessa User Stories ersätter inte en sådan kravspecifikation. Helautomatisering innebär här automatiskt genomförande av regelrätta passbyten, inte att undantag, felaktiga underlag eller säkerhetsincidenter lämnas utan ansvarig hantering.

## Underlag

- ShiftSwap-produktvision.md – produktvision, syfte och primär målgrupp.
- Tidigare User Stories-underlag (200 förslag) – bearbetat och avgränsat till gruppens fyra Epics.
- Grupp-uppgift.pdf – lärarens krav på User Stories, Product Backlog, mockup och planerad utvecklingssprint.
- Agila metoder _ Scrum.pdf – lärarens format för User Stories och stöd för prioritering.
