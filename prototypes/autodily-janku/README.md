# Autodíly Janků — pokladní prototyp

Samostatný klikací návrh tří částí provozního rozhraní: pultový prodej, detail servisní zakázky a fronta EET. Používá pouze ukázková data, nemá backend a nic neodesílá ani neukládá.

Spuštění z kořene repozitáře:

```sh
python3 -m http.server 4173 --directory prototypes/autodily-janku
```

Pak otevřete <http://localhost:4173>. Prototyp je záměrně oddělený od gateway: skutečná aplikace by potřebovala napojení na sklad, zákazníky, zakázky a platby; EET Gateway pokrývá pouze validaci, evidenci a bezpečné odeslání tržby.
