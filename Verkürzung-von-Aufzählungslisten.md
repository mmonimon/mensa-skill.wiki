# Chunking

—> **Vorschlag**: Split von Gerichtsnamen an ',' und/oder 'oder'
--> **Überlegen**: auch nach 'mit' splitten? kann viel zu unaussagekräftig werden wie bei "Italienisches Nudelgericht mit Tofu" vs. "Italienisches Nudelgericht mit Salami"...

## Allgemeine Beobachtungen:

- Chunking mit SpaCy funktioniert zwar ok, aber es gibt keine Einheitliche Form von den Phrasen, wo man allgemein entscheiden kann, dass jetzt genau die NP passt und extrahiert werden soll (z.B. bei "Fusilli Tricolore alla Saporita mit Seelachswürfel in Weißwein-Sahnesoße").
- immer ein Tradeoff zwischen Kürze und ausreichnendem Informationsgrad!
- manche Phrasen sind schon kurz genung (—> «Schweinegeschnetzeltes mit Pasta»)
- bei manchen Phrasen sind trotz der Länge "relevante" Informationen drin (—> «Lammhacksteak mit Joghurtdip und buntem Nudelreis» - wo musste man denn hier abschneiden? wichtiger Jogurtdip oder Nudelreis?)
- bei 3erlei Nudeln besser split nach ‘oder’, weil sonst die drei Gerichte völlig gleich sind
- Kategorie ist wichtig! (Mensas in Berlin unterscheiden z.B. Vorspeisen und Beilagen etc.)

## Beispiele:
**Potsdam - Golm**  
1. 
* Gemüseeintopf mit Tofu
* Rindergeschnetzeltes mit Pasta und Salate
* Rinderbraten mit Pasta und Salate
* Tofu in Sesam-Tempura auf Tomaten-Gemüsesugo
* Pulled Turkey im Oliven-Ciabatta
* Pulled Soja im Oliven-Ciabatta
* 3erlei Nudeln --> 3erlei Nudeln, dazu Austernpilzsauce
* 3erlei Nudeln --> 3erlei Nudeln, dazu veganes Gemüse
* 3erlei Nudeln --> 3erlei Nudeln, dazu Hähnchenpfanne mit Oliven und Tomaten
2. 
* Italienisches Nudelgericht mit Tofu
* Italienisches Nudelgericht mit Salami
* Gebratene Sojastreifen in Honig-Senf-Sauce mit Mischgemüse und Reis
* Hähnchengeschnetzeltes mit Mischgemüse und Nudelreis
* Lammhacksteak mit Joghurtdip und buntem Nudelreis
* Älpler Maggerone mit Appenzeller Käse überbacken
* Schweinegeschnetzeltes mit Pasta
* 3erlei Nudeln
* 3erlei Nudeln
* 3erlei Nudeln

**Magdeburg:**
* Crunchy Chicken-Burger mit Kartoffelspalten und Sour Cream
* Geflügel-Frühlingsrolle mit süß-saurer Soße
* 2 gekochte Eier in Senfsoße mit Kartoffelpüree
* Pastabuffet: Fusilli Tricolore alla Saporita mit Seelachswürfel in Weißwein-Sahnesoße

**Berlin:**  
1.
* Italienischer Pastasalat mit getrockneten Tomaten
* Doppelte Salatschale
* Große Salatschale
* Kleine Salatschale
* Allgäuer Käsecremesuppe
* Gemüsebrühe mit Wildreis
* Würzige Sojastreifen mit Schluppen
* Badische Schupfnudeln mit Spinatrahm und Tomatenwürfeln
* Italienische Spaghetti mit Tomaten-Basilikum-Ragout
* Buchweizenpfanne mit geräuchertem Tofu und frischem Gemüse
* Ein Matjes - Doppelfilet Hausfrauen Art mit Äpfeln und Zwiebeln
* Schweinegulasch nach ungarischer Art
* Ein Germknödel mit Kirschfüllung
* Prinzessbohnen mit Zwiebelwürfeln
* Gartengemüse
* Brokkoli
* Kartoffeln
* Muschelnudeln
* Erdnussreis
* Hausfrauen Sauce mit Äpfeln und Zwiebeln
* Obstschälchen
* Haselnussjoghurt
* Quark mit Schwarzen Johannisbeeren
* Schokoladenpudding
2.
* Antipasti
* Italienischer Pastasalat mit getrockneten Tomaten
* Doppelte Salatschale
* Große Salatschale
* Kleine Salatschale
* Allgäuer Käsecremesuppe
* Gemüsebrühe mit Wildreis
* Badische Schupfnudeln mit Spinatrahm und Tomatenwürfeln
* Pulled Pork Burger mit Barbecuesauce
* Italienische Spaghetti mit Tomaten-Basilikum-Ragout
* Buchweizenpfanne mit geräuchertem Tofu und frischem Gemüse
* Ein Matjes - Doppelfilet Hausfrauen Art mit Äpfeln und Zwiebeln
* Schweinegulasch nach ungarischer Art
* Buntes Gemüsefrikassee mit Geflügel und Reis
* Gartengemüse
* Bratkartoffeln
* Brokkoli
* Kartoffeln
* Muschelnudeln
* Erdnussreis
* Quark mit Schwarzen Johannisbeeren
* Haselnussjoghurt
* Schokoladenpudding

## Code

```python
import de_core_news_sm
import requests

def http_get(url):
    response = requests.get(url)
    if response.status_code < 200 or response.status_code >= 300:
        response.raise_for_status()
    return response.json()

api_url_base = 'https://openmensa.org/api/v2/canteens'
r = requests.get(api_url_base)

mensas = [m for m in r.json() if m['city'] == 'Potsdam']
# mensas = [m for m in r.json() if m['city'] == 'Magdeburg']
# mensas = [m for m in r.json() if m['city'] == 'Berlin']

name2id = dict([(e['name'], e['id']) for e in mensas])
id2name = dict([(e['id'], e['name']) for e in mensas])

day = '2019-07-03'
this_query = api_url_base + '/' + str(name2id['Mensa Golm']) + '/days/' + day + '/meals'
# this_query = api_url_base + '/' + str(name2id['Magdeburg Herrenkurg']) + '/days/' + day + '/meals'
# this_query = api_url_base + '/' + str(name2id['Mensa TU Hardenbergstraße']) + '/days/' + day + '/meals'
# this_query = api_url_base + '/' + str(name2id['Mensa FU II Otto-von-Simson-Straße']) + '/days/' + day + '/meals'

r = requests.get(this_query)

all_dishes = http_get(this_query)

nlp = de_core_news_sm.load()

dishes = [j['name'] for j in all_dishes]
categories = [j['category'] for j in all_dishes]
print(categories)

for phrase in dishes:
    phrase = nlp(phrase)
    for token in phrase:
        print([token.text, token.dep_, token.head.text, token.head.pos_])

    print('\n')

for phrase in dishes:
    if ',' in list(phrase) and '3erlei' not in phrase.split(' '):
        phrase1 = phrase[:list(phrase).index(',')]
        # print(phrase, ' ', phrase1)
        print(phrase1)
    elif '3erlei' in phrase.split(' ') and 'oder' in phrase.split(' '):
        phrase2 = phrase.split(' ')[:phrase.split(' ').index('oder')]
        print(' '.join(phrase2))
    else:
        print(phrase)

```