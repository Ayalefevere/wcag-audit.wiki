**Opdracht is doe een WCAG audit op een bestaande website uit eigen omgeving en rapporteer daarover.**

Ik heb de toegankelijkheid getest van een website uit mijn eigen omgeving en ik heb gekozen voor de website van mijn manege (paardrijden).

De website link van de manege: https://www.delarensemanege.nl/

### Lighthouse Accessibility test
Lighthouse zit Google Chrome. Ik begon daar de toegankelijkheid te testen.

<img width="590" height="783" alt="larensemanege-lighthousetest2" src="https://github.com/user-attachments/assets/bf8af3ad-c2b0-4aef-9699-92b4876ec690" />

**Testproblemen**
* Sommige foto's in de footer hebben geen alt. Oplossing: Je kunt het oplossen door een `alt` toe te voegen.
* De foto's die geen alt hebben, zijn ook links dus een `a`. Maar deze kunnen niet gelezen worden door screenreaders. Oplossing: Er moet een `alt` tekst komen of een `aria-label`.
* De button op de home en de rode link teksten hebben weinig contrast waardoor het moeilijk voor veel mensen is om het te lezen. Oplossing: achtergrondkleur donkerder maken en de rode teksten feller of donkerder maken.
* De klikbare rondjes bovenaan de home pagina zijn klein en zitten te dicht op elkaar. Voor kleine apparaten en mensen met een minder goede motoriek is het lastig om erop te klikken. Oplossing: Maak de rondjes groter en meer ruimte tussen elkaar. Of zet er pijltjes neer aan de zijkanten in plaats van de rondjes.
* De hele pagina heeft geen main landmark. Dit helpt de screenreader de navigeren op een website. Oplossing: Voeg tussen de header en footer een `main `toe.
* Een review van een klant heeft een heading: `h5`. Er worden headings geskipt en dat mag niet. Oplossing: Verander h5 naar h2 of h3 en pas de `font-size` in de css aan.

**Passed audits**
* `aria-hidden="true"` is not present on the document <body>. - De hele pagina is zichtbaar voor screenreaders.
* [user-scalable="no"] is not used in the <meta name="viewport"> element and the [maximum-scale] attribute is not less than 5. - Je kunt inzoomen op de pagina.
* Document has a <title> element. - Dat zorgt ervoor dat screenreaders een overview krijgen over de pagina. En gebruikers van zoekmachines gebruiken de titel om te bepalen od de pagina relevant is voor de zoekopdracht.
* Links are distinguishable without relying on color. Links/buttons hoeven niet op te vallen met een kleur. Vooral voor mensen die kleurenblind zijn of scherm heeft waarbij kleuren slecht te onderscheiden zijn.
* List items `li` are contained within `ul`, `ol` or `menu` parent elements. - Screenreaders willen dat een `li` in een `ul` of `ol` element bevinden zodat het goed kan worden voorgelezen.

## A11Y Project checklist
Ja het klopt dat veel checks hetzelfde zijn.

## How To Do an Accessibility Review
De website: https://web.dev/articles/how-to-review

**Keyboard:** Als ik tab knop gebruik, dan selecteert die alle linkjes steeds. En gaat steeds naar de volgende link.

**Screen reader:**
Niet alle foto's hebben een alt, want daar kwam ik al achter tijdens de lighthouse test. De reading mode in Chrome leest alleen de teksten op. Ik zie geen afbeeldingen en deze noemt die ook niet van wat in de alt staat.

NVA Screenreader werkte meteen. Het heeft een engels accent op Nederlandse tekst. Het leest de teksten goed voor, maar de foto's leest die niet.
De Windows Narrator screenreader leest de foto's voor die een alt hebben dus alleen de 3 foto's bovenaan de pagina. Dus de foto's in de footer worden niet voorgelezen.

**Headings and landmarks:**
Er zit geen goede headings in. Dat had ik al gezien bij de lighthouse test. En er mist een main landmark in de body. 


## Andere problemen
Op de homepagina zie je rondjes en als je over dat witte vlak hovert, dan komen er pijltjes aan de linker- en rechterkant. Daar zitten foto's, maar alle foto's kan ik niet zien.

<img width="1887" height="851" alt="homepagina-manege" src="https://github.com/user-attachments/assets/72312962-6af0-4e53-ad42-e9146598ca66" />

