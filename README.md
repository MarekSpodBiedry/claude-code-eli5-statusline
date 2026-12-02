# claude-code-eli5-statusline

Moje ustawienia Claude Code na Windowsa:

- `statusline-command.sh`: pasek na dole. Pokazuje folder, gałąź gita, zajęcie
  kontekstu, limity 5h i 7 dni, godzinę wygaśnięcia cache, koszt, zmienione
  linie, tokeny i model. Ostatni napis, `MSB`, jest zielony, gdy działa Remote
  Control, i czerwony, gdy nie działa.
- `output-styles/ELI5.md`: Claude pisze prostymi słowami i krótko.
- `CLAUDE.md`: ogólne zasady pracy dla Claude.
- `settings.json`: ustawienia (najnowszy Sonnet na medium, tryb auto, pasek,
  styl ELI5).
- `skills/`: skille `commit` i `plotki`.

## Jak zainstalować

1. Pobierz repo jako ZIP (zielony przycisk `Code` > `Download ZIP`) i rozpakuj.
2. Skopiuj całą zawartość rozpakowanego folderu do
   `C:\Users\<twoja nazwa>\.claude` i zgódź się na zastąpienie plików.
3. Odpal Claude Code i napisz: "Przeczytaj ~/.claude/README.md i zrób, co
   tam jest". Claude dokończy instalację i oprowadzi Cię po wszystkim.

Aktualizacja: to samo jeszcze raz.

---

## Instrukcja dla Claude Code

Użytkownik skopiował zawartość tego repo do `~/.claude` i poprosił, żebyś
zrobił to, co tu jest. System to Windows. Użytkownik dopiero zaczyna
z Claude Code. Twoje zadanie: sprawdzić pliki, pomóc zainstalować narzędzia,
doinstalować 3 skille, a potem oprowadzić go po wszystkim i raz zapytać, czy
coś wyrzucić.

Zasady:

- Najpierw pokaż użytkownikowi krótki plan kroków poniżej, potem rób po kolei.
- Przed każdą instalacją powiedz, co instalujesz i po co.
- Imienia, nazwiska ani e-maila nie zgaduj. Pytaj.
- Gdy coś wygląda inaczej, niż opisuje ta instrukcja, zatrzymaj się, opisz,
  co widzisz, i zapytaj.

### 1. Czy pliki są na miejscu

Sprawdź, że istnieją:

- `~/.claude/CLAUDE.md`
- `~/.claude/settings.json` (i że jest poprawnym JSON-em)
- `~/.claude/statusline-command.sh`
- `~/.claude/output-styles/ELI5.md`
- `~/.claude/skills/commit/SKILL.md`
- `~/.claude/skills/plotki/SKILL.md`

Jeśli czegoś brakuje, powiedz czego i poproś o ponowne skopiowanie.

### 2. Narzędzia: Git, GitHub CLI, Python, Node.js

Sprawdź:

```
git --version
gh --version
python --version
node --version
```

Brakujące zainstaluj przez `winget`:

```
winget install --id Git.Git -e --source winget
winget install --id GitHub.cli -e --source winget
winget install --id Python.Python.3.15 -e --source winget
winget install --id OpenJS.NodeJS.LTS -e --source winget
```

Jeśli `Python.Python.3.15` nie istnieje, wybierz najnowszy z
`winget search --id Python.Python.3 --source winget`.

- Nowo zainstalowany program nie jest widoczny w trwającej sesji. Powiedz
  użytkownikowi, że trzeba zamknąć i otworzyć Claude Code i napisać to samo
  polecenie jeszcze raz. Zrobione kroki przy sprawdzeniu pominiesz.
- Jeśli `python --version` nic nie wypisuje albo otwiera Microsoft Store, to
  działa atrapa Windowsa, a nie prawdziwy Python. Użytkownik wyłącza ją
  w: Ustawienia > Aplikacje > Zaawansowane ustawienia aplikacji > Aliasy
  wykonywania aplikacji > `python.exe` i `python3.exe` na Wyłączone.

### 3. Git i GitHub

Sprawdź `gh auth status`. Jeśli użytkownik nie jest zalogowany, logowanie
robi sam, bo jest interaktywne. Poproś, żeby wpisał w Claude Code:

```
! gh auth login
```

Wybory: `GitHub.com`, `HTTPS`, `Login with a web browser`.

Potem sprawdź `git config --global user.name` i
`git config --global user.email`. Jeśli któregoś brakuje, zapytaj o wartość
i ustaw ją przez `git config --global`.

### 4. Skille z zewnątrz

```
npx skills add vercel-labs/skills --skill find-skills --agent claude-code -g -y --copy
npx skills add mattpocock/skills --skill grill-me --agent claude-code -g -y --copy
npx skills add anthropics/skills --skill skill-creator --agent claude-code -g -y --copy
```

### 5. Test paska

```
echo '{"model":{"display_name":"Opus 5.5"},"workspace":{"current_dir":"'"$PWD"'"}}' | bash ~/.claude/statusline-command.sh
```

Ma wypisać jedną kolorową linię bez błędu.

### 6. Oprowadzenie

Przeprowadź użytkownika po wszystkim, co dostał, część po części: ustawienia,
skille, pasek, styl ELI5, zasady z CLAUDE.md. Przy każdej rzeczy powiedz, co
robi i dlaczego tu jest. Użyj powodów poniżej, nie wymyślaj własnych. Pisz
krótko, prostymi słowami. Po drodze o nic nie pytaj.

**Ustawienia (`settings.json`):**

- Sonnet na medium (`model`, `effortLevel`): wystarcza do większości roboty
  i nie zjada limitów jak Opus.
- `ANTHROPIC_MODEL`: po każdym starcie wraca Sonnet, nawet gdy `/model` zapisze
  inny. Zmiana tylko na jedną sesję: w menu `/model` klawisz `s` zamiast Enter.
- Kompaktowanie przy 400 tys. tokenów (`modelSettings`): długa praca, zanim
  rozmowa zostanie streszczona, ale bez palenia limitów jak przy 1M.
- Tryb auto (`permissions.defaultMode`, `useAutoModeDuringPlan`): nie trzeba
  klikać zgody na każdą akcję, a groźne rzeczy i tak są blokowane.
- Transkrypty na zawsze (`cleanupPeriodDays`): bywają jedyną kopią
  skasowanego pliku.
- Telemetria wyłączona (`DISABLE_ERROR_REPORTING`, `DISABLE_BUG_COMMAND`,
  `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY`, `CLAUDE_CODE_SEND_FEEDBACK`,
  `DISABLE_FEEDBACK_COMMAND`): bez ankiet i bez wysyłania raportów o błędach.
- Bez podpisu Claude (`attribution`, `CLAUDE_CODE_SUPPRESS_SESSION_ATTRIBUTION`,
  `CLAUDE_CODE_ATTRIBUTION_HEADER`): commity i PR-y bez dopisku
  "Co-Authored-By: Claude".
- Lista zadań (`CLAUDE_CODE_ENABLE_TODO_TOOLS`): pokazuje, ile roboty już
  zrobione.
- Hooki funkcyjne (`CLAUDE_CODE_ENABLE_FUNCTION_HOOKS`): przydatne funkcje,
  które użytkownik będzie mógł później tworzyć sam.
- `worktree.baseRef: fresh`: worktree startuje od czystej wersji, więc nie
  miesza w plikach, nad którymi pracujesz.
- Pasek co minutę (`statusLine`, `refreshInterval`): limity i godzina cache są
  aktualne bez żadnej akcji.
- Styl ELI5 (`outputStyle`): Claude pisze krótko i prostymi słowami.
- Pytania bez limitu czasu (`askUserQuestionTimeout`): pytanie czeka, aż
  użytkownik odpowie.
- Streszczenia myślenia (`showThinkingSummaries`): widać plan Claude'a, zanim
  zacznie.
- Powiadomienia (`inputNeededNotifEnabled`, `agentPushNotifEnabled`):
  użytkownik dostaje znać, gdy Claude na niego czeka.

**Skille:**

- `commit`: `/commit` czyta zmiany i pisze opis commita w stylu repo.
  `/commit amend` poprawia ostatni, niewypchnięty commit.
- `plotki`: dwie sesje Claude wymieniają się wiedzą. Przydaje się, gdy jedna
  wie coś, czego druga nie.
- `find-skills`: Claude sam znajdzie i zainstaluje skill do nowego zadania.
- `grill-me`: wypytuje o plan, zanim ruszy robota.
- `skill-creator`: pomaga pisać własne skille.

**Pasek**, od lewej: folder, gałąź gita (`*` = niezacommitowane zmiany, `#12`
= otwarty PR), pasek zajęcia kontekstu liczony do kompaktowania, limit 5h
z godziną resetu, limit 7 dni jako "zużyte/ile powinno być o tej porze
tygodnia", godzina wygaśnięcia cache (`○` = wygasł), koszt sesji, dodane
i usunięte linie, tokeny wysłane i odebrane, model w kolorze effortu
(podkreślony = `/fast`), `MSB`: zielone, gdy działa Remote Control, czerwone,
gdy nie.

**Styl ELI5:** odpowiedzi krótkie, w trzech częściach: co zrobione, czy
działa, co dalej.

**CLAUDE.md:** przeczytaj `~/.claude/CLAUDE.md` i streść każdą zasadę jednym,
dwoma zdaniami, razem z jej powodem, który jest zapisany w pliku.

### 7. Jedno pytanie na koniec

Zapytaj raz: "Czy chcesz coś z tego wyrzucić?". Usuń tylko to, co użytkownik
nazwie: klucz z `settings.json` (potem sprawdź, że JSON jest poprawny), folder
skilla albo zasadę z CLAUDE.md. Powiedz mu, że ponowne skopiowanie repo przy
aktualizacji przywróci usunięte rzeczy.
