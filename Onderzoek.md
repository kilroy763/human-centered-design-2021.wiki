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
            <th scope="col">Product</th>
            <th scope="col">Price</th>
            <th scope="col">Vegan</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <th scope="row" class="th-inner">Peach</th>
            <td>1.99 €</td>
            <td>yes</td>
        </tr>
        <tr>
            <th scope="row" class="th-inner">Cucumber</th>
            <td>0.99 €</td>
            <td>yes</td>
        </tr>
        <tr>
            <th scope="row" class="th-inner">Cheeseburger</th>
            <td>7.99 €</td>
            <td>no</td>
        </tr>
        <tr>
            <th scope="row" class="th-inner">Eggplant</th>
            <td>1.35 €</td>
            <td>yes</td>
        </tr>
    </tbody>
</table>
```
