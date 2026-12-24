### Artur Piechal

Fullstack developer. Na co dzień buduję systemy B2B dla logistyki. Większość mojego kodu
jest w prywatnych repozytoriach, więc niżej opisuję, nad czym pracuję.

**Praca zawodowa** (kod prywatny)
Rozwijam kilka powiązanych aplikacji webowych i mobilnych dla firmy z branży logistycznej oraz
backend, który je obsługuje: od interfejsów dla użytkowników w terenie i w biurze, przez mapy
i dane na żywo, po API, uprawnienia i integracje z istniejącymi systemami. Systemy działają
na produkcji, więc dużo pracy idzie w zgodność wsteczną, bezpieczeństwo i stopniowe
zastępowanie starego kodu.


**eSadownik** (projekt własny, repo prywatne)
Aplikacja mobilna dla sadowników: rejestr zabiegów ochrony roślin, terminy karencji
i zbioru, magazyn środków, kwatery zakładane z numeru działki ewidencyjnej.
Pierwszym użytkownikiem jest sad mojego taty.
- Expo / React Native, offline-first: lokalna, szyfrowana baza synchronizowana przez PowerSync
- Supabase i PostgreSQL z RLS, testami pgTAP i migracjami sprawdzanymi w CI
- automatyczny import rejestru środków ochrony roślin MRiRW, dane działek z ULDK i ARiMR

**Jak pracuję**
Piszę z agentami AI na własnym narzędziu (agents-workflow, Node.js). Dla każdego repozytorium
rozmawiam z jednym agentem-koordynatorem. Koordynator dzieli pracę na fale, czyli jedną zmianę
na ekran albo funkcję, a w nich na zadania, i przydziela je modelom (Claude, Codex) dobranym
do trudności i ryzyka. Każde zadanie idzie we własnym git worktree. Broker sam uruchamia testy
i lint, wysyła poprawki, gdy coś padnie, przy zmianach UI zleca przegląd wizualny i scala
zadania w gałąź fali. Ja ustalam zakres, przeglądam diff całej fali i decyduję, co trafia do commita.

Buduję do tego aplikację desktopową (Electron): jedno okno nad kilkoma repozytoriami naraz,
które pokazuje, gdzie praca czeka na mnie i dlaczego, bez czytania logów. Do tego mam własne
skille do Claude Code i Codex: opisy MR z diffa, podział na commity, worktree, bramki CI.

**Stack:** TypeScript, React, Vite, Next.js, React Native (Expo), Node.js,
Python (FastAPI, Celery), Rust (axum), PostgreSQL, Supabase, Redis, Keycloak,
MapLibre, Docker

[LinkedIn](https://linkedin.com/in/artur-piechal-3b5a213a6)
