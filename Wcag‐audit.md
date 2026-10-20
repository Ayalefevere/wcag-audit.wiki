**Opdracht is doe een WCAG audit op een bestaande website uit eigen omgeving en rapporteer daarover.**

Ik heb de toegankelijkheid getest van een website uit mijn eigen omgeving en ik heb gekozen voor de website van mijn manege (paardrijden) en de website van waar mijn moeder werkt. 

De manege: https://www.delarensemanege.nl/

Waar mijn moeder werkt: https://www.rivm.nl/


### Lighthouse Accessibility test
Lighthouse zit Google Chrome. Ik begon daar de toegankelijkheid te testen.

**De website van mijn manege**
<img width="1920" height="1080" alt="larensemanege-lighthousetest" src="https://github.com/user-attachments/assets/23c03319-b686-438d-80cd-508aba703912" />

**Testproblemen**
- Sommige foto's in de footer hebben geen alt. Oplossing: Je kunt het oplossen door een `alt` toe te voegen.
- De foto's die geen alt hebben, zijn ook links dus een `a`. Maar deze kunnen niet gelezen worden door screenreaders. Oplossing: Er moet een alt tekst komen of een `aria-label`.
- De button op de home en de rode link teksten hebben weinig contrast waardoor moeilijk voor veel mensen is om het te lezen. Oplossing: achtergrondkleur donkerder maken en de rode teksten feller of donkerder te maken.
- De klikbare rondjes bovenaan de home pagina zijn klein en zitten te dicht op elkaar. Voor kleine apparaten en mensen met een minder goede motoriek is het lastig om erop te klikken. Oplossing: Maak de rondjes groter en meer ruimte tussen elkaar. Of zet er pijltjes neer aan de zijkanten in plaats van de rondjes.
- De hele pagina heeft geen main landmark. Dit helpt de screenreader de navigeren op een website. Oplossing: Voeg tussen de header en footer een `main `toe.
- Een review van een klant heeft een heading: `h5`. Er worden headings geskipt en dat mag niet. Oplossing: Verander h5 naar h2 of h3 en pas de `font-size` in de css aan.

**De website van waar mijn moeder werkt**
<img width="1902" height="836" alt="rivm-lighthousetest" src="https://github.com/user-attachments/assets/12cbba81-6427-4781-ba10-50fb655a85f6" />




### Handmatige tests
