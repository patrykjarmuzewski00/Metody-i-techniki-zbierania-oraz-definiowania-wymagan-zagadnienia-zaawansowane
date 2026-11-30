# Case study: pozyskiwanie wymagań przy wymianie głównego systemu bankowego

**Przedmiot:** Metody i techniki zbierania oraz definiowania wymagań – zagadnienia zaawansowane  
**Autor:** Patryk Jarmużewski  
**Studia podyplomowe:** Sztuczna inteligencja i analiza danych w Pythonie, Politechnika Gdańska  
**Wersja do pobrania:** [Case_study_rozwiazanie.docx](Case_study_rozwiazanie.docx)

## Kontekst

**Treść zadania.** Bank przygotowuje się do wymiany głównego systemu bankowego. Stary system nie spełnia wymagań ani klientów, ani banku. Jako główny analityk biznesowy przygotowuję działania związane z ujawnianiem wymagań:

1. identyfikuję interesariuszy i umieszczam ich na macierzy interesariuszy (siła × interes),
2. określam, którzy interesariusze są związani z danym rodzajem wymagania,
3. dobieram techniki pozyskiwania wymagań do każdej pary „rodzaj wymagania – interesariusze”.

**Przyjęte założenia (bank fikcyjny).** Bank uniwersalny średniej wielkości, ok. 1,2 mln klientów i 150 oddziałów. Obecny core banking pochodzi z lat 90. i jest rozwijany na własną rękę (COBOL i Oracle). Ma kilkaset nieudokumentowanych modyfikacji, przetwarzanie dzienne trwa do 6 godzin, nie ma API dla kanałów cyfrowych, a każda zmiana produktowa trwa miesiącami. Bank wybiera gotowy, parametryzowalny system core od zewnętrznego dostawcy. Migracja ma być etapowa, a projekt podlega nadzorowi KNF oraz wymaganiom DORA i RODO.

Rodzaje wymagań przyjmuję według BABOK®: **biznesowe**, **wymagania dotyczące rozwiązania** (funkcjonalne i niefunkcjonalne) oraz **przejściowe**. Wymagania interesariuszy są pomostem między biznesowymi a rozwiązania i pojawiają się w każdej sesji pozyskiwania.

## 1. Interesariusze i macierz interesariuszy

### 1.1. Rejestr interesariuszy

| Interesariusz (rola BABOK) | Kto konkretnie w banku | Czego oczekuje / czego się obawia | Siła | Interes |
|---|---|---|:---:|:---:|
| **Sponsor** | Członek Zarządu ds. Operacji i IT | Realizacja strategii cyfrowej, budżet, brak incydentu przy migracji | wysoka | wysoki |
| **Klient** (właściciel biznesowy) | Dyrektorzy pionów: bankowość detaliczna, firmowa, skarb | Krótszy czas wprowadzania produktów, niższe koszty operacyjne | wysoka | wysoki |
| **Kierownik projektu** | Kierownik programu (PMO) | Zakres, harmonogram, ryzyka, zależności między strumieniami | wysoka | wysoki |
| **Regulatorzy** (wewn.) | CISO / Departament Bezpieczeństwa | Ciągłość działania, bezpieczeństwo danych, zgodność z DORA | wysoka | wysoki |
| **Dostawca** | Producent systemu core i jego zespół wdrożeniowy | Jak najwięcej standardu, a jak najmniej kosztownej kastomizacji | średnia/wysoka | wysoki |
| **Regulatorzy** (zewn.) | KNF, UODO, BFG | Bezpieczeństwo depozytów, raportowanie, ochrona danych, outsourcing | wysoka | niski/średni |
| **Regulatorzy** (wewn.) | Audyt wewnętrzny, Compliance | Ślad audytowy, kontrola zmian, zgodność z politykami | wysoka | średni |
| — | Pozostali członkowie Zarządu, CFO | Business case, ROI, ryzyko reputacyjne | wysoka | niski |
| **Użytkownik końcowy** | Doradcy w oddziałach, back-office, call center, windykacja | Prostsza praca, mniej obejść, szybkie wyszukiwanie klienta | niska | wysoki |
| **Ekspert dziedzinowy** | Product managerowie, księgowość, ryzyko, AML | Poprawność reguł: oprocentowanie, prowizje, księgowania, limity | niska/średnia | wysoki |
| **Osoby odpowiedzialne za utrzymanie** | IT: architekci, administratorzy, zespół integracji | Stabilność, monitoring, procedury, wiedza o nowym systemie | niska | wysoki |
| **Ekspert odpowiedzialny za wdrożenie** | Zespół migracji danych, integrator, kierownicy wdrożeń w regionach | Jakość i mapowanie danych, plan przełączenia, okno serwisowe | niska | średni/wysoki |
| **Tester** | Zespół QA, testerzy biznesowi (UAT) | Testowalne, jednoznaczne wymagania, dane testowe | niska | średni/wysoki |
| **Klient banku** (użytkownik zewnętrzny) | Klienci detaliczni i firmowi | Brak przerw w dostępie do pieniędzy, szybsze usługi | niska (indywidualnie) | średni/wysoki |
| — | Partnerzy integracyjni: KIR (Elixir, Express Elixir), BIK, BLIK, organizacje kartowe, SWIFT | Zgodność formatów i interfejsów, terminy certyfikacji | niska | niski/średni |
| — | HR / Akademia szkoleń | Plan szkoleń dla kilku tysięcy pracowników | niska | niski |
| — | Marketing i PR | Komunikacja przerw serwisowych i zmian dla klientów | niska | niski |
| **Analityk biznesowy** | Główny analityk (ja) i zespół analityków | Facylitator pozyskiwania wymagań, właściciel ich śledzenia, nie umieszczam go na macierzy | — | — |

### 1.2. Macierz interesariuszy

![Macierz interesariuszy](macierz_interesariuszy.png)

| Ćwiartka | Interesariusze | Strategia zaangażowania |
|---|---|---|
| **Zarządzaj blisko**<br>(wysoka siła, wysoki interes) | Sponsor, właściciele biznesowi, kierownik programu, CISO, dostawca systemu core | Komitet sterujący co 2 tygodnie, akceptacja kluczowych decyzji i wymagań, udział w warsztatach priorytetyzacji |
| **Utrzymuj zadowolenie**<br>(wysoka siła, niższy interes) | KNF, UODO, BFG, audyt wewnętrzny i compliance, pozostali członkowie Zarządu i CFO | Krótkie, formalne raporty i notyfikacje. Konsultacje w punktach kontrolnych, np. ocena outsourcingu i DPIA. Bez obciążania szczegółami |
| **Informuj i angażuj**<br>(niska siła, wysoki interes) | Użytkownicy końcowi, eksperci dziedzinowi, IT utrzymanie, eksperci od wdrożenia, testerzy, klienci banku | Najważniejsze źródło wymagań szczegółowych: warsztaty, obserwacje, ankiety, demo prototypów. Sieć „ambasadorów zmiany” w oddziałach |
| **Monitoruj**<br>(niska siła, niski interes) | Partnerzy integracyjni, HR, marketing i PR | Newsletter programu, kontakt w razie potrzeby, czyli przy zmianie interfejsu, planie szkoleń lub komunikacji |

## 2. Interesariusze związani z rodzajami wymagań

| Rodzaj wymagań | Czego dotyczy w tym projekcie (przykłady) | Interesariusze powiązani z danym wymaganiem |
|---|---|---|
| **Wymagania biznesowe** | <ul><li>skrócenie czasu wprowadzenia nowego produktu z ok. 6 miesięcy do 4 tygodni</li><li>obniżenie kosztów utrzymania IT o 30% w 3 lata</li><li>otwarcie API dla kanałów cyfrowych i partnerów</li><li>zgodność z DORA</li></ul> | Sponsor, właściciele biznesowi (dyrektorzy pionów), pozostali członkowie Zarządu i CFO, kierownik programu, regulatorzy zewnętrzni (ograniczenia), analityk biznesowy |
| **Wymagania dotyczące rozwiązania – funkcjonalne** | <ul><li>obsługa rachunków, lokat i kredytów</li><li>parametryzacja produktów bez programowania</li><li>naliczanie odsetek i prowizji</li><li>księgowania w czasie rzeczywistym</li><li>widok 360° klienta</li><li>obsługa przelewów i zajęć komorniczych</li></ul> | Użytkownicy końcowi (oddziały, back-office, call center), eksperci dziedzinowi (produkty, księgowość, ryzyko, AML), klienci banku, właściciele biznesowi, dostawca (możliwości standardu), testerzy |
| **Wymagania dotyczące rozwiązania – niefunkcjonalne** | <ul><li>dostępność 99,95% i praca 24/7</li><li>przetwarzanie dzienne poniżej 1 h</li><li>wydajność 500 transakcji/s</li><li>RTO ≤ 2 h, RPO ≈ 0</li><li>szyfrowanie i ślad audytowy</li><li>zgodność z RODO i DORA</li><li>skalowalność</li><li>integracje (KIR, BIK, BLIK, SWIFT)</li></ul> | CISO i Bezpieczeństwo, IT utrzymanie i architektura, regulatorzy (KNF, UODO), audyt i compliance, dostawca systemu core, testerzy (testy wydajności i bezpieczeństwa), partnerzy integracyjni |
| **Wymagania przejściowe** | <ul><li>migracja danych 1,2 mln klientów i historii transakcji</li><li>uzgodnienie sald 1:1</li><li>okno przełączenia w weekend</li><li>okres pracy równoległej</li><li>szkolenia ok. 3 tys. pracowników</li><li>komunikacja do klientów</li><li>notyfikacja do KNF</li><li>procedura wycofania (rollback)</li></ul> | Eksperci od wdrożenia (zespół migracji, integrator), kierownik programu, IT utrzymanie, dostawca, użytkownicy końcowi, HR / Akademia szkoleń, marketing i PR, klienci banku, regulatorzy (notyfikacja), testerzy (testy migracji, próby generalne) |

## 3. Techniki pozyskiwania wymagań dla par „wymaganie – interesariusze”

### 3.1. Wymagania biznesowe

| Interesariusze | Technika | Uzasadnienie i sposób użycia |
|---|---|---|
| Sponsor, członkowie Zarządu, CFO | **Wywiady** (indywidualne, częściowo ustrukturyzowane) | Kadra zarządcza ma mało czasu i nie wypowie się swobodnie na dużym forum. W 45 minut ustalam cele, mierniki sukcesu, budżet i ograniczenia. |
| Właściciele biznesowi, kierownik programu | **Warsztaty** wizji i celów + **burza mózgów** | Wspólne uzgodnienie celów i ich priorytetów (np. metodą MoSCoW) między pionami, które konkurują o zakres. Wynik: drzewo celów i KPI. |
| Właściciele biznesowi, CFO | **Benchmarking i analiza rynku** | Porównanie z bankami, które już wymieniły core: czas wdrożenia, koszty, efekty. Urealnia oczekiwania i business case. |
| Regulatorzy, compliance | **Analiza dokumentów** | Strategia banku, rekomendacje KNF i wyniki inspekcji, raporty audytu, DORA. Z nich wynikają ograniczenia nadrzędne wobec celów. |

### 3.2. Wymagania dotyczące rozwiązania – funkcjonalne

| Interesariusze | Technika | Uzasadnienie i sposób użycia |
|---|---|---|
| Użytkownicy końcowi (oddziały, back-office, call center) | **Obserwacje** (job shadowing, aktywne i pasywne) | Użytkownicy nie opisują obejść, do których przywykli: Excel obok systemu, ręczne korekty. Obserwacja ujawnia rzeczywisty proces i wymagania ukryte. 2–3 dni w wybranych oddziałach i w back-office. |
| Użytkownicy końcowi, eksperci dziedzinowi | **Analiza procesów** (BPMN AS-IS / TO-BE) | Wymiana core to okazja do uproszczenia procesów, a nie przepisania starych na nowy system. Wymagania funkcjonalne wyprowadzam z modelu TO-BE. |
| Eksperci dziedzinowi (produkty, księgowość, ryzyko, AML) | **Analiza reguł biznesowych** + **analiza dokumentów** | Reguły oprocentowania, prowizji, księgowań i limitów są ukryte w kodzie i regulaminach. Analiza tabel opłat, regulaminów, planu kont i specyfikacji starego systemu (inżynieria wsteczna). |
| Eksperci dziedzinowi, użytkownicy, dostawca | **Warsztaty** (JAD) z analizą luk (fit-gap) | Przegląd standardu nowego systemu proces po procesie. Każda luka to decyzja: zmiana procesu albo kastomizacja. Dostawca obecny na sali. |
| Użytkownicy końcowi | **Prototypowanie** (makiety ekranów, prototyp klikalny) | Szybka weryfikacja ergonomii ekranów obsługi klienta i widoku 360°, zanim dostawca zacznie konfigurację. |
| Użytkownicy końcowi (call center, windykacja) | **Odgrywanie ról** | Scenariusze rozmów z klientem, np. reklamacja albo zastrzeżenie karty, pokazują dane i funkcje potrzebne w danym momencie. |
| Klienci banku | **Ankiety i kwestionariusze** + **grupy fokusowe** | Ankieta na dużej próbie klientów pokazuje problemy (np. czas księgowania przelewu, dostępność w nocy). Grupy fokusowe (6–8 osób z segmentów detal, firmy i senior) pozwalają je pogłębić. |
| Testerzy | **Analiza dokumentów** + udział w warsztatach | Przegląd testowalności wymagań i kryteriów akceptacji (Given/When/Then) już na etapie pozyskiwania. |

### 3.3. Wymagania dotyczące rozwiązania – niefunkcjonalne

| Interesariusze | Technika | Uzasadnienie i sposób użycia |
|---|---|---|
| CISO, Bezpieczeństwo, audyt, compliance | **Wywiady** eksperckie + **analiza dokumentów** | Polityki bezpieczeństwa, DORA, RODO, wytyczne KNF i wyniki audytów IT przekładam na mierzalne wymagania: szyfrowanie, uprawnienia, ślad audytowy, retencja. |
| IT utrzymanie i architektura | **Warsztaty** techniczne + **benchmarking** | Ustalam docelowe parametry: dostępność, RTO/RPO, czas przetwarzania dziennego, obciążenie w szczycie. Punktem odniesienia są metryki starego systemu i standardy rynkowe. |
| IT, dostawca, partnerzy integracyjni | **Analiza interfejsów** | Inwentaryzacja ok. 80 integracji: KIR, BIK, BLIK, karty, SWIFT, bankowość internetowa, hurtownia danych, AML. Ustalam formaty, protokoły, wolumeny i wymagania czasowe. |
| Dostawca, IT, testerzy | **Prototypowanie** (proof of concept, testy wydajności) | Wymagania wydajnościowe sprawdzam na środowisku PoC z wolumenem produkcyjnym, zanim zostaną zapisane w umowie z dostawcą jako SLA. |
| Regulatorzy zewnętrzni | **Analiza dokumentów** | Rekomendacje KNF, komunikat chmurowy, wymogi BFG (plik SCV) i raportowanie nadzorcze. Z nich wynikają wymagania obowiązkowe, które nie podlegają negocjacji. |

### 3.4. Wymagania przejściowe

| Interesariusze | Technika | Uzasadnienie i sposób użycia |
|---|---|---|
| Eksperci od wdrożenia (migracja), IT, dostawca | **Analiza dokumentów** (model danych, słowniki) + **analiza interfejsów** | Mapowanie danych ze starego systemu na nowy i profilowanie jakości danych, np. duplikaty klientów i niepełne adresy. Z tego wynikają reguły czyszczenia i uzgodnień sald. |
| Kierownik programu, eksperci od wdrożenia, IT, dostawca | **Warsztaty** planowania przełączenia + **burza mózgów** (pre-mortem ryzyk) | Plan migracji (etapy, okno weekendowe, praca równoległa, kryteria go/no-go, rollback). Pre-mortem zakłada, że wdrożenie się nie udało, i pyta dlaczego. To ujawnia brakujące wymagania przejściowe. |
| Testerzy, eksperci od wdrożenia, użytkownicy | **Odgrywanie ról** (próba generalna przełączenia) | Symulacja weekendu migracyjnego z rolami i harmonogramem godzinowym pokazuje luki w procedurach, zanim pojawią się na produkcji. |
| Użytkownicy końcowi, HR | **Ankiety i kwestionariusze** | Ocena gotowości do zmiany i potrzeb szkoleniowych ok. 3 tys. pracowników. Na tej podstawie powstają ścieżki szkoleń według ról. |
| Klienci banku, marketing i PR | **Grupy fokusowe** | Test komunikatów o przerwie serwisowej i zmianach, np. nowy numer rachunku albo nowe zestawienia. Sprawdzam, czy są zrozumiałe i nie budzą niepokoju. |
| Regulatorzy | **Analiza dokumentów** + konsultacje | Wymogi notyfikacji KNF i harmonogram raportowania w okresie przejściowym. |

## 4. Plan i kolejność działań

1. **Przygotowanie (tydzień 1–2).** Rejestr interesariuszy, analiza dokumentów i benchmarking. Dzięki temu na sesje z ludźmi idę z wiedzą, a nie z pustą kartką.
2. **Wymagania biznesowe (tydzień 2–4).** Wywiady z Zarządem i warsztat celów. Wynik to zatwierdzone cele i KPI, czyli podstawa do priorytetyzacji pozostałych wymagań.
3. **Wymagania funkcjonalne i niefunkcjonalne (tydzień 4–12).** Obserwacje, analiza procesów i reguł, warsztaty fit-gap z dostawcą, analiza interfejsów, PoC. Prowadzę je równolegle w strumieniach: detal, firmy, płatności, finanse i ryzyko, IT.
4. **Wymagania przejściowe (od tygodnia 8, ciągle).** Profilowanie danych, plan przełączenia, ankiety szkoleniowe, testy komunikacji.
5. **Potwierdzenie i komunikacja (po każdej sesji).** Notatka w ciągu 48 h do akceptacji interesariuszy. Wymagania zapisuję w repozytorium (np. Jira lub Confluence) z macierzą śledzenia: cel biznesowy → wymaganie → przypadek testowy. Priorytety zatwierdza komitet sterujący.

**Ryzyka pozyskiwania i jak je ograniczam:**

- **„Chcemy tak jak w starym systemie”.** Zaczynam od modelu procesu TO-BE i standardu dostawcy, a nie od ekranów starego systemu.
- **Ukryta wiedza nielicznych ekspertów.** Inżynieria wsteczna kodu i reguł, nagrane sesje oraz dokumentacja na bieżąco.
- **Konflikt priorytetów między pionami.** Decyzje odnoszone do celów biznesowych, a rozstrzyganie sporów należy do sponsora.
- **Przeciążenie użytkowników.** Sesje krótkie i zaplanowane z wyprzedzeniem, a w oddziałach działają „ambasadorzy zmiany”.
