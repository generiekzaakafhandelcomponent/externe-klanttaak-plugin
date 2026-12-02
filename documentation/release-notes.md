# Release notes

Overzicht van wijzigingen per versie van de Externe Klanttaak-plugin.

## 4.0.0

Vereist Valtimo 13.57.0 of hoger. De plugin is bijgewerkt naar Spring Boot 4 en Jackson 3 en werkt daardoor niet
meer met eerdere Valtimo-versies.

## 3.0.5

Een ontbrekende of ongeldige Object management- of Objecttypen API-configuratie blokkeert niet langer de registratie van
abonnementen op de Notificaties-API. Voorheen mislukte daardoor het hele abonnement, ook voor andere plugins. Nu wordt een foutmelding
gelogd en worden alleen de kanaalfilters van de Externe Klanttaak-plugin overgeslagen.

## 3.0.4

Abonnement op de Notificaties-API hersteld voor afgeronde externe klanttaken. Het `objectType`-filter in het abonnement
kwam niet overeen met het objecttype van de aangemaakte klanttaak als de URL van de Objecttypen API-plugin niet eindigde
op een `/`. Daardoor werden afgeronde klanttaken niet verwerkt.

## 3.0.3

Ondersteuning voor Valtimo 13.48.0.

## 3.0.2

Valtimo bijgewerkt naar versie 13.41.0.

## 3.0.1
Patch-release met kleine verbeteringen

## 3.0.0
Ondergebracht in een eigen repository met voorbeeldapplicatie en aparte documentatie.

## 2.0.2
Ondersteuning voor het objecten-kanaal van de Notificaties-API toegevoegd en een onbedoeld meegeleverde proceslink verwijderd.

## 2.0.1
Geschikt gemaakt voor Valtimo 13.1.2.

## 2.0.0
Geschikt gemaakt voor Valtimo 13.

## 1.0.1
Geen foutmelding meer bij onbekende verwerker-taak-ID's.

## 1.0.0
Eerste publieke release: externe klanttaken beheren via ZGW.
