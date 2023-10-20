<details>
<summary>Test Fase</summary>

Voor deze test heb ik besloten om de website van Amazon(https://www.amazon.nl) te inspecteren door middel van Lighthouse te gebruiken. Hiermee kan ik zien of de website 0-100% toegankelijk is voor gebruikers met een beperking. Tot mijn verbazing had ik verwacht dat Amazon, het grote bedrijf dat veel producten verkoopt en verzendt, de website 100% toegankelijk zou zijn. Het zit op 93%, wat wel goed is en ook een hoge score. Het zou echter nog steeds lastig zijn voor een gebruiker die een screenreader gebruikt om te begrijpen wat er voor de gebruiker wordt voorgelezen.

![Schermafbeelding 2023-10-17 161838](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/a9694889-2e0a-4008-bc7a-ba40c0506e6f)

Hier kun je ook zien dat de score veranderde naar 81% toen ik het weer ging testen. Amazon is actief bezig met het plaatsen van nieuwe content, dus denk ik dat ze ook de nieuwe content toegankelijk moeten maken.

![Schermafbeelding 2023-10-17 172305](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/4fb60d29-1aef-4c84-a11d-092340880ab4)
</details>

***

<details>
<summary>Meldingen</summary>

Hiervoor vertelde ik over issues dat een gebruiker die een screenreader gebruikt mogelijk tegenkomt. De gebruiker kan tegen iets aanlopen dat voorgelezen wordt, maar niet begrijpt wat het precies is. Dit kwam ook aan bod bij de meldingen bij de Lighthouse van de inspector.

Er werdt aangegeven dat de elementen geen titel hadden deze waren de iframe en divs.

![Schermafbeelding 2023-10-17 163553](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/afb9b63d-20d8-4e44-8600-e5e3f1140ebc)

Tijdens het inspecteren van de iframe zag ik geen titel die omschrijft wat de afbeelding is. Ik heb wat onderzoek gedaan naar hoe je dit kunt oplossen.

De iframe ging over een cadeaubon en ik heb hierbij een dummy code.

In de iframe zet je de titel en in een spatie zet je de omschrijving van dit element. Hierdoor wordt, als de gebruiker die een screenreader gebruikt hierop zou klikken, voorgelezen wat dit product is.
`<iframe src="Amazon-Cadeaubon" title="Amazon Baby wagen Cadeaubon"></iframe>`

Voor de div kunnen we de zelfde principe gebruiken of te wel er zijn 2 manieren door met alt en title de omschrijving van de element te kunnen aangeven.


```<div id="cadeaubon" alt="Amazon Baby wagen Cadeaubon"></div> of <div id="cadeaubon" title="Amazon Baby wagen Cadeaubon"></div>```
</details>


***

<details>
<summary>Verteller/Screen reader van Windows</summary>

Ik was benieuwd naar hoe de screen reader functie werkte ik dacht dat je er wat voor moest instaleren maar het zit al in windows als je naar instellingen  > Toegangelijkheid > verteller gaat. Ik had hierbij de verteller aangezet en de Amazon website getest of het werkelijk werkt.
![Schermafbeelding 2023-10-17 175506](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/3ebe65e0-e614-4aa7-b603-102c1bd750ac)

Je kunt de website navigeren met de tab, en het geeft aan waar je precies bent met de tab.

In de afbeelding gaf het aan dat het een navigatie was met de naam "Bestellers" en een categorie met "Decoratie".

![Schermafbeelding 2023-10-17 165406](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/3b63690d-0e21-465f-929a-33c544b8763d)
![Schermafbeelding 2023-10-17 165347](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/b7804b52-856f-4166-912f-2f3d1663916d)

waar ik wel tegen aanliep dat beter kon naar mijn mening als je op de menu stond gaf het alleen aan dat het een menu was maar wat zit er precies in de menu lijkt mij handig voor de gebruiker om te weten.

In de inspecter staat in de code een `<a href="Amazonlinkje" aria-label="menu openen"> </a>`. Dit wordt ook door de verteller aangekondigd. Een betere oplossing lijkt mij om de titel of alt-tag te gebruiken om de menucategorieën te beschrijven. Een andere optie is om de aria-label een betere omschrijving te geven, zoals `<a href="Amazonlinkje" aria-label="menu openen categorieën"> </a>`. Verder geeft het menu ook aan waar je bent als je met de tab navigeert, waar het duidelijk aangeeft of je op elektronica, make-up, etc. staat. Toch zou een extra beetje informatie de ervaring voor de gebruiker veel makkelijker maken.

![Schermafbeelding 2023-10-17 180657](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/8a038924-77fd-4114-a811-370c6280f4cc)
![Schermafbeelding 2023-10-17 181528](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/77cf8b7d-4d7d-4d59-b062-44425f069ec2)


Verder werkte het filtersysteem goed. Het geeft aan of het aanvinken uit of aangeschakeld is, en de omschrijving van het item waarop je klikt.

Meeste dingen hebben een omschrijving. Als Amazon de website aanpast, kun je ze betrappen op toegankelijkheid die nog niet is toegepast.
</details>


***


<details>
<summary>KLEUR EN CONTRAST</summary>

Onze webpagina voldoet niet aan de eisen van w3c (1.4.3)<br>
zo wel de h1(lichtblauw) & h2(lichtgroen) zijn niet geschikt voor een witte achtergrond<br>

Contrast voor h1:<br>
<img src="https://github.com/Daan645/b-rain/assets/144009667/4b955463-dd3c-4901-9f04-19ab57eeac95" width=500px>

Contrast voor Selection:<br>
<img src="https://github.com/Daan645/b-rain/assets/144009667/e45d333a-26a8-4eb4-a301-adfbdc8cb7f6" width=250px>


**Check the contrast for all icons.**

Wij hebben een social media-icoon gemaakt dat linkt naar de LinkedIn van SpatWater.

Wij hebben ook een test gedaan op het icoon en het voldoet aan de AA-eisen (componenten van de gebruikersinterface en grafische objecten).


![Schermafbeelding 2023-10-18 115654](https://github.com/Daan645/b-rain/assets/144009897/e0c8ec4e-b209-4364-aeb5-e4d370711802)

</details>

