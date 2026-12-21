# 1. Configurar Ollama i executar el bot `endreca`

## 1. Què necessites

- Linux.
- Python 3.9 o superior (`python3 --version`).
- Ollama instal·lat i en marxa en local.
- El fitxer executable `endreca` dins de la carpeta que vols endreçar.

No cal instal·lar cap paquet Python addicional: el bot només fa servir la biblioteca estàndard (`urllib`, `csv`, `shutil`, `argparse`, `dataclasses`).

---

## 2. Instal·lar i arrencar Ollama

### Instal·lació

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

### Arrencada

A la majoria de distribucions amb systemd:

```bash
sudo systemctl enable --now ollama
systemctl status ollama
```

Si no tens el servei actiu, pots arrencar-lo en una terminal:

```bash
ollama serve
```

### Comprovació

```bash
curl http://127.0.0.1:11434/api/tags
```

També pots fer:

```bash
ollama list
```

Si respon (encara que la llista sigui buida), Ollama està actiu. El bot farà exactament aquesta comprovació a l'arrencada.

---

## 3. Instal·lar el model

El model predefinit és **`qwen2.5:7b`**:

```bash
ollama pull qwen2.5:7b
ollama list
```

Alternatives més lleugeres si tens poca RAM o CPU:

```bash
ollama pull llama3.2:3b
./endreca --model llama3.2:3b
```

> **Important:** el bot comprova el model abans de començar. Si el model no està descarregat, s'atura sense copiar ni moure res i et mostra quins models tens instal·lats. Això evita que tot acabi a `Altres/` per un simple error de nom.

Per canviar el model per defecte de manera permanent, edita la línia 38 d'`endreca`:

```python
DEFAULT_MODEL = "qwen2.5:7b"
```

---

## 4. URL d'Ollama (opcional)

Per defecte el bot usa `http://127.0.0.1:11434`. Pots canviar-la de dues maneres:

```bash
export OLLAMA_HOST=http://127.0.0.1:11434
./endreca
```

o bé amb l'argument:

```bash
./endreca --ollama-url http://127.0.0.1:11434
```

---

## 5. Executar el bot

El fitxer ja té permís d'execució. Si el copies a una altra carpeta, torna a posar-lo:

```bash
chmod +x endreca
```

Posa `endreca` dins de la carpeta que vols endreçar i des d'allà mateix:

```bash
./endreca --dry-run   # 1) mostra el pla sense tocar res (recomanat)
./endreca             # 2) execució real
```

No cal dir-li quina carpeta ha de processar: **ell fa servir la carpeta on està el fitxer**. Pots cridar-lo des d'una altra banda amb la ruta completa i continuarà actuant sobre la seva carpeta:

```bash
"/home/dinamitzacio/Documents/Programació/Endreça de carpetes/endreca" --dry-run
```

Si excepcionalment vols endreçar una altra carpeta:

```bash
./endreca --source /ruta/una/altra/carpeta --dry-run
```

---

## 6. Què passa segons l'estat d'Ollama

| Situació | Resultat |
|---|---|
| Ollama actiu i model instal·lat | Classificació normal: extensions conegudes per regla fixa, desconegudes consultades al model. |
| Ollama no respon | El bot continua. Les extensions conegudes es classifiquen igual; les desconegudes van a `Altres/` i l'informe ho indica. |
| Ollama respon, però el model no existeix | El bot s'atura **abans** de copiar ni moure res i mostra els models disponibles. |
| Ollama respon amb una resposta invàlida | El fitxer en dubte va a `Altres/` i queda registrat a l'informe. |

---

## 7. Què crearà el bot

```text
carpeta/
├── endreca                         ← el bot (auto-exclòs)
├── .gitignore                      ← exclou còpies i informes de Git
├── Documentació/                   ← aquests documents, exclosos del bot
├── Còpia de seguretat/
│   └── 20261221-143000/            ← estat original + copia.csv
├── Informe final/
│   ├── informe_20261221-143000.md
│   └── moviments_20261221-143000.csv
├── Documents/
│   ├── Text/2026/05/...
│   ├── Presentacions/2025/11/...
│   └── Fulls de càlcul/2026/01/...
├── Imatges/2026/05/...
├── Música/2026/05/...
└── Altres/2026/05/...
```

El `timestamp` (`AAAAMMDD-HHMMSS`) evita sobreescriure execucions anteriors.

---

## 8. Bones pràctiques

- Fes sempre un `--dry-run` abans de la primera execució real i revisa el pla.
- No executis el bot mentre s'estiguin escrivint fitxers a la carpeta.
- No eliminis `Còpia de seguretat/` fins que hagis revisat l'informe.
- Per desfer un moviment, obre `moviments_*.csv` i torna el fitxer des de la còpia.
- El bot **no sobreescriu**: si el destí ja existeix, afegeix ` (1)`, ` (2)`, etc.
- El bot no llegeix mai el contingut: només nom, extensió, mida i data.
