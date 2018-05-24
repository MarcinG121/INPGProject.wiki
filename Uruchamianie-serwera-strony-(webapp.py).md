1. Należy zainstalować zależności poleceniem python setup.py install będąc w katalogu głównym INPGProject.
   Można to zrobić również np. z poziomu IDE: wymagane paczki to Flask, Jinja2 i networkx
2. Będąc w terminalu w katalogu INPGProject/INPGProject wpisujemy kolejno polecenia:
  - set FLASK_APP=webapp.py
  - python -m flask run
Strona jest dostępna pod adresem http://127.0.0.1:5000/. 


Żeby wyznaczyć ścieżkę należy wejść pod adres http://127.0.0.1:5000/route/?n1=IDPIERWSZEGOWEZLA&n2=IDDRUGIEGOWEZLA

np. http://127.0.0.1:5000/route/?n1=2480489000&n2=262201255


Oczywiście wszystko jest w fazie tworzenia ;)