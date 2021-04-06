Questa pagina spiega come installare Python, l'editor Jupyter, e Knime nella tua macchina.

## Installa Python
1. Visita la [download page di Python](https://www.python.org/downloads/release/python-386/)
2. Scarica Python 3.8.X per la tua macchina
3. Installa il package scaricato
    1. Se richiesto, seleziona 'Add Python to PATH'
    2. Se richiesto, disabilita il 'path length limit'
4. Testa la tua installazione Python
   1. Apri un terminale (Unix, Mac OS) o prompt dei comandi (Windows - cerca per cmd)
   2. Scrivi `python3 --version`. Dovresti ottenere: `Python 3.8.X`
      *. Altrimenti scrivi `python --version`. Dovresti ottenere: `Python 3.8.X`
         * _NOTA: Nel resto di questa pagina ci riferiremo sempre a `python3`. Usa `python` se è stato necessario quis_
   4. Riavvia la tua macchina


## Installa JupyterLab
1. Apri un terminale/prompt dei comandi
2. Installa jupyter scrivendo `python3 -m pip install jupyterlab`
   * [Optional] Aggiorna `pip` usando `python3 -m pip install --upgrade pip` se viene segnalato un warning
3. [Optional] È conveniente installare ipykernel e aggiungere un nuovo _kernel_ per questo corso. Questo ti aiuterà a mantenere pulita l'installazione python
   1. Apri un terminale/prompt dei comanda e naviga alla directory dove vuoi immagazzinare le configurazioni python per questo corso (__non il codice__): `cd the/directory/path`
   3. Crea un nuovo virtual environment: `python3 -m venv  env_iproda2021`
   4. Attivalo:
      -	Linux/Mac: `source env_iproda2021/bin/activate`
      -	Windows: `env_iproda2021\Scripts\activate`
   5. Installa ipykernel: `python3 -m pip install ipykernel`
   6. Installa un nuovo kernel `python3 -m ipykernel install --user --name=env_iproda2021`
   7. Deattiva il virtual environment:
      -	Linux/Mac: `deactivate`
      -	Windows: `env_iproda2021\Scripts\deactivate.bat` 

4. [Optional] Installa altri utili estensioni per jupyter-lab
   1. Installa uno spell-checker per celle Markdown
      - python3 -m pip install jupyter_contrib_nbextensions
      - jupyter contrib nbextension install --user
      - jupyter nbextension enable spellchecker/main
   2. Installa un debugger (solo per jupyter-lab 3 o superiore)
      - python3 -m pip install xeus-python notebook
  

A questo punto puoi avviare jupyter-lab in __ogni directory a scelta__, crea un nuovo notebook e seleziona il kernel

## Testa il tuo sistema
1. Aprim un terminale/prompt dei comandi
2. Lancia jupyter-lab scrivendo `jupyter-lab`
3. Dvorebbe aprirsi un browser web contente qualcosa tipo
![A screenshot of jupyter](https://github.com/EMbeDS-education/StatsAndComputing20202021/raw/main/IPDP/jupyterlab.png)
4. Clicka nel logo Python con nome env_iproda2021 (o in quello chiamato Python 3)
5. Alla destra di '[ ]:' scrivi `print('Hello, world!')`
![Hello, world!](https://github.com/EMbeDS-education/StatsAndComputing20202021/raw/main/IPDP/HelloWorldBefore.png)
6. Click nella icona di Run (il triangolo grigio sopra l'editor). Dovresti ottenere:
![Hello, world!](https://github.com/EMbeDS-education/StatsAndComputing20202021/raw/main/IPDP/HelloWorldAfter.png)