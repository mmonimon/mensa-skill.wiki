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