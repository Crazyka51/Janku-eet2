# Autodíly Janků — pokladní prototyp

Samostatný klikací návrh tří částí provozního rozhraní: pultový prodej, detail servisní zakázky a fronta EET. Používá pouze ukázková data, nemá backend a nic neodesílá ani neukládá.

Spuštění z kořene repozitáře:

```sh
python3 -m http.server 4173 --directory prototypes/autodily-janku
```

Pak otevřete <http://localhost:4173>. Prototyp je záměrně oddělený od gateway: skutečná aplikace by potřebovala napojení na sklad, zákazníky, zakázky a platby; EET Gateway pokrývá pouze validaci, evidenci a bezpečné odeslání tržby.

## GitHub Pages

Workflow `.github/workflows/pages.yml` publikuje tuto statickou stránku na <https://crazyka51.github.io/Janku-eet2/>, jakmile jsou Pages v repozitáři zapnuté. První nastavení vyžaduje v **Settings → Pages → Build and deployment** zvolit **GitHub Actions**; pak spusťte workflow **Deploy demo to GitHub Pages** z karty Actions. Další změny `index.html` na `main` se publikují automaticky.

Repozitář je soukromý, takže dostupnost Pages pro jeho zdroj vyžaduje plán GitHubu podporující Pages v soukromých repozitářích. Samotná publikovaná stránka je veřejná — nevkládejte do ní skutečné zákaznické, přihlašovací ani jiné neveřejné údaje.
