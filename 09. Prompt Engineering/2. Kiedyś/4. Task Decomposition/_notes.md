# Task Decomposition (dekompozycja zadania)

## Czym jest?

Kilka wariantów definicji — do wyboru na slajd:

1. **Krótko:** rozbicie dużego, złożonego zadania na mniejsze kroki, które model wykonuje po kolei.
2. **Technicznie:** zamiast jednego promptu „zrób wszystko” — sekwencja (lub drzewo) mniejszych promptów, gdzie wynik jednego kroku jest wejściem kolejnego (*prompt chaining*).
3. **Analogia:** jak zadanie w JIRA rozbite na subtaski — każdy subtask jest prosty, sprawdzalny i ma jasne wejście/wyjście.
4. **Dlaczego działało:** starsze modele gubiły się przy wielu wymaganiach naraz (pomijały punkty, myliły kolejność, „zapominały” o części polecenia). Mniejszy krok = mniej do ogarnięcia w jednej odpowiedzi = mniej błędów.

Odmiany:

- **Ręczna dekompozycja w jednym prompcie** — wypisanie kroków: „1. … 2. … 3. …”.
- **Prompt chaining** — kilka osobnych wywołań, wynik przekazywany dalej (np. przez człowieka albo kod).
- **Least-to-most prompting** — model najpierw sam rozbija problem na podproblemy, potem rozwiązuje je od najprostszego.
- **Plan-and-solve** — „najpierw ułóż plan, potem go wykonaj”.

Powiązane z Chain-of-thought, ale to nie to samo: CoT = model *myśli* krok po kroku w jednej odpowiedzi; dekompozycja = *zadanie* jest podzielone na osobne kroki/wywołania.

## Przykłady

### Przykład 1 — przestarzały: raport w jednym prompcie vs. w krokach

Zamiast:

> Napisz raport o rynku samochodów elektrycznych w Polsce z analizą i rekomendacjami.

dawniej:

> Krok 1: Wypisz 5 najważniejszych tematów, które powinien zawierać raport o rynku samochodów elektrycznych w Polsce.

> Krok 2: Dla tematu „infrastruktura ładowania” napisz 2 akapity.

> Krok 3: (powtórz dla każdego tematu)

> Krok 4: Na podstawie poniższych sekcji napisz podsumowanie i 3 rekomendacje.

### Przykład 2 — przestarzały: kroki wypisane w jednym prompcie

> Przeanalizuj poniższy mail od klienta.
> 1. Określ, czego dotyczy problem.
> 2. Określ sentyment.
> 3. Wypisz, jakich danych brakuje.
> 4. Na końcu zaproponuj odpowiedź.

### Przykład 3 — least-to-most (model sam dzieli)

> Zanim odpowiesz, rozbij problem na mniejsze podproblemy. Rozwiąż je po kolei, zaczynając od najprostszego, a na końcu połącz wyniki.
>
> Problem: Ile kosztuje miesięcznie ładowanie auta elektrycznego, jeśli jeżdżę 1200 km, auto zużywa 17 kWh/100 km, 70% ładuję w domu po 1,10 zł/kWh, a resztę na szybkiej ładowarce po 2,80 zł/kWh?

### Przykład 4 — wciąż aktualny: pipeline w aplikacji

Przetwarzanie 500 faktur PDF:

1. **Ekstrakcja** — z każdej faktury wyciągnij NIP, kwotę, datę (structured output).
2. **Walidacja** — kod sprawdza NIP i sumy (bez LLM).
3. **Klasyfikacja** — LLM przypisuje kategorię kosztu.
4. **Raport** — LLM pisze podsumowanie miesiąca na podstawie danych z kroków 1–3.

Każdy krok jest osobno testowalny, tańszy model tam, gdzie wystarczy, zwykły kod tam, gdzie LLM nie jest potrzebny.

### Przykład 5 — wciąż aktualny: agent kodujący

> Dodaj logowanie przez Google do aplikacji.

Agent (Copilot, Claude Code, Cursor) sam tworzy listę TODO: znajdź moduł auth → dodaj konfigurację OAuth → dodaj endpoint callback → dodaj przycisk w UI → uruchom testy. Dekompozycja dzieje się **wewnątrz agenta**, nie w prompcie użytkownika.

## Czy to jest dziś używane, czy przestarzałe?

Do wyboru — kilka sposobów ujęcia odpowiedzi:

1. **Krótko:** jako *trik w prompcie czatu* — w dużej mierze przestarzałe. Jako *zasada projektowania systemów z LLM* — bardzo aktualne, wręcz podstawa agentów.
2. **„Przeniosło się niżej”:** tak jak CoT „wypalił się” w modelu, tak dekompozycja przeniosła się do modelu (reasoning) i do narzędzi (agenci, plan mode, listy TODO).
3. **„Zmienił się autor dekompozycji”:** kiedyś dzielił **człowiek**, dziś dzieli **model/agent**, a człowiek co najwyżej zatwierdza plan.
4. **„Zmienił się powód”:** kiedyś dzieliliśmy, bo model *nie dawał rady*. Dziś dzielimy z powodów *inżynierskich*: koszt, testowalność, kontrola, równoległość, limit kontekstu.

### Dlaczego (jako trik w prompcie) jest przestarzałe?

- **Modele reasoning** (o-series, GPT-5 thinking, Claude z extended thinking, Gemini thinking) same planują i rozbijają problem przed odpowiedzią — ręczne „krok 1, krok 2” niczego nie dodaje, a czasem narzuca gorszy plan niż ten, który model ułożyłby sam.
- **Trening na danych z dekompozycją** — podobnie jak CoT, rozbijanie na kroki jest wyuczone (RL na zadaniach wieloetapowych).
- **Duże okno kontekstowe** — nie trzeba ciąć zadania tylko dlatego, że „się nie zmieści”.
- **Lepsze podążanie za instrukcjami** — model z listą 10 wymagań w jednym prompcie zwykle realizuje wszystkie; dawniej pomijał część.
- **Agenci i tryby planowania** — *plan mode*, listy TODO, subagenci, *deep research* robią dekompozycję automatycznie.
- **Ręczne dzielenie kosztuje czas człowieka** i często gubi kontekst między krokami (model w kroku 3 nie wie, po co był krok 1).

### Kiedy nadal warto dzielić?

- **Aplikacje / pipeline’y produkcyjne** — każdy krok osobno testowany, logowany, z walidacją (prompt chaining, workflow).
- **Koszt i szybkość** — prosty krok na tanim/szybkim modelu, trudny na mocnym; część kroków wykonuje zwykły kod.
- **Kontrola i human-in-the-loop** — zatwierdzenie planu przed wykonaniem (np. plan mode w agencie), zwłaszcza przy akcjach nieodwracalnych.
- **Bardzo długie zadania** — przekraczające kontekst albo trwające godziny (tysiące dokumentów, duże refaktoryzacje).
- **Równoległość** — niezależne podzadania wykonywane jednocześnie przez subagentów.
- **Security** — oddzielenie kroku czytającego niezaufane dane od kroku wykonującego akcje (ogranicza skutki prompt injection).

### Co dziś pisać zamiast „krok 1, krok 2…”?

Zamiast:

> 1. Przeczytaj plik. 2. Znajdź błędy. 3. Popraw je. 4. Uruchom testy.

dziś wystarczy:

> Napraw błędy w tym module tak, żeby testy przechodziły. Najpierw pokaż plan, zanim zaczniesz zmieniać kod.

Czyli: **cel + kryterium sukcesu + ewentualnie prośba o plan do akceptacji** — samą dekompozycję zostawiamy modelowi.

## Podsumowanie

| | Kiedyś | Dziś |
|---|---|---|
| Kto dzieli zadanie? | Człowiek w prompcie | Model (reasoning) / agent |
| Po co? | Model nie dawał rady złożonym zadaniom | Koszt, kontrola, testowalność, równoległość |
| Gdzie? | W treści promptu | W architekturze aplikacji / w agencie |
| Status | Trik promptowy — przestarzały | Zasada projektowania systemów — aktualna |

**Wniosek:** ręczne rozpisywanie kroków w zwykłym prompcie to dziś zwykle zbędny trik. Dekompozycja jako *idea* nie zniknęła — przeniosła się do modeli reasoning, agentów (plan, TODO, subagenci) i do architektury aplikacji (prompt chaining, workflow).

Więcej:
- [Anthropic — Chain complex prompts](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/chain-prompts)
- [Anthropic — Building effective agents](https://www.anthropic.com/research/building-effective-agents)
- [Least-to-Most Prompting (Zhou i in., 2022)](https://arxiv.org/abs/2205.10625)
- [Plan-and-Solve Prompting (Wang i in., 2023)](https://arxiv.org/abs/2305.04091)
