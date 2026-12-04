---
name: correccio-ortografica
description: Criteris per corregir les paraules que marca el corrector ortogràfic (pyspelling amb hunspell) en apunts MkDocs en valencià. Use when fixing spelling errors or typos reported by pyspelling, reviewing a spell-check log (pyspelling.log), or when the user asks to "corregir l'ortografia" or "revisar el corrector".
---

# Correcció ortogràfica

El corrector ortogràfic (`pyspelling` amb `hunspell`) revisa el lloc generat (`site/**/*.html`)
i marca les paraules que no troba en el diccionari. Cada paraula marcada indica el fitxer HTML
on apareix; el fitxer font és el `.md` corresponent de `docs/`.

No totes les paraules marcades són errors. Per a cada paraula, cerca-la en el fitxer font,
llig-ne el context i aplica el criteri que correspon.

## Criteris

| Tipus de paraula                                  | Acció                                          |
|---------------------------------------------------|------------------------------------------------|
| Codi o ferramenta                                 | Escriu-la com a `codi`                         |
| Paraula valenciana amb una errada                 | Corregeix-la                                   |
| Paraula valenciana correcta que no és al diccionari | Proposa afegir-la a `hunspell/custom.txt`    |
| Nom de persona o referència bibliogràfica         | Embolcalla-la amb la classe `.spell-ignore`    |
| Nom d'empresa, sigla, abreviatura...              | Afig-la a `hunspell/custom.txt`                |
| Cas dubtós                                        | Pregunta abans de fer cap canvi                |

### Codi i ferramentes
Escriu entre accents greus els noms de classes, mètodes, anotacions, ordres, dominis
i ferramentes: `@ExtendWith`, `Javadoc`, `@edu.gva.es`.

### Paraules valencianes
Si la paraula té una errada (_d'avluació_, _conéix_), corregeix-la (_d'avaluació_, _coneix_).

Si la paraula és correcta però el diccionari no la conté (_postcondicions_, _refactorització_),
comprova primer si hi ha una forma normativa equivalent que puga substituir-la. Si no n'hi ha,
proposa afegir-la a `hunspell/custom.txt`, però __pregunta sempre abans d'afegir-la__.

### Noms i bibliografia
Els noms de persones, els títols d'obres en altres llengües i les fonts dels enllaços
s'ignoren amb la classe `.spell-ignore`. En un element de llista, afig la classe en la línia
següent:

```markdown
- [:lucide-external-link: Curso de TDD desde Cero](https://...) – midudev
{.spell-ignore}
```

Dins d'un paràgraf, aplica-la només al fragment: `[Liskov]{.spell-ignore}`.

### Empreses i sigles
Afig directament a `hunspell/custom.txt` els noms d'empreses i productes (_Baeldung_, _JetBrains_)
i les sigles (_CI_, _DWES_). Després, ordena el fitxer amb `hunspell/sort.sh`.

### Casos dubtosos
Si no està clar quin criteri s'aplica, o si la paraula marcada indica un altre problema
(com un missatge d'error renderitzat en la pàgina), pregunta abans de canviar res.

## Procediment

1. Llig el registre del corrector (`pyspelling.log`) i agrupa les paraules per fitxer.
2. Per a cada paraula, localitza-la en el fitxer font i aplica el criteri corresponent.
3. Aplica directament els canvis clars i recull els dubtes en una sola pregunta.
4. En acabar, indica quines paraules s'han afegit a `hunspell/custom.txt`.
