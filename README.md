# Variant 4 — Customer Support SLA Analytics

*(analytika zákazníckych požiadaviek a dodržiavania SLA)*

## Biznis scenár

Spoločnosť prijíma zákaznícke požiadavky cez viacero kanálov (email, chat, telefón,
webový formulár) a chce pochopiť, kde vznikajú oneskorenia pri spracovaní, ktoré
kategórie požiadaviek trvajú dlhšie, ktoré tímy častejšie porušujú SLA a ako sa mení
záťaž podľa dňa a hodiny. Manažér podpory očakáva od analytika report so závermi a
odporúčaniami na zlepšenie rýchlosti odozvy, kvality spracovania a rozloženia záťaže
medzi tímy.

## Hlavný cieľ projektu

Vyvinúť analytické riešenie v Pythone na analýzu zákazníckych požiadaviek a práce
podpory na základe sady dátových súborov — načítanie, čistenie, zlučovanie,
analýza, vizualizácie a stručné biznis závery pre manažment.

## Kľúčoví účastníci systému
- Dátový analytik
- Manažér podpory
- Team lead podporného tímu
- Manažér kvality služieb
- Prevádzkový manažér

## Je potrebné pracovať s informáciami o
- zákazníckej komunikácii (dátum a čas vzniku, kategória, priorita, kanál),
- stavoch a fázach spracovania požiadaviek,
- zamestnancoch/tímoch podpory, ktorí požiadavky riešia,
- čase prvej odpovede a čase úplného vyriešenia,
- SLA normách podľa kategórie/priority,
- hodnoteniach kvality/CSAT.

## Predpokladané možnosti (etapy 1–5)

1. **Načítanie a príprava dát** — min. 3 súbory (napr. tickets.csv, agents.csv,
   sla_rules.csv), kódovanie/oddeľovače, typy dát (dátum a čas), chýbajúce hodnoty,
   duplicity, nesprávne hodnoty (záporný čas spracovania, prázdne ID požiadavky,
   dátum uzavretia skôr než dátum vzniku).
2. **Zlučovanie a transformácia dát** — `merge` podľa kľúča, jednotný analytický
   dataset požiadaviek a SLA, nové atribúty (deň, deň v týždni, hodina požiadavky,
   dĺžka spracovania, dĺžka do prvej odpovede, príznak porušenia SLA, príznak
   opakovanej požiadavky).
3. **Analýza dát (EDA)** — počet požiadaviek, počet uzavretých, podiel uzavretých v
   SLA, priemerný čas prvej odpovede, priemerný čas vyriešenia, metriky podľa
   kanálu/kategórie/priority/tímu, záťaž v čase (deň, hodina, deň v týždni),
   porušenia SLA podľa tímu/kategórie/obdobia, detekcia anomálií.
4. **Vizualizácia dát** — min. 5 grafov (línia dynamiky počtu požiadaviek, bar podľa
   kanálu, porovnanie kategórií podľa priemerného času riešenia, bar podľa
   tímu/zamestnanca, histogram času riešenia, boxplot na odľahlé hodnoty, +
   voliteľný graf).
5. **Formulácia výsledkov a záverov** — min. 3 pozorovania, min. 2 odporúčania
   (rozloženie záťaže, SLA, kanály, kategórie, výkonnosť tímov).

---

## Reálny verejný dataset

Použitý dataset: **Customer Support Ticket Dataset** (Kaggle, autor suraj520), tu
stiahnutý z verejného GitHub mirroru.

| Súbor | Zdroj | Popis | Riadky |
|---|---|---|---|
| `data/raw/customer_support_tickets.csv` | [julialaskar/Customer-Support-Ticket-Analysis](https://github.com/julialaskar/Customer-Support-Ticket-Analysis) (pôvodne [Kaggle: suraj520/customer-support-ticket-dataset](https://www.kaggle.com/datasets/suraj520/customer-support-ticket-dataset)) | Zákaznícke tikety s kanálom, prioritou, typom, časom prvej odpovede, časom vyriešenia a CSAT hodnotením | 8 469 |

**Doplnené: súbory agents.csv, sla_rules.csv, ticket_agent_assignment.csv vygenerované pomocou AI.**

### Stĺpce
`Ticket ID, Customer Name, Customer Email, Customer Age, Customer Gender,
Product Purchased, Date of Purchase, Ticket Type, Ticket Subject,
Ticket Description, Ticket Status, Resolution, Ticket Priority, Ticket Channel,
First Response Time, Time to Resolution, Customer Satisfaction Rating`

### Mapovanie na požadované entity zadania

| Požadovaná entita | Reálny zdroj | Poznámka |
|---|---|---|
| Komunikácia (dátum, kategória, priorita, kanál) | `Date of Purchase` (proxy pre vznik vzťahu), `Ticket Type`, `Ticket Subject`, `Ticket Priority`, `Ticket Channel` | Priamo dostupné. Dataset nemá presný `created_at` timestamp tiketu (len dátum nákupu produktu) — zdokumentovaný predpoklad pri odvodzovaní časovej osi. |
| Stavy/fázy spracovania | `Ticket Status`, `Resolution` | Priamo dostupné (Open/Closed/Pending a text riešenia). |
| Zamestnanci/tímy podpory | **chýba** — dataset nemá stĺpec agent/team | Zdokumentovaná medzera. Pre analýzu "podľa tímu" treba tím k tiketu domodelovať (napr. malá syntetická priraďovacia tabuľka tiket→tím, jasne označená), alebo túto časť zadania vynechať a nahradiť analýzou podľa `Ticket Type`/`Ticket Channel`. |
| Čas prvej odpovede a vyriešenia | `First Response Time`, `Time to Resolution` | Priamo dostupné, reálne SLA-relevantné polia. |
| SLA normy podľa kategórie/priority | **chýba** samostatná tabuľka noriem | Treba doplniť malú referenčnú tabuľku SLA prahov (napr. "Critical → 4 h prvá odpoveď / 24 h vyriešenie") — zdokumentovať ako doménový predpoklad, keďže konkrétne firemné SLA pravidlá nie sú verejne publikované. |
| CSAT hodnotenia | `Customer Satisfaction Rating` | Priamo dostupné. |
