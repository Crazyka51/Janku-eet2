# Autodíly Janků — pokladní prototyp

Samostatný klikací návrh tří částí provozního rozhraní: pultový prodej, detail servisní zakázky a fronta EET. Používá pouze ukázková data, nemá backend a nic neodesílá ani neukládá.

V prodeji lze založit novou demo stvrzenku, přidat položky, zvolit způsob platby a zobrazit nebo vytisknout její náhled. Ukázkové ceny zahrnují DPH 21 %; základ a daň se počítají z celkové ceny a zaokrouhlují na haléře. Náhled je označen jako neplatný doklad, nepředstavuje platbu ani evidenci EET a po obnovení stránky se rozpracovaná data ztratí.

Spuštění z kořene repozitáře:

```sh
python3 -m http.server 4173 --directory prototypes/autodily-janku
```

Pak otevřete <http://localhost:4173>. Prototyp je záměrně oddělený od gateway: skutečná aplikace by potřebovala napojení na sklad, zákazníky, zakázky a platby; EET Gateway pokrývá pouze validaci, evidenci a bezpečné odeslání tržby.

## GitHub Pages

Adresa dema při současném nastavení Pages je <https://crazyka51.github.io/Janku-eet2/prototypes/autodily-janku/>; publikuje se z kořene větve `main`. Alternativní workflow `.github/workflows/pages.yml` publikuje prototyp na kořenové URL webu, pokud je v **Settings → Pages → Build and deployment** jako zdroj zvoleno **GitHub Actions**.

Publikovaná stránka je veřejná — nevkládejte do ní skutečné zákaznické, přihlašovací ani jiné neveřejné údaje.
