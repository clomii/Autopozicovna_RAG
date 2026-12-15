# Motor Rent — lokálny RAG

Zadanie 3: vyhľadávanie a generovanie odpovedí nad 10 PDF a pôvodnou ontológiou
autopožičovne. Motor Rent je fiktívna požičovňa. Všetky ceny, pravidlá, osoby a
záznamy sú výučbové.

Projektová dokumentácia v konferenčnej šablóne IEEEtran obsahuje architektúru,
vyhodnotenie a postup obhajoby. [PDF](docs/Motor_Rent_RAG.pdf) ·
[Zdroj LaTeX](docs/Motor_Rent_RAG.tex)

## Spustenie

1. Rozbaľ celý ZIP do zapisovateľného priečinka. Nainštaluj
   [Python 3.11 alebo novší](https://www.python.org/downloads/) a
   [Ollamu](https://ollama.com/download). Odporúčaná verzia Pythonu je 3.12.
2. Spusti Ollamu. Vo Windows/macOS beží po otvorení aplikácie na pozadí; na
   Linuxe môžeš použiť službu Ollama alebo spustiť `ollama serve` v samostatnom
   termináli, ak služba ešte nebeží.
3. V termináli raz stiahni oba modely:

       ollama pull qwen3:4b-instruct-2507-q4_K_M
       ollama pull qwen3-embedding:0.6b

   Modely spolu zaberajú približne 3,1 GB. Na ich prvé stiahnutie treba internet.
4. **Windows:** dvojklik na **Spustit_Windows.bat**. **Linux/macOS:**
   v priečinku projektu spusti `bash spustit.sh`. Vytvorí sa .venv a potrebná
   knižnica na čítanie PDF sa nainštaluje z pribaleného balíka, bez PyPI.
   Aplikácia sa otvorí na **http://127.0.0.1:8000/**. Konzolu nechaj otvorenú.
5. Pri prvom spustení sa vypočítajú vektory. Po uložení indexu ich netreba
   opakovať, kým sa nezmení korpus alebo model. Na ukončenie stlač Ctrl+C.

Na odpovedanie sa používa iba lokálny model. Aplikácia posiela otázky a výňatky
na loopback adresu Ollamy. Nepotrebuje cloudový účet ani API kľúč. Ollamu možno
spustiť s OLLAMA_NO_CLOUD=1 podľa jej dokumentácie. Samotná Ollama a váhy
modelov nie sú pribalené.

## Súbory a testy

- **data/pdfs/**: 10 pôvodných fiktívnych dokumentov, každý má 2 strany.
- **data/ontology/**: neupravovaná ontológia z prvého zadania, verzia 1.4 (OWL/XML).
- **rag/**: extrakcia, obmedzené odvodenie z OWL, BM25, vektory, spojenie výsledkov
  a volanie lokálneho modelu.
- **web/** a **app.py**: webové rozhranie a lokálne HTTP API.
- **evaluation/questions.json**: 18 otázok s očakávanými zdrojmi a odpoveďami.
- **evaluation/results.json** obsahuje výsledky pôvodného behu pred opravou správania pri otázke P10.
- **docs/**: dokumentácia, obhajoba a manifest korpusu.
- **vendor/**: oficiálny balík pypdf 6.21.4 pre offline inštaláciu (licencia je vo wheel súbore).

Po prvom spustení spusti z koreňa projektu v termináli:

    # Windows:
    .venv\Scripts\python.exe evaluate.py --generate --output evaluation/moj_test.json
    # Linux/macOS:
    .venv/bin/python evaluate.py --generate --output evaluation/moj_test.json

Bez parametra --generate sa vyhodnotí iba vyhľadávanie. Možno pridať
--id K01 pre jednu otázku a --lexical pre vyhľadávanie bez embedding modelu.
Parametre `--generate --id P10` overia lehotu odoslania faktúry a informáciu
o chýbajúcej lehote doručenia.
Výsledky generovania a čas sa môžu líšiť podľa zariadenia a verzií modelov.
