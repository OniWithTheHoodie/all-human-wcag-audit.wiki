## Test fase

Voor deze test heb ik besloten om de website van Amazon te inspecteren door middel van Lighthouse te gebruiken. Hiermee kan ik zien of de website 0-100% toegankelijk is voor gebruikers met een beperking. Tot mijn verbazing had ik verwacht dat Amazon, het grote bedrijf dat veel producten verkoopt en verzendt, de website 100% toegankelijk zou zijn. Het zit op 93%, wat wel goed is en ook een hoge score. Het zou echter nog steeds lastig zijn voor een gebruiker die een screenreader gebruikt om te begrijpen wat er voor de gebruiker wordt voorgelezen.
![Schermafbeelding 2023-10-17 161838](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/a9694889-2e0a-4008-bc7a-ba40c0506e6f)

Hier kun je ook zien dat de score veranderde naar 81% toen ik het weer ging testen. Amazon is actief bezig met het plaatsen van nieuwe content, dus denk ik dat ze ook de nieuwe content toegankelijk moeten maken.
![Schermafbeelding 2023-10-17 172305](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/4fb60d29-1aef-4c84-a11d-092340880ab4)

***

## Meldingen
Hiervoor vertelde ik over issues dat een gebruiker die een screenreader gebruikt mogelijk tegenkomt. De gebruiker kan tegen iets aanlopen dat voorgelezen wordt, maar niet begrijpt wat het precies is. Dit kwam ook aan bod bij de meldingen bij de Lighthouse van de inspector.

Er werdt aangegeven dat de elementen geen titel hadden deze waren de iframe en divs.

![Schermafbeelding 2023-10-17 163553](https://github.com/OniWithTheHoodie/all-human-wcag-audit/assets/144009897/afb9b63d-20d8-4e44-8600-e5e3f1140ebc)

Tijdens het inspecteren van de iframe zag ik geen titel die omschrijft wat de afbeelding is. Ik heb wat onderzoek gedaan naar hoe je dit kunt oplossen.

De iframe ging over een cadeaubon en ik heb hierbij een dummy code.

In de iframe zet je de titel en in een spatie zet je de omschrijving van dit element. Hierdoor wordt, als de gebruiker die een screenreader gebruikt hierop zou klikken, voorgelezen wat dit product is.
`<iframe src="Amazon-Cadeaubon" title="Amazon Baby wagen Cadeaubon"></iframe>`

Voor de div kunnen we de zelfde principe gebruiken of te wel er zijn 2 manieren door met alt en title de omschrijving van de element te kunnen aangeven.
`<div id="cadeaubon" alt="Amazon Baby wagen Cadeaubon"></div>` of `<div id="cadeaubon" title="Amazon Baby wagen Cadeaubon"></div> `



