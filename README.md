# Irregular Verbs · Pràctica

*[Versión en castellano](#versión-en-castellano) · [English version](#english-version)*

Web per a practicar els verbs irregulars de l'anglés (infinitive, past simple i past participle) i la seua traducció. Està pensada perquè el professorat prepare rondes de preguntes i les comparteixca amb l'alumnat per mitjà d'un enllaç o d'un codi QR. Funciona en qualsevol navegador, també en mòbils i tauletes.

Tota la web és un sol fitxer, `index.html`, sense instal·lacions ni servidor propi. No recull ni guarda cap dada de l'alumnat; només hi ha un comptador anònim de visites i de rondes (vegeu «Privacitat»). Es publica gratis amb GitHub Pages.

## Què fa

Qui prepara la ronda tria els verbs que vol treballar entre els 155 que inclou la llista: un a un, tots, cap, o un nombre d'aleatoris. També pot buscar un verb pel nom o per la traducció. Després decideix la llengua del test (català, castellà o només anglés, sense traducció), quina forma es dóna d'exemple (l'infinitiu, el past simple, el past participle, la traducció, o una de diferent a l'atzar a cada verb) i si els verbs es barregen o es mantenen en l'ordre de la llista.

A cada pregunta, qui fa el test veu sempre les mateixes caselles en el mateix ordre: Infinitive, Past simple, Past participle i, si el test té traducció, Traducció. La forma donada apareix escrita al seu lloc i la resta queden en blanc per a omplir-les. Amb Enter es passa a la casella següent i, a l'última, a la pregunta següent.

En acabar, es veu la puntuació i, verb per verb, què s'ha respost, en roig les errades i què era correcte. Es poden mostrar només els verbs amb errades, repetir només els que s'han fallat, tornar a fer tota la ronda o copiar el resultat en forma de text.

## Com es corregeix

Les formes verbals accepten les variants vàlides, com `was / were`, `dreamed / dreamt` o `got / gotten`. A la traducció no es tenen en compte els accents ni la part reflexiva, de manera que `despertar-se` i `despertar` valen igual. Es poden escriure diverses respostes separades per `/`, `,` o `;`, i totes han de ser vàlides.

## Publicar-la a GitHub Pages

Crea un repositori nou i puja-hi `index.html` (i este `README.md`). Ves a *Settings → Pages*, tria «Deploy from a branch», la branca `main` i la carpeta `/ (root)`. Al cap d'un minut la web estarà a `https://elteuusuari.github.io/nom-del-repositori/`. Per a actualitzar-la, substitueix el fitxer al repositori.

## Compartir una ronda amb l'alumnat

Quan s'obri l'adreça de la web sense res darrere, apareix la pantalla de configuració. Amb el botó «Copiar l'enllaç per als alumnes» es copia una adreça que du dins els verbs triats i totes les opcions, i apareix també un codi QR amb el mateix enllaç. L'alumnat el pot escanejar amb la càmera del mòbil o de la tauleta. El QR es pot ampliar per a projectar-lo a la pissarra i es pot descarregar com a imatge PNG. Si es canvien els verbs o les opcions, el QR s'amaga fins que es torna a copiar l'enllaç, perquè ja no correspondria a la ronda.

Qui òbri l'enllaç veu només una pantalla d'inici amb el botó «Començar», sense accés a la configuració, a l'editor de traduccions ni a la tria d'altres verbs. El botó «Provar la ronda» permet a qui l'ha preparada veure-la abans de compartir-la.

L'enllaç és sempre curt, siga quin siga el nombre de verbs. La ronda sencera (els verbs triats, la llengua, la forma donada i si s'ordenen a l'atzar) va codificada en unes poques lletres, al paràmetre `r` de l'adreça, sense servidors ni serveis externs pel mig. Un exemple:

```
https://elteuusuari.github.io/irregular-verbs/?r=EAAAAAhAAIAAsAAAAAQQAAAEAQ
```

El codi QR resultant és senzill i es llig bé fins i tot des de lluny. Els enllaços llargs de versions anteriors, amb paràmetres com `?v=go,be,leave&c=rnd&l=ca&s=1`, continuen funcionant. Cada verb ocupa una posició fixa dins del codi, per això la llista `VERB_ORDER` d'`index.html` no s'ha de reordenar ni esborrar; si s'afegixen verbs nous, cal afegir-los al final d'eixa llista perquè els enllaços ja compartits continuen apuntant als mateixos verbs.

## Editar les traduccions

Les traduccions poden variar segons la zona o el nivell, així que es poden modificar des de la pantalla de configuració, amb el botó «Editar traduccions». Cada verb accepta totes les traduccions que es donen per bones, separades per `/`, tant en català com en castellà. Hi ha un botó per restablir les originals.

Els canvis es guarden només en el navegador des d'on s'han fet. Perquè l'alumnat també els veja, cal descarregar el fitxer `traduccions.json` amb el botó de baix i pujar-lo al repositori, al costat d'`index.html`. La web el llig sola a l'obrir-se. L'ordre de prioritat és: traduccions incloses al codi, després `traduccions.json` i, per damunt de tot, els canvis guardats en el navegador. El fitxer té esta forma, i només cal que continga els verbs que s'han canviat:

```json
{
  "ca": { "go": ["anar", "marxar"] },
  "es": { "go": ["ir", "marcharse"] }
}
```

## Personalitzar la pàgina

Al començament del codi d'`index.html`, dins del `<script>`, hi ha un bloc anomenat `PERSONALITZACIÓ` amb els paràmetres que es poden canviar sense tocar res més. `title` és el títol de la pàgina. `logo` és la imatge que apareix al costat del títol: pot ser el nom d'un fitxer pujat al repositori, com `logo.png`, o l'adreça d'una imatge; en blanc, no es mostra res. `logoAlt` és el text alternatiu del logo. `credits` és el text del peu de pàgina, que admet HTML senzill, com enllaços; en blanc, el peu desapareix.

## Privacitat

El test funciona al navegador de cada persona. La web no envia cap resultat ni cap resposta enlloc: ningú no ha d'escriure el seu nom ni cap sobrenom, i el professorat no rep res automàticament. Si es vol compartir com ha anat, es pot copiar el resultat des de l'última pantalla i enviar-lo pel canal que use el centre.

Les úniques dades que es recullen són el recompte anònim de visites i el de rondes iniciades i acabades, que es fan amb [GoatCounter](https://www.goatcounter.com/). Només es compta que una ronda s'ha iniciat o acabat; no se sap qui la fa, ni quins verbs s'hi treballen, ni què s'hi respon, i només es compta quan s'entra amb l'enllaç per a l'alumnat. GoatCounter és un servei que, segons el seu proveïdor, no usa galetes ni identificadors personals. Només registra dades agregades, com la pàgina visitada, d'on ve la visita, el país, el navegador i la mida de la pantalla. Si no es vol, n'hi ha prou amb esborrar l'etiqueta `<script data-goatcounter=…>` del `<head>` d'`index.html`. L'altra connexió externa és la dels tipus de lletra de Google Fonts; si no es poden carregar, la web utilitza les lletres per defecte del sistema.

## Fitxers del repositori

`index.html` és tota l'aplicació, amb el generador de codis QR inclòs. `traduccions.json` és opcional i conté les traduccions modificades. Un fitxer d'imatge, com `logo.png`, és opcional i serveix per al logo. `LICENSE` indica la llicència de l'obra. Este `README.md` és la documentació.

## Llicència

© 2026 A. Gisbert. Esta obra està subjecta a la llicència [Reconeixement-NoComercial-CompartirIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.ca). Es pot usar, copiar i adaptar lliurement per a fins no comercials, sempre que es reconega l'autoria i que les versions derivades es compartisquen amb la mateixa llicència. No es pot vendre ni incloure en cap producte o servei de pagament. El text legal complet es troba en [creativecommons.org](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode). El generador de QR inclòs conserva la seua pròpia llicència MIT (vegeu l'apartat següent).

## Crèdits de tercers

Els codis QR es generen amb [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), de Kazuhiko Arase, amb llicència MIT. «QR Code» és una marca registrada de DENSO WAVE INCORPORATED.

---

# Versión en castellano

*Irregular Verbs · Práctica*

Web para practicar los verbos irregulares del inglés (infinitive, past simple y past participle) y su traducción. Está pensada para que el profesorado prepare rondas de preguntas y las comparta con el alumnado mediante un enlace o un código QR. Funciona en cualquier navegador, también en móviles y tabletas.

Toda la web es un único archivo, `index.html`, sin instalaciones ni servidor propio. No recoge ni guarda ningún dato del alumnado; solo hay un contador anónimo de visitas y de rondas (véase «Privacidad»). Se publica gratis con GitHub Pages.

## Qué hace

Quien prepara la ronda elige los verbos que quiere trabajar entre los 155 que incluye la lista: uno a uno, todos, ninguno, o un número de aleatorios. También puede buscar un verbo por su nombre o por su traducción. Después decide el idioma del test (catalán, castellano o solo inglés, sin traducción), qué forma se da como ejemplo (el infinitivo, el past simple, el past participle, la traducción, o una distinta al azar en cada verbo) y si los verbos se mezclan o se mantienen en el orden de la lista.

En cada pregunta, quien hace el test ve siempre las mismas casillas en el mismo orden: Infinitive, Past simple, Past participle y, si el test tiene traducción, Traducción. La forma dada aparece escrita en su sitio y el resto quedan en blanco para rellenarlas. Con Enter se pasa a la casilla siguiente y, en la última, a la pregunta siguiente.

Al terminar se ve la puntuación y, verbo por verbo, lo que se ha respondido, en rojo los errores y cuál era la respuesta correcta. Se pueden mostrar solo los verbos con errores, repetir únicamente los que se han fallado, volver a hacer toda la ronda o copiar el resultado como texto.

## Cómo se corrige

Las formas verbales aceptan las variantes válidas, como `was / were`, `dreamed / dreamt` o `got / gotten`. En la traducción no se tienen en cuenta los acentos ni la parte reflexiva, de modo que `despertar-se` y `despertar` valen igual. Se pueden escribir varias respuestas separadas por `/`, `,` o `;`, y todas deben ser válidas.

## Publicarla en GitHub Pages

Crea un repositorio nuevo y sube `index.html` (y este `README.md`). Ve a *Settings → Pages*, elige «Deploy from a branch», la rama `main` y la carpeta `/ (root)`. Al cabo de un minuto la web estará en `https://tuusuario.github.io/nombre-del-repositorio/`. Para actualizarla, sustituye el archivo en el repositorio.

## Compartir una ronda con el alumnado

Cuando se abre la dirección de la web sin nada detrás, aparece la pantalla de configuración. Con el botón «Copiar l'enllaç per als alumnes» (copiar el enlace para el alumnado) se copia una dirección que lleva dentro los verbos elegidos y todas las opciones, y aparece también un código QR con el mismo enlace. El alumnado puede escanearlo con la cámara del móvil o de la tableta. El QR se puede ampliar para proyectarlo en la pizarra y se puede descargar como imagen PNG. Si se cambian los verbos o las opciones, el QR se oculta hasta que se vuelva a copiar el enlace, porque ya no correspondería a la ronda.

Quien abra el enlace ve únicamente una pantalla de inicio con el botón «Començar» (empezar), sin acceso a la configuración, al editor de traducciones ni a la elección de otros verbos. El botón «Provar la ronda» (probar la ronda) permite a quien la ha preparado verla antes de compartirla.

El enlace es siempre corto, sea cual sea el número de verbos. La ronda entera (los verbos elegidos, el idioma, la forma dada y si se ordenan al azar) va codificada en unas pocas letras, en el parámetro `r` de la dirección, sin servidores ni servicios externos de por medio. Un ejemplo:

```
https://tuusuario.github.io/irregular-verbs/?r=EAAAAAhAAIAAsAAAAAQQAAAEAQ
```

El código QR resultante es sencillo y se lee bien incluso desde lejos. Los enlaces largos de versiones anteriores, con parámetros como `?v=go,be,leave&c=rnd&l=es&s=1`, siguen funcionando. Cada verbo ocupa una posición fija dentro del código, por eso la lista `VERB_ORDER` de `index.html` no debe reordenarse ni borrarse; si se añaden verbos nuevos, hay que añadirlos al final de esa lista para que los enlaces ya compartidos sigan apuntando a los mismos verbos.

## Editar las traducciones

Las traducciones pueden variar según la zona o el nivel, así que se pueden modificar desde la pantalla de configuración, con el botón «Editar traduccions» (editar traducciones). Cada verbo acepta todas las traducciones que se den por buenas, separadas por `/`, tanto en catalán como en castellano. Hay un botón para restablecer las originales.

Los cambios se guardan solo en el navegador desde el que se han hecho. Para que el alumnado también los vea, hay que descargar el archivo `traduccions.json` con el botón de abajo y subirlo al repositorio, junto a `index.html`. La web lo lee sola al abrirse. El orden de prioridad es: traducciones incluidas en el código, después `traduccions.json` y, por encima de todo, los cambios guardados en el navegador. El archivo tiene esta forma, y solo hace falta que contenga los verbos que se han cambiado:

```json
{
  "ca": { "go": ["anar", "marxar"] },
  "es": { "go": ["ir", "marcharse"] }
}
```

## Personalizar la página

Al principio del código de `index.html`, dentro del `<script>`, hay un bloque llamado `PERSONALITZACIÓ` con los parámetros que se pueden cambiar sin tocar nada más. `title` es el título de la página. `logo` es la imagen que aparece junto al título: puede ser el nombre de un archivo subido al repositorio, como `logo.png`, o la dirección de una imagen; en blanco, no se muestra nada. `logoAlt` es el texto alternativo del logo. `credits` es el texto del pie de página, que admite HTML sencillo, como enlaces; en blanco, el pie desaparece.

## Privacidad

El test funciona en el navegador de cada persona. La web no envía ningún resultado ni ninguna respuesta a ningún sitio: nadie tiene que escribir su nombre ni ningún apodo, y el profesorado no recibe nada automáticamente. Si se quiere compartir cómo ha ido, se puede copiar el resultado desde la última pantalla y enviarlo por el canal que use el centro.

Los únicos datos que se recogen son el recuento anónimo de visitas y el de rondas iniciadas y terminadas, que se hacen con [GoatCounter](https://www.goatcounter.com/). Solo se cuenta que una ronda se ha iniciado o terminado; no se sabe quién la hace, ni qué verbos se trabajan, ni qué se responde, y solo se cuenta cuando se entra con el enlace para el alumnado. GoatCounter es un servicio que, según su proveedor, no usa cookies ni identificadores personales. Solo registra datos agregados, como la página visitada, de dónde viene la visita, el país, el navegador y el tamaño de la pantalla. Si no se quiere, basta con borrar la etiqueta `<script data-goatcounter=…>` del `<head>` de `index.html`. La otra conexión externa es la de las tipografías de Google Fonts; si no se pueden cargar, la web usa las fuentes por defecto del sistema.

## Archivos del repositorio

`index.html` es toda la aplicación, con el generador de códigos QR incluido. `traduccions.json` es opcional y contiene las traducciones modificadas. Un archivo de imagen, como `logo.png`, es opcional y sirve para el logo. `LICENSE` indica la licencia de la obra. Este `README.md` es la documentación.

## Licencia

© 2026 A. Gisbert. Esta obra está sujeta a la licencia [Reconocimiento-NoComercial-CompartirIgual 4.0 Internacional (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es). Se puede usar, copiar y adaptar libremente con fines no comerciales, siempre que se reconozca la autoría y que las versiones derivadas se compartan con la misma licencia. No se puede vender ni incluir en ningún producto o servicio de pago. El texto legal completo se encuentra en [creativecommons.org](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode). El generador de QR incluido conserva su propia licencia MIT (véase el apartado siguiente).

## Créditos de terceros

Los códigos QR se generan con [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator), de Kazuhiko Arase, con licencia MIT. «QR Code» es una marca registrada de DENSO WAVE INCORPORATED.

---

# English version

*Irregular Verbs · Practice*

A web page for practising English irregular verbs (infinitive, past simple and past participle) and their translation. It is designed so that teachers can prepare rounds of questions and share them with their students through a link or a QR code. It works in any browser, including phones and tablets.

The whole site is a single file, `index.html`, with nothing to install and no server of its own. It does not collect or store any student data; the only thing it has is an anonymous counter of visits and rounds (see "Privacy"). It can be published for free with GitHub Pages.

## What it does

Whoever prepares the round chooses which verbs to practise from the 155 in the list: one by one, all of them, none, or a number of random ones. Verbs can also be searched by name or by translation. They then decide the language of the test (Catalan, Spanish or English only, with no translation), which form is given as an example (the infinitive, the past simple, the past participle, the translation, or a different one at random for each verb), and whether the verbs are shuffled or kept in the order of the list.

For each question, the person taking the test always sees the same boxes in the same order: Infinitive, Past simple, Past participle and, if the test includes translation, Translation. The given form is written in its place and the other boxes are left blank to be filled in. Pressing Enter moves to the next box and, from the last one, to the next question.

At the end, the score is shown along with a verb-by-verb review of what was answered, with mistakes in red and the correct answer beside them. It is possible to show only the verbs with mistakes, repeat only the ones that were missed, redo the whole round, or copy the result as text.

## How answers are checked

Verb forms accept valid variants, such as `was / were`, `dreamed / dreamt` or `got / gotten`. For translations, accents and the reflexive part are ignored, so `despertar-se` and `despertar` count as the same. Several answers can be written separated by `/`, `,` or `;`, and all of them must be valid.

## Publishing on GitHub Pages

Create a new repository and upload `index.html` (and this `README.md`). Go to *Settings → Pages*, choose "Deploy from a branch", the `main` branch and the `/ (root)` folder. After a minute the site will be live at `https://yourusername.github.io/repository-name/`. To update it, replace the file in the repository.

## Sharing a round with students

When the site address is opened with nothing after it, the setup screen appears. The button «Copiar l'enllaç per als alumnes» (copy the link for students) copies an address that contains the chosen verbs and all the options, and also shows a QR code with the same link. Students can scan it with the camera on their phone or tablet. The QR code can be enlarged to project it on the board and downloaded as a PNG image. If the verbs or options are changed, the QR code is hidden until the link is copied again, because it would no longer match the round.

Anyone opening the link only sees a start screen with the «Començar» (start) button, with no access to the setup, the translation editor or the choice of other verbs. The «Provar la ronda» (try the round) button lets the person who prepared it see it before sharing.

The link is always short, however many verbs are chosen. The whole round (the chosen verbs, the language, the form given and whether the order is shuffled) is encoded in a few letters, in the `r` parameter of the address, with no servers or external services in between. For example:

```
https://yourusername.github.io/irregular-verbs/?r=EAAAAAhAAIAAsAAAAAQQAAAEAQ
```

The resulting QR code is simple and easy to read even from a distance. Long links from earlier versions, with parameters such as `?v=go,be,leave&c=rnd&l=en&s=1`, still work. Each verb has a fixed position inside the code, so the `VERB_ORDER` list in `index.html` must not be reordered or have entries deleted; if new verbs are added, they must be added at the end of that list so that links already shared keep pointing to the same verbs.

## Editing translations

Translations can vary by region or level, so they can be changed from the setup screen with the «Editar traduccions» (edit translations) button. Each verb accepts every translation that is considered correct, separated by `/`, in both Catalan and Spanish. There is a button to restore the originals.

Changes are saved only in the browser where they were made. For students to see them too, download the `traduccions.json` file with the button at the bottom and upload it to the repository, next to `index.html`. The site reads it automatically when it opens. The order of priority is: translations built into the code, then `traduccions.json` and, above all, the changes saved in the browser. The file looks like this, and only needs to contain the verbs that were changed:

```json
{
  "ca": { "go": ["anar", "marxar"] },
  "es": { "go": ["ir", "marcharse"] }
}
```

## Customising the page

At the beginning of the code in `index.html`, inside the `<script>`, there is a block called `PERSONALITZACIÓ` with the settings that can be changed without touching anything else. `title` is the page title. `logo` is the image shown next to the title: it can be the name of a file uploaded to the repository, such as `logo.png`, or the address of an image; if left blank, nothing is shown. `logoAlt` is the alternative text for the logo. `credits` is the footer text, which accepts simple HTML such as links; if left blank, the footer disappears.

## Privacy

The test runs in each person's own browser. The site does not send any result or answer anywhere: nobody has to enter their name or a nickname, and teachers do not receive anything automatically. If someone wants to share how it went, they can copy the result from the last screen and send it through whatever channel the school uses.

The only data collected is an anonymous count of visits and of rounds started and finished, done with [GoatCounter](https://www.goatcounter.com/). It only counts that a round was started or finished; it does not know who is doing it, which verbs are being practised or what is answered, and it only counts when the student link is used. GoatCounter is a service that, according to its provider, uses no cookies or personal identifiers. It only records aggregated data, such as the page visited, where the visit came from, the country, the browser and the screen size. If this is not wanted, simply delete the `<script data-goatcounter=…>` tag from the `<head>` of `index.html`. The other external connection is to Google Fonts for the typefaces; if they cannot be loaded, the site uses the system's default fonts.

## Repository files

`index.html` is the whole application, with the QR code generator included. `traduccions.json` is optional and contains the modified translations. An image file, such as `logo.png`, is optional and is used for the logo. `LICENSE` states the licence of the work. This `README.md` is the documentation.

## Licence

© 2026 A. Gisbert. This work is licensed under a [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International licence (CC BY-NC-SA 4.0)](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en). It may be freely used, copied and adapted for non-commercial purposes, as long as the author is credited and any derived versions are shared under the same licence. It may not be sold or included in any paid product or service. The full legal text is available at [creativecommons.org](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode). The bundled QR generator keeps its own MIT licence (see the next section).

## Third-party credits

QR codes are generated with [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) by Kazuhiko Arase, under the MIT licence. "QR Code" is a registered trademark of DENSO WAVE INCORPORATED.
