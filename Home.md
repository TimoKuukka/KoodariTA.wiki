# Python ohjelmoijan TA
Ohjelmoijan työasemaan liittyviä dokumentteja.

Työasema on toteutettu WMWare virtuaalikoneena, jossa seuraavana asetukset:

| Asetus | Arvo |
|---|---|
Keskusmuisti(RAM) | 4 GB
Kiintolevy | 60 GB
Prosessoriytimet | 4
Käyttöjärjestelmä (OS) | Windows 10 Enterprise 64 bit 21H2

## Sovellukset

| Sovellus | Käyttötarkoitus | Latauslinkki |
|---|---|---|
Mozilla FireFox | Selain | [Mozilla](https://www.mozilla.org/fi/firefox/new/)
Google Chrome | Selain |[Chrome](https://www.google.com/chrome/?brand=YTUH&gclid=EAIaIQobChMI0-S0zeve-QIVGwCiAx1hVAaEEAAYASAAEgJgCPD_BwE&gclsrc=aw.ds)
Github desktop | Graafinen versiohallinta | [Github](https://desktop.github.com/)
Git | Versiohallinnan ydintoiminnot | [Git](https://git-scm.com/download/win)
Draw.io | ICT-kaavioiden piirtäminen | [Draw.io](https://draw-io.en.download.it/)
Visual Studio | Ohjelmistoeditori | [Visual Studio](https://code.visualstudio.com/download)
ShareX | Kuvaruutukaappausten tekeminen ja muokkaaminen | [ShareX](https://getsharex.com/)
Python 3.9.13 | Python tulkki ja kehitystyökalut | [Python](https://www.python.org/downloads/release/python-3913/)

![Työpöydän kuvakkeet](https://user-images.githubusercontent.com/101090056/186352762-ee2ab33f-b034-4f6c-bc93-250ef4e9dc15.png)

Python-sovelluksia rakennettaessa kannattaa luoda virtuaaliympäristö, jolloin sovelluksella on oma erillinen Python-tulkki ja siihen liittyvät kirjastot. Virtuaaliympäristö luodaan komennolla: `python -m venv venv`.

```python
 MAIN APPLICATION 

# Ask user name
firstName = 'Mika'
likeCats = input('Pidätkö kissoista? (k/e)')
print('Morjensta', firstName)

if likeCats == 'k':
    print('Olet kissaihminen')

def nameLength(name):
    """Calculates length of the name

    Args:
        name (str): name of the person

    Returns:
        int: length of the name 
    """
    length = len(name)
    return length

# Calculate name lenght
length = nameLength(firstName)
print(firstName, 'sanassa on', length, 'kirjainta')
```


