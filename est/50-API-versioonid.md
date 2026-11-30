# REST API versioonihaldus ja hoolduspoliitika

- [Sissejuhatus](#sissejuhatus)
- [Versioneerimise põhimõtted](#versioneerimise-põhimõtted)
- [API elutsükli etapid](#api-elutsükli-etapid)
- [Üleminekuperioodid](#üleminekuperioodid)
- [Migreerimisjuhised](#migreerimisjuhised)
- [Teavitused](#teavitused)
- [API versioonid ja ülemineku tähtajad](#api-versioonid-ja-ülemineku-tähtajad)

## Sissejuhatus

See dokument kirjeldab Estfeed Datahub REST API-de versiooni strateegiat, sealhulgas elutsükli etappe, aegumise kuupäevasid ja ülemineku reegleid.

## Versioneerimise põhimõtted

- REST API-d versioneeritakse kasutades **põhiversiooni numbrit** URL-is:
  - Näide:  
    - `https://datahub.elering.ee/api/v1/...`  
    - `https://datahub.elering.ee/api/v2/...`

- **Väikesed muudatused** (tagasiühilduvad) võivad olla tehtud ilma uut versiooni loomata.  
- **Tagasiühildumatud muudatused** toovad alati kaasa uue põhiversiooni.

## API elutsükli etapid

Iga API versioon läbib järgmised etapid:

1. **Aktiivne** – Täielikult toetatud.  
2. **Aegunud** – Kasutamine on veel võimalik, kuid sulgemine on planeeritud.  
3. **Suletud** – Kasutamine ei ole enam võimalik.

## Üleminekuperioodid

- **Vähemalt 6-kuuline üleminekuperiood** on garanteeritud pärast versiooni *aegunuks* märkimist.  
- Selle perioodi jooksul vana ja uus versioon töötavad paralleelselt.  

## Migreerimisjuhised

- Alusta uusi integratsioone alati **viimase aktiivse versiooniga**.  
- Kui kasutad aegunud versiooni:
  - Planeeri üleminek **enne lõpetamise kuupäeva**.  
  - Järgi avaldatud migreerimisjuhendeid sujuvaks üleminekuks.
- Täpsem info uue versiooni kohta on leitav vastava teema dokumentatsiooni lehelt ja Swaggerist.

## Teavitused

- Kõik versioonide uuendused edastatakse:
  - Meili teel lepingujärgsetele halduritele.
  - Muudatused on dokumenteeritud Githubis
  - API veateadete päistes (kui rakendatav).  
- Tagasiühildumatuid muudatusi **ei** tehta ilma aegumise ajakava etteteatamata.


## API versioonid ja ülemineku tähtajad

| Tüüp   | Otspunkt                                     | Versioon | Staatus  | Kasutusel alates | Aegumise kuupäev | Sulgemise kuupäev | Kommentaar                                                            |
|--------|----------------------------------------------|----------|----------|------------------|------------------|-------------------|-----------------------------------------------------------------------|
| POST   | /api/v2/agreements                           | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| GET    | /api/v2/agreements                           | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| GET    | /api/v2/agreements/{id}                      | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| GET    | /api/v2/metering-points/{eic}/agreements     | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| GET    | /api/v2/agreements/export                    | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| DELETE | /api/v2/agreements/{id}                      | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| POST   | /api/v2/agreements/bulk                      | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| PUT    | /api/v2/agreements/{id}                      | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| PUT    | /api/v2/agreements/{id}                      | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| PUT    | /api/v2/meter                                | v2       | aktiivne | 10.11.2025       | -                | -                 |                                                                       |
| PUT    | /api/v3/metering-points/electricity/{eic}                              | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| PUT    | /api/v3/metering-points/aggregation/{eic}                              | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| PUT    | /api/v3/metering-points/natural-gas/{eic}                              | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| POST   | /api/v2/meter                                | v2       | aktiivne | 10.11.2025       | -                | -                 |                                                                       |
| POST   | /api/v3/metering-points/electricity                              | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| POST   | /api/v3/metering-points/aggregation                                | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| POST   | /api/v3/metering-points/natural-gas                              | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| POST   | /api/v2/meter/search                         | v2       | aktiivne | 10.11.2025       | -                | -                 |                                                                       |
| GET    | /api/v3/metering-points/electricity                              | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| GET    | /api/v3/metering-points/aggregation                               | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| GET    | /api/v3/metering-points/natural-gas                              | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| POST   | /api/v2/meter/search/customer                | v2       | aktiivne | 10.11.2025       | -                | -                 |                                                                       |
| GET    | /api/v3/customers/{customerEic}/metering-points/electricity                              | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| GET    | /api/v3/customers/{customerEic}/metering-points/natural-gas                               | v3       | tulemas | Q1 2027    | -                | -                 |                                                                       |
| POST   | /api/v1/meter/search/border                  | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/meter/eic/amount                     | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/meter/eic/range                      | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/meter-data                           | v1       | aegunud | 22.11.2024       | 20.07.2026                | 31.01.2027                | Alates 20.07.2026 ei saa seda kasutada võrguettevõtjad ja suletud jaotusvõrgu ettevõtjad.  
| POST   | /api/v2/metering-data/electricity                           | v2      | aktiivne | 20.07.2026      | -               | -                 |                                                                   |
| POST | /api/V2/metering-data/natural-gas | V2 | aktiivne | 17.11.2026 | - | - | |
| GET | /api/V2/metering-data/natural-gas | V2 | aktiivne | 17.11.2026 | - | - | |
| POST   | /api/v1/meter-data/status                    | v1       | aegunud | 22.11.2024       | 30.06.2026 | 31.01.2027 | Palume võtta kasutusele V2 versioon. Alates 17.11.2026 gaasi mõõteandmete staatust saab ainult V2 API-st pärida                                                   |
| GET | /api/V2/metering-data/status | V2 | aktiivne | 30.06.2026 | - | - | alates 17.11.2026 gaasi mõõteandmete staatust saab ainult sellest API-st pärida |
| POST   | /api/v1/meter-data/search                    | v1       | aegunud | 22.11.2024       | 26.06.2026               | 31.01.2027                 | Seda versiooni ei saa kasutada neto mõõdetud andmete pärimiseks. 
| GET   | /api/v2/metering-data/electricity                    | v2       | aktiivne | 26.06.2026        | -                | -                 |                                                                         |
| POST   | /api/v1/network-bill                         | v1       | aegunud | 22.11.2024       | 20.07.2026                | 31.01.2027                 |                                                                       |
| POST   | /api/v2/network-bills                         | v2       | aktiivne | 20.07.2026       | -                | -                 |                                                                       |
| POST   | /api/v1/network-bill/search                  | v1       | aegunud | 22.11.2024       | 20.07.2026                | 31.01.2027                  |                                                                       |
| PUT    | /api/v1/joint-invoice                        | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/joint-invoice                        | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/joint-invoice/search                 | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/joint-invoice/download               | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/customer-authorization/search        | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/connection-state/search              | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/connection-state/message             | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/connection-state/message-history     | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/connection-state/initiate            | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/customer                             | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/customer/search                      | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/report/export/json                   | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/report/export/excel                  | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/report/search                        | v1       | aktiivne | 22.11.2024       | -                | -                 |                                                                       |
| POST   | /api/v1/data-distribution/search             | v1       | aktiivne | 22.11.2024       | -                | -                 | Alates 31.03.2026 ei teki enam lepingute kohta sõnumeid ja alates 01.08.2026 ei teki enam mõõteandmete ja võrguteenuse V2 arve kohta sõnumeid. |
| GET    | /api/v2/data-distributions/agreement         | v2       | aktiivne | 17.09.2025       | -                | -                 |                                                                       |
| GET    | /api/v2/data-distributions/metering-data/electricity        | v2       | aktiivne | 26.06.2026      | -                | -                 | Võimalik on ühenduda, kuid andmeid ei tagastata enne 20.07.2026                                                                      |
| GET    | /api/v2/data-distributions/network-bill         | v2       | aktiivne | 26.06.2026      | -                | -                 | Võimalik on ühenduda, kuid andmeid ei tagastata enne 20.07.2026                                                                      |
| GET    | /api/v2/data-distributions/metering-point/electricity         | v2       | tulemas | Q1 2027      | -                | -                 |                                                                      |
| GET    | /api/v2/data-distributions/metering-point/aggregation         | v2       | tulemas | Q1 2027      | -                | -                 |                                                                      |
| GET    | /api/v2/data-distributions/metering-point/natural-gas         | v2       | tulemas | Q1 2027      | -                | -                 |                                                                      |
| POST   | /api/v1/agreement-coordinations/bulk         | v1       | aktiivne | 13.10.2025       | -                | -                 |                                                                       |
| POST   | /api/v1/agreement-coordinations/{id}/approve | v1       | aktiivne | 13.10.2025       | -                | -                 |                                                                       |
| POST   | /api/v1/agreement-coordinations/{id}/deny    | v1       | aktiivne | 13.10.2025       | -                | -                 |                                                                       |
| POST   | /api/v1/agreement-coordinations/{id}/cancel  | v1       | aktiivne | 13.10.2025       | -                | -                 |                                                                       |
| GET    | /api/v1/agreement-coordinations              | v1       | aktiivne | 13.10.2025       | -                | -                 |                                                                       |
| GET    | /api/v1/agreement-coordinations/{id}         | v1       | aktiivne | 13.10.2025       | -                | -                 |                                                                       |
| GET    | /api/v1/aggregation-resources        | v1       | tulemas | 01.05.2027       | -                | -                 | Public-test keskkonnas saadaval alates 01.02.2027.                                                                      |
| POST   | /api/v1/baseline-data        | v1       | tulemas | 01.05.2027      | -                | -                 | Public-test keskkonnas saadaval alates 01.02.2027.                                                                       |
| GET   | /api/v1/baseline-data        | v1       | tulemas | 01.05.2027      | -                | -                 | Public-test keskkonnas saadaval alates 01.02.2027.                                                                       |
| GET   | /api/v1/baseline-data/status       | v1       | tulemas | 01.05.2027      | -                | -                 | Public-test keskkonnas saadaval alates 01.02.2027.                                                                       |



