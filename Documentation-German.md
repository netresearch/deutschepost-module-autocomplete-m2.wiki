# Deutsche Post Direkt Datafactory Autocomplete for Magento® 2

Das Modul Datafactory Autocomplete bietet Kunden im Shop-Frontend eine automatische Vervollständigung für Rechnungs- und Lieferadressen in Deutschland.

Diese Dokumentation erklärt die **Installation, Konfiguration und Nutzung** des Moduls.

[[_TOC_]]

# Voraussetzungen

Die nachfolgenden Voraussetzungen müssen für den reibungslosen Betrieb des Moduls erfüllt sein.

## Magento® 2

Folgende Magento® 2-Versionen werden vom Modul unterstützt:

- Open Source 2.2.0 und neuer
- Commerce 2.2.0 und neuer

## PHP

Folgende PHP-Versionen werden vom Modul unterstützt:

- PHP 7.1+
- PHP 7.2+
- PHP 7.3+

Weitere Informationen finden Sie auch in diesen Dateien im Modulpackage:

- `README.md`
- `composer.json`

Im Zweifelsfall sind die Versionsangaben in der Datei *composer.json* maßgeblich.

## Browser-Support

Grundsätzlich werden die aktuellen Versionen gängiger Browser unterstützt. Das Modul kann in älteren Browserversionen ebenfalls funktionieren, jedoch wird dies nicht garantiert.

Die Funktion im Shop-Frontend wurde in folgenden Desktop-Browsern getestet:

- Chrome 69
- Firefox 62
- Edge 42
- IE 11
- Safari 11
- Opera 56

# Hinweise zur Verwendung des Moduls

## Zugangsdaten

Das Modul kommuniziert mit dem Service *Datafactory Autocomplete* von Deutsche Post Direkt. Zur Nutzung sind entsprechende Zugangsdaten notwendig, welche Sie von Deutsche Post Direkt erhalten.

Weitere Informationen: https://www.deutschepost.de/de/d/deutsche-post-direkt/datafactory.html

## Darstellung im Shop-Frontend

Die optische Darstellung der Adress-Vervollständigung im Shop-Frontend kann je nach Browser und Betriebssystem variieren. Die grundlegende Funktionalität ist davon jedoch nicht betroffen. Ein Beispiel sehen Sie im Abschnitt [Modulnutzung](#modulnutzung).

Beachten Sie bitte auch die Hinweise zum [Browser-Support](#browser-support).

## Unterstützte Länder

Die Adress-Vervollständigung funktioniert ausschließlich für deutsche Adressen.

Es wird empfohlen, das Standardland im Shop auf Deutschland einzustellen, damit der Kunde im Shop-Frontend das Land nicht selbst wählen muss.

## Datenschutz / DSGVO

Zur Vervollständigung der Kundenadresse werden persönliche Daten des Kunden (Straße, Postleitzahl, Ort) an Deutsche Post Direkt übertragen. Dies ist für die Funktion des Moduls erforderlich. Gemäß DSGVO (Datenschutz-Grundverordnung der EU) müssen Sie sich hierfür das Einverständnis Ihrer Kunden einholen, z.B. über die AGB des Shops.

Es werden keine zusätzlichen Daten oder Meta-Angaben in Magento® 2 gespeichert, sondern lediglich die im Shop-Frontend eingegebene Kundenadresse.

# Installation und Konfiguration

## Installation

Installieren Sie das Modul gemäß der Anweisung in der Datei *README.md*, die Sie im Modulpackage finden. Achten Sie darauf, alle Anweisungen exakt zu befolgen und keine Schritte zu überspringen.

Bei der Installation werden keine Datenbank-Tabellen verändert oder Felder hinzugefügt, da das Modul keine zusätzlichen Daten speichert.

## Modulkonfiguration

Die Konfigurations-Einstellungen finden Sie im Magento® 2 Adminpanel unter:

> Stores → Konfiguration → Kunden → Kunden Konfiguration → Deutsche Post Direkt Autocomplete

Im diesem Konfigurationsbereich können folgende Einstellungen vorgenommen werden:

- *Aktiviert (Enabled)*: Wählen Sie, ob das Modul aktiv sein soll.
- *Benutzername (Username)*: Geben Sie den Nutzernamen ein, den Sie von Deutsche Post Direkt erhalten haben, siehe [Zugangsdaten](#zugangsdaten).
- *Passwort (Password)*: Geben Sie das Passwort für den o.g. Nutzer ein.
- *Logging aktivieren (Logging enabled)*: Wenn aktiviert, wird die Kommunikation mit der *Datafactory Autocomplete* in `var/log/postdirekt_autocomplete.log` protokolliert.

Das Modul verfügt nicht über einen Sandbox-Modus. Es sind in jedem Fall [Zugangsdaten](#zugangsdaten) erforderlich.

## Magento® 2 Konfiguration

Es wird empfohlen, das Standardland des Shops auf Deutschland einzustellen, damit die Vervollständigung von Adressen im Shop-Frontend funktioniert, ohne dass der Kunde zunächst das Land wählen muss (siehe auch [Unterstützte Länder](#unterstütze-länder)).

Wenn ein anderes Land eingestellt ist, erfolgt keine Vervollständigung der Adresse.

# Modulnutzung

## Bestellung im Checkout

Im Checkout steht die Vervollständigung für Rechnungs- und Lieferadressen zur Verfügung.

Folgende Eingabefelder werden vom Datafactory Autocomplete Modul vervollständigt:

- Straße 1
- Postleitzahl
- Ort

Sobald in eines der o.g. Felder Daten eingegeben werden, die zur Vervollständigung der Adresse ausreichen, erscheinen Vorschläge, aus denen der Kunde wählen kann. Die übrigen Felder werden dann (soweit möglich) automatisch befüllt.

Das Land muss auf Deutschland eingestellt sein, bevor in die o.g. Felder Daten eingegeben werden, sonst erfolgt keine Vervollständigung. Beachten Sie die Hinweise im Abschnitt [Unterstützte Länder](#unterstütze-länder).

## Adresseingabe im Kundenkonto

Beim Bearbeiten von Rechungs- und Lieferadressen im Kundenkonto steht die Adress-Vervollständigung im Shop-Frontend ebenfalls zur Verfügung. Es gelten die gleichen Bedingungen wie bei einer [Bestellung im Checkout](#bestellung-im-checkout).

## Adresseingabe im Magento® 2 Adminpanel

Im Adminpanel steht die Adress-Vervollständigung nicht zur Verfügung.

# Troubleshooting

## Keine Adressvorschläge

Wenn bei der Eingabe von Adressen keine Vorschläge erscheinen, prüfen Sie folgende Punkte:

- Ist das Modul aktiviert?
- Ist das Land auf Deutschland eingestellt?
- Gibt es Probleme mit den Zugangsdaten? Diese sind an 401-Fehlern in der Browserkonsole (Dev Tools) sowie im Log erkennbar.

# Modul deinstallieren

Befolgen Sie die Anleitung aus der Datei *README.md* im Modulpackage, um das Modul zu deinstallieren. Die Datei *README.md* ist im Package enthalten.

# Modulnutzung

## Bestellung im Checkout

Im Checkout steht die Vervollständigung für Rechnungs- und Lieferadressen zur Verfügung.

Folgende Eingabefelder werden vom Datafactory Autocomplete Modul vervollständigt:

- Straße 1
- Postleitzahl
- Ort

Sobald in eines der o.g. Felder Daten eingegeben werden, die zur Vervollständigung der Adresse ausreichen, erscheinen Vorschläge, aus denen der Kunde wählen kann. Die übrigen Felder werden dann (soweit möglich) automatisch befüllt.

Das Land muss auf Deutschland eingestellt sein, bevor in die o.g. Felder Daten eingegeben werden, sonst erfolgt keine Vervollständigung. Beachten Sie die Hinweise im Abschnitt [Unterstützte Länder](#unterstütze-länder).

## Adresseingabe im Kundenkonto

Beim Bearbeiten von Rechungs- und Lieferadressen im Kundenkonto steht die Adress-Vervollständigung im Shop-Frontend ebenfalls zur Verfügung. Es gelten die gleichen Bedingungen wie bei einer [Bestellung im Checkout](#bestellung-im-checkout).

## Adresseingabe im Magento® 2 Adminpanel

Im Adminpanel steht die Adress-Vervollständigung nicht zur Verfügung.
