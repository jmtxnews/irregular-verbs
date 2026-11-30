# Irregular Verbs · Pràctica

Web per a practicar els verbs irregulars de l'anglés (infinitive, past simple i past participle) i la seua traducció. Està pensada perquè el mestre o mestra prepare rondes de preguntes i les comparteixca amb l'alumnat per mitjà d'un enllaç o d'un codi QR. Funciona en qualsevol navegador, també en mòbils i tauletes.

Tota la web és un sol fitxer, `index.html`, sense instal·lacions ni servidor propi. No recull ni guarda cap dada dels alumnes. Es publica gratis amb GitHub Pages.

## Què fa

El mestre tria els verbs que vol treballar entre els 155 que inclou la llista: un a un, tots, cap, o un nombre d'aleatoris. També pot buscar un verb pel nom o per la traducció. Després decideix la llengua del test (català, castellà o només anglés, sense traducció), quina forma es dóna d'exemple (l'infinitiu, el past simple, el past participle, la traducció, o una de diferent a l'atzar a cada verb) i si els verbs es barregen o es mantenen en l'ordre de la llista.

A cada pregunta l'alumne veu sempre les mateixes caselles en el mateix ordre: Infinitive, Past simple, Past participle i, si el test té traducció, Traducció. La forma donada apareix escrita al seu lloc i la resta queden en blanc per a omplir-les. Amb Enter passa a la casella següent i, a l'última, a la pregunta següent.

En acabar veu la puntuació i, verb per verb, què ha respost, en roig les errades i què era correcte. Pot mostrar només els verbs amb errades, repetir només els que ha fallat, tornar a fer tota la ronda o copiar el seu resultat en forma de text.

## Com es corregeix

Les formes verbals accepten les variants vàlides, com `was / were`, `dreamed / dreamt` o `got / gotten`. A la traducció no es tenen en compte els accents ni la part reflexiva, de manera que `despertar-se` i `despertar` valen igual. L'alumne pot escriure diverses respostes separades per `/`, `,` o `;`, i totes han de ser vàlides.

## Publicar-la a GitHub Pages

Crea un repositori nou i puja-hi `index.html` (i este `README.md`). Ves a *Settings → Pages*, tria «Deploy from a branch», la branca `main` i la carpeta `/ (root)`. Al cap d'un minut la web estarà a `https://elteuusuari.github.io/nom-del-repositori/`. Per a actualitzar-la, substitueix el fitxer al repositori.

## Compartir una ronda amb els alumnes

Quan el mestre obri l'adreça de la web sense res darrere, veu la pantalla de configuració. Amb el botó «Copiar l'enllaç per als alumnes» es copia una adreça que du dins els verbs triats i totes les opcions, i apareix també un codi QR amb el mateix enllaç. Els alumnes poden escanejar-lo amb la càmera del mòbil o de la tauleta. El QR es pot ampliar per a projectar-lo a la pissarra i es pot descarregar com a imatge PNG. Si el mestre canvia els verbs o les opcions, el QR s'amaga fins que es torna a copiar l'enllaç, perquè ja no correspondria a la ronda.

L'alumne que òbri l'enllaç veu només una pantalla d'inici amb el botó «Començar», sense accés a la configuració, a l'editor de traduccions ni a la tria d'altres verbs. El botó «Provar la ronda» deixa al mestre veure-la ell mateix abans de compartir-la.

L'enllaç es construïx amb paràmetres a l'adreça, de manera que també es pot escriure a mà. `v` és la llista de verbs separats per comes; `c` és la forma donada (`inf`, `past`, `pp`, `tr` o `rnd`); `l` és la llengua (`ca`, `es` o `en`); i `s` val `1` per a barrejar l'ordre i `0` per a mantindre'l. Un exemple:

```
https://elteuusuari.github.io/irregular-verbs/?v=go,be,leave&c=rnd&l=ca&s=1
```

Com més verbs es trien, més llarg és l'enllaç i més dens el codi QR. Amb la llista completa continua sent llegible, però en este cas convé mostrar-lo ampliat.

## Editar les traduccions

Les traduccions poden variar segons la zona o el nivell, així que es poden modificar des de la pantalla de configuració, amb el botó «Editar traduccions». Cada verb accepta totes les traduccions que el mestre done per bones, separades per `/`, tant en català com en castellà. Hi ha un botó per restablir les originals.

Els canvis es guarden només en el navegador del mestre. Perquè els alumnes també els vegen, cal descarregar el fitxer `traduccions.json` amb el botó de baix i pujar-lo al repositori, al costat d'`index.html`. La web el llig sola a l'obrir-se. L'ordre de prioritat és: traduccions incloses al codi, després `traduccions.json` i, per damunt de tot, els canvis guardats en el navegador. El fitxer té esta forma, i només cal que continga els verbs que s'han canviat:

```json
{
  "ca": { "go": ["anar", "marxar"] },
  "es": { "go": ["ir", "marcharse"] }
}
```

## Personalitzar la pàgina

Al començament del codi d'`index.html`, dins del `<script>`, hi ha un bloc anomenat `PERSONALITZACIÓ` amb els paràmetres que es poden canviar sense tocar res més. `title` és el títol de la pàgina. `logo` és la imatge que apareix al costat del títol: pot ser el nom d'un fitxer pujat al repositori, com `logo.png`, o l'adreça d'una imatge; en blanc, no es mostra res. `logoAlt` és el text alternatiu del logo. `credits` és el text del peu de pàgina, que admet HTML senzill, com enllaços; en blanc, el peu desapareix.

## Privacitat

Tot el funcionament és al navegador de cada persona. La web no envia cap resultat ni cap dada enlloc: els alumnes no han d'escriure el seu nom ni cap sobrenom, i el mestre no rep res automàticament. Si vol saber com ha anat, l'alumne pot copiar el seu resultat des de l'última pantalla i enviar-lo pel canal que el centre use. L'única connexió externa és la dels tipus de lletra de Google Fonts; si no es poden carregar, la web utilitza les lletres per defecte del sistema.

## Fitxers del repositori

`index.html` és tota l'aplicació, amb el generador de codis QR inclòs. `traduccions.json` és opcional i conté les traduccions modificades pel mestre. Un fitxer d'imatge, com `logo.png`, és opcional i serveix per al logo. Este `README.md` és la documentació.

## Crèdits de tercers

Els codis QR es generen amb [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), de Kazuhiko Arase, amb llicència MIT. «QR Code» és una marca registrada de DENSO WAVE INCORPORATED.
