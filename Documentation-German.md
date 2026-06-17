<span class="toc-anchor anchor-level-1" id="deutsche-post-direkt-datafactory-autocomplete-f%C3%BCr-magento-2"></span>
# Deutsche Post Direkt Datafactory Autocomplete für Magento® 2

Das Modul Datafactory Autocomplete bietet Kunden im Shop-Frontend eine automatische Vervollständigung für Rechnungs- und Lieferadressen in Deutschland.

Diese Dokumentation erklärt die **Installation, Konfiguration und Nutzung** des Moduls.

<span class="toc-anchor anchor-level-2" id="inhaltsverzeichnis"></span>
## Inhaltsverzeichnis

<div class="toc">
<ul>
<li>
<a href="#inhaltsverzeichnis">Inhaltsverzeichnis</a>
</li>
<li>
<a href="#voraussetzungen">Voraussetzungen</a>
<ul>
<li>
<a href="#magento-2">Magento® 2</a>
</li>
<li>
<a href="#php">PHP</a>
</li>
<li>
<a href="#browser-support">Browser-Support</a>
</ul>
</li>
<li>
<a href="#hinweise-zur-verwendung-des-moduls">Hinweise zur Verwendung des Moduls</a>
<ul>
<li>
<a href="#zugangsdaten">Zugangsdaten</a>
</li>
<li>
<a href="#unterst%C3%BCtzte-l%C3%A4nder">Unterstützte Länder</a>
</li>
<li>
<a href="#datenschutz-%2F-dsgvo">Datenschutz / DSGVO</a>
</ul>
</li>
<li>
<a href="#installation-und-konfiguration">Installation und Konfiguration</a>
<ul>
<li>
<a href="#installation">Installation</a>
</li>
<li>
<a href="#modulkonfiguration">Modulkonfiguration</a>
</ul>
</li>
<li>
<a href="#modulnutzung">Modulnutzung</a>
<ul>
<li>
<a href="#bestellung-im-checkout">Bestellung im Checkout</a>
</li>
<li>
<a href="#adresseingabe-im-kundenkonto">Adresseingabe im Kundenkonto</a>
</li>
<li>
<a href="#adresseingabe-im-magento-2-adminpanel">Adresseingabe im Magento® 2 Adminpanel</a>
</ul>
</li>
<li>
<a href="#troubleshooting">Troubleshooting</a>
<ul>
<li>
<a href="#keine-adressvorschl%C3%A4ge">Keine Adressvorschläge</a>
</ul>
</li>
<li>
<a href="#modul-deinstallieren">Modul deinstallieren</a>
</li>
<li>
<a href="#technischer-support">Technischer Support</a>
</li>
</ul>
</div>

<span class="toc-anchor anchor-level-2" id="voraussetzungen"></span>
## Voraussetzungen

Die nachfolgenden Voraussetzungen müssen für den reibungslosen Betrieb des Moduls erfüllt sein.

<span class="toc-anchor anchor-level-3" id="magento-2"></span>
### Magento® 2

Folgende Magento® 2-Versionen werden vom Modul unterstützt:

* Open Source 2.3.0 und neuer
* Commerce 2.3.0 und neuer

<span class="toc-anchor anchor-level-3" id="php"></span>
### PHP

Folgende PHP-Versionen werden vom Modul unterstützt:

* PHP 7.1 und neuer

Weitere Informationen finden Sie auch in diesen Dateien im Modulpackage:

* `README.md`
* `composer.json`

Im Zweifelsfall sind die Versionsangaben in der Datei *composer.json* maßgeblich.

<span class="toc-anchor anchor-level-3" id="browser-support"></span>
### Browser-Support

Grundsätzlich werden die aktuellen Versionen gängiger Browser unterstützt. Das Modul kann in älteren Browserversionen ebenfalls funktionieren, jedoch wird dies nicht garantiert.

Die Funktion im Shop-Frontend wurde in folgenden Desktop-Browsern getestet:

* Chrome 69
* Firefox 62
* Edge 42
* Safari 11
* Opera 56

<span class="toc-anchor anchor-level-2" id="hinweise-zur-verwendung-des-moduls"></span>
## Hinweise zur Verwendung des Moduls

<span class="toc-anchor anchor-level-3" id="zugangsdaten"></span>
### Zugangsdaten

Das Modul kommuniziert mit dem Service *Datafactory Autocomplete* von Deutsche Post Direkt. Zur Nutzung sind entsprechende Zugangsdaten notwendig, welche Sie von Deutsche Post Direkt erhalten.

Weitere Informationen: https://www.deutschepost.de/de/d/deutsche-post-direkt/datafactory.html

<span class="toc-anchor anchor-level-3" id="unterst%C3%BCtzte-l%C3%A4nder"></span>
### Unterstützte Länder

Die Adress-Vervollständigung funktioniert ausschließlich für deutsche Adressen.

Es wird empfohlen, das Standardland im Shop auf Deutschland einzustellen, damit der Kunde im Shop-Frontend das Land nicht selbst wählen muss.

Wenn ein anderes Land eingestellt ist, erfolgt keine Vervollständigung der Adresse.

<span class="toc-anchor anchor-level-3" id="datenschutz-%2F-dsgvo"></span>
### Datenschutz / DSGVO

Zur Vervollständigung der Kundenadresse werden persönliche Daten des Kunden (Straße, Postleitzahl, Ort) an Deutsche Post Direkt übertragen. Dies ist für die Funktion des Moduls erforderlich.

Es werden keine zusätzlichen Daten oder Meta-Angaben in Magento® 2 gespeichert, sondern lediglich die im Shop-Frontend eingegebene Kundenadresse.

<span class="toc-anchor anchor-level-2" id="installation-und-konfiguration"></span>
## Installation und Konfiguration

<span class="toc-anchor anchor-level-3" id="installation"></span>
### Installation

Installieren Sie das Modul gemäß der Anweisung in der Datei *README.md*, die Sie im Modulpackage finden. Achten Sie darauf, alle Anweisungen exakt zu befolgen und keine Schritte zu überspringen.

Bei der Installation werden keine Datenbank-Tabellen verändert oder Felder hinzugefügt, da das Modul keine zusätzlichen Daten speichert.

<span class="toc-anchor anchor-level-3" id="modulkonfiguration"></span>
### Modulkonfiguration

Die Konfigurations-Einstellungen finden Sie im Magento® 2 Adminpanel unter:

```
Stores → Konfiguration → Kunden → Kunden Konfiguration → Deutsche Post Direkt Autocomplete
```

Im diesem Konfigurationsbereich können folgende Einstellungen vorgenommen werden:

* *Aktiviert (Enabled)*: Wählen Sie, ob das Modul aktiv sein soll.
* *Benutzername (Username)*: Geben Sie den Nutzernamen ein, den Sie von Deutsche Post Direkt erhalten haben, siehe [Zugangsdaten](#zugangsdaten).
* *Passwort (Password)*: Geben Sie das Passwort für den o.g. Nutzer ein.
* *Hausnummern Hinweis anzeigen (Enabled)*: Wählen Sie, ob die Straßennummern-Infobox aktiviert werden soll.
* *Hausnummern Hinweistext (House number hint text)*: Geben Sie den Text ein, der als Infobox am Adress-Straßenfeld bei Adressvorschlagsauswahl angezeigt werden soll. 

Das Modul verfügt nicht über einen Sandbox-Modus. Es sind in jedem Fall [Zugangsdaten](#zugangsdaten) erforderlich.

<span class="toc-anchor anchor-level-2" id="modulnutzung"></span>
## Modulnutzung

<span class="toc-anchor anchor-level-3" id="bestellung-im-checkout"></span>
### Bestellung im Checkout

Im Checkout steht die Vervollständigung für Rechnungs- und Lieferadressen zur Verfügung.

![Screenshot_2020-02-28_at_09.40.07](uploads/c0fb9a614ce9d572548d365955324e20/Screenshot_2020-02-28_at_09.40.07.png)

Folgende Eingabefelder werden vom Datafactory Autocomplete Modul vervollständigt:

* Straße 1
* Postleitzahl
* Ort

Sobald in eines der o.g. Felder Daten eingegeben werden, die zur Vervollständigung der Adresse ausreichen, erscheinen Vorschläge, aus denen der Kunde wählen kann. Die übrigen Felder werden dann (soweit möglich) automatisch befüllt.

Das Land muss auf Deutschland eingestellt sein, bevor in die o.g. Felder Daten eingegeben werden, sonst erfolgt keine Vervollständigung. Beachten Sie die Hinweise im Abschnitt [Unterstützte Länder](#unterst%C3%BCtzte-l%C3%A4nder).

<span class="toc-anchor anchor-level-3" id="adresseingabe-im-kundenkonto"></span>
### Adresseingabe im Kundenkonto

Beim Bearbeiten von Rechungs- und Lieferadressen im Kundenkonto steht die Adress-Vervollständigung im Shop-Frontend ebenfalls zur Verfügung. Es gelten die gleichen Bedingungen wie bei einer [Bestellung im Checkout](#bestellung-im-checkout).

<span class="toc-anchor anchor-level-3" id="adresseingabe-im-magento-2-adminpanel"></span>
### Adresseingabe im Magento® 2 Adminpanel

Im Adminpanel steht die Adress-Vervollständigung nicht zur Verfügung.

<span class="toc-anchor anchor-level-2" id="troubleshooting"></span>
## Troubleshooting

<span class="toc-anchor anchor-level-3" id="keine-adressvorschl%C3%A4ge"></span>
### Keine Adressvorschläge

Wenn bei der Eingabe von Adressen keine Vorschläge erscheinen, prüfen Sie folgende Punkte:

* Ist das Modul aktiviert?
* Ist das Land auf Deutschland eingestellt?
* Gibt es Probleme mit den Zugangsdaten? Diese sind an 401-Fehlern in der Browserkonsole (Dev Tools) sowie im Log erkennbar.

<span class="toc-anchor anchor-level-2" id="modul-deinstallieren"></span>
## Modul deinstallieren

Befolgen Sie die Anleitung aus der Datei *README.md* im Modulpackage, um das Modul zu deinstallieren. Die Datei *README.md* ist im Package enthalten.

<span class="toc-anchor anchor-level-2" id="technischer-support"></span>
## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ):

[postdirekt.support.netresearch.de](http://postdirekt.support.netresearch.de/)

Sollte sich das Problem damit nicht beheben lassen, können Sie das Supportteam über das o.g. Portal oder per Mail unter postdirekt.support@netresearch.de kontaktieren.
