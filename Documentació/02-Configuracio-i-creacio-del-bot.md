# 2. Configuració i creació del bot `endreca`

**Data de creació:** 2026-12-21  
**Fitxer:** `endreca` — executable, Python 3, sense dependències externes  
**Ubicació:** dins de la carpeta que s'ha d'endreçar

---

## 1. Objectiu

Endreçar automàticament els fitxers de la carpeta on resideix l'script:

- Classificar per categoria i subcategoria.
- Organitzar dins de cada categoria per **any** i després per **mes** numèric.
- Crear una còpia de seguretat prèvia.
- Generar un informe final.
- **No llegir mai el contingut** dels fitxers: només metadades.

---

## 2. Decisions tancades durant el disseny

| # | Decisió | Valor adoptat |
|---|---|---|
| 1 | Camp de data | `birth time` si el sistema el dona; si no, `mtime` |
| 2 | Còpia de seguretat | Dins de l'origen: `Còpia de seguretat/<timestamp>/` |
| 3 | Abast de la còpia | Estat original complet dels fitxers a processar, **abans** de moure |
| 4 | Acció sobre els fitxers | **Moure** (no copiar) al destí endreçat |
| 5 | Rol d'Ollama | Classificar extensions desconegudes i redactar l'informe |
| 6 | Format de mes | Numèric: `AAAA/MM/` (p. ex. `2026/05/`) |
| 7 | Fitxers desconeguts | Consultar Ollama primer; si no classifica, `Altres/` |
| 8 | Executable | `endreca`, dins la carpeta, amb detecció automàtica de l'origen |
| 9 | Pla inicial | Sempre generat i mostrat; `--dry-run` no aplica canvis |
| 10 | Model predefinit | `qwen2.5:7b`, sobreescrivible amb `--model` |
| 11 | Ollama no disponible | *Fallback* a `Altres/` amb avís a l'informe |
| 12 | Model no instal·lat | Aturar abans de copiar ni moure res |
| 13 | Ús d'Ollama | Híbrid: **no** per a extensions conegudes (seria més lent i menys predible) |
| 14 | Exclusions | El propi script, `Còpia de seguretat/`, `Informe final/`, `Documentació/` i metadades de Git (`.git/`, `.gitignore`, `.gitattributes`, `.gitmodules`) |

---

## 3. Estructura de destí

```text
Categoria/[Subcategoria]/AAAA/MM/nom_original.ext
```

Exemple:

```text
Documents/Text/2026/05/acta.pdf
Documents/Presentacions/2025/11/xarxa.pptx
Documents/Fulls de càlcul/2026/01/pressupost.xlsx
Imatges/2026/05/foto.jpg
Música/2024/08/canço.mp3
Altres/2026/05/fitxer.xyz
```

---

## 4. Mapa d'extensions configurat

### Documents → Text

`.txt`, `.text`, `.md`, `.markdown`, `.odt`, `.doc`, `.docx`, `.rtf`, `.tex`, `.pdf`, `.epub`, `.pages`

### Documents → Presentacions

`.ppt`, `.pptx`, `.odp`, `.key`

### Documents → Fulls de càlcul

`.xls`, `.xlsx`, `.ods`, `.csv`, `.tsv`, `.numbers`

### Imatges (sense subcategoria)

`.jpg`, `.jpeg`, `.png`, `.gif`, `.bmp`, `.tif`, `.tiff`, `.webp`, `.svg`, `.ico`, `.heic`, `.heif`, `.raw`, `.cr2`, `.nef`

### Música (sense subcategoria)

`.mp3`, `.wav`, `.flac`, `.aac`, `.ogg`, `.oga`, `.m4a`, `.wma`, `.aiff`, `.aif`, `.opus`, `.mid`, `.midi`

### Altres

Qualsevol altra extensió, o cap extensió, **després** de la consulta a Ollama. Si Ollama no respon o no ho té clar, també acaba aquí.

> No hi ha categoria de vídeos perquè no es va demanar: `.mp4`, `.mkv`, etc. acaben a `Altres/` via Ollama/fallback.

---

## 5. Flux d'execució

1. **`main()`** resol l'origen: per defecte, la carpeta on està `endreca`.
2. Comprova Ollama amb `GET /api/tags` (timeout 3 s):
   - si no respon → mode degradat;
   - si respon però falta el model → atura amb la llista de models disponibles.
3. **`collect_files()`** enumera fitxers regulars de manera recursiva, podant:
   - `Còpia de seguretat/`, `Informe final/`, `Documentació/`;
   - les carpetes generades de primer nivell (`Documents/`, `Imatges/`, `Música/`, `Altres/`);
   - enllaços simbòlics i el propi script.
4. **`build_plan()`** decideix destí per a cada fitxer:
   - extensió coneguda → `EXT_MAP`;
   - extensió desconeguda → una sola crida a Ollama amb les metadades de tots els desconeguts;
   - resposta no vàlida o model absent → `Altres/`.
5. S'assigna `AAAA/MM` amb la data de creació o, si no n'hi ha, `mtime`.
6. Si el destí existeix, s'afegeix ` (1)`, ` (2)`, etc. No es sobreescriu res.
7. Es mostra el pla. Amb `--dry-run` s'acaba aquí.
8. **`make_backup()`** crea `Còpia de seguretat/<timestamp>/`, recrea l'estructura original i copia els fitxers amb `copy2` (metadades preservades). També escriu `copia.csv`.
9. **`apply_moves()`** mou cada fitxer amb `shutil.move`.
10. **`write_report()`** escriu l'informe i el CSV de moviments; demana a Ollama un comentari breu si està disponible.

---

## 6. Metadades utilitzades (i les que no s'usen)

S'usen:

- `Path.name` — nom del fitxer.
- `Path.suffix` — extensió (en minúscules).
- `stat().st_size` — mida.
- `stat().st_birthtime` — data de creació, si el sistema la proporciona.
- `stat().st_mtime` — respatller (*fallback*) si no hi ha `st_birthtime`.
- Ruta relativa dins la carpeta (context per a Ollama).

No s'usen:

- `st_ctime` (no és la data de creació a Linux).
- El contingut dels fitxers, en cap cas.

---

## 7. Configuració dins del codi

Els números de línia són els de la versió creada el 2026-12-21; poden canviar si edites el fitxer.

| Línia | Element | Funció |
|---:|---|---|
| 28 | `SCRIPT_PATH` | Ruta resolta del propi bot (per auto-excloure'l) |
| 29 | `DEFAULT_SOURCE` | Carpeta origen per defecte = carpeta del bot |
| 31 | `BACKUP_DIR_NAME` | `Còpia de seguretat` |
| 32 | `REPORT_DIR_NAME` | `Informe final` |
| 33 | `DOC_DIR_NAME` | `Documentació` (exclosa) |
| 34 | `GENERATED_TOP_DIRS` | Carpetes generades que no es reprocessen |
| 35 | `SKIP_DIR_NAMES` | Inclou a més `.git/` entre les carpetes excloses |
| 36 | `SKIP_FILE_NAMES` | `.gitignore`, `.gitattributes`, `.gitmodules` exclosos |
| 38 | `DEFAULT_MODEL` | `qwen2.5:7b` |
| 39 | `DEFAULT_OLLAMA_URL` | `http://127.0.0.1:11434` o `$OLLAMA_HOST` |
| 40 | `TAG_TIMEOUT` | 3 s per comprovar Ollama |
| 41 | `GEN_TIMEOUT` | 120 s per a les respostes del model |
| 43 | `EXT_MAP` | Mapa extensió → (categoria, subcategoria) |
| 101 | `ALLOWED` | Categories i subcategories acceptades per Ollama |
| 203 | `should_skip_dir()` | Exclusions de carpetes del recorregut |
| 222 | `collect_files()` | Enumeració; també exclou fitxers de metadades de Git |
| 335 | `build_plan()` | Generació del pla |
| 416 | `make_backup()` | Còpia de seguretat amb timestamp |
| 434 | `apply_moves()` | Moviments reals |
| 455 | `write_report()` | Informe + CSV |
| 551 | `main()` | CLI i orquestració |

---

## 8. Paràmetres de línia d'ordres

| Paràmetre | Descripció |
|---|---|
| `-h`, `--help` | Mostra l'ajuda i surt. |
| `--source DIR` | Sobreescriu la carpeta origen (per defecte, la de l'script). |
| `--model NAME` | Model d'Ollama a fer servir. |
| `--ollama-url URL` | URL base d'Ollama. |
| `--dry-run` | Mostra el pla sense copiar ni moure res. |

---

## 9. Fitxers generats

### Dins de `Còpia de seguretat/<timestamp>/`

- Estructura original recreada.
- Fitxers copiats amb metadades preservades.
- `copia.csv`: `origen,copia`.

### Dins de `Informe final/`

- `informe_<timestamp>.md`: data, origen, còpia, model, estat d'Ollama, resum, errors, fitxers en dubte i comentari del model (si ha respost).
- `moviments_<timestamp>.csv`: `origen,desti,categoria,subcategoria,criteri,data_any_mes,font_data,motiu,estat`.

---

## 10. Creació tècnica i verificacions

- Un sol fitxer Python amb `#!/usr/bin/env python3`.
- Només biblioteca estàndard: `argparse`, `csv`, `json`, `os`, `shutil`, `sys`, `urllib.request`, `dataclasses`, `datetime`, `pathlib`, `typing`.
- Comunicació amb Ollama via HTTP (`/api/tags` i `/api/generate`), sense paquet `requests`.
- Permís aplicat: `chmod +x endreca` → `-rwxrwxr-x`.
- Verificacions realitzades: compilació sintàctica, `./endreca --help` i permís d'execució.
- **No s'ha executat el bot** per no endreçar la carpeta de treball durant la seva creació.

---

## 11. Limitacions conegudes

- Els enllaços simbòlics s'ignoren.
- Si dos fitxers tenen el mateix nom de destí, s'afegeix un sufix; no es sobreescriu.
- No hi ha desfer automàtic: es fa servir la còpia i el CSV per revertir manualment.
- Les carpetes generades de primer nivell no es tornen a processar en execucions posteriors.
- Els fitxers en ús poden fallar en moure's; l'error queda a l'informe i la còpia ja existeix.
- No s'usa hash per comparar fitxers perquè això implicaria llegir contingut.

---

## 12. Possibles millores futures

- `--watch`: vigilància contínua amb `inotify`/systemd.
- `--require-ollama`: aturar si el servei no està actiu (inverteix el *fallback* actual).
- Configuració externa en YAML/JSON per al mapa d'extensions.
- `--undo`: desfer moviments llegint `moviments_*.csv`.
- Categoria addicional per a vídeos, si es vol.
