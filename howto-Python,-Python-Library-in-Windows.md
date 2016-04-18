# Guida d'installazione di Python e delle librerie OpenNI2, Numpy, OpenCV e PrimeSense su piattaforma Windows

In questa guida si vogliono illustrare i passi necessari all'installazione di Python e delle librerie necessarie al corretto utilizzo del sensore RGB-D Xtion PRO LIVE Asus in ambiente Windows.

### Install Python
La prima cosa da fare è installare Python dalla sezione download del [sito di Python]. Si consgilia di installare la versione 2.7.a, dove a indica il numero relativo all'ultima release disponibile.

### Install OpenNI2
Si procede quindi all'installazione delle librerie OpenNI2, che offrono la possibilità di gestire file .oni, oltre ad altre numerose funzionalità. Scaricare la versione delle suddette librerie compatibile con il proprio sistema operativo Windows dal [sito] e installarle. La versione per Windows include i drivers per tale sistema operativo.

### Install Numpy, OpenCV e Primesense
Prima di installare le librerie Numpy, OpenCV e PrimeSense è necessario assicurarsi di avere all'interno della directory Scripts di Python (C:\Python27\Scripts, ma il percorso può cambiare a seconda del path scelto in fase di installazione del programma) i file .exe di:
  - pip
  - pip2
  - pip2.7
 
Tali file dovrebbero essere automaticamente installati con l'installazione di Python, ma in caso contrario vanno installati.

A questo punto è possibile scaricare la versione delle librerie Numpy e OpenCV per ambiente Windows compatibile col proprio sistema da [questo sito]. I file così scaricati, che avranno un nome simile a "numpy-1.10.4+mkl-cp27-none-win32.whl" e "opencv_python-2.4.12-cp27-none-win32.whl", devono essere copiati nella directory Scripts di Python (C:\Python27\Scripts).

Aprire il Prompt dei comandi e tramite l'istruzione cd accedere nella directory Scripts di Python:
```sh
cd C:\Python27\Scripts
```
Digitare ora:
```sh
pip2.7.exe install "numpy-1.10.4+mkl-cp27-none-win32.whl"
```
per installare la libreria Numpy e, una volta completata l'installazione digitare:
```sh
pip2.7.exe install "opencv_python-2.4.12-cp27-none-win32.whl"
```
per installare la libreria OpenCV.

Ovviamente è necessario digitare il corretto nome dei file scaricati se questi diferiscomo per versione e sistema operativi da quelli sopra indicati.

Per installare la libreria Primesense è sufficiente scaricare il pacchetto Python Primesense dalla [pagina], copiarlo nella directory Scripts di Python (cd C:\Python27\Scripts) e, quindi, digitare sul Prompt dei comandi la riga:
```sh
pip install primesense
```
Ovviamente anche per installare quest'ultima libreria è necessario essere all'interno della directory Scripts di Python, pertanto se non si segue questo ordine di installazione fare attenzione a digitare prima di quest'ultima istruzione il comando:
```sh
cd C:\Python27\Scripts
```

### Installare PyCharm e verificare la corretta installazione delle librerie
Scaricare come interpreter di Python la versione gratuita Community di PyCharm per Windows dalla [pagina di download del sito di PyCharm] e installarla.

Una volta aperto l'interpreter cliccare su "File" e quindi su "New Project" per creare una nuova directory all'interno della quale si può copiare il file PiNiViewer.py o il file PyNiRecorder.py per verificare il corretto funzionamento  delle librerie appena scaricate.

Per eseguire il file .py è però necessario copiare all'interno della directory appena creata, oltre al file stesso, la cartella della libreria OpenNI2 e il file "OpenNI2.dll", che si trovano nella directory Bin seguendo il percorso C:\Program Files (x86)\OpenNI2\Samples\Bin (il path può cambiare a seconda del percorso di installazione della libreria), e il file "OpenNI2.lib", che si trova all'interno della directory Lib (C:\Program Files (x86)\OpenNI2\Lib).

Per avviare il file .py è possibile lanciarlo dall'interfaccia di PyCharm cliccando sul tasto della Toolbox bar "Run" e quindi "Run 'test'" oppure lanciando il comando dal terminale di PyCharm, che si apre cliccando su "View", "Tool Windows" e "Terminal".

Il file PyNiViewer.py permette di visualizzare un file .oni (depth e color), precedentemente registrato, digitando da terminale il seguente comando (ci si può aiutare col tab per completare il comando):
```sh
python PyNiViewer.py -v nome_file.oni
```

Il file PyNiRecorder.py permette di registrare un file .oni utilizzando una camera RGB-D come device connesso al PC digitando il seguente comando da terminale:
```sh
python PyNiRecorder.py
```

Infine il file SoundRecorder.py permette di registrare un file audio sempre utilizzando come device connesso al PC la camera RGB-D (si utilizza il microfono della camera), digitando il seguente comando da terminale:
```sh
python SoundRecorder.py
```

Per il funzionamento dell'ultimo programma è necessario installare il programma "pyaudio" digitando da terminale il comando per Windows fruibile da [questa pagina] per le varie versioni di sistemi operativi:
```sh
python -m pip install pyaudio
```
In questo modo si installa l'ultima versione del programma pyaudio. Versioni precedenti del programma sono [archiviate qui].

Per scrivere un nuovo programma .py all'interno di una directory con PyCharm è sufficiente cliccare sul nome della directory col tasto destro, cliccare su "New" e quindi su "Python File".

In alternativa, i file .py per la verifica della corretta installazione delle librerie possono essere lanciati anche dal Prompt dei comandi di Windows.
In questo caso si accede alla directory dove risiedono i file .py (e il video .oni nel caso del programma PiNiViewer.py) con il comando cd dal Prompt dei comandi e si digitano gli stessi comandi precedentemente scritti per il terminale di PyCharm.

### Settaggio delle variabili d'ambiente
Affinchè il Prompt dei comandi o il terminale di PyCharm riconoscano il comando "python" è necessario riconfigurare Windows modificando le variabili d'ambiente seguendo i passaggi successivi:
  - Accedere al percorso Pannello di controllo->Sistema->Impostazioni di sistema avanzate;
  - Cliccare il tasto "Variabili d'ambiente"
  - Selezionare dalla finestra "Variabili di Sistema" la variabile "Path" e premere il tasto "Modifica";
  - Nella nuova schermata aggiungere al path già presente il percorso della directory di Python appena installata preceduto da punto e virgola (nel nostro caso ;C:\Python27) e quindi premere "OK" su tutte le finestre.


   [sito di Python]: <http://www.python.it/>
   [sito]: <http://structure.io/openni>
   [questo sito]: <http://www.lfd.uci.edu/~gohlke/pythonlibs/>
   [pagina]: <http://pypi.python.org/pypi/primesense>
   [pagina di download del sito di PyCharm]: <https://www.jetbrains.com/pycharm/download/#section=windows>
   [questa pagina]: <https://people.csail.mit.edu/hubert/pyaudio/>
   [archiviate qui]: <https://people.csail.mit.edu/hubert/pyaudio/packages/>
   