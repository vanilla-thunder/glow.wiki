# Willkommenstext
Dieser wird über die CMS Seite "oxstartwelcome" gesteuert. Für einen weißen Hintergrund benötigt Ihr ein ``<div class="content"> .... </div>``, für Schatten die Klasse "``shadow``" und um den Abstand links und rechts wegzumachen - die Klasse "``banner``".  
Das ist Inhalt der CMS Seite im Demoshop:
````HTML
<div class="banner shadow">
  <div class="content">
    <h2>Willkommen!</h2>
    Dieser Inhalt wird aus der CMS Seite "oxstartwelcome" geladen und kann im OXID eShop Admin Interface bearbeitet werden
  </div>
</div>
````
## Banner
**Bildbreite: 1300px**  
Die Banner werden wie gewohnt im OXID Backend gepflegt. Gibt es nur 1 oder 2 Banner, so werden diese wie einfache Banner untereinander angezeigt. Bei > 2 Bannern wird der Slider aktiviert. Grundlegende Einstellungen des Sliders können in den Theme-Einstellungen von Glow im Dropdown-Bereich "Startseite" getroffen werden.

## Promotions
**Bildbreite: 650px**  
Es werden 3 Promotions nebeneinander angezeigt, diese können im Admin unter "Kundeninformation -> Aktionen verwalten" angelegt werden. Um ein Bild hinterlegen oder Produkt zuweisen zu können, wird das Modul "bla-extended-actions" benötigt, ansonsten verfügen Promotionen nur über einen Freitext.

## Aktive Kategorie beim Start
Admin -> Stammdaten -> Grundeinstellungen -> Reiter "Einstellungen" -> Aufklapp-Bereich "Shop Frontend"  
Hier kann man der Startseite eine Kategorie zuweisen.  
Wurde eine Kategorie zugewiesen, erscheinen unter dem Willkommenstext das Thumbnail der Kategorie (falls vorhanden) und Langtext-Beschreibung (ebenfalls, falls vorhanden). Hierüber können zusätzliche Inhalte auf der Startseite angezeigt werden. Hier sind der weiße Hintergrund und Schatten bereits vorprogrammiert.

# Frisch eingetroffen und Angebote der Woche
Hier besteht die Möglichkeit zwischen 4 Layouts für diese Angebote auszusuchen:  
4+4 => es werden in zwei Zeilen jeweils 4 Angebote angezeigt  
3+1 => es werden in einer gemeinsamen Zeile 3 "Frisch eingetroffen" und 1 "Angebot der Woche" angezeigt  
2+2 => es werden in einer gemeinsamen Zeile 2"Frisch eingetroffen" und 2 "Angebote der Woche" angezeigt  
1+3 => es werden in einer gemeinsamen Zeile 1 "Frisch eingetroffen" und 3 "Angebote der Woche" angezeigt 

# Topseller
Hier kann sich das Layout automatisch an bis zu 4 Produkte anpassen. Werden der Aktion mehr als  Produkte zugewiesen, sieht es blöd aus.