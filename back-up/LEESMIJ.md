# Back-up van de actieprijzen

`actieprijzen-2026-12-08.json` is de stand van zaken vlak voordat alle
kortingen eraf gingen: per product het id, de naam, het artikelnummer, de
reguliere prijs en de actieprijs die erop stond.

Wil je een actie terugzetten, dan zet je per product `sale_price` weer op de
waarde uit dit bestand. De reguliere prijzen zijn nooit aangeraakt, dus de
hele operatie is omkeerbaar zolang dit bestand bestaat.

De categorie Sale vult zichzelf weer zodra er een actieprijs staat: dat gaat
via de regel in de plugin die meeloopt met de prijs, en via
De Klokjesman -> Gereedschap -> Sale-categorie bijwerken voor de hele
catalogus in een keer.
