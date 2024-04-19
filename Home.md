# Testbevindingen desktop

Hoewel ik zelf nooit de desktop versie van pinterest gebruik weet ik wel dat bij veel mensen de voorkeur uitgaat naar de desktop versie van de pagina hierdoor was ik heel geintresseerd naar de resultaten van de website, dit is wat uit de testen zijn gekomen.

## performance test en internet snelheid

Als eerste ben ik met mijn groepje gaan kijken naar de snelheid van de website. Omdat het zo een populaire website is had ik hoge scoren verwacht. Tot mijn verbazing scorde de website vrij laag.


![Screenshot 2024-04-16 at 23 48 03](https://github.com/rileyesther/break-the-web/assets/144009597/fd3ced3a-ce6d-4227-a469-e4b45bf9280a)

![Screenshot 2024-04-19 at 10 54 24](https://github.com/rileyesther/break-the-web/assets/144009597/1e08977e-04d0-4eb8-a6b8-c9ba349847e9)


Laten we dit plaatje eens in eenvoudige bewoordingen uitleggen:

Performance:
Op de desktop versie van Pinterest werd een score van 31.

**First Contentful Paint(FCP)**: Het kostte 2,2 seconden voordat de eerste inhoud opkwam nadat de website was geladen.

**Largest Contentful Paint(LCP)**: Het duurde 4,7 seconden voordat het grootste stuk inhoud op het scherm te voorschijn kwam.

**Total Blocking Time(TBT)**: In totaal werd de browser voor 1.540 milliseconden geblokkeerd door taken met prioriteit.

**Cumulative Layout Shift(CLS)**: Er waren geen onverwachte layout shifts.

**Speed Index**: De totale snelheidsindex van de pagina was 4,5 seconden. Dit is beter dan de mobiele versie.



# Testbevindingen mobiele versie

## Performance test en internet snelheid

Zoals ik al eerder heb vermeld gaat mijn voorkeur uit naar de mobiele versie van pinterest, maar na de resultaten van de testen die ik heb uitgevoerd op de mobiele versie is het toch misschien tijd om daar verandering in te brengen.


![Screenshot 2024-04-17 at 00 18 07](https://github.com/rileyesther/break-the-web/assets/144009597/e8a7709d-90ae-48ff-bd08-a9e425dc21ad)

![Screenshot 2024-04-19 at 10 54 35](https://github.com/rileyesther/break-the-web/assets/144009597/a76e016b-9885-4437-baee-b18150b01731)


Performance:
De mobiele versie van Pinterest scoorde een magere 26 op het gebied van prestaties. 

**First Contenful Paint(FCP)**: Het duurde 8,4 seconden voordat enige inhoud van de pagina zichtbaar werd.

**Largest Contentful Paint(LCP)**: Het duurde maar liefst 21,2 seconden voordat de grootste inhoud werd geladen.

**Total Blocking Time(TBT)**: Tijdens het laden van de pagina werden er in totaal 2530 milliseconden aan blokkeringen gevonden.

**Cumulative Layout Shift(CLS)**: Er was een lichte verschuiving in de layout met een score van 0.003, wat niet rampzalig is.

**Speed index**: De totale snelheidsindex is 13,7 seconden.


## Javascript

Wat ik heel opmerkelijk vond was zodra ik javascript uitschakelde op chrome , de hele website als het ware verdween. Geen enkele pagina wilde laden. Ik heb de pagina vele malen opnieuw geprobeerd in te laden maar desondanks mijn vele pogingen was de gehele Pinterest website er niet meer. Door deze bevinding vraag ik me nu wel af hoe de website daadwerkelijk is gebouwd, ik had namelijk verwacht dat een paar buttons het bijvoorbeeld niet meer zouden doen maar de gehele website is toch wel merkwaardig.

![Screenshot 2024-04-19 at 10 47 11](https://github.com/rileyesther/break-the-web/assets/144009597/8d97036d-db95-4e07-9748-5ca9c7cc4aac)

Oplossingen 


Er zijn een aantal dingen die Pinterest kan veranderen waardoor hun website wel zou kunnen werken:

1. **Progressive Enhancement**: bouw de website zodanig dat het basisonderdeel zonder JavaScript werkt en voeg vervolgens met JavaScript extra functionaliteiten toe. Op deze manier hebben gebruikers zonder JavaScript nog steeds toegang tot de essentiële functies.

2. **Semantische HTML**: Gebruik semantische HTML-tags om de structuur van hun pagina's duidelijk te maken. Dit zorgt ervoor dat de inhoud begrijpelijk blijft, zelfs als JavaScript niet beschikbaar is.

3. **CSS voor Interactie**: Gebruik CSS om eenvoudige interactieve elementen te creëren, zoals hover-effecten en menu's. Dit kan veel van de basisfunctionaliteit bieden zonder dat JavaScript nodig is.

4. **Server-side Rendering (SSR)**: Overweeg server-side rendering voor dynamische content. Hierdoor kan de server de pagina renderen voordat deze naar de browser wordt verzonden, waardoor JavaScript niet vereist is voor het weergeven van inhoud.





## Afbeeldingen

Het komt als geen verassing wat voor resultaten uit deze test kwamen aangezien Pinterest een en al afbeeldingen is. Alle afbeeldingen waren zoals verwacht verdwenen maar alle functies die met de afbeelding te maken hadden deden het wel nog. Zo kon ik nog wel op de afbeelding klikken desondanks er niks te zien was, ik kon de afbeelding nog steeds opslaan en een comment achter laten als ik dat zou willen. Al en al werkt Pinterest nog prima zonder afbeeldingen het maakt het zelfs nog spannender nu je niet eens weet wat je bijvoorbeeld opslaat.

![Screenshot 2024-04-19 at 01 00 40](https://github.com/rileyesther/break-the-web/assets/144009597/8e8aa688-7a35-4dba-b9c1-7d2cb449ae89)


![Screenshot 2024-04-19 at 01 19 02](https://github.com/rileyesther/break-the-web/assets/144009597/7299b591-d36c-44ae-a207-40b03c5f407e)


