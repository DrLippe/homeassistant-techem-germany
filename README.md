# Techem Germany for Home Assistant

HACS-Integration für die monatliche Verbrauchsinfo aus dem [Techem-Mieterportal](https://mieter.techem.de/).

Dieses Projekt basiert auf [mrueg/home-assistant-techem](https://github.com/mrueg/home-assistant-techem) (Apache License 2.0) und verwendet die eigene Home-Assistant-Domain `techem_germany`.

## Funktionen

- Anmeldung mit E-Mail-Adresse und Passwort über den Login des Mieterportals (Azure AD B2C)
- Automatische Token-Erneuerung
- Monatlicher Verbrauch für Heizung, Warmwasser und – sofern verfügbar – Kaltwasser und Kühlung
- Werte für den aktuellen Abrechnungszeitraum und Vergleiche mit ähnlichen Wohnungen
- Import historischer Monatsverbräuche als externe Home-Assistant-Langzeitstatistik
- Konfiguration für Abrechnungsbeginn und Umgang mit als unplausibel markierten Messwerten
- Update alle sechs Stunden, kein direkter Zugriff auf die Funkzähler

## Installation

1. HACS → Integrationen → Benutzerdefinierte Repositories.
2. `https://github.com/DrLippe/homeassistant-techem-germany` als **Integration** hinzufügen.
3. **Techem Germany** installieren und Home Assistant neu starten.
4. Einstellungen → Geräte & Dienste → Integration hinzufügen → **Techem Germany**.
5. Mit dem Benutzerkonto von `mieter.techem.de` anmelden.

Home Assistant **2026.9 oder neuer** erforderlich (Stand des Upstream-Projekts).

**Hinweis:** Techem stellt keine offizielle öffentliche Schnittstelle bereit. Die Abfrage beruht auf dem Webportal und kann durch Änderungen am Portal ausfallen. Die Werte sind monatliche Verbrauchsinformationen und keine live ausgelesenen Zählerstände.

## Energie-Dashboard

Die Historie wird als externe Statistik mit dem Präfix `techem_germany:` in den tatsächlichen Verbrauchsmonat importiert. Heizung (kWh) kann als Gasverbrauch oder Einzelgerät, Wasser (m³) als Wasserverbrauch eingebunden werden. Heizkostenverteiler-Einheiten (HCU) sind keine physikalische Energiemenge.

## Herkunft und Lizenz

Abgeleitet von [mrueg/home-assistant-techem](https://github.com/mrueg/home-assistant-techem), lizenziert unter Apache-2.0. Anpassungen: Integrationsdomain, Repositorymetadaten und Benennung. Siehe [LICENSE](LICENSE).

Nicht von Techem entwickelt oder unterstützt.
