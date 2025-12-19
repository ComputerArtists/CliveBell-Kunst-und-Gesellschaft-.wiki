# Social Media Echo Chamber – Detaillierte Dokumentation

## Einführung

Dieses generative und interaktive Processing-Skript visualisiert die Mechanismen von **Filterblasen** und **Echo Chambers** in sozialen Medien. Es zeigt auf poetische, aber kritische Weise, wie Algorithmen Nutzer:innen in immer engere, gleichgesinnte Gruppen einschließen und wie Desinformation sich schleichend ausbreitet.

Hunderte farbiger, pulsierender Blasen schweben durch den Bildraum. Jede Blase steht metaphorisch für eine Meinung, einen Post oder einen Nutzer. Ähnliche Farben ziehen sich gegenseitig an und bilden Cluster – genau wie Plattformen Inhalte priorisieren, die zur bereits bestehenden Haltung passen. In der Bildmitte thront eine große schwarze „Fake-News“-Blase, die alle anderen langsam anzieht und dunkler färbt: ein Symbol für die schleichende Vergiftung des Diskurses durch Desinformation.

Bewegt man die Maus in die Nähe einer Blase, flieht sie und färbt sich rot – die Konfrontation mit abweichenden Meinungen wird als unangenehm und abstoßend dargestellt. Große Blasen tragen echte Hashtags, die aus einer Textdatei geladen werden, und machen die politische Dimension sichtbar.

Das Werk ist bewusst hypnotisch und ästhetisch ansprechend gestaltet – genau wie die Plattformen selbst. Die Schönheit der Neon-Glow-Effekte und sanften Bewegungen verführt zum längeren Betrachten, während die kritische Botschaft unterschwellig wirkt.

## Konzeptuelle Einordnung

- **Filterblase:** Blasen mit ähnlichen Farben bilden natürliche Cluster.
- **Algorithmische Verstärkung:** Die zentrale Fake-News-Blase als Metapher für Plattform-Algorithmen, die reichweitenstarke, polarisierende Inhalte bevorzugen.
- **Vermeidung von Dissonanz:** Die Flucht vor der Maus symbolisiert das bewusste oder unbewusste Ausweichen vor konträren Ansichten.
- **Virale Desinformation:** Die langsame Verdunkelung aller Blasen zeigt, wie Falschinformation den gesamten Diskursraum infiltrieren kann.

Das Skript lädt bewusst zur Reflexion ein: Wie frei ist unser Blick auf die Welt eigentlich noch?

## Technische Features

- **Neon-Glow-Effekt** mit mehreren überlagernden Ringen für leuchtende Ästhetik
- **Trail-Effekt** durch leichtes Überblenden – erzeugt hypnotische Spuren
- **Maus-Interaktion** als Störer (Repulsion + Rotfärbung)
- **Zentrale Fake-News-Blase** mit Anziehungskraft und Verdunkelungseffekt
- **Dynamische Hashtags** aus externer TXT-Datei (eine Zeile = ein Hashtag)
- **Datei-Auswahl-Dialog** beim Programmstart
- **Pulsierende Blasengröße** für lebendige Atmung
- **Screenshot-Funktion** mit Taste **S** (Dateien werden als `echo_chamber_####.png` im Sketch-Ordner gespeichert)

## Bedienung

- **Start:** Beim ersten Ausführen öffnet sich ein Datei-Dialog. Wähle eine TXT-Datei mit Hashtags (z. B. `#FakeNews`, `#ClimateHoax`, `#WokeMob` etc.). Ohne Auswahl werden Standard-Hashtags verwendet.
- **Interaktion:** Bewege die Maus langsam durch den Raum, um zu sehen, wie Blasen reagieren.
- **Screenshot:** Drücke **S**, um den aktuellen Zustand als PNG zu speichern – ideal für Dokumentation, Social-Media-Posts oder Ausstellungen.

## Tipps für Präsentation & Weiterentwicklung

- In **Vollbild** (`fullScreen()`) entfaltet das Werk seine volle Wirkung.
- Für Ausstellungen: Projiziere es großflächig und lasse Besucher:innen mit Maus oder Touch interagieren.
- Erweiterungsideen: Mehrere Fake-News-Blasen, Farbpaletten pro politischem Spektrum, Export als Video mit `saveFrame()` in einer Schleife.

Dieses Stück ist Kunst und Kritik zugleich – und ironischerweise perfekt geeignet, selbst in sozialen Medien geteilt zu werden.

Kunst und Gesellschaft:

[Klassiker der Soziologie der Künste](https://www.gw.uni-jena.de/phifakmedia/155628/strehle-2017-klassiker-der-soziologie-der-kuenste-jean-baudrillard.pdf?nonactive=1&suffix=pdf)

[GESELLSCHAFT UND BILDENDE KUNST - UPLOpen](https://uplopen.com/books/6214/files/7c91ee68-46bc-47db-87b9-8dce7ecbe86d.pdf)

[Niklas Luhmann Die Kunst der Gesellschaft](https://luhmann.ir/wp-content/uploads/2021/07/Die-Kunst-der-Gesellschaft.pdf)

Kunst und Kommunikation:

[(PDF) Kunstkommunikation - ResearchGate](https://www.researchgate.net/publication/357752536_Kunstkommunikation)

[Kommunikation mit und über bildende Kunst im mehrsprachigen ...](https://div.kuwi.tu-dortmund.de/storages/div-kuwi/r/Forschung/Psycholinguistics_Laboratories/Studentische_Arbeiten/Masterarbeit_Lisa_Froehlich.pdf)

[Handout Grundlagen Kommunikation & Kommunikationstechniken](https://www.efas-web.de/files/teges/Teges_Handout_Kommunikation_FINAL_SCREEN.pdf)

Soziale Medien:

[Soziale Netzwerke](https://www.datenschutzzentrum.de/uploads/blauereihe/blauereihe-soziale-netzwerke.pdf)

[Potenziale und Herausforderungen sozialer Medien für die ...](https://wissenschaft-im-dialog.de/documents/275/TransferUnit_Forschungsueberblick_sozialeMedien.pdf)

[Meinungsbildung und soziale Medien - Weizenbaum Institut](https://www.weizenbaum-institut.de/media/Publikationen/Einzelpublikationen/broschuere_meinungsbildung_soziale_medien.pdf)

Soziale Medien und Kunst:

[Ästhetische Erfahrungen in der Nutzung von sozialen Medien](https://reposit.haw-hamburg.de/bitstream/20.500.12738/15958/1/%C3%84sthetische_Erfahrungen_BA.pdf)

[Studie zur Social Media Nutzung von Kulturbesuchern](https://www.ph-ludwigsburg.de/fileadmin/phlb/hochschule/fakultaet2/kulturmanagement/PDF/Projekte/Abschlussbericht_Social_Media_Studie.pdf)

[Social Media verändert den Kulturbereich](https://journals.ub.uni-heidelberg.de/index.php/akmb-news/article/view/10960/4818)

Soziale Medien und Bauhaus:

[Das Bauhaus als kommunikatives Netzwerk - Netlibrary](https://netlibrary.aau.at/download/pdf/9156368.pdf)

[Atlas der Datenkörper 2 - Digitale Körperlichkeit im Bauhaus, der ...](https://www.ssoar.info/ssoar/bitstream/handle/document/95237/ssoar-2024-bart_et_al-Atlas_der_Datenkorper_2_Digitale.pdf?sequence=1&isAllowed=y&lnkname=ssoar-2024-bart_et_al-Atlas_der_Datenkorper_2_Digitale.pdf)

[Das elektronische Bauhaus". Soweit mir bekannt, war es der ...](https://www.db-thueringen.de/servlets/MCRFileNodeServlet/dbt_derivate_00042692/Rainer_K_Wick_pdfa.pdf)