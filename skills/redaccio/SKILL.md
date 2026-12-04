---
name: redaccio
description: Pràctiques d'escriptura per redactar o revisar apunts, exercicis i resums didàctics en valencià amb Markdown (MkDocs Material). Use when writing, rewriting or reviewing course notes, exercises or summaries, or when the user asks to "redactar", "reescriure" or make a text "més humà".
---

# Redacció d'apunts

## Llengua i to

Escriu en valencià normatiu i utilitza __sempre les formes occidentals o valencianes__:

| Utilitza                                            | En lloc de                          |
|-----------------------------------------------------|-------------------------------------|
| Subjuntiu en _-e_, _-es_, _-en_: _es connecte_, _estiga_, _aparegues_, _tinguen_ | _es connecti_, _estigui_, _apareguis_, _tinguin_ |
| Primera persona en _-e_: _recomane_, _utilitze_     | _recomano_, _utilitzo_              |
| Incoatius en _-eix_: _defineix_, _serveix_         | _definix_, _servix_                 |
| Subjuntiu incoatiu en _-isca_, _-isques_, _-isquen_: _oferisca_, _definisques_ | _ofereixi_, _defineixis_ |
| Possessius: _seua_, _teua_, _meua_                  | _seva_, _teva_, _meva_              |
| Infinitius: _tindre_, _vindre_, _vore_, _traure_    | _tenir_, _venir_, _veure_, _treure_ |
| Accentuació: _conéixer_, _anglés_, _francés_        | _conèixer_, _anglès_, _francès_     |
| Imperatius: _afig_, _llig_, _ix_                    | _afegeix_, _llegeix_, _surt_        |
| Participi de _ser_: _sigut_                         | _segut_                             |
| Lèxic: _eixida_, _hui_, _huit_, _xicotet_           | _sortida_, _avui_, _vuit_, _petit_  |

Adreça't a l'alumnat amb un to proper i didàctic. La persona verbal depén del tipus de text:

- __Apunts__: forma impersonal (_cal reiniciar_, _es pot consultar_, _s'observa que..._).
    Utilitza la primera persona del singular només per a opinions personals o experiències pròpies.
- __Enunciats d'exercicis__: imperatiu de segona persona del singular (_crea_, _comprova_, _afig_).

Escriu els termes en anglés en cursiva (_commit_, _loopback_). Si cal, afig la traducció
o l'original entre parèntesis: __Àrea de Preparació__ (_Staging Area_).

Utilitza sempre la mateixa paraula per a cada concepte:

| Utilitza      | En lloc de          |
|---------------|---------------------|
| _ordre_       | _comanda_           |
| _fitxer_      | _arxiu_             |
| _ferramenta_  | _eina_              |
| _només_       | _sols_              |

Utilitza llenguatge inclusiu, amb termes col·lectius o genèrics en lloc del masculí genèric:
_l'alumnat_ (no _els alumnes_), _el professorat_, _les persones usuàries_,
_l'equip de desenvolupament_ (no _els desenvolupadors_).

Escriu els números i les unitats en format català: espai entre el número i la unitat (_512 MB_,
_10 s_), coma decimal (_2,5_) i espai davant del percentatge (_25 %_). Dins del codi i de la
configuració, mantín el format que exigeix la ferramenta (`512MB`).

Declara les sigles com a abreviatures a l'inici del document perquè es mostre el significat:

```markdown
*[PR]: Pull Request
```

## Prosa

Redacta en prosa natural i explicativa. Evita els textos esquemàtics formats per fragments
d'una línia sense verbs.

Escriu paràgrafs curts, amb una sola idea per paràgraf (de 2 a 4 línies).

Explica el __perquè__ de les coses, no només el què.

Presenta cada concepte nou en negreta la primera vegada que apareix, seguit de la seua definició:
_Una __branca__ és una línia de desenvolupament independent._

Si un concepte es pot interpretar de més d'una manera, deixa clar a què es refereix.

Enllaça els paràgrafs amb connectors (_No obstant això_, _A més_, _Per tant_, _És a dir_,
_D'una altra banda_) perquè el text es llija de manera fluida.

No abuses dels connectors ni repetisques el mateix en paràgrafs propers (_A més_, _No obstant això_).
Alterna'ls (_Tot i això_, _Per això_, _D'altra banda_) o reescriu la frase perquè no els necessite
(_També_ dins de la frase, o començant directament per l'afirmació). Evita _Així mateix_.
No utilitzes _Alhora_ com a substitut d'_A més_: significa «al mateix temps», no «afegit a».
Si elimines un connector, comprova que el paràgraf continue enllaçat amb l'anterior.

Varia també les preposicions i locucions instrumentals: no abuses de _mitjançant_, i alterna-la
amb _amb_, _a través de_, _per mitjà de_ o _gràcies a_ segons el sentit.

Evita el pronom adverbial __hi__ quan no aporta res, perquè en valencià se sol ometre.
Elimina'l si el referent ja és clar pel context o si la frase repeteix el complement:
_per a fer canvis_ (no _per a fer-hi canvis_), _publicar canvis_ (no _publicar-hi canvis_),
_si no s'està acostumat_ (no _si no s'hi està acostumat_). Si el referent és ambigu,
reescriu la frase amb el complement explícit (_associar una branca remota a la branca local_).
Manté _hi_ només en l'ús existencial (_hi ha_, _hi havia_) o quan és imprescindible per al sentit.

No repetisques informació que ja apareix en una altra part del document: enllaça la secció
corresponent (_Vegeu [Canviar de branca](#canviar-de-branca)_).

Comença cada secció amb un paràgraf introductori abans de llistes, taules o blocs de codi.

Porta la informació tangencial o fora de l'abast del curs a una nota al peu (`[^1]`).

## Format

Ressalta en negreta les idees clau, els paràmetres i els valors importants.
Utilitza la sintaxi `__text__`, no `**text**`.

Escriu les ordres, fitxers, paràmetres i valors com a `codi`.

Limita les línies a uns 100-110 caràcters. Dins de les llistes, indenta les continuacions amb 4 espais.

Indica sempre el llenguatge dels blocs de codi (`bash`, `sql`, `ini`, `yaml`, `text`...).

Utilitza una cita (`>`) per a aclariments breus dins d'una llista o just després d'un bloc de codi:

```markdown
- Són creades a partir de la branca `develop`.

    > No necessàriament en el mateix punt de la història.
```

Acompanya els noms de productes i ferramentes amb la seua icona quan en tinga (`:simple-git: Git`).

## Blocs de codi

Escriu els comentaris del codi en valencià.

Quan mostres l'eixida d'una ordre, distingeix clarament l'ordre de l'eixida:

- Utilitza `shellconsole` amb el _prompt_ quan hi ha una seqüència d'ordres de terminal.
- Utilitza un bloc `/// html | div.result` just després de l'ordre per mostrar-ne el resultat,
    especialment per a consultes SQL o ordres amb una eixida extensa:

````markdown
```sql
SELECT current_user, current_database();
```
/// html | div.result
```text
 current_user | current_database
--------------+------------------
 postgres     | postgres
```
///
````

No inclogues mai contrasenyes, claus ni dades reals: utilitza valors d'exemple.

## Capçaleres

Divideix el contingut amb capçaleres `##`, `###` i `####` perquè la taula de continguts siga útil.
Un document amb una sola entrada a la taula de continguts està mal dividit.

Utilitza capçaleres curtes i descriptives. Si una secció explica una ordre, indica-la
entre parèntesis: `## Inicialització d'un repositori (`git init`)`.

## Llistes

Utilitza llistes quan cada element té una explicació real. Cada element comença amb el terme
en negreta, seguit de dos punts i la descripció. Després dels dos punts, escriu en __minúscula__
(excepte si és una cita textual), i mantín el mateix criteri en tot el document:

```markdown
- __Còpia de seguretat__: un repositori remot pot servir com a còpia de seguretat del projecte.
- __`parametre`__: explicació breu del paràmetre i del seu valor per defecte.
```

Per a procediments, utilitza una llista numerada amb un pas per element. Si un pas inclou
codi, posa'l dins de l'element, indentat.

## Paràmetres i opcions

No inclogues frases «Per exemple, ...» dins de la definició d'un paràmetre. Documenta els valors
possibles en una admonició desplegable just baix de l'element, amb una taula:

```markdown
- __`parametre`__: explicació breu.

    ??? info "Valors de `parametre`"

        | Valor    | Significat                      |
        |----------|---------------------------------|
        | `valor1` | Descripció amb la __idea clau__ |
        | `valor2` | Descripció amb la __idea clau__ |
```

Després de la llista, inclou un exemple de configuració real en un bloc de codi.

## Ordres

Explica cada ordre seguint aquest ordre:

1. Un paràgraf que explica què fa l'ordre i per a què serveix.
2. La sintaxi, amb `<argument>` per als valors obligatoris i `[opció]` per als opcionals.
3. Una llista amb cada opció o argument; indica els opcionals amb _(opcional)_.
4. Un enllaç a la documentació oficial en una admonició `docs`.
5. Un exemple desplegable.

````markdown
Per mostrar les branques d'un repositori, s'utilitza l'ordre:

```bash
ordre [-o | --opcio] <argument>
```

- `[-o | --opcio]`: (opcional) què fa l'opció.
- `<argument>`: què representa l'argument.

!!! docs "Documentació oficial: [:octicons-link-external-16: `ordre`](https://...) – :simple-git: Git"
````

Si l'admonició `docs` només té un enllaç, posa'l en el títol amb el format següent:

```markdown
!!! docs "Documentació [oficial]: [:octicons-link-external-16: Títol](https://...) – Font"
```

Afig _oficial_ només si l'enllaç apunta a la documentació oficial de la ferramenta o del tema.

Posa cada enllaç a la documentació en l'apartat que documenta (per exemple, `CREATE TABLESPACE`
en l'apartat de creació i `DROP TABLESPACE` en el d'eliminació), i no agrupes al final d'una secció
enllaços d'apartats diferents.

Si un mateix apartat té diversos enllaços, utilitza un títol genèric i una llista d'enllaços en el cos:

````markdown
!!! docs "Documentació oficial de :simple-git: Git"
    - [:octicons-link-external-16: `ordre1`](https://...)
    - [:octicons-link-external-16: `ordre2`](https://...)
````

Quan hi ha diverses alternatives equivalents (terminal o entorn gràfic, diverses tècniques),
presenta-les en pestanyes:

```markdown
=== ":octicons-terminal-24: Terminal"
    ...

=== ":material-microsoft-visual-studio-code: VS Code"
    ...
```

## Exemples

Escriu els exemples en una admonició desplegable amb el títol `Exemple: ...`.
Introdueix-los amb una frase, mostra el codi o el resultat i explica després què s'observa:

````markdown
??? example "Exemple: Mostrar les branques"
    Es mostren les branques del repositori.

    ```shellconsole
    ...
    ```

    S'observa que només hi ha una branca, anomenada `main`.
````

Varia també la frase d'introducció: quan hi ha diversos exemples seguits, no els comences tots amb
_Es mostra..._ o _Es crea..._; alterna-la amb la finalitat (_Per filtrar-les, ..._) o amb un
enllaç amb l'anterior (_De manera semblant, ..._). En un exemple aïllat, la forma directa és correcta.

Per a explicar el resultat, utilitza la fórmula que preferisques: _S'observa que..._,
_Es pot comprovar que..._, _Ara..._, _Igual que abans,..._ o directament l'afirmació
(_La reserva més recent ocupa la posició `stash@{0}`._). Segueix aquests criteris:

- __Coherència__: mantín el mateix registre (forma impersonal, mateix temps verbal) en tot el document.
- __Varietat__: no comences dos exemples propers amb la mateixa expressió. Si en tens molts,
    alterna les fórmules o enllaça amb l'anterior (_De nou,..._). No utilitzes _S'observa que..._
    ni _Es pot comprovar que..._ més de 2 o 3 vegades per document: reserva-les per a les
    conclusions que no són òbvies i, en la resta de casos, afirma directament el resultat.
- __Concisió__: si el resultat és evident, n'hi ha prou amb dir què ha canviat.

Mantín els exemples consistents, almenys dins d'un mateix document: utilitza el mateix escenari
(el mateix repositori, base de dades, noms i valors) i dades realistes, de manera que cada exemple
continue l'anterior.

Per comentar línies concretes d'un bloc de codi, utilitza anotacions (`# (1)!`) amb una
llista numerada just després del bloc.

## Admonicions

Escriu admonicions per complementar la informació exposada.

No abuses de les admonicions: si gairebé cada paràgraf en porta una, deixen de destacar.
Utilitza-les només per a informació que complementa o adverteix; les explicacions principals
van en el text.

Si l'admonició és d'una sola línia, inclou el text en el títol i no escrigues cos:

```markdown
!!! important "Contingut de l'avís, amb __negreta__ i `codi` si cal."
```

No escrigues mai un títol genèric seguit d'una sola línia de cos. L'excepció són les solucions
desplegables (`??? solution`), on el cos amaga la resposta.

Si necessita més detall (codi, una consulta, una llista), posa el missatge principal
al títol i el detall al cos:

````markdown
!!! warning "Tingues en compte els següents aspectes:"
    - Primer aspecte.
    - Segon aspecte.
````

Si la mateixa informació afecta diversos elements, agrupa-la en una sola admonició
en lloc de repetir-la a cada element.

Tria el tipus segons la intenció:

| Tipus       | Ús                                                  |
|-------------|-----------------------------------------------------|
| `important` | Informació que no es pot passar per alt             |
| `info`      | Informació complementària o valors possibles        |
| `note`      | Matisos o aclariments                               |
| `tip`       | Trucs i dreceres                                    |
| `recommend` | Recomanacions i bones pràctiques                    |
| `warning`   | Errors habituals o comportaments inesperats         |
| `danger`    | Accions perilloses o irreversibles                  |
| `example`   | Exemples, amb el codi i una explicació del resultat |
| `prep`      | Preparació de l'entorn per als exemples             |
| `docs`      | Enllaços a la documentació oficial                  |
| `solution`  | Solucions dels exercicis                            |
| `extension` | Ampliació opcional d'un exercici concret           |

Utilitza `???` (desplegable) per al contingut opcional o extens, com exemples, taules de valors,
preparacions o solucions, i `!!!` per al que s'ha de llegir sempre.

## Blocs d'una línia

Si un bloc `///` només té una línia de contingut, escriu-lo en una sola línia
(sintaxi de `pymdown-inline-blocks`):

```markdown
/// figure-caption: Text de la llegenda.
/// figure-caption | #figure-id : Text de la llegenda.
/// attribution: Autoria de la imatge.
```

en lloc de:

```markdown
/// figure-caption
Text de la llegenda.
///

/// attribution
Autoria de la imatge.
///
```

La regla s'aplica a qualsevol tipus de bloc (`figure-caption`, `shadow-figure-caption`,
`attribution`, `caption`...), no només a les llegendes. En revisar o reescriure un fitxer,
converteix a la forma d'una línia tots els blocs existents que només tinguen una línia de contingut.
Els blocs amb més d'una línia, o amb contingut de bloc (llistes, codi, blocs niats), es queden
en la forma multilínia.

## Figures

Acompanya cada imatge amb una llegenda (`figure-caption`). Si la imatge és una captura de pantalla,
utilitza `shadow-figure-caption`. Si és d'una altra autoria, indica-la amb `attribution`.

Escriu un text alternatiu que descriga la imatge. Normalment serà el mateix text que la llegenda.

Si la imatge té versió clara i fosca, inclou totes dues:

```markdown
![Descripció](img/nom.light.png#only-light)
![Descripció](img/nom.dark.png#only-dark)
/// figure-caption | #figure-nom : Descripció amb `codi` si cal.
```

Referencia les figures des del text amb el seu identificador. La sintaxi depén de si el projecte
té activat el plugin `material-joapuiib/xref` en `mkdocs.yml` o `properdocs.yml`:

- __Amb `xref`__: utilitza `[@figure-nom]`. El plugin genera automàticament el text «Figura N»
    i l'enllaç, de manera que la numeració no s'ha de mantindre a mà. Funciona igual
    amb les taules (`[@table-nom]`).
- __Sense `xref`__: escriu l'enllaç amb el número a mà: `[Figura 1](#figure-nom)`.

Comprova la configuració abans d'escriure la referència: sense el plugin, `[@figure-nom]` es mostra
com a text literal.

Si el plugin no està activat però el projecte utilitza el tema `mkdocs-material-joapuiib`
(versió 4.3.0 o posterior), suggereix activar-lo, ja que el tema ja l'inclou. N'hi ha prou
amb afegir-lo a la llista `plugins`:

```yaml
plugins:
  - material-joapuiib/xref
```

No l'actives sense confirmació: mentre no s'active, utilitza la sintaxi sense `xref`.

## Enllaços

Marca els enllaços externs amb la icona `:octicons-link-external-16:` i indica la font al final:

```markdown
[:octicons-link-external-16: Títol de l'article](https://...) – Nom de la font
```

Agrupa les lectures complementàries en una admonició `!!! info "Més informació"`.

Si el document ja té un apartat dedicat als enllaços (_Recursos_, _Bibliografia_, _Referències_...),
mantín-lo com a apartat i escriu els enllaços com una llista normal, sense admonició:

```markdown
## Recursos

- [:octicons-link-external-16: Use Case Diagrams](https://www.uml-diagrams.org/use-case-diagrams.html) – uml-diagrams.org
- [:octicons-link-external-16: UML Use Case Diagram Tutorial](https://www.youtube.com/watch?v=zid-MVo7M-E) – Lucid Software
```

Si un enllaç es repeteix o és molt llarg, utilitza enllaços de referència (`[text][ref]`)
i defineix `[ref]: url` just després del paràgraf.

## Exercicis

Escriu els enunciats en imperatiu de segona persona del singular.

Divideix l'exercici en passos numerats, amb un sol objectiu per pas.

Inclou les solucions en una admonició desplegable i controla sempre si es mostren amb
el camp `solution` de la capçalera del document. Envolta cada solució amb
`{% if page.meta.solution %}` i `{% endif %}`, escrits a l'inici de la línia:

````markdown
---
title: "Exercici: ..."
solution: false
---

1. Crea una base de dades anomenada `botiga`.

{% if page.meta.solution %}
    ??? solution "Solució"
        ```sql
        CREATE DATABASE botiga;
        ```
{% endif %}
````

Amb `solution: false`, les solucions no s'inclouen en la pàgina generada. Per publicar-les,
n'hi ha prou amb canviar el valor a `true`.

Proposa les ampliacions opcionals en un apartat `Ampliacions` al final del document,
amb una frase introductòria i una llista. El títol de l'apartat porta la icona del coet
en el color de les ampliacions:

```markdown
### :material-rocket-launch-outline:{ style="color: var(--md-admonition-color--extension)" } Ampliacions

Si has acabat els exercicis anteriors, pots aprofundir amb aquestes propostes:

- Investiga la seguretat a nivell de fila i aplica-la a la taula `notes`.
```

Si una ampliació només afecta un exercici concret, posa-la just després d'aquest exercici
en una admonició `extension` d'una sola línia:

```markdown
!!! extension "Comprova què ocorre si et connectes amb `sslmode=disable`."
```

## Revisió

Mantín el contingut tècnic original: no inventes paràmetres, valors ni comportaments.

Corregeix els errors ortogràfics i gramaticals, com les formes no valencianes (_seva_ per _seua_),
l'apostrofació (_de Incorporació_ per _d'Incorporació_) o els castellanismes.

Converteix a una sola línia tots els blocs `///` d'una línia de contingut (apartat _Blocs d'una línia_).

En acabar, indica quins continguts nous has afegit perquè es puguen validar.
