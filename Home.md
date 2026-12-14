# Company Brain – ryhmätyö

Tukipalvelun sisäinen työkalu: tukihenkilö hakee desktop-sovelluksella asiakkaan tiedot, kannettavat, tiketit, sopimukset ja ohjeet yhdestä paikasta.

```
Desktop-sovellus (PySide6) ──HTTP──▶ Nginx (proxy) ──▶ Flask-API (api) ──▶ MariaDB (db)
```


## Teknologiat

| Osa | Valinta |
|---|---|---|
| Backend | Python + Flask |
| Asiakassovellus | Python + PySide6 (desktop) |
| Tietokanta | MariaDB |
| Palvelimet | 3 Debian 13 -konttia: proxy, api, db |

Perustelut tarkemmin: `docs/decisions.md`

## Miten työskentelemme

1. **Ota tehtävä:** merkitse itsesi issuen Assigneeksi ja siirrä kortti projektitaululla **In Progress** -sarakkeeseen.
2. **Tee haara mainista:** `feature/12-lyhyt-kuvaus`. Alku kertoo tyypin: `feature/`, `fix/`, `docs/` tai `deploy/`. Käytä vain ASCII-merkkejä (ei ä/ö).
3. **Commitoi ja pushaa:** viestiin issuen numero, esim. `Add laptop endpoint (#12)`.
4. **Avaa pull request:** GitHub täyttää kuvauspohjan. Kirjoita loppuun `Closes #12` ja valitse Reviewer.
5. **Review:** toinen tiimiläinen hyväksyy (Files changed → Review changes → Approve). Omaa PR:ää ei voi hyväksyä.
6. **Merge:** **Squash and merge** → **Delete branch**.

### Projektitaulu

| Siirto | Kuka |
|---|---|
| Uusi issue → Backlog | Automaattinen |
| Backlog → In Progress | Tekijä itse |
| → Review | Automaattinen, kun PR:ssä on `Closes #numero` |
| → Done | Automaattinen mergessä |

`Closes #12` sulkee issuen mergessä. `Refs #12` vain linkittää, jos issuesta jää osa tekemättä.

### Säännöt

- Main-haaraan ei voi pushata suoraan. Kaikki muutokset kulkevat PR:n kautta.
- Jokainen PR tarvitsee vähintään yhden hyväksynnän.


## Tehtävät

| Issue | Tehtävä | Tila |
|---|---|---|
| #2 | Teknologiat ja PR-pohja | ✅ |
| #3 | Kontit, Nginx ja tietokanta | ✅ |
| #4 | Tietokannan taulut ja esimerkkidata | ✅ |
| #6 | API:n runko ja asiakashaku | ✅ |
| #7 | Desktop-sovelluksen runko ja asiakashaku | ✅ |
| #8 | Endpointit: asiakas, kannettava, tiketit | ✅ |
| #11 | Endpointit: ohjeet ja sopimus-PDF | ✅ |
| #5 | Tuontiskripti | 🔄 |
| #9 | Näkymät: asiakas, kannettava, tiketit | 🔄 |
| #10 | Sopimus-PDF:t ja Markdown-ohjeet | ✅ |
| #12 | Näkymät: sopimukset ja ohjeet | ✅ |
| #13 | Asennusskriptit | 🔄 |
| #14 | Arkkitehtuurikuvaus ja asennusohje | 🔄 |
| #15 | API-dokumentaatio | ✅ |
| #16 | LT-1042-skenaarion testaus | ⬜ |
| #17 | Poista kysy-kohta sivupalkista | ⬜ |


Ajantasainen tilanne ja tekijät: repon **Projects**-välilehti → Company Brain.

## Dokumentaatio

## Dokumentaatio

| Tiedosto | Sisältö |
|---|---|
| [docs/decisions.md](https://github.com/EliasAhjolahti/CloudComputingProject/blob/main/docs/decisions.md) | Teknologiapäätökset ja perustelut |
| [docs/deployment.md](https://github.com/EliasAhjolahti/CloudComputingProject/blob/main/docs/deployment.md) | Kontit, asennus ja tietokannan käyttöoikeudet |
| [docs/api.md](https://github.com/EliasAhjolahti/CloudComputingProject/blob/main/docs/api.md) | Kaikki API:n endpointit esimerkkeineen |
| [client/README.md](https://github.com/EliasAhjolahti/CloudComputingProject/blob/main/client/README.md) | Desktop-sovelluksen asennus ja käynnistys |
| [CONTRIBUTING.md](https://github.com/EliasAhjolahti/CloudComputingProject/blob/main/CONTRIBUTING.md) | Työskentelyohje lyhyesti |