# hermes-lang-pl — polski język interfejsu Hermesa

Pełne tłumaczenie interfejsu Hermesa: powłoka CLI, komunikaty gatewaya, `hermes --tui` i panel Desktop/webapp.

## Zawartość

| Plik | Powierzchnia | Klucze |
|---|---|---|
| `locales/pl.yaml` | core (Python: `t()`, zatwierdzenia, błędy, tipy, slash-komendy) | 3576 |
| `locales/pl.tui.yaml` | TUI (`hermes --tui`) | 1445 |
| `locales/pl.desktop.yaml` | Desktop / webapp (katalog i18n panelu) | 5745 |

`hermes plugins validate` przechodzi bez błędów: wszystkie klucze trafiają w katalog angielski.

## Instalacja

```bash
hermes plugins install ~/hermes-lang-pl        # albo URL repo po publikacji
hermes config set display.language pl
hermes gateway restart                         # TUI/panel czytają paczkę przy starcie
```

Alternatywa bez pluginu: skopiuj pliki z `locales/` do `~/.hermes/locales/` (overlay profilu).

## Czego nie obejmuje

- Odpowiedzi modelu (język rozmowy ustawia się promptem, nie paczką).
- Opisy konektorów MCP i zestawów narzędzi — te idą z backendu Pythona; w tym repo uzupełnia je
  lokalna łatka `methods_tools.py` + mapy `toolsets.pl.json`/`mcp.pl.json`.
- Tablice katalogu panelu (intro czatu, podpowiedzi w polu wpisywania) — YAML ich nie udźwignie;
  dostarcza je wtyczka desktopowa `pl-intro`.

## Liczba mnoga

Klucze z liczbą mnogą używają składni `{0, plural, one{…} few{…} many{…} other{…}}`, którą rozumie
silnik z łatki `formatPositional` (panel: `apps/shared/src/i18n.ts`, TUI: `ui-tui/src/i18n/runtime.ts`)
oraz `agent/i18n.py` (`t()`). Na Hermesie bez tej łatki takie klucze pokażą surowy szablon — przy
dystrybucji poza ten komputer usuń bloki `, plural,` albo dołącz łatkę.

## Aktualizacja po `hermes update`

```bash
python3 ~/.hermes/scripts/pl-audyt.py      # czego brakuje po nowych stringach
```

Potem uzupełnij brakujące klucze (TSV → `i18n-merge-pack.py` ze skilla `hermes-ui-language-pack`),
zsynchronizuj `locales/*.yaml` do tego repo i podbij `version:` w `plugin.yaml`.

## Statystyki

Pokrycie stringów statycznych: panel 100%, TUI 100%, core 100% (jeden klucz to spacja).
