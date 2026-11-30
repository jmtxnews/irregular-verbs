Irregular Verbs · Pràctica

Web per a practicar els verbs irregulars de l'anglés (infinitive, past simple i past participle) i la seua traducció. Està pensada perquè el mestre prepare rondes de preguntes, les comparteix amb els alumnes per mitjà d'un enllaç i, si ho vol, recull els resultats en un full de càlcul. Funciona en qualsevol navegador, també en mòbils i tauletes.

Tota la web és un sol fitxer, index.html, sense instal·lacions ni servidor propi. Es publica gratis amb GitHub Pages.

Què fa

El mestre tria els verbs que vol treballar entre els 155 que inclou la llista: un a un, tots, cap, o un nombre d'aleatoris. També pot buscar un verb pel nom o per la traducció. Després decideix la llengua del test (català, castellà o només anglés, sense traducció), quina forma es dóna d'exemple (l'infinitiu, el past simple, el past participle, la traducció, o una de diferent a l'atzar a cada verb) i si els verbs es barregen o es mantenen en l'ordre de la llista.

A cada pregunta l'alumne veu sempre les mateixes caselles en el mateix ordre: Infinitive, Past simple, Past participle i, si el test té traducció, Traducció. La forma donada apareix escrita al seu lloc i la resta queden en blanc per a omplir-les. Amb Enter passa a la casella següent i, a l'última, a la pregunta següent.

En acabar veu la puntuació i, verb per verb, què ha respost, en roig les errades i què era correcte. Pot mostrar només els verbs amb errades, repetir només els que ha fallat, tornar a fer tota la ronda o copiar el seu resultat en forma de text.

Com es corregeix

Les formes verbals accepten les variants vàlides, com was / were, dreamed / dreamt o got / gotten. A la traducció no es tenen en compte els accents ni la part reflexiva, de manera que despertar-se i despertar valen igual. L'alumne pot escriure diverses respostes separades per /, , o ;, i totes han de ser vàlides.

Publicar-la a GitHub Pages

Crea un repositori nou i puja-hi index.html (i este README.md). Ves a Settings → Pages, tria «Deploy from a branch», la branca main i la carpeta / (root). Al cap d'un minut la web estarà a https://elteuusuari.github.io/nom-del-repositori/. Per a actualitzar-la, substitueix el fitxer al repositori.

Compartir una ronda amb els alumnes

Quan el mestre obri l'adreça de la web sense res darrere, veu la pantalla de configuració. Amb el botó «Copiar l'enllaç per als alumnes» obté una adreça que du dins els verbs triats i totes les opcions. L'alumne que l'òbri veu només una pantalla d'inici amb el botó «Començar», sense accés a la configuració, a l'editor de traduccions ni a la tria d'altres verbs. El botó «Provar la ronda» deixa al mestre veure-la ell mateix abans de compartir-la.

L'enllaç es construïx amb paràmetres a l'adreça, de manera que també es pot escriure a mà. v és la llista de verbs separats per comes; c és la forma donada (inf, past, pp, tr o rnd); l és la llengua (ca, es o en); s val 1 per a barrejar l'ordre i 0 per a mantindre'l; n=1 activa el sobrenom i la recollida de resultats; i t és el nom de la ronda. Un exemple:

https://elteuusuari.github.io/irregular-verbs/?v=go,be,leave&c=rnd&l=ca&s=1&n=1&t=Unit%203
Editar les traduccions

Les traduccions poden variar segons la zona o el nivell, així que es poden modificar des de la pantalla de configuració, amb el botó «Editar traduccions». Cada verb accepta totes les traduccions que el mestre done per bones, separades per /, tant en català com en castellà. Hi ha un botó per restablir les originals.

Els canvis es guarden només en el navegador del mestre. Perquè els alumnes també els vegen, cal descarregar el fitxer traduccions.json amb el botó de baix i pujar-lo al repositori, al costat d'index.html. La web el llig sola a l'obrir-se. L'ordre de prioritat és: traduccions incloses al codi, després traduccions.json i, per damunt de tot, els canvis guardats en el navegador. El fitxer té esta forma, i només cal que continga els verbs que s'han canviat:

json
{
  "ca": { "go": ["anar", "marxar"] },
  "es": { "go": ["ir", "marcharse"] }
}
Personalitzar la pàgina

Al començament del codi d'index.html, dins del <script>, hi ha un bloc anomenat PERSONALITZACIÓ amb els paràmetres que es poden canviar sense tocar res més. title és el títol de la pàgina. logo és la imatge que apareix al costat del títol: pot ser el nom d'un fitxer pujat al repositori, com logo.png, o l'adreça d'una imatge; en blanc, no es mostra res. logoAlt és el text alternatiu del logo. credits és el text del peu de pàgina, que admet HTML senzill, com enllaços; en blanc, el peu desapareix. Els altres dos paràmetres, resultsUrl i formLink, són per a recollir resultats.

Recollir els resultats

Quan l'enllaç es crea amb l'opció «Demanar un sobrenom i recollir els resultats», l'alumne ha d'escriure un sobrenom abans de començar i, en acabar, el resultat s'envia a un full de càlcul de Google que és propietat del mestre. Hi ha dos camins.

Opció A: Google Apps Script. És la més completa. Crea un full de càlcul, ves a Extensions → Apps Script i enganxa el codi que apareix a l'Ajuda de la web, dins de la configuració. Implementa'l com a aplicació web, executada com a «Jo» i amb accés per a «Qualsevol persona», i copia l'adreça que acaba en /exec al paràmetre resultsUrl. El full tindrà una pestanya Resultats, amb una fila per alumne i intent (data, ronda, sobrenom, tipus, encerts, total i percentatge), i una pestanya Errades, amb una fila per cada errada (verb, casella, resposta i resposta correcta), útil per a veure quins verbs falla més la classe. L'script ignora els enviaments duplicats. Si canvies el codi de l'script, implementa'l de nou amb «Nova versió» perquè l'adreça es mantinga.

Opció B: Google Form. Serveix si no pots crear scripts. Crea un formulari amb sis preguntes de resposta curta, sense obligatòries, anomenades Ronda, Sobrenom, Tipus, Encerts, Total i Errades (esta última, de tipus paràgraf). Obtín-ne l'enllaç prellenat escrivint en cada pregunta exactament RONDA, SOBRENOM, TIPUS, ENCERTS, TOTAL i ERRADES, i enganxa'l al paràmetre formLink. La pàgina en traurà sola els camps. Es fa servir només si resultsUrl està en blanc.

A la pantalla de configuració, el botó «Provar la connexió amb el full» envia una fila de prova amb el sobrenom PROVA i diu si l'adreça respon. Tingues en compte que «Provar la ronda» no envia mai resultats; només ho fa l'enllaç per als alumnes.

Si no es connecta cap full, l'alumne continua podent copiar el seu resultat des de l'última pantalla i enviar-lo al mestre per Aules, Teams o on vulga.

Limitacions i protecció de dades

Tot el funcionament és al navegador. Això vol dir que un alumne amb coneixements informàtics podria alterar el seu propi resultat, i que l'adreça de l'script, que queda visible en el codi de la pàgina i en un repositori públic, podria rebre dades falses. Per això el sistema serveix per al seguiment formatiu i no per a posar notes.

L'alumne escriu un sobrenom inventat, que només admet lletres, números, espais, guions i punts, amb un màxim de 20 caràcters, i no se li demana cap dada personal. Abans d'usar la recollida de resultats amb alumnat menor d'edat, convé consultar la política de protecció de dades del centre, sobretot si el full de càlcul es troba en un compte personal i no en el del centre.

Fitxers del repositori

index.html és tota l'aplicació. traduccions.json és opcional i conté les traduccions modificades pel mestre. Un fitxer d'imatge, com logo.png, és opcional i serveix per al logo. Este README.md és la documentació. L'única dependència externa són els tipus de lletra de Google Fonts; si no es poden carregar, la web utilitza les lletres per defecte del sistema.
