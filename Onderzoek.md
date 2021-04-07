Welcome to the human-centered-design-2021 wiki!

# Hoe voer je een test uit op afstand?
Nu door het corona virus is het handig om te weten hoe je op afstand een test kan uitvoeren.
Hiervoor is een handig stappenplan

## Kies via welke tool je gaat communiceren
* Zoom
* GoToMeeting
* Join.me
* Skype
* Lookback.io

## Plan hoe je alles gaat vastleggen
Geef geen lijst aan de deelnemer maar geef steeds losse taken. Hierdoor kan de deelnemer niet al vooruit denken.
Dit kan je doen door de verschillende taken los toe te sturen of door ze los hard op te zeggen. Laat de deelnemer uiteraard ook haar of zijn scherm delen. Vraag eventueel of je het scherm mag opnemen zodat je het kan terugkijken en maak tijdens de losse taken aantekeningen van wat de deelnemer doet.

## Leg de deelnemer uit wat het doel is.
Leg goed uit aan de deelnemer wat hij of zij moet doen. Doe dit bij elke taak alleen vraag ook of de deelnemer hardop wilt nadenken. Hierdoor weet je waar een gebruiker van jouw website aan denkt als hij of zij erop zit. Geef de deelnemer in het begin ook zo min mogelijk informatie over de website of wat hem of haar te wachten staat. 

## Maak een script
Maak voor de deelnemer een lijst met wat hij of zij allemaal moet uitvoeren op jouw site. Help de deelnemer niet maar laat hem of haar zelf gokjes wagen. Hierdoor zie je hoe ze jouw site echt doorlopen. Maak ook 3 soorten vragen voor de deelnemer

* Contextuele vragen
Dit zijn wat simpelere vragen. Meer ijsbrekers. Hierdoor voelt de deelnemer zich op zijn gemak. Vraag bijvoorbeeld wat voor werk de deelnemer doet en hoe dat nu is in deze tijden.

* Scenario's en taken;
Maak voor de deelnemer een scenario en pas daar taken aan toe die hij of zij moet uitvoeren op jouw website. Bijvoorbeeld
*scenario* Je bent aan het koken maar weet het recept van een gerecht niet meer
*task* Zoek op de website het recept voor pannenkoeken.

* Vragen over de ervaring.
Dit zijn de laatste vragen. Hier rond je het onderzoek in af. Vraag bijvoorbeeld hoe de ervaring was, wat vond je goed en wat minder goed of vraag hoe de deelnemer de website zal omschrijven.  

_Gorski, G. (2021, 18 januari). How to run a remote usability testing - UX Collective. Medium. https://uxdesign.cc/how-to-run-a-remote-usability-testing-4350c7786f20  _
_Moran, K., & Pernice, K. (z.d.). Remote Moderated Usability Tests: How to Do Them. Nielsen Norman Group. Geraadpleegd op 26 april 2020, van https://www.nngroup.com/articles/moderated-remote-usability-test/_

# Hoe maak je een semantisch correct formulier in HTML
Een semantisch correct formulier is belangrijk voor het gebruik van screen readers. 
Een semantisch correct formulier ziet er als volgt uit:
```
<table>
    <caption>Things to eat</caption>
    <thead>
        <tr>
            <th>Product</th>
            <th>Price</th>
            <th>Vegan</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th>Peach</th>
            <td>1.99 €</td>
            <td>yes</td>
        </tr>
        <tr>
            <th>Cucumber</th>
            <td>0.99 €</td>
            <td>yes</td>
        </tr>
        <tr>
            <th>Cheeseburger</th>
            <td>7.99 €</td>
            <td>no</td>
        </tr>
        <tr>
            <th>Eggplant</th>
            <td>1.35 €</td>
            <td>yes</td>
        </tr>
    </tbody>
</table>
```

De ``<caption>`` tag is belangrijk voor de screenreaders. Hierdoor zegt een screenreader het volgende: "Things to eat 3 columns, 5 rows".
Verders is het belangrijk om je tabel netjes op te delen in een ``<thead>``, ``<tbody>`` en eventueel ``<tfoot>``.

Een grafiek dat via een image in html is geplaatst kan je het best toelichten met de alt text. Hierdoor kan een screenreader alsnog toelichten wat er staat. Dit vraagt alleen wel om een uitgebreide toelichting van de afbeelding.

_Tables - Accessibility Introduction. (z.d.). A11y-101. https://a11y-101.com/development/tables_
_How screen readers navigate data tables - Tink - Léonie Watson. (2020, 28 september). Tink - Léonie Watson - On Technology, Food & Life in the Digital Age. https://tink.uk/how-screen-readers-navigate-data-tables/_