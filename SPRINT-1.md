# Fiktiv utvecklarsprint – Sprint 1

**Status:** planeringsförslag, inte ett åtagande. **Antagande:** en tvåveckors sprint med en fiktiv utvecklargrupp. Faktisk kapacitet, datum, Story Points och ansvar förankras i Sprint Planning. Befintliga Story Points från Planning Poker ska användas; inga nya poäng har hittats på.

## Sprintmål
En medarbetare kan logga in med ett testarbetskonto, se sitt eget schema och publicera ett giltigt arbetspass för byte i en demonstrerbar desktop-/mobilvy. Övriga funktioner kan vara tydligt markerade som ej tillgängliga i denna sprint.

## Föreslagen Sprint Backlog

| Ordning | User Story | Utvecklingsissue | Leverans |
|---|---|---|---|
| 1 | #11 | #32 | Autentisering och sessioner |
| 2 | #6 | #27 | Läsa eget schema |
| 3 | #17 | #38 | Huvudnavigation |
| 4 | #1 | #21 | Databasmodell för bytesförslag |
| 5 | #1 | #22 | Publicering, giltighetstid, återkallande |

Beroenden: #32 före skyddade vyer; #27 och #21 före publicering i #22. #38 kan utvecklas parallellt när gränssnitt och åtkomstkontrakt är överenskomna. Story #1 räknas en gång trots två utvecklingsissues.

## Kapacitetskontroll
Utvecklarna tar fram tillgänglig tid efter frånvaro och möten, jämför med tidigare estimat och väljer ett realistiskt urval. Om hela förslaget inte ryms, minska omfattningen genom att välja färre färdiga stories och anpassa sprintmålet. Inget arbete räknas som levererat enbart för att det är designat.

## Övriga utvecklingsissues – Product Backlog
#23–26, #28–31, #33–37, #39–41. Prioritera efter värde och beroenden i nästa refinement. Nästa naturliga mål är acceptans och låsning av bytesvillkor, därefter slutkontroller, atomär schemauppdatering och bekräftelser. Inget av detta är ett bindande sprintåtagande.

## Definition of Done (förslag)
- [ ] Kod och tester är granskade och integrerade.
- [ ] Relevanta acceptanskriterier verifierade; negativa fall testade.
- [ ] Behörighet, integritet och tillgänglighet kontrollerade där relevant.
- [ ] Desktop och mobil fungerar för vald omfattning.
- [ ] Dokumentation uppdaterad och inkrement demonstrerbart.

## Arbetsflöde
Product Backlog → Ready → In Progress → Review/Test → Done. Utvecklarna äger Sprint Backlog och bryter ned arbetet; produktägaren förklarar värde och prioritering; Scrum Master faciliterar och hjälper undanröja hinder. Daily Scrum används för anpassning. Sprint Review granskar inkrementet med intressenter; Retrospective förbättrar arbetssättet.

## Demo för fiktiv Sprint Review
1. Logga in med testkonto.
2. Visa eget schema och navigation på båda vyer.
3. Välj ett eget pass, granska och publicera med giltighetstid.
4. Visa att ogiltigt eller förfallet förslag inte kan användas samt att återkallande fungerar före låsning.

Detta är en planerad demo; prototypens befintliga funktioner får inte förväxlas med implementerad kod. Alla utvecklingsissues lämnas öppna och utan tilldelning tills gruppen beslutat.
