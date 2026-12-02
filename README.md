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
3. Wklej całe to README do Claude Code i napisz: "Dokończ instalację".

Aktualizacja: to samo jeszcze raz.

---

## Instrukcja dla Claude Code

Użytkownik skopiował zawartość tego repo do `~/.claude` i wkleił to README.
System to Windows. Użytkownik dopiero zaczyna z Claude Code. Twoje zadanie:
sprawdzić pliki, pomóc zainstalować narzędzia i doinstalować 3 skille.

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
  użytkownikowi, że trzeba zamknąć i otworzyć Claude Code i wkleić README
  jeszcze raz. Zrobione kroki przy sprawdzeniu pominiesz.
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

Co robią skille, żeby powiedzieć użytkownikowi:

- `commit`: `/commit` robi commit z opisem dopasowanym do repo.
- `plotki`: dwie sesje Claude wymieniają się wiedzą o planach użytkownika.
- `find-skills`: szuka i instaluje kolejne skille.
- `grill-me`: wypytuje o plan, zanim ruszy robota.
- `skill-creator`: pomaga pisać własne skille.

### 5. Test paska

```
echo '{"model":{"display_name":"Opus 5.5"},"workspace":{"current_dir":"'"$PWD"'"}}' | bash ~/.claude/statusline-command.sh
```

Ma wypisać jedną kolorową linię bez błędu.
