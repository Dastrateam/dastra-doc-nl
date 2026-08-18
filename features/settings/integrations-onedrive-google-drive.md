---
description: >-
  Deze pagina legt uit hoe u Dastra verbindt met OneDrive of Google Drive om uw
  cloudopslag te gebruiken als het belangrijkste documentbeheersysteem van de werkruimte.
---

# OneDrive / Google Drive-integraties

## Waarom aangepaste cloudopslag gebruiken?

Standaard maakt het [documentbeheersysteem van Dastra](../gestion-de-documents-ged/) gebruik van Azure Blob Storage: bestanden worden versleuteld, gescand op virussen en redundant opgeslagen op een tweede server. Zie de [beveiligingsdocumentatie](../../security/general.md) voor meer informatie.

In sommige organisaties overlapt deze opslag met een bestaand cloudbestandssysteem (SharePoint/OneDrive, Google Drive). Dastra integreert native met beide providers om deze duplicatie te vermijden.

<figure><img src="../../.gitbook/assets/settings-files-attachment-panel.png" alt="Bestandsbronkiezer in het Dastra-documentbeheersysteem"><figcaption><p>Bestanden kunnen worden opgeslagen in Dastra, OneDrive of Google Drive</p></figcaption></figure>

## Type verbinding: OAuth met gebruikersgegevens

{% hint style="warning" %}
Deze integratie maakt gebruik van **OAuth-authenticatie met de inloggegevens van een gebruikersaccount**. Het is geen applicatieverbinding via de Microsoft Graph API of de Google API.

In de praktijk betekent dit:

* De verbinding wordt **namens de gebruiker** tot stand gebracht die de integratie configureert
* De toegang tot bestanden hangt af van de **rechten van dat account**
* Als dit account wordt gedeactiveerd of de tokens worden ingetrokken, werkt de integratie niet meer totdat er opnieuw verbinding wordt gemaakt
* Het wordt aanbevolen een **speciaal serviceaccount** (niet persoonlijk) te gebruiken voor het configureren van deze integratie
{% endhint %}

## De integratie instellen

Ga naar **Werkruimte-instellingen > Integraties** en klik op **OneDrive** of **Google Drive**.

<figure><img src="../../.gitbook/assets/settings-integrations-onedrive-page.png" alt="OneDrive-integratiepagina in de Dastra-instellingen met de knop Integratie toevoegen"><figcaption><p>Klik op "Integratie toevoegen" om de verbinding te starten</p></figcaption></figure>

Klik op **Integratie toevoegen**. U wordt doorgestuurd naar de inlogpagina van de provider, waar u toegang tot uw opslag moet autoriseren.

### Kies de basismap (alleen OneDrive)

Na authenticatie vraagt Dastra u om de schijf te kiezen die als basis wordt gebruikt:

<figure><img src="../../.gitbook/assets/settings-integrations-onedrive-drive-selector.png" alt="OneDrive-schijfkiezer met de opties Root site en persoonlijke schijf"><figcaption><p>Kies tussen de SharePoint-site of uw persoonlijke schijf</p></figcaption></figure>

| Optie | Beschrijving | Aanbeveling |
|---|---|---|
| **Root site / Dastra** | SharePoint-site van de organisatie | ✅ Aanbevolen voor zakelijk gebruik — gedeelde ruimte, niet gekoppeld aan een persoonlijk account |
| **Your personal drive** | Persoonlijke OneDrive van het verbonden account | ⚠️ Vermijden in productie — geeft toegang tot alle persoonlijke bestanden |

{% hint style="info" %}
Als u de persoonlijke schijf gebruikt, wordt het sterk aanbevolen een speciaal serviceaccount zonder persoonlijke bestanden te gebruiken. U kunt ook een [speciale SharePoint-site](https://learn.microsoft.com/nl-nl/sharepoint/create-site-collection) aanmaken om Dastra-bestanden te isoleren.
{% endhint %}

Dastra maakt automatisch een map **Applications\DastraOneDrive** aan op de gekozen schijf en gebruikt deze als basis voor alle bestanden.

## Cloudbestanden koppelen aan een Dastra-entiteit

Vanuit elke entiteit (verwerking, taak, actor…) kunt u bestanden uit uw cloud koppelen:

1. Open het bestandspaneel van de entiteit
2. Selecteer de **gegevensbron** linksboven in het paneel

![](<../../.gitbook/assets/settings-files-manager-header.png>)

3. Blader door uw schijf via de bestandsbeheerder
4. Klik op **Selecteer in beheerder** om het bestand te koppelen

![](<../../.gitbook/assets/settings-files-select-from-manager.png>)

U kunt ook nieuwe bestanden rechtstreeks vanuit Dastra naar uw schijf uploaden.

## Beperkingen

### OneDrive

* De verbinding gebruikt gebruikers-OAuth — niet de Microsoft Graph API. Als het account dat de integratie heeft ingesteld wordt gedeactiveerd, wordt de verbinding verbroken.
* Dastra heeft alleen toegang tot de map **Applications\DastraOneDrive** op de gekozen schijf.
* Geef voor bedrijfsomgevingen de voorkeur aan de SharePoint-site ("Root site / Dastra") boven een persoonlijke schijf.

### Google Drive

* Alleen bestanden die **vanuit Dastra zijn aangemaakt** kunnen worden toegevoegd of bewerkt in Google Drive. Dastra heeft geen toegangsrechten tot bestanden die rechtstreeks in Drive zijn aangemaakt — dit is een beperking van de OAuth-connector.
* Bestanden die in Dastra zijn aangemaakt kunnen zonder beperkingen worden gedeeld met andere medewerkers.
