# Output Formatting (formatowanie odpowiedzi)

## Czym jest?

Output formatting to określenie **jak ma wyglądać odpowiedź modelu**, a nie tylko co ma zawierać. W promptcie można ustalić strukturę, kolejność informacji, styl prezentacji, format danych i ograniczenia, np. długość albo dozwolone wartości.

Pomaga odbiorcy szybciej znaleźć potrzebne informacje, a aplikacji — odczytać wynik i przekazać go do kolejnego etapu. Sam prompt nie zawsze gwarantuje jednak, że model zachowa format.

## Przykładowe formy

- **Zwykły tekst:** „Wyjaśnij różnicę między tokenem a embeddingiem w jednym krótkim akapicie”.
- **Lista:** „Podaj trzy zalety i trzy ograniczenia, w punktach”.
- **Sekcje z nagłówkami:** „Użyj nagłówków: Problem, Przyczyna, Rozwiązanie”.
- **Tabela:** „Porównaj rozwiązania w tabeli z kolumnami: koszt, szybkość, ograniczenia”.
- **Szablon:** „Odpowiedz w formacie: `Problem: ...`, `Rekomendacja: ...`, `Uzasadnienie: ...`”.
- **Format maszynowy:** JSON, XML, CSV lub YAML, kiedy wynik ma być dalej przetwarzany.

## Przykłady promptów

### Prosta odpowiedź dla człowieka

> Wyjaśnij, czym jest tokenizacja. Odpowiedz po polsku, maksymalnie w 4 zdaniach, a na końcu podaj jeden prosty przykład.

### Stała struktura odpowiedzi

> Przeanalizuj zgłoszenie i odpowiedz w trzech sekcjach: `Problem`, `Prawdopodobna przyczyna`, `Następny krok`. Jeśli brakuje danych, napisz to zamiast zgadywać.

### Format do dalszego przetwarzania — podejście prompt-only

> Zwróć wyłącznie JSON bez markdownu, z polami `sentiment` i `reason`. `sentiment` może przyjąć tylko wartość `positive`, `neutral` albo `negative`.
>
> Tekst: „Dostawa dotarła dzień później, ale produkt jest w porządku”.

Przykładowy wynik:

```json
{
  "sentiment": "neutral",
  "reason": "Opóźnienie dostawy jest negatywne, ale produkt spełnił oczekiwania."
}
```

W zwykłej rozmowie taki prompt często wystarcza. W aplikacji nie należy zakładać, że model zawsze zwróci poprawny JSON: może dodać komentarz, pominąć pole albo użyć wartości spoza listy.

## Czy to jest dziś używane, czy przestarzałe?

**To nadal jest używane — nie jest przestarzałe.** Nadal warto jasno powiedzieć, czy chcemy krótki akapit, listę, tabelę, określone sekcje albo format przyjazny dla odbiorcy. Nowsze modele zwykle lepiej rozumieją takie polecenia, więc nie trzeba traktować każdej odpowiedzi jak skomplikowanego „triku promptowego”.

Zmieniło się przede wszystkim podejście do **ścisłego formatu dla programów**:

1. **Prompt-only** — opisz format w języku naturalnym. Najprostsze rozwiązanie do rozmów, szkiców i zadań, w których drobne odstępstwo nie szkodzi.
2. **Przykład (few-shot)** — pokaż jedną lub kilka odpowiedzi w oczekiwanym formacie. Przydatne, gdy sama instrukcja jest niejednoznaczna albo format jest specyficzny.
3. **Structured outputs / schemat** — jeśli API i model to obsługują, przekaż schemat (np. JSON Schema), według którego odpowiedź ma być zbudowana. To lepsza opcja dla pól, typów i dozwolonych wartości niż samo „zwróć poprawny JSON”.
4. **Walidacja po stronie aplikacji** — sprawdź wynik oraz obsłuż brakujące dane, odmowę, niekompletną odpowiedź i błędy. Schemat pilnuje struktury, ale nie potwierdza, że treść jest prawdziwa lub spełnia wszystkie reguły biznesowe.
5. **Tool/function calling** — gdy model ma przekazać aplikacji argumenty do wykonania konkretnej operacji, użyj mechanizmu wywoływania narzędzi zamiast prosić go o ręczne wypisanie JSON-a. To format komunikacji z aplikacją, nie format zwykłej odpowiedzi dla użytkownika.

Warto rozróżniać **JSON mode** i **structured outputs**: tryb JSON może zapewniać poprawną składnię JSON, ale niekoniecznie zgodność z konkretnym schematem. Structured outputs, jeśli dostępne, są przeznaczone do wymuszania zgodności ze schematem. Szczegóły zależą od dostawcy, modelu i API.

## Kiedy wybrać którą opcję?

| Potrzeba | Dobre podejście |
|---|---|
| Czytelna odpowiedź dla człowieka | Zwykły tekst, nagłówki, lista lub tabela |
| Powtarzalny układ w rozmowie | Jasna instrukcja albo szablon; w razie potrzeby przykład |
| Wynik przekazywany do kodu | Structured outputs / schemat, walidacja i obsługa błędów |
| Wywołanie akcji lub narzędzia | Tool/function calling |

**Wniosek:** formatowanie odpowiedzi w promptach jest nadal podstawową, użyteczną praktyką. Przestarzałe jest raczej poleganie wyłącznie na mocnym sformułowaniu promptu, gdy aplikacja wymaga gwarantowanej struktury. Dla człowieka zwykle wystarczy dobrze opisana forma; dla kodu używaj mechanizmów strukturalnych i walidacji.

Więcej: [OpenAI — Structured Outputs](https://developers.openai.com/api/docs/guides/structured-outputs).