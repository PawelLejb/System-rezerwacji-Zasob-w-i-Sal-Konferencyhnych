# ZAP-System-rezerwacji-Zasob-w-i-Sal-Konferencyhnych

> Projekt systemu informatycznego realizowany w ramach przedmiotu **Zaawansowany projekt zespołowy cz. 1**.  
> Produktem semestru jest **Zwarty Dokument Projektowy** (bez implementacji).

| | |
|---|---|
| **Temat** | nr [___] z listy tematów: System Rezerwacji Zasobów i Sal Konferencyjnych (B2B) |
| **Klient (Zamawiający)** | Park naukowo-technologiczny / biurowiec wielonajemcowy — w roli Zamawiającego: prowadzący zajęcia |
| **Grupa zajęciowa** | [G1] |
| **Bieżąca wersja** | v0.1 — w opracowaniu; patrz [Releases](../../releases) |
| **Status** | w opracowaniu |

## Zespół

| Imię i nazwisko | Rola | Login GitHub |
|---|---|---|
| Paweł [Lejb] | Architekt Systemu | @[PawelLejb] |
| Kacper [Gęborys] | Analityk Biznesowy | @[login] |
| Emil [Gniecki] | QA / Tester | @[login] |
| Krzysztof [Barczykowski] | Project Manager / Tech Writer | @[login] |

## Cel systemu

System jest przeznaczony dla firm i ich pracowników korzystających z przestrzeni biurowych w parku naukowo-technologicznym lub biurowcu wielonajemcowym. Jego zadaniem jest umożliwienie rezerwacji sal konferencyjnych i wybranych zasobów dodatkowych, z uwzględnieniem uprawnień użytkowników, limitów najemców oraz dostępności pomieszczeń. Najważniejszą korzyścią biznesową będzie ograniczenie konfliktów rezerwacji i usprawnienie zarządzania wspólną infrastrukturą budynku.

## Zwarty Dokument Projektowy

| Rozdz. | Plik | Właściciel | Status |
|---|---|---|---|
| — | [Strona tytułowa, historia zmian, spis treści](docs/00_zwarty_dokument.md) | QA / Tech Writer | ☐ |
| 1 | [Karta Projektu i Uzasadnienie Biznesowe](docs/01_karta_projektu.md) | PM | ☐ |
| 2 | [Specyfikacja Wymagań Systemowych](docs/02_wymagania.md) | Analityk + QA | ☐ |
| 3 | [Architektura Systemu i Decyzje Technologiczne](docs/03_architektura.md) | Architekt | ☐ |
| 4 | [Szczegółowy Projekt Danych i Logiki](docs/04_dane_i_logika.md) | Projektant Danych + Architekt | ☐ |
| 5 | [Bezpieczeństwo, Infrastruktura i Eksploatacja](docs/05_bezpieczenstwo_eksploatacja.md) | Projektant Danych i Bezpieczeństwa | ☐ |
| 6 | [Matryca Śledzenia Wymagań](docs/06_macierz_sledzenia.md) | QA / Tech Writer | ☐ |
| — | [Rejestr decyzji architektonicznych (ADR)](docs/adr/README.md) | Architekt | ☐ |

Statusy: ☐ nie rozpoczęto · ◐ w opracowaniu · ☑ zrecenzowane i scalone.

## Zakres projektu — MVP

W ramach minimalnej wersji systemu przewiduje się:

- możliwość rezerwowania sal konferencyjnych przez pracowników firm będących najemcami budynku;
- sprawdzanie dostępności sal i wykrywanie konfliktów terminów;
- kontrolowanie uprawnień użytkowników oraz limitów rezerwacji przypisanych do najemcy;
- uwzględnienie zasobów dodatkowych, takich jak catering czy rzutnik, w założeniach projektowych.

Integracje z kalendarzami Outlook i Google zostaną opisane na poziomie koncepcji i interfejsów zewnętrznych. Nie są częścią implementacji w ramach tego projektu.

## Struktura repozytorium

```text
/
├── README.md                 ← ten plik
├── CONTRIBUTING.md           ← zasady pracy zespołu (gałęzie, PR, recenzje)
├── CHANGELOG.md              ← historia wersji (tagów)
├── .github/                  ← szablony PR i Issues
└── docs/
    ├── 00_zwarty_dokument.md  ← scalenie rozdziałów do PDF
    ├── 01_karta_projektu.md … 06_macierz_sledzenia.md
    ├── adr/                   ← ADR-001, ADR-002 …
    ├── diagramy/              ← źródła diagramów (.drawio, .puml, .bpmn)
    ├── img/                   ← eksporty diagramów (SVG/PNG)
    └── zalaczniki/            ← prezentacja, protokół odbioru i makiety
```
