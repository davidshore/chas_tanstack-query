# Tanstack Query Grunder

## 🎯 Mål

Lär dig grunderna i **TanStack Query (React Query)** genom att hämta och visa data från ett publikt API. Öva på att använda `useQuery` för server-state, samt hantera laddnings- och fel-tillstånd.

Här kan ni läsa på lite innan ni börjar: https://tanstack.com/query/v5/docs/framework/react/overview

---

## 📝 Uppgift

### 1. Skapa ett nytt React-projekt

- Använd Vite med TypeScript.
- Installera React Query (`@tanstack/react-query`) och React Query Devtools.

---

### 2. Sätt upp QueryClient

- I din `main.tsx`, wrappa `<App />` i `QueryClientProvider`.
- Lägg till React Query Devtools så du kan se vad som händer.

---

### 3. Hämta en lista med Pokémon

- Använd PokéAPI endpoint: `https://pokeapi.co/api/v2/pokemon?limit=20`.
- Skapa en funktion som hämtar datan och returnerar JSON.
- Använd `useQuery` i din komponent för att anropa funktionen.
- **Tips:** Ange en **query key** när du använder `useQuery`, t.ex. `["pokemon"]`.

---

### 4. Visa Pokémon-namnen

- När datan laddas, visa en laddningstext.
- Om något går fel, visa ett felmeddelande.
- När datan är klar, rendera en lista med Pokémon-namn.

---

### 5. Lägg till en detaljvy

- Varje Pokémon i listan ska vara klickbar.
- När man klickar, visa extra info om just den Pokémon (t.ex. höjd och vikt).
- Använd en separat query för detaljhämtningen, med en egen query key t.ex. `["pokemon", id]`.

---

## ✅ Det här ska du ha lärt dig

- Hur man wrappper appen i `QueryClientProvider`.
- Hur man hämtar data med `useQuery`.
- Hur man hanterar laddning och fel.
- Hur man inspekterar queries med React Query Devtools.
