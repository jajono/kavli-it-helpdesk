# IT-hjelp – gratis kunnskapsbase (utkast)

En statisk nettside med **12 generelle IT-veiledninger på norsk, svensk og engelsk (36 selvstendige HTML-artikler)**, responsivt design og søk uten server, konto eller betalte tillegg. Forsiden er `index.html`. Artikler er ekte HTML-sider med vanlige lenker (og kan leses av webcrawlere uten JavaScript). Koden har ingen eksterne skrifter, analyseverktøy, informasjonskapsler eller API-nøkler.

## VIKTIG: GJENNOMGÅ FØR OFFENTLIG PUBLISERING

- Hele GitHub Pages-siden og kildekoden i et gratis, offentlig GitHub-repo er **offentlig**. Ikke legg inn passord, interne nettverksnavn, IP-adresser, hemmelige URL-er, kontaktlister eller driftsrutiner.
- Sidene er **generiske utkast**, ikke godkjent dokumentasjon. Få IT/sikkerhetsansvarlig til å bekrefte alle trinn og eventuelle lenker før produksjon.
- Utkast-banneret fjernes/endres først når innholdet er formelt godkjent.
- Ikke legg ut interne dokumenter, skjermbilder eller originalfiler til denne katalogen uten eksplisitt godkjenning.
- Kontaktsiden oppgir bevisst **ingen interne telefonnumre eller e-postadresser**.

## Publiser gratis med GitHub Pages

1. Opprett en gratis GitHub-konto hvis du ikke allerede har en.
2. Opprett et nytt **Public** repository, for eksempel `it-hjelp` (må være offentlig for GitHub Pages på GitHub Free).
3. Last opp **innholdet i denne mappen** til rotmappen på repoet: `index.html`, `style.css`, `search.js`, `robots.txt` og mappene `no/`, `sv/`, `en/` (README.md er valgfri). Bruk «Add file → Upload files» og commit.
4. Gå til **Settings → Pages → Build and deployment**. Velg **Deploy from a branch**, **main**, **/(root)** og **Save**.
5. Når GitHub oppgir nettadressen, åpne `https://BRUKERNAVN.github.io/it-hjelp/no/index.html` og kontroller at alle artikler fungerer. Ved eget `BRUKERNAVN.github.io` repo bruker du nettadresse uten `/it-hjelp/`.
6. Gjennomfør innholdsgodkjenning og test på mobil før siden deles med ansatte.

Offisiell veiledning: https://docs.github.com/pages/quickstart

## Koble til Zendesk AI agent (dersom funksjonen er tilgjengelig i abonnementet)

1. Åpne **Kavli Helpdesk AI Agent** i Zendesk og finn kunnskapskilder / **Web crawler**.
2. Bruk «Crawler name»: `IT-hjelp offentlig` og «Start URLs»: `https://BRUKERNAVN.github.io/it-hjelp/no/index.html` (bytt med din faktiske adresse). For dekning av alle språk, inkluder også `.../sv/index.html` og `.../en/index.html` hvis crawleren ikke følger språkkoblingene automatisk.
3. Ikke velg «Limit crawl to these URLs» hvis det begrenser crawlingen til bare forsider; alle artikkelsider må hentes. Kontroller crawled/synkroniserte URL-er.
4. Test at agenten svarer korrekt på tre språk, oppgir kilde og sender spørsmål den ikke kan dokumentere videre til IT. Publiser ikke agenten før den private helpcenter-innloggingen er kontrollert.
5. Sjekk Zendesk-abonnementets faktiske tilganger og kostnader. Gratis statisk hosting **betyr ikke nødvendigvis** gratis AI-agents-bruk.

Zendesk-dokumentasjon: https://support.zendesk.com/hc/en-us/articles/8357749301658-Connecting-knowledge-sources-to-power-generative-replies-in-AI-agents

## Rediger artikler

- Alle sider er vanlige HTML-filer i `no/guide/`, `sv/guide/`, `en/guide/`.
- Endre teksten i artikkelfilene direkte for små rettelser. For større endringer: rediger innholdet i `build.py`, kjør `python3 build.py` lokalt og last opp genererte sider på nytt.
- Oppdater alle tre språk når en artikkel endres. Oppdater tittel og beskrivelse i forsiden ved behov.
- `search.js` filtrerer kort etter kategori og tekst på den aktuelle forsiden; den sender aldri søk til en server. For å søke i nytt artikkelinnhold må `build.py` kjøres på nytt.

## Omfang

12 tema × 3 språk = 36 separate guider. Ingen Zendesk- eller GitHub-tilkobling er opprettet; dette er et lokalt nettsted som må publiseres av en konto med de riktige rettighetene.
