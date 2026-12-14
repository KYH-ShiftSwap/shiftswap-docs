# EP-04 – Bellas utvecklarunderlag

Det här är min uppföljning av mockups och kommande utveckling i ShiftSwap. [Mockups och sprintar](EP-04-mockups-och-sprintar.md) beskriver planeringen. [Figma-prototypen](https://www.figma.com/design/hCsC8wnfauYtw1p2dCc8hL/ShiftSwap-%E2%80%93-Prototyp) är gruppens gemensamma underlag.

## Backlog och tekniska uppgifter

| Story | Poäng | Teknisk uppgift | Det som ska kontrolleras |
| --- | ---: | --- | --- |
| [#16 Personlig startsida](../../issues/16) | 3 | [#37 Startsida och ärendedetaljer](../../issues/37) | Visa rätt uppgifter för inloggad användare och prova vägen från startsidan till en ärendedetalj. |
| [#17 Huvudnavigation](../../issues/17) | 2 | [#38 Navigation för desktop och mobil](../../issues/38) | Hitta de viktigaste vyerna, se vilken vy som är aktiv och kunna ta sig tillbaka. |
| [#18 Aktuell bytesstatus](../../issues/18) | 3 | [#39 Statusmodell och presentation](../../issues/39) | Visa status med text, exempelvis Väntar på kollegans svar. Prova aktivt, förfallet, återkallat och låst byte. |
| [#19 Användarprofil](../../issues/19) | 2 | [#40 Profil och notifieringsinställningar](../../issues/40) | Kontrollera vad som kan ändras, att valet sparas och att felmeddelandet förklarar vad användaren kan göra. |
| [#20 Notifikationer om passbyten](../../issues/20) | 5 | [#41 Notifikationer vid acceptans och genomförande](../../issues/41) | Visa vilka notiser som alltid skickas och vilka som går att välja bort, när teamet har beslutat reglerna. Testa faktisk leverans för båda händelserna när funktionen finns. |

De fem posterna har sammanlagt 15 story points i Product Backlog. Teamet behöver välja sprintinnehåll och bekräfta ansvar, beroenden, uppskattad tid och kapacitet vid planeringen. Förslag till ordning är att först säkra vägarna via startsida och navigation, sedan enas om statusmodellen och vilka händelser som utlöser en notis. Profil och inställningar kan prototypas parallellt. Leveranstesterna behöver överenskomna regler och en fungerande implementation.

## Kontroller som har gjorts

| Kontroll | Resultat | Återstår |
| --- | --- | --- |
| Desktop, startsida och navigation | I Figma Present gick det att öppna Mitt månadsschema från startsidan och därefter Notifikationer via sidomenyn. | Prova ärendedetaljer, övriga huvudvyer och motsvarande vägar på mobil. |
| [Acceptera bytesförslag](https://www.figma.com/design/hCsC8wnfauYtw1p2dCc8hL/ShiftSwap-%E2%80%93-Prototyp?node-id=123-18) | Det gick att öppna Granska, acceptera, se vänteläget och simulera kollegans godkännande så att bytet låstes i prototypen. | Prova förfallet och återkallat byte, ändrade villkor och begriplighet utan färg. Verifiera reglerna i den byggda appen. |

Profilens sparning, felmeddelanden och faktisk notifieringsleverans är fortfarande öppna kontroller. Genomgången gäller prototypens klickflöden.

## Förslag till Sprint Review och användartest

1. Låt en användare hitta sitt schema och sedan sina notiser utan att peka ut vägen. Upprepa på desktop och mobil.
2. Visa ett väntande byte och be användaren förklara vem som ska agera härnäst. Kontrollera att statusen går att förstå med bara text. Prova även ett avslutat eller förfallet byte.
3. Be användaren hitta profilens notisinställningar och förklara vad ett val innebär. Testa ett felscenario och fråga vad användaren skulle göra för att komma vidare.
4. Dokumentera datum, enhet, story, uppgift, observation, teamets beslut och eventuell före/efter-bild. Lägg uppföljningen vid berörd story när teamet har beslutat hur den ska följas upp.

Observationer från användare och beslut från review fylls i efter genomförandet.

## Min insats och gruppens arbete

- **5 december:** Jag tog fram tio user stories för EP-04 ([ed7b295](../../commit/ed7b295)) och tog bort preliminära estimat inför gemensam bedömning ([07dfb0f](../../commit/07dfb0f)).
- **6 december:** Gruppen använde gemensam Planning Poker. Se [README](README.md) och de valda EP-04-stories ovan.
- **9 december:** Jag tog fram underlag för tre mockupsprintar ([bc10998](../../commit/bc10998)). Gruppen gick igenom mockupförslagen (Loggbok 9/12).
- **10 och 12 december:** Jag arbetade med gruppen i Figma kring inloggning, notiser och bytesflödet. Den tekniska planeringen och estimeringen följdes upp tillsammans med Sorush (Loggbok 10/12 och 12/12).
- **14 december:** Jag följde upp EP-04 mot den gemensamma prototypen och dokumenterade klickkontroller och vad som behöver testas i nästa steg.
