**Spis treści**\
Narzędzia offline do tworzenia dokumentacji:
1. `JavaDoc` dla języka `Java` tworzy witrynę dokumentacji
2. `PyDoc` dla języka `Python` tworzy dokument HTML lub Python'owski plik pomocy terminalowej
3. `Sphinx` dla języka `Python` tworzy witrynę dokumentacji
4. `phpDocumentator` dla języka `PHP` tworzy witrynę dokumentacji 

# Narzędzie JavaDoc
Link: [https://docs.oracle.com/javase/9/javadoc/javadoc-command.htm](https://docs.oracle.com/javase/9/javadoc/javadoc-command.htm)
## Instalacja
To narzędzie jest dostarczane wraz z `JDK` przez firmę Oracle
## Użycie
`javadoc [packages|source-files] [options][@files]`\
`javadoc MojaKlasa.java`\
`javadoc *.java`
## Wynik
![javadoc](https://github.com/Solarczyk/zse-docs-gh/assets/100097010/a9582de1-c4ae-4ce5-b49f-cada2d24c490)

# Narzędzie PyDoc
Link: [https://docs.python.org/3/library/pydoc.html](https://docs.python.org/3/library/pydoc.html)
## Instalacja
To narzędzie jest dostępne jako moduł do instalacji z managera pakietów `pip` przez twórców Python'a
```
pip install pydoc
```
```
python3 -m pip install pydoc
```
## Użycie
Gdy moduł pydoc jest zarejestrowany jako aplikacja w systemie opercyjnym:\
`pydoc -w MojaKlasa`\
`pydoc -w MojModul/MojaKlasa`\
Gdy moduł nie jest rozpoznawalny jako aplikacja dostępna w systemie:\
`python3 -m pydoc -w MojaKlasa`\
`python3 -m pydoc -w MojModul/MojaKlasa`
## Wynik
![pydoc](https://github.com/Solarczyk/zse-docs-gh/assets/100097010/7a6f78fb-546b-4972-8282-ce882b20c134)

# Narzędzie Sphinx
Link: [https://www.sphinx-doc.org/en/master/usage/quickstart.html](https://www.sphinx-doc.org/en/master/usage/quickstart.html)
## Instalacja
To narzędzie jest dostępne jako moduł do instalacji z managera pakietów `pip` przez społeczność Python'a
```
pip install sphinx
```
```
python3 -m pip install sphinx
```
## Użycie
`sphinx-quickstart`\
`sphinx-build -b [format] [sourcedir] [builddir]`\
`sphinx-build -b html katalogKlas mojaDokumentacja`\
## Wynik
![sphinx](https://github.com/Solarczyk/zse-docs-gh/assets/100097010/9b353dfe-e285-4b72-9907-a3c25cfba67d)


# Narzędzie phpDocumentator
Link: [ https://www.phpdoc.org/]( https://www.phpdoc.org/)
## Instalacja
To narzędzie jest dostępne do pobrania jako PHParchiwum `pip` przez społeczność PHP
## Użycie
`./phpDocumentator -d katalogKlas mojaDokumentacja`
## Wynik
![documentor](https://github.com/Solarczyk/zse-docs-gh/assets/100097010/a02faac6-eab5-4c61-857a-24a805584862)

# Autor
**4TP Krzysztof Solarczyk**
* E-mail: krzysztof.solarczyk@zsegw.pl
* Phone: 789-456-123
* School: ZSE, room 201, 2-floor
* Link RtD: https://zse-4tpks-rtd.readthedocs.io/pl/latest/
