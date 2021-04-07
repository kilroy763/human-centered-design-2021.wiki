Welcome to the human-centered-design-2021 wiki!

# Hoe voer je een test uit op afstand?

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

_Tables - Accessibility Introduction. (z.d.). A11y-101. https://a11y-101.com/development/tables_