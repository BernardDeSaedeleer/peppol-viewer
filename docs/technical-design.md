# Peppol Viewer — Conception technique

La **v0.1.8, publiée en préversion le 4 décembre 2026**, ajoute la restitution
des plaques d’immatriculation par ligne, à l’écran et à l’impression, et refuse
le bulletin en présence de totaux ou de communications de paiement multiples.
Elle part de la dernière version GitHub publiée, la v0.1.7. Le mapping et ses
limites sont décrits en sections 5.3, 5.5 et 5.6 ; les résultats historiques
ci-dessous gardent leur portée.

Le **5 décembre 2026**, l’export PDF de six exemples a été vérifié avec Chromium
sous Windows, avec une réserve limitée au fond blanc du bulletin. La section
10.5 distingue ces résultats de l’aperçu d’impression natif, du papier et de la
reconnaissance bancaire, qui restent à contrôler.

La **v0.1.7, publiée en préversion le 14 novembre 2026**, réunit l’application
dans un seul fichier HTML téléchargeable. Les 57 tests passent. Les 20 scénarios
d’interface ont aussi été exécutés avec les scripts extraits du fichier distribué.
L’ouverture par double-clic reste à confirmer dans un navigateur de bureau.
La section 10.4 présente les contrôles du bulletin réalisés pour la v0.1.6.
Ces contrôles historiques ne confirmaient pas les dimensions du bulletin dans le
PDF ni sur papier ; les mesures PDF de la v0.1.8 sont consignées en section 10.5.

Ce document décrit le fonctionnement implémenté, ses décisions de conception et
ses limites. Il complète le [README](../README.md), qui contient le démarrage rapide.
Les comportements décrits proviennent des fichiers du dépôt ; les références
Peppol servent à situer le format, sans constituer une certification du lecteur.

## Sommaire

1. [Objectif et périmètre](#1-objectif-et-périmètre)
2. [Architecture et décisions](#2-architecture-et-décisions)
3. [Cycle de lecture et état de l’interface](#3-cycle-de-lecture-et-état-de-linterface)
4. [Contrat du lecteur XML](#4-contrat-du-lecteur-xml)
5. [Mapping UBL vers l’aperçu](#5-mapping-ubl-vers-laperçu)
6. [Règles de restitution](#6-règles-de-restitution)
7. [Sécurité et confidentialité](#7-sécurité-et-confidentialité)
8. [Interface, accessibilité et impression](#8-interface-accessibilité-et-impression)
9. [Intégration WebMCP facultative](#9-intégration-webmcp-facultative)
10. [Tests et niveau de vérification](#10-tests-et-niveau-de-vérification)
11. [Exploitation, construction et publication](#11-exploitation-construction-et-publication)
12. [Maintenance et limites connues](#12-maintenance-et-limites-connues)
13. [Références](#13-références)

## 1. Objectif et périmètre

L’utilisateur dépose un fichier XML, obtient une présentation lisible de sa facture
et peut l’imprimer ou enregistrer un PDF avec son navigateur. Le contenu de la
facture est traité sur son appareil. Auteur : Bernard De Saedeleer.

Le lecteur accepte les racines UBL `Invoice` et `CreditNote` dont le
`CustomizationID` correspond exactement au profil codé dans le lecteur :

```text
urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0
```

Cette reconnaissance de format ne vérifie pas la conformité du document. Le code
ne contrôle ni l’ensemble des cardinalités UBL, ni les règles métier Peppol, ni
`ProfileID`. Un document partiellement renseigné peut donc être affiché.

| Inclus dans la version actuelle | Hors périmètre |
| --- | --- |
| Une facture ou note de crédit à la fois | Lots, historique, recherche et archivage |
| Lecture XML et aperçu synthétique en français | Édition, émission ou transmission de factures |
| Fournisseur, client, lignes, TVA, totaux et paiement | Recalcul comptable ou vérification du compte auprès d’une banque |
| Bulletin d’aide au paiement pour les virements admissibles | Transmission d’un ordre ou formulaire bancaire homologué |
| Impression via le navigateur | Moteur PDF autonome ou PDF/A garanti |
| Application statique locale ou hébergée | Connexion à un point d’accès du réseau Peppol |
| Affichage des références documentaires et signalement des fichiers/liens | Ouverture des pièces jointes, décodage de leur Base64 |
| XML UBL directement à la racine | Enveloppes de transport, CII, Factur-X/PDF, autres profils |

## 2. Architecture et décisions

### 2.1 Composants

```mermaid
flowchart LR
    F["Fichier sélectionné ou déposé"] --> R["app.js : openFiles"]
    R --> D["parser.js : decodeXml"]
    D --> P["parser.js : parseInvoice"]
    P --> M["Objet facture en mémoire"]
    M --> V["app.js : renderInvoice / showXml"]
    V --> H["Aperçu HTML"]
    H --> I["window.print : imprimante ou PDF"]
    W["WebMCP facultatif : chaîne XML"] --> P
```

Tous les traitements de ce diagramme ont lieu dans l’onglet. Le serveur local ou
l’hébergement distribue les fichiers de l’application ; il ne reçoit pas les
factures par ce parcours.

| Fichier | Responsabilité |
| --- | --- |
| [index.html](../index.html) | Structure initiale, boutons, zones d’état, métadonnées et CSP |
| [parser.js](../parser.js) | Décodage, reconnaissance UBL, extraction, formatage textuel |
| [app.js](../app.js) | Événements, création du DOM, remplacement de l’aperçu, impression et WebMCP |
| [styles.css](../styles.css) | Présentation écran, adaptations mobiles et styles d’impression |
| [favicon.svg](../favicon.svg) | Icône statique locale |
| [mascot.png](../mascot.png) | Quatre expressions de la mascotte, sélectionnées par CSS |
| [scripts/serve.mjs](../scripts/serve.mjs) | Serveur HTTP local à liste de fichiers autorisés |
| [scripts/build.mjs](../scripts/build.mjs) | Intègre les ressources dans le fichier autonome `dist/index.html` |
| [scripts/version.mjs](../scripts/version.mjs) | Synchronise la version du pied de page depuis `package.json` |
| [tests/parser.test.mjs](../tests/parser.test.mjs) | Tests du lecteur et du formatage |
| [tests/payment.test.mjs](../tests/payment.test.mjs) | Tests des communications et de l’admissibilité du bulletin |
| [tests/app.test.mjs](../tests/app.test.mjs) | Tests de l’application avec un adaptateur DOM Node |
| [tests/fixtures/](../tests/fixtures/) | Exemples publics OpenPeppol et provenance |
| [package.json](../package.json), [pnpm-lock.yaml](../pnpm-lock.yaml) | Commandes et dépendance de développement verrouillée |

### 2.2 Choix structurants

| Décision | Pourquoi | Conséquence acceptée |
| --- | --- | --- |
| HTML, CSS et JavaScript natif | Réduire les composants à maintenir pour un seul parcours | Gestion explicite du DOM et de l’état |
| Traitement dans le navigateur | Éviter l’envoi des factures à un service de conversion | Mémoire et vitesse dépendent du poste et du navigateur |
| Scripts classiques | Exécuter le lecteur avant l’initialisation de l’interface | Les sources utilisent `defer`. Le fichier autonome insère les scripts en fin de corps, dans l’ordre `parser.js` puis `app.js` |
| Séparation extraction / restitution | Modifier le mapping sans mêler les règles XML à la création HTML | Un objet intermédiaire constitue le contrat interne |
| Montants conservés comme chaînes | Préserver les décimales et signes du document | Aucune vérification arithmétique des totaux |
| Impression native | Éviter une bibliothèque de génération PDF | Pagination et options dépendent du navigateur |
| Pas de persistance applicative | Garder un outil ponctuel sans gestion d’historique | Le document doit être rouvert après rechargement |

Il n’y a ni framework, ni transpilation, ni dépendance applicative à l’exécution.
`@xmldom/xmldom` **0.9.12** est uniquement utilisé par les tests Node. Le navigateur
utilise son propre `DOMParser`. Le champ `type: module` de `package.json` concerne
les scripts Node ; il ne transforme pas les scripts classiques de la page en modules.

## 3. Cycle de lecture et état de l’interface

### 3.1 Du fichier à l’aperçu

1. Un clic dans la zone de dépôt déclenche le sélecteur natif. Le texte discret sous
   le titre est porté par un bouton HTML sans apparence de bouton, dont la surface
   cliquable est étendue à tout le panneau par CSS. Ce contrôle conserve l’activation
   native par Entrée/Espace et un seul arrêt de tabulation ; son focus clavier
   encadre le panneau. La valeur du sélecteur est remise à vide pour permettre
   de sélectionner à nouveau le même fichier.
2. La sélection ou le dépôt appelle `openFiles(files)`. Les événements de dépôt sont
   écoutés sur `document`, y compris lorsqu’un aperçu est déjà affiché.
3. `openFiles` exige exactement un fichier et vérifie `File.size`.
4. Le fichier est lu de façon asynchrone par `File.arrayBuffer()`.
5. `decodeXml` convertit les octets en chaîne, puis `showXml` appelle `parseInvoice`.
6. Le lecteur retourne un objet facture ; `renderInvoice` construit un
   `DocumentFragment` détaché.
7. Après extraction et préparation du rendu réussies, `showXml` remplace le contenu
   de `#invoice`, affiche les avertissements, masque l’accueil et affiche l’aperçu.
8. Le titre de l’onglet et la zone d’annonce sont mis à jour. Le focus est placé sur
   la facture et la page remonte en haut.

Le filtre `accept` du sélecteur facilite le choix d’un XML ; il ne constitue pas une
validation. Le contenu et les namespaces sont déterminants, y compris pour les
fichiers déposés sans extension `.xml`.

### 3.2 États et erreurs

| Situation | Comportement |
| --- | --- |
| Chargement initial | Accueil visible, aperçu et erreur masqués |
| Lecture en cours | Annonce « Lecture du fichier… » dans la zone de statut ; aperçu précédent conservé |
| Lecture réussie | Nouvel aperçu, nom de fichier et avertissements ; erreur précédente masquée |
| Échec avant le premier aperçu | Message d’erreur, accueil conservé |
| Échec après un aperçu | Message précisant que l’aperçu précédent est conservé |
| Annulation du sélecteur | Aucun changement de document |
| Plusieurs fichiers déposés | Refus de l’ensemble ; aucun traitement en lot |
| Rechargement de la page | Retour à l’accueil, sans restauration applicative |

La variable `loadSequence` numérote les tentatives de lecture. Si une nouvelle
tentative arrive pendant `arrayBuffer()`, le résultat de l’ancienne lecture est
ignoré. Le fichier n’est pas annulé au niveau système ; c’est son résultat qui
n’est plus appliqué. L’ouverture réussie par WebMCP invalide également une lecture
de fichier antérieure encore en attente.

Le modèle facture n’est pas conservé dans un magasin global. L’aperçu DOM porte les
données affichées ; le sélecteur natif peut garder la référence du dernier fichier
sélectionné jusqu’à sa remise à zéro ou au rechargement. Il n’y a pas de mécanisme
d’effacement sécurisé de la mémoire du navigateur.

## 4. Contrat du lecteur XML

### 4.1 API exposée

`parser.js` publie un objet gelé `globalThis.Peppol` :

| Fonction / constante | Entrée | Résultat |
| --- | --- | --- |
| `decodeXml(buffer)` | Octets compatibles avec `Uint8Array` | Chaîne XML ou exception |
| `parseInvoice(xml)` | Chaîne XML | Objet facture ou exception |
| `decimal(raw, minimum = 0)` | Valeur textuelle, nombre minimum de décimales | Texte formaté |
| `money(amount, fallback = '')` | `{ value, currency }`, devise de secours | Montant textuel ou `—` |
| `date(raw)` | Date textuelle | `JJ/MM/AAAA`, texte original ou `—` |
| `paymentReference(reference, account)` | Communication et compte textuels | `{ text, structured }` : texte à afficher et reconnaissance d’une communication structurée belge |
| `transferDetails(data)` | Objet facture normalisé | Données du bulletin si le paiement est admissible, sinon `null` ; contrat conservé |
| `febelfinDetails(data)` | Objet facture normalisé | Toujours un résultat : `{ transfer: null, reason }` pour une exclusion préalable, `{ transfer, reason }` en cas d’incompatibilité avec le gabarit, ou `{ transfer, fields, reason: '' }` |
| `formCharacters(text)` | Chaîne de présentation | Liste de caractères affichés, regroupant chaque lettre latine avec ses accents combinants ; utilisée pour compter les cases et y placer le texte |
| `MAX_BYTES` | Sans objet | `5 * 1024 * 1024`, soit 5 242 880 octets |

Forme simplifiée du résultat, en notation de type documentaire :

```typescript
type Amount = { value: string; currency: string };
type Invoice = {
  credit: boolean;
  id: string;
  typeCode: string;
  issueDate: string;
  dueDate: string;
  currency: string;
  supplier: Party;
  customer: Party;
  payee: Party | null;
  references: [string, string][];
  lines: Line[];
  adjustments: Adjustment[];
  totals: Record<string, Amount>;
  legalMonetaryTotalCount: number;
  payableAmountCount: number;
  taxAmount: Amount;
  taxes: TaxSubtotal[];
  payments: Payment[];
  terms: string[];
  notes: string[];
  warnings: string[];
};
```

Les structures `Party`, `Line`, `Adjustment`, `TaxSubtotal` et `Payment` sont des
objets JavaScript ordinaires décrits par le mapping ci-dessous. Cette notation
n’implique ni TypeScript dans le projet, ni validation automatique d’un schéma objet.

### 4.2 Décodage et limites

Le décodage choisit UTF-16 LE ou BE à partir du BOM ou des premiers octets de `<`.
Sinon, il examine les 250 premiers octets pour une déclaration XML `encoding` et
utilise UTF-8 par défaut. `TextDecoder` est appelé avec `fatal: true` ; un encodage
non reconnu ou une séquence invalide produit une erreur lisible.

La taille est contrôlée à trois endroits : taille du fichier avant lecture, taille
du tampon dans `decodeXml`, puis taille de la chaîne réencodée en UTF-8 dans
`parseInvoice`. Un fichier d’un encodage différent peut donc passer la limite en
octets d’origine mais être refusé après conversion en UTF-8.

La limite de **2 000 lignes** est vérifiée après la création du DOM XML. Les limites
bornent les entrées, mais ne sont pas des garanties de temps de réponse. Lecture
XML, extraction et création HTML s’effectuent sur le thread principal, sans Web
Worker, traitement en flux ou virtualisation du tableau.

### 4.3 Reconnaissance et extraction

Le lecteur refuse une chaîne vide, une DTD ou déclaration d’entité personnalisée,
un XML signalé mal formé par le parseur, une racine/URI inconnue, un
`CustomizationID` différent, l’absence de numéro/lignes/bloc de totaux, ou un
nombre de lignes supérieur à la limite.

Les chemins sont parcourus avec les fonctions internes `nodes`, `first`, `value`,
`values`, `attr` et `amount`. Il s’agit de parcours d’enfants directs par nom local
et URI, pas d’un moteur XPath. `value` prend le premier résultat et applique
`trim()` ; `values` collecte les textes non vides. Les namespaces utilisés sont :

| Préfixe documentaire | URI |
| --- | --- |
| Racine facture | `urn:oasis:names:specification:ubl:schema:xsd:Invoice-2` |
| Racine note de crédit | `urn:oasis:names:specification:ubl:schema:xsd:CreditNote-2` |
| `cbc` | `urn:oasis:names:specification:ubl:schema:xsd:CommonBasicComponents-2` |
| `cac` | `urn:oasis:names:specification:ubl:schema:xsd:CommonAggregateComponents-2` |

Un fournisseur peut changer les préfixes de son XML sans changer ces URI. Un élément
de même nom dans une autre URI n’est pas reconnu comme un champ UBL.

## 5. Mapping UBL vers l’aperçu

Les chemins suivants sont relatifs à la racine, sauf indication contraire. `@`
désigne un attribut. Pour tout `Amount`, le texte de l’élément devient `value` et
son attribut `currencyID` devient `currency`.

### 5.1 En-tête et références

| Champ interne / affichage | Chemin | Particularité |
| --- | --- | --- |
| `credit` / nature du document | Racine `CreditNote` ou `Invoice` | Le code type ne décide pas du libellé |
| `id` / numéro | `cbc:ID` | Obligatoire pour afficher |
| `typeCode` | `cbc:InvoiceTypeCode` ou `cbc:CreditNoteTypeCode` | Extrait mais non affiché |
| `issueDate` | `cbc:IssueDate` | Absence affichée `—` |
| `dueDate` | `cbc:DueDate` | Repli sur `cac:PaymentMeans/cbc:PaymentDueDate` ; bloc masqué si absent |
| `currency` | `cbc:DocumentCurrencyCode` | Vérification limitée à trois lettres majuscules |
| Commande | `cac:OrderReference/cbc:ID` | Premier résultat |
| Référence acheteur | `cbc:BuyerReference` | Omission si vide |
| Contrat | `cac:ContractDocumentReference/cbc:ID` | Premier résultat |
| Facture d’origine | `cac:BillingReference/cac:InvoiceDocumentReference/cbc:ID` | Références jointes par des virgules |
| Période | `cac:InvoicePeriod/cbc:StartDate` et `cbc:EndDate` | Dates formatées, réunies avec une flèche |
| Notes | `cbc:Note` | Tous les textes non vides |

### 5.2 Parties

Le fournisseur est lu sous `cac:AccountingSupplierParty/cac:Party`, le client sous
`cac:AccountingCustomerParty/cac:Party`, le bénéficiaire facultatif directement sous
`cac:PayeeParty`. Les chemins du tableau sont relatifs à cette partie.

| Champ interne | Chemin | Restitution |
| --- | --- | --- |
| `name` | `cac:PartyLegalEntity/cbc:RegistrationName` | Repli sur `cac:PartyName/cbc:Name` |
| `trading` | `cac:PartyName/cbc:Name` | Affiché s’il diffère du nom principal |
| `address` | `cac:PostalAddress` | Composition détaillée ci-dessous |
| `postal` | `cac:PostalAddress` | Composants textuels séparés pour placer l’adresse dans le gabarit sans deviner sa structure |
| `vat` | `cac:PartyTaxScheme/cbc:CompanyID` | Seulement les groupes dont `cac:TaxScheme/cbc:ID` vaut `VAT` |
| `registration` | `cac:PartyLegalEntity/cbc:CompanyID` | Identifiant légal |
| `endpoint` | `cbc:EndpointID` | Extrait mais non affiché ; `schemeID` non extrait |
| `contact` | `cac:Contact/cbc:Name`, `cbc:Telephone`, `cbc:ElectronicMail` | Textes simples, sans liens automatiques |

L’adresse réunit `StreetName`, `AdditionalStreetName`, les `AddressLine/Line`, le
code postal `PostalZone` et `CityName` sur une même ligne, `CountrySubentity`, puis
`Country/IdentificationCode`. Le code pays reste brut. Les chemins simples sont
préfixés `cbc`, les groupes `cac`.

Depuis la v0.1.6, `postal` conserve également les composants `street`,
`additionalStreet`, `addressLines`, `postalCode`, `city`, `region` et `country`,
issus respectivement des mêmes chemins. Ces valeurs restent celles extraites
du XML. La liste `address`, utilisée pour l’aperçu général, n’est pas remplacée
par les formes en majuscules destinées au bulletin.

Le bloc paiement standard affiche le nom du bénéficiaire ou, à défaut, son
identifiant légal, ainsi que les lignes de son adresse. Ces informations restent
visibles même si le gabarit ne peut pas recevoir l’adresse. Le bulletin
complémentaire utilise la priorité décrite en section 6.5 pour choisir son
bénéficiaire et l’adresse qui lui correspond.

### 5.3 Lignes

Chaque ligne est lue sous `cac:InvoiceLine` ou `cac:CreditNoteLine`.

| Champ interne | Chemin relatif à la ligne | Restitution |
| --- | --- | --- |
| `id` | `cbc:ID` | Extrait mais non affiché |
| `name` | `cac:Item/cbc:Name` | Intitulé principal |
| `descriptions` | `cac:Item/cbc:Description` | Textes secondaires |
| `notes` | `cbc:Note` | Sous la description |
| `registrationPlates` | `cac:Item/cac:AdditionalItemProperty/cbc:Value`, filtré par le `cbc:Name` du même groupe | Une mention « Plaque d’immatriculation : valeur » par occurrence, après les descriptions et notes |
| `quantity`, `unit` | `cbc:InvoicedQuantity` ou `cbc:CreditedQuantity`, `@unitCode` | Valeur et unité |
| `price` | `cac:Price/cbc:PriceAmount` | Prix net HT fourni |
| `priceBase`, `priceUnit` | `cac:Price/cbc:BaseQuantity`, `@unitCode` | « pour N unités » si renseigné |
| `taxCategory` | `cac:Item/cac:ClassifiedTaxCategory/cbc:ID` | Code et libellé connu |
| `taxPercent` | `cac:Item/cac:ClassifiedTaxCategory/cbc:Percent` | Pourcentage, y compris zéro |
| `amount` | `cbc:LineExtensionAmount` | Total HT de ligne fourni |
| `adjustments` | `cac:AllowanceCharge` | Remises/frais sous la description |

Depuis la v0.1.8, `registrationPlates` est un tableau de chaînes, vide si aucune
plaque n’est renseignée. Les propriétés retenues portent l’un des libellés
`Plaque`, `Plaque d’immatriculation` ou `Immatriculation`. La comparaison ignore
la casse, les espaces périphériques ou répétés et la différence entre apostrophe
droite et courbe. Cette souplesse concerne uniquement le nom de propriété.

Chaque valeur non vide est extraite avec la lecture textuelle habituelle : les
espaces périphériques sont retirés, mais la casse, les espaces internes, les
accents et les signes sont conservés. Les occurrences restent dans l’ordre du
XML, sans dédoublonnage. Une entité déjà décodée par le parseur XML n’est pas
décodée une seconde fois. Aucun numéro n’est déduit d’une description ou d’une
autre référence ; les autres propriétés d’article restent hors aperçu.

Le rattachement est strictement local à l’article de chaque `InvoiceLine` ou
`CreditNoteLine`, ce qui permet plusieurs véhicules sur un document. L’absence
de plaque n’ajoute ni tiret ni avertissement. Le rendu utilise `textContent` dans
la cellule de description, après les descriptions et notes et avant les remises
ou frais. Le même contenu est imprimé par les styles existants ; aucune copie
distincte n’est fabriquée pour le PDF. L’exemple fictif
[`13-plaques-immatriculation.xml`](../exemples/13-plaques-immatriculation.xml)
permet de comparer deux véhicules avec plaque et une ligne sans plaque.

### 5.4 Remises et frais

La même extraction s’applique aux groupes `cac:AllowanceCharge` des lignes et de
la racine.

| Champ interne | Chemin relatif au groupe | Règle |
| --- | --- | --- |
| `charge` | `cbc:ChargeIndicator` | `true` ou `1` signifie frais ; toute autre valeur signifie remise |
| `reason` | `cbc:AllowanceChargeReason` | Repli sur `cbc:AllowanceChargeReasonCode` |
| `amount` | `cbc:Amount` | Valeur et devise d’origine |
| `base` | `cbc:BaseAmount` | Affichée uniquement dans le détail des ajustements globaux |
| `percent` | `cbc:MultiplierFactorNumeric` | Ajout du suffixe `%` sans calcul |

Les groupes de remise sous `cac:Price/cac:AllowanceCharge` ne sont pas extraits.
Le prix net reste affiché, sans développer la remise intégrée à sa formation.

### 5.5 TVA et totaux

Le lecteur recherche dans les `cac:TaxTotal` le premier groupe dont
`cbc:TaxAmount/@currencyID` correspond à `DocumentCurrencyCode` et qui contient des
`cac:TaxSubtotal`. À défaut, il prend le premier groupe de la même devise, même
sans ventilation. Il ne fusionne pas plusieurs groupes et ne prend pas le total
d’une autre devise pour remplacer la TVA de la facture.

| Champ de ventilation | Chemin relatif à `cac:TaxSubtotal` |
| --- | --- |
| Base taxable | `cbc:TaxableAmount` |
| Montant TVA | `cbc:TaxAmount` |
| Catégorie | `cac:TaxCategory/cbc:ID` |
| Taux | `cac:TaxCategory/cbc:Percent` |
| Exonération | `cac:TaxCategory/cbc:TaxExemptionReason`, sinon `cbc:TaxExemptionReasonCode` dans le même groupe |

Les totaux monétaires proviennent de `cac:LegalMonetaryTotal` :

| Élément `cbc` / clé de `totals` | Libellé | Affichage si absent |
| --- | --- | --- |
| `LineExtensionAmount` | Somme des lignes HT | Ligne omise |
| `AllowanceTotalAmount` | Remises globales | Ligne omise |
| `ChargeTotalAmount` | Frais globaux | Ligne omise |
| `TaxExclusiveAmount` | Total HT | `—` et avertissement |
| `TaxInclusiveAmount` | Total TTC | `—` et avertissement |
| `PrepaidAmount` | Déjà payé / acomptes | Ligne omise |
| `PayableRoundingAmount` | Arrondi | Ligne omise |
| `PayableAmount` | Montant à payer / à créditer | `—` et avertissement |

La ligne récapitulative « TVA » vient du `TaxTotal` retenu, pas de
`LegalMonetaryTotal`. Aucun taux effectif ou total manquant n’est calculé.

Deux métadonnées à la racine du modèle préservent les cardinalités nécessaires
au bulletin, indépendamment des premières valeurs retenues pour la consultation :

| Métadonnée | Chemin compté depuis la racine |
| --- | --- |
| `legalMonetaryTotalCount` | `cac:LegalMonetaryTotal` |
| `payableAmountCount` | `cac:LegalMonetaryTotal/cbc:PayableAmount`, à travers tous les blocs de totaux |

Ces compteurs utilisent `nodes(...).length` : ils comptent les éléments, même
vides ou identiques, avec les chemins directs et les URI de namespaces de la
section 4.3. Les helpers `first`, `value` et `amount` restent inchangés. Leurs
premières valeurs restent consultables ; l’aperçu n’est pas une restitution
exhaustive des doublons présents dans le XML.

### 5.6 Paiement et documents associés

Tous les groupes `cac:PaymentMeans` sont parcourus.

| Champ interne | Chemin relatif au groupe | Libellé |
| --- | --- | --- |
| `code` | `cbc:PaymentMeansCode` | Moyen de paiement connu, sinon code brut |
| `reference` | `cbc:PaymentID` | Communication, avec présentation belge si reconnue |
| `referenceCount` | `cbc:PaymentID` | Nombre d’éléments directs, même identiques ou vides, pour exclure une communication ambiguë du bulletin |
| `account` | `cac:PayeeFinancialAccount/cbc:ID` | Compte / IBAN |
| `accountCount` | Groupes `cac:PayeeFinancialAccount` et leurs `cbc:ID` | Maximum des deux nombres, pour exclure plusieurs comptes ou plusieurs identifiants dans un seul compte |
| `name` | `cac:PayeeFinancialAccount/cbc:Name` | Titulaire |
| `bank` | `cac:PayeeFinancialAccount/cac:FinancialInstitutionBranch/cbc:ID` | Banque / BIC |
| `mandate` | `cac:PaymentMandate/cbc:ID` | Mandat |
| `hasMandate` | Présence de `cac:PaymentMandate` | Exclusion du bulletin même lorsque le mandat est vide |
| `hasCardAccount` | Présence de `cac:CardAccount` | Exclusion du bulletin même si le code indique un virement |

Les conditions de paiement viennent de `cac:PaymentTerms/cbc:Note`. Les champs
du bloc paiement restent visibles même si le bulletin complémentaire est absent.
La reconnaissance d’une communication structurée et le contrôle local de la clé
IBAN servent uniquement à préparer ce bulletin (sections 6.4 et 6.5). Ils ne
vérifient ni l’existence d’un compte, ni son titulaire, ni la validité d’un BIC,
et ne produisent aucun ordre de paiement.

Les groupes racine `cac:AdditionalDocumentReference` alimentent `documents` :
identifiant, description, type, noms des fichiers joints et nombre de liens externes.
Ils sont affichés dans « Documents complémentaires » ; le code `130` est présenté
comme une référence à l’objet facturé. Une référence seule ne déclenche pas d’avertissement.

Seuls les `cbc:EmbeddedDocumentBinaryObject` non vides, sous `cac:Attachment`,
sont comptés comme pièces jointes. Les `cbc:URI` non vides, sous
`cac:Attachment/cac:ExternalReference`, sont comptés séparément comme liens externes.
Ces deux catégories produisent des messages distincts. Le Base64 n’est ni conservé
dans le modèle normalisé ni décodé ; les URL ne sont ni conservées dans ce modèle,
ni affichées sous forme de liens actifs, ni ouvertes. Les métadonnées sont insérées
dans l’aperçu uniquement comme texte.

## 6. Règles de restitution

### 6.1 Montants et dates

`decimal` reconnaît un signe facultatif, des chiffres et une fraction facultative
introduite par un point. Il groupe les milliers par espaces fines insécables
(`U+202F`) et utilise la virgule décimale. `money` ajoute au moins deux décimales,
sans tronquer les décimales supplémentaires, puis une espace insécable (`U+00A0`)
et la devise du montant, ou la devise générale en repli.

| Entrée | Résultat textuel |
| --- | --- |
| Montant `1234.5`, devise `EUR` | `1 234,50 EUR` |
| Montant `-12.10`, devise `EUR` | `-12,10 EUR` |
| Montant `0`, devise `EUR` | `0,00 EUR` |
| Décimal `9007199254740993.123456` | `9 007 199 254 740 993,123456` |
| Montant absent | `—` |

Une valeur non vide qui ne correspond pas au motif numérique reste affichée comme
texte d’origine. Le lecteur ne vérifie pas qu’un montant est un décimal UBL valide,
ni que toutes les devises sont cohérentes. Une chaîne `0` est une valeur présente,
elle ne doit pas être confondue avec une donnée manquante.

`date` transforme seulement la forme `AAAA-MM-JJ` en `JJ/MM/AAAA`. Elle ne contrôle
pas la validité calendaire et ne réalise aucune conversion de fuseau horaire.

### 6.2 Notes de crédit

La racine `CreditNote` change le titre, le chemin des lignes et des quantités, ainsi
que le libellé final « Montant à créditer ». Les signes des montants et quantités
ne sont jamais inversés. Une facture négative reste une `Invoice` affichée comme
facture ; un code type particulier n’entraîne pas de présentation spécialisée.

### 6.3 Libellés et données absentes

Les tables de libellés sont locales à `app.js` :

- Unités reconnues : `C62`, `H87`, `HUR`, `DAY`, `MON`, `KGM`, `MTR`, `MTK`, `LTR`,
  `KWH`, `XPP`.
- Catégories fiscales reconnues : `S`, `Z`, `E`, `AE`, `K`, `G`, `O`, `L`, `M`.
- Moyens de paiement reconnus : `10`, `30`, `42`, `48`, `49`, `58`, `59`.

Ces listes sont un sous-ensemble d’affichage et ne constituent pas des listes de
validation exhaustives. Un code non traduit reste visible sous sa forme brute.

Les avertissements couvrent une devise absente ou inhabituelle, l’absence du total
TVA dans la devise de facture, les trois totaux clés absents, le nom manquant du
fournisseur ou du client, les pièces jointes et liens externes non ouverts, et les lignes sans nom, quantité
ou montant. D’autres absences peuvent se traduire par un tiret ou l’omission du
champ sans avertissement spécifique.

### 6.4 Communication structurée belge

`paymentReference(reference, account)` retourne `{ text, structured }`. Une
communication belge reconnue est présentée sous la forme
`+++ddd/dddd/ddddd+++` ; la référence déjà présentée sous cette forme est conservée.
La reconnaissance repose sur douze chiffres et leur clé de contrôle : les deux
derniers chiffres doivent correspondre au reste modulo 97 des dix premiers,
avec `97` lorsque ce reste est nul. Les zéros initiaux sont conservés.

Une référence brute de douze chiffres n’est interprétée ainsi que dans le contexte
d’un IBAN belge valide, identifié par le préfixe `BE` et sa clé de contrôle. Les
séparateurs usuels (espaces, barres obliques, points et tirets) sont tolérés. Un numéro de facture, une
référence étrangère ou une communication dont la clé ne correspond pas reste un
texte libre. La reconnaissance de la communication ne remplace pas le contrôle
de l’IBAN effectué séparément pour l’admissibilité du bulletin.

Le format et le calcul de clé proviennent des
[conditions Febelfin pour proposer des virements](https://febelfin.be/fr/themes/numerisation-et-innovation/regelgeving-voorwaarden/conditions-pour-proposer-des-virements).
L’application conserve le texte source en mémoire ; cette présentation n’effectue
aucune écriture dans le XML d’origine.

### 6.5 Bulletin d’aide au paiement

L’admissibilité du bulletin ajouté à la fin de la facture est évaluée dans la
fonction interne commune `assessTransfer`, qui fournit les données du virement ou une raison
d’exclusion. `transferDetails(data)` conserve son contrat public historique :
un objet si le paiement est admissible, `null` sinon. Toutes les conditions
suivantes doivent être réunies :

| Condition | Règle |
| --- | --- |
| Document | Facture `Invoice`, jamais une note de crédit |
| Devise | Facture et montant à payer en EUR, sans conversion |
| Cardinalités des totaux | Aucun compteur `legalMonetaryTotalCount` ou `payableAmountCount` supérieur à 1 |
| Montant | `LegalMonetaryTotal/PayableAmount` strictement positif, représentable exactement en euros et centimes, sans arrondi ni recalcul |
| Moyen de paiement | Un seul groupe `PaymentMeans`, un seul compte bénéficiaire et un seul identifiant bancaire |
| Communication | `referenceCount` du moyen de paiement inférieur ou égal à 1 ; une communication absente reste permise pour un virement explicite |
| Compte | Un IBAN dont la forme et la clé modulo 97 sont valides |
| Bénéficiaire | Un nom disponible selon la priorité ci-dessous |
| Code | `30`, `58` ou `42` ; code `1` ou absent seulement avec un compte `BE` et une communication structurée belge valide |
| Exclusions | Aucun prélèvement, mandat, carte ou paiement en espèces ; la présence de `PaymentMandate` ou `CardAccount` suffit à exclure le bulletin |

Un montant nul, négatif, absent ou nécessitant un arrondi, une autre devise,
plusieurs moyens de paiement, plusieurs comptes ou plusieurs identifiants dans
un même compte empêchent l’affichage du bulletin. Un `CardAccount` présent avec
un code de virement reste exclu. Le bloc paiement général reste disponible. Le cas du code `1` repose
sur le contexte belge complet : ce code seul n’est pas assimilé à un virement.

Les trois contrôles de cardinalité ajoutés en v0.1.8 utilisent strictement
`> 1`, sans imposer de compteur aux objets construits manuellement. Après le
type de document et la devise, les blocs de totaux sont contrôlés, puis les
montants à payer ; après la sélection du seul moyen de paiement, ses
communications sont contrôlées. Les motifs correspondants sont :

| Compteur supérieur à 1 | Motif |
| --- | --- |
| `legalMonetaryTotalCount` | La facture contient plusieurs blocs de totaux ; aucun n’est choisi automatiquement. |
| `payableAmountCount` | La facture contient plusieurs montants à payer ; aucun n’est choisi automatiquement. |
| `referenceCount` | Le moyen de paiement contient plusieurs communications de paiement ; aucune n’est choisie automatiquement. |

`transferDetails` et `febelfinDetails` partagent ces exclusions. Aucun montant ni
texte n’est fusionné, corrigé ou réécrit. Ces contrôles ciblés du bulletin ne
remplacent pas une validation complète XSD/Schematron Peppol.

`febelfinDetails(data)` reprend aussi la raison des exclusions préalables. Pour
un document déjà lu, elle renvoie toujours un objet de résultat ; une exclusion
du type de document, de la devise, des moyens de paiement, de l’IBAN, du montant
ou du bénéficiaire produit `{ transfer: null, reason }`. L’interface affiche
« Bulletin de virement indisponible » et la première raison rencontrée. Elle
n’affiche pas une liste cumulative de motifs et ne transforme pas cette
indisponibilité en erreur de lecture XML. Une note de crédit, une facture en
USD ou un paiement en espèces reste consultable normalement.

Le nom du bénéficiaire provient en priorité de `PayeeParty`, puis du titulaire
du compte (`PayeeFinancialAccount/Name`), puis du fournisseur. L’adresse doit
appartenir à la partie retenue ; l’adresse du fournisseur n’est pas reprise
lorsque le titulaire du compte est différent. Une adresse absente n’est pas inventée.
Le montant est celui qui reste à payer dans le XML, jamais le total TTC avant
acompte. Le bulletin ne corrige aucune donnée financière.

#### Contraintes du gabarit

Pour un paiement admissible, `febelfinDetails(data)` vérifie ensuite les
contraintes du gabarit. Cette fonction ne modifie ni
le modèle reçu, ni les résultats de `transferDetails`, ni le fichier XML. Elle
prépare un objet `fields` réservé à la présentation, ou une raison expliquant
pourquoi le bulletin ne peut pas être produit sans perte d’information.

| Champ | Règle de présentation |
| --- | --- |
| `beneficiary` | Nom en majuscules, 26 caractères affichés au maximum, accents conservés |
| `street` | Rue, complément et lignes d’adresse joints par une espace, 26 caractères affichés au maximum |
| `locality` | Pays, code postal et ville joints par une espace, 26 caractères affichés au maximum |
| `account` | IBAN contrôlé ; caractères placés dans les cases sans espaces de séparation |
| `bank` | BIC absent ou conforme à la forme de 8 ou 11 caractères, en majuscules ; aucun BIC n’est inventé |
| `reference` | Communication structurée valide au format `+++ddd/dddd/ddddd+++`, ou communication libre en majuscules de 34 caractères au maximum |
| `euros`, `cents` | Huit chiffres euros au maximum, alignés à droite, et exactement deux centimes ; valeur maximale représentable `99999999.99` |
| `code` | `03` pour une communication structurée, `02` pour une communication libre ou absente |

Les noms et adresses acceptent les lettres latines et leurs accents, les chiffres
et la ponctuation usuelle admise par le lecteur. Les caractères de contrôle,
les alphabets non latins et les séquences ressemblant à une entité non décodée
empêchent la génération du bulletin. La communication libre se limite aux lettres
`A` à `Z`, aux chiffres, aux espaces et aux signes `+`, `-`, `/`, `=`. La lettre
`X` appartient à l’alphabet autorisé. Ces contrôles portent sur la présentation
en majuscules ; une conversion de casse qui augmente la longueur reste soumise
à la même capacité.

Le comptage et le placement utilisent tous deux `formCharacters(text)` après
la mise en majuscules de la copie de présentation. Cette fonction regroupe une
lettre latine et ses accents combinants dans le même caractère affiché. Ainsi,
`É` précomposé et `E` suivi de l’accent combinant U+0301 consomment chacun une
case. Un nom, une rue ou une localité de 26 caractères affichés est admis en NFC
comme en NFD ; 27 sont refusés. Les espaces conservent leur case. Ce découpage
n’applique aucune normalisation Unicode au texte : le XML et le modèle gardent
exactement leur représentation initiale.

Une région postale ne possède pas de zone distincte dans ce gabarit : sa présence
empêche le bulletin plutôt que de la supprimer. Si une adresse existe sans ses
composants `postal`, elle n’est pas réinterprétée à partir de lignes libres.
Une adresse absente reste vierge. L’adresse d’un fournisseur n’est jamais prêtée
à un autre titulaire de compte.

Lorsqu’un champ ne tient pas ou ne respecte pas ces règles, l’interface affiche
la raison et conserve l’aperçu de facture et ses informations de paiement.
Elle n’utilise ni troncature, ni abréviation, ni réduction de taille des caractères.
Le décodage XML normal reste unique : `&amp;apos;` devient le texte littéral
`&apos;`, qui n’est pas transformé ensuite en apostrophe. Ce comportement préserve
les erreurs éventuelles de l’émetteur au lieu de les corriger silencieusement.

#### Géométrie, typographie et origine

Le bulletin est un SVG local inséré dans le DOM, avec un repère de
**210 × 101,6 unités**, correspondant à **210 × 101,6 mm à l’impression**.
Son décor est reconstruit à partir du modèle du guide public Febelfin. Le choix
de suivre les cases est autorisé au § 2.1, page 4 du guide ; ce choix renvoie
aux règles de remplissage manuel du § 3, page 7. Chaque caractère occupe donc
une case, y compris dans l’IBAN et la communication.

Le décor et les données utilisent une même grille géométrique. Pour chaque
case, le texte est placé à son centre horizontal et vertical avec
`text-anchor="middle"` et `dominant-baseline="central"`. Un caractère accentué
et ses éventuels signes combinants forment un seul graphème, conservé dans une
même case. Les espaces des champs textuels réservent leur position sans encre.

| Zone | Répartition dans la grille |
| --- | --- |
| Montant EUR | Huit cases ; chiffres alignés à droite, cases initiales inutilisées vides |
| Montant CENT | Deux cases toujours remplies, y compris `00` |
| IBAN bénéficiaire | 34 cases ; caractères depuis la première, sans espaces entre les groupes ; le décor conserve les repères de groupement |
| BIC bénéficiaire | Onze cases ; huit ou onze caractères depuis la première, ou zone vide si le BIC est absent |
| Nom, rue et localité bénéficiaire | 26 cases par ligne ; un graphème par case, espaces inclus comme cases vides |
| Communication | 34 cases ; texte depuis la première case, avec chaque `+`, `/` ou espace à sa place |
| Code `02` / `03` | Deux cases ; un chiffre centré dans chacune |

Les données sont noires, en police système monospace `Courier New` avec des
replis locaux, en majuscules et sans italique, à 4,6 mm de corps (environ
13,04 points). Le code `02` / `03` utilise un corps fixe de 4,4 mm pour ses
cases plus étroites. Ces tailles sont fixes : elles ne sont pas ajustées à la
longueur du texte. La position vient de chaque case et le rendu des glyphes
dépend aussi des polices disponibles. Le XML et le modèle ne sont pas modifiés
par cette répartition visuelle.

Le repère `T` est un tracé vectoriel OCR-B à 10 points, intégré directement dans
le SVG pour éviter une dépendance aux polices installées. Il conserve son
positionnement à 205,8 mm du bord gauche, avec son pied à 45,2 mm du bord
supérieur, soit 56,4 mm du bord inférieur. Le contour provient
de `ocrb10.sfd` du paquet [OCR-B Outline sur CTAN](https://ctan.org/tex-archive/fonts/ocr-b-outline),
de Z. Wagner d’après les fontes METAFONT de Norbert Schwarz. Le README de ce
paquet autorise l’utilisation, la modification et la distribution sans
limitation. Seul le contour nécessaire est inclus ; aucune fonte complète
n’est chargée ni téléchargée à l’exécution.

Le fond saumon, les traits et les mentions rouges approchent à l’écran le
PMS OCR Warm Red et son fond à 20 % : rouge `#ff3617`, fond `#ffd7d1` et cases
teintées `#ffebe8`. Ces valeurs résultent d’une conversion RVB simple des
proportions CMJN. La représentation RVB d’un navigateur n’est
pas une garantie colorimétrique d’impression. Le guide autorise une quadrichromie
à 79 % de magenta et 91 % de jaune ; les propriétés physiques du papier, la
trame et les encres ne sont pas pilotées par l’application.

La date d’exécution, les coordonnées du donneur d’ordre et les signatures sont
laissées vides. La date limite de paiement de la facture ne devient pas une
instruction bancaire d’exécution ; elle reste affichée hors du formulaire.

Sources : [guide Febelfin, version 1.3](https://febelfin.be/media/pages/publicaties/2021/het-formulier-voor-een-europese-overschrijvingsopdracht/2262359393-1731507689/copy-formulaire-pour-un-ordre-de-virement-europeen.pdf)
et [page des fichiers techniques d’impression](https://febelfin.be/fr/themes/numerisation-et-innovation/regelgeving-voorwaarden/fichiers-techniques-d-impression).
Les fichiers maîtres s’obtiennent sur demande à Febelfin ; le catalogue public
contient des spécimens. Le décor reconstruit n’est donc pas présenté comme un
fichier maître officiel ni comme un formulaire bancaire homologué. Aucun ordre
de paiement n’est transmis. La reconnaissance par les applications bancaires
reste à vérifier par des essais réels, sans exécuter de paiement de test.

## 7. Sécurité et confidentialité

### 7.1 Frontières de confiance

Le XML et le nom du fichier sont considérés comme du texte non fiable. La page
créée par le projet est le composant de confiance chargé de les lire. Le modèle
XML n’est pas inséré directement dans le document HTML.

| Mesure implémentée | Effet et limite |
| --- | --- |
| Création d’éléments puis affectation par `textContent` | Les noms, notes et descriptions ne deviennent pas du HTML actif |
| Refus préalable de `DOCTYPE` et `ENTITY` | Pas de traitement de DTD ou d’entités personnalisées ; les entités XML usuelles restent lisibles |
| Aucun chargement des URL ou pièces jointes du XML | Pas de récupération automatique de ressources indiquées dans la facture |
| Limites de taille et de lignes | Réduction de la charge admise ; aucune limite spécifique de profondeur XML |
| Absence de `fetch`, stockage web, analytics ou base applicative | Aucun envoi ou archivage de facture par le code applicatif |
| `.gitignore` exclut `private/` et les `.env` réels | Prévention de versionnement accidentel, pas contrôle d’accès au système de fichiers |

Le test lexical des DTD est volontairement conservateur : il peut aussi refuser
une mention de ces déclarations dans un commentaire ou une section CDATA.

### 7.2 Politique de contenu

La balise `meta` de la page source `index.html` déclare la politique suivante.

```text
default-src 'self'; script-src 'self'; style-src 'self';
img-src 'self' data:; connect-src 'none'; object-src 'none';
base-uri 'none'; form-action 'none'
```

Dans le HTML autonome, le build calcule l’empreinte SHA-256 de chaque bloc
JavaScript et CSS et l’inscrit dans `script-src` ou `style-src`. Le navigateur
applique ainsi la politique aux blocs intégrés. L’icône et la mascotte utilisent
des URL `data:` autorisées par `img-src`.

`connect-src 'none'`
interdit les connexions programmatiques couvertes par cette directive ; les objets
embarqués, changements de base et soumissions de formulaires sont également bloqués.
Cette politique complète l’insertion textuelle, sans remplacer la sécurité du
navigateur ou les contrôles de l’hébergeur. Elle ne promet pas de contrôler toutes
les activités réseau du navigateur, ses extensions ou son environnement hôte.

### 7.3 Conservation des données

Le code ne conserve pas la facture dans `localStorage`, `sessionStorage`, IndexedDB
ou un service worker. Recharger ferme le parcours courant sans restauration
applicative. En revanche, le nom/numéro peuvent apparaître dans l’interface et le
titre de l’onglet ; l’utilisateur peut imprimer ou enregistrer le résultat. La
visionneuse ne contrôle ni ces exports, ni l’historique ou les mécanismes internes
du navigateur.

Le serveur local n’implémente pas de téléversement : il ne lit pas de corps de
requête pour enregistrer ou convertir une facture. La version hébergée possède
un contrôle d’accès Sites distinct du traitement de la facture. Charger une page
hébergée implique des requêtes pour l’application et son accès, même si le contenu
du XML reste traité localement par le lecteur.

## 8. Interface, accessibilité et impression

L’interface comporte deux sections d’une même page, pilotées par `hidden`. Aucun
routeur n’est utilisé et le document ouvert n’est pas placé dans l’URL.

Le pied de page rapproche le numéro de version installé d’un lien « GitHub · Versions »
vers les [versions publiées](https://github.com/BernardDeSaedeleer/peppol-viewer/releases).
La comparaison est manuelle ; aucun appel réseau ne vérifie les mises à jour.
Le lien ouvre un nouvel onglet avec `noopener noreferrer`. Le logo GitHub est
un SVG intégré au HTML, issu de Primer Octicons ; sa notice MIT est conservée
dans un commentaire de `index.html` et concerne uniquement cette icône.

| Élément | Mise en œuvre |
| --- | --- |
| Clavier | Boutons natifs pour sélectionner et imprimer, focus visible sur les boutons |
| Erreurs | `role="alert"` sur `#error` |
| Annonces | `role="status"`, `aria-live="polite"` sur une zone visuellement masquée |
| Aperçu | Article doté d’un libellé et de `tabindex="-1"` pour le focus programmatique |
| Tableau des lignes | Légende masquée et en-têtes `scope="col"` |
| Mobile | Réorganisation à 700 px, adaptation supplémentaire à 380 px, tableau défilant |
| Typographie | Polices système de repli ; aucun téléchargement de police |

Ces dispositifs sont présents dans le code. Ils ne constituent pas un audit
d’accessibilité ni une vérification avec lecteur d’écran.

Le bouton « Imprimer / PDF » appelle uniquement `window.print()`. L’utilisateur
choisit son imprimante ou l’enregistrement PDF dans la boîte de dialogue.

Les règles CSS demandent du papier A4 avec une marge de 12 mm en haut et de
16 mm en bas pour la numérotation. Les marges horizontales de `@page` sont nulles
depuis la v0.1.6 : le conteneur du contenu de facture ajoute 12 mm à gauche et à
droite, ce qui conserve ses **186 mm de largeur utile** tout en laissant au
bulletin sa largeur complète de 210 mm. Les pieds de page restent décalés de
12 mm des bords latéraux. Les règles retirent la barre
d’actions, l’accueil, les décorations et les messages d’erreur, conservent les
avertissements, réactivent l’affichage complet du tableau et demandent la répétition
de ses en-têtes. Les lignes et les totaux utilisent `break-inside: avoid-page`,
avec les alias `page-break-*` pour les moteurs plus anciens. Le récapitulatif
n’est plus indivisible : un long commentaire TVA peut continuer sur une autre page.
Les titres restent associés au contenu suivant ; les notes longues utilisent
`orphans` et `widows` plutôt qu’une interdiction de coupure de tout le paragraphe.

Le bulletin d’aide au paiement est placé après les autres sections de la facture.
La v0.1.6 impose un saut de page avant ce bloc et demande de le garder entier.
Le SVG imprimé mesure 210 × 101,6 mm, sans repli mobile des champs ni réduction
automatique par les styles. À l’écran, il est réduit proportionnellement à
l’espace disponible. Les deux paragraphes de consignes et de référence sous le
bulletin sont absents du DOM, à l’écran comme à l’impression. Les instructions
restent dans la documentation et le mode d’emploi : imprimer à **100 % / Taille
réelle**, en A4 portrait, couleur et recto uniquement. Le
réglage « Ajuster à la page » modifierait les dimensions attendues ; les marges
matérielles d’une imprimante peuvent également rogner les bords. Le décor
commence à environ 2,17 mm du bord latéral ; une imprimante non bord à bord
peut donc le couper. Réduire le formulaire pour compenser ce rognage ferait
perdre les dimensions prescrites.

Les réglages de la boîte de dialogue restent sous le contrôle de l’utilisateur.
Un PDF ou un exemplaire papier doit être mesuré pour confirmer la taille réelle
sur une combinaison de navigateur et d’imprimante donnée. Les contrôles de la
v0.1.6 figurent en section 10.4. Le PDF historique de la v0.1.5, décrit en
section 10.3, ne valide pas la géométrie du nouveau gabarit. Les mesures de la
v0.1.8 sous Chromium/Windows, leurs tolérances et la réserve sur le fond blanc
figurent en section 10.5 ; elles ne valident pas une imprimante physique. Les observations
historiques ci-dessous concernent la v0.1.2.

Les zones `@bottom-left` et `@bottom-right` ajoutent le nom de l’application et
« Page x / y ». Leur prise en charge est documentée pour
[Chrome à partir de la version 131](https://developer.chrome.com/blog/print-margins).
Les navigateurs ne prenant pas en charge ces zones continuent à imprimer la facture
sans ce pied de page. Désactiver les en-têtes/pieds automatiques du navigateur pour
éviter l’ajout de la date, du titre et de l’URL.

Les montants, devises, quantités et en-têtes restent sur une seule ligne. Le tableau
réserve aux colonnes numériques la largeur nécessaire à leur contenu ; les
descriptions utilisent l’espace restant et peuvent revenir à la ligne. Les règles
de mise en page mobile sont limitées au média `screen` pour ne pas modifier l’A4.
Les libellés de TVA tels que « Exonération » ne sont jamais coupés, à l’écran comme
sur papier. Le symbole pour cent est relié au taux par une espace insécable.

Contrôle du 20 octobre 2026 : les six exemples ont été rendus dans le navigateur
avec les styles d’impression à la largeur A4 (186 mm utiles), sans débordement
horizontal. Le libellé « Exonération » tient sur une ligne à l’écran et en A4.
Un contrôle complémentaire a été effectué le même jour sur le PDF natif fourni
pour `05-facture-longue-48-lignes.xml` (facture `DEMO-2026-005`, version 0.1.2).
Le fichier comporte cinq pages A4 portrait ; ses métadonnées indiquent le producteur
`Microsoft: Print To PDF`. Les cinq pages ont été rendues et inspectées visuellement :

| Page | Contenu constaté |
| --- | --- |
| 1 | En-tête de facture, parties, références et lignes 1 à 9 |
| 2 | Lignes 10 à 23, en-têtes de colonnes répétés |
| 3 | Lignes 24 à 37, en-têtes de colonnes répétés |
| 4 | Lignes 38 à 48, en-têtes répétés, détail TVA et totaux regroupés |
| 5 | Paiement et notes, avec un espace blanc important sous ces blocs |

Aucune ligne tronquée, coupée entre deux pages ou manquante n’a été observée.
Les taux `21 %` restent sur une ligne, les montants ne débordent pas et les pieds
de page affichent correctement `Page 1 / 5` à `Page 5 / 5`. Le montant à payer
reste groupé avec les autres totaux en page 4. Le paiement et les notes occupent
une page distincte ; ce cas ne permet pas de conclure à une pagination minimale.

Ce contrôle valide le rendu observé de cet exemple, pas tous les navigateurs ni
tous les documents. La version du navigateur et les réglages exacts d’impression
ne sont pas consignés dans le PDF. Le cas « Exonération » reste contrôlé à l’écran
avec les styles A4, sans export PDF natif de cet exemple.

Le navigateur reste responsable de la pagination ; un bloc plus grand qu’une page
ne peut pas toujours rester indivisible. Le nom de fichier PDF, les en-têtes/pieds
de page et les options d’impression ne sont pas pilotés par le code. La note sous
l’aperçu sur l’absence de certification est masquée à l’impression.

## 9. Intégration WebMCP facultative

Cette section documente l’API expérimentale telle qu’utilisée par le code ; elle
n’affirme pas sa disponibilité dans tous les navigateurs.

Au chargement, `app.js` vérifie `document.modelContext?.registerTool`. Si elle est
disponible, l’application enregistre un seul outil `open_peppol_xml` :

| Propriété | Valeur / comportement |
| --- | --- |
| `xml` | Chaîne requise ; `maxLength` déclaré à `MAX_BYTES` dans le schéma |
| `filename` | Chaîne facultative, 255 caractères au maximum ; défaut `facture.xml` |
| Propriétés supplémentaires | Refusées par le schéma et le contrôle explicite |
| `readOnlyHint` | `false` : l’appel remplace l’état visible |
| `untrustedContentHint` | `true` : le XML provient d’une entrée externe |
| Action | Appel du même `showXml` que pour les fichiers |
| Résultat | `{ type: 'invoice' ou 'credit_note', lineCount, warningCount }` |
| Échec d’entrée | Exception ; l’échec de parsing conserve l’aperçu précédent |

Le schéma mesure une longueur de chaîne ; le lecteur contrôle aussi les octets de
la représentation UTF-8. Ces deux limites ne sont pas interchangeables. Cette
entrée reçoit déjà du texte et ne passe pas par `decodeXml`.

L’enregistrement utilise un `AbortController`, annulé à l’événement `pagehide`.
Une API absente ou un échec d’enregistrement ne bloque pas la lecture par fichier.
Il n’y a pas de polyfill ni de mécanisme spécifique de réenregistrement au retour
depuis le cache de navigation. Le contrat est testé dans l’adaptateur Node.
Le 30 octobre 2026, l’ouverture de l’exemple 07 par WebMCP natif a réussi dans le
navigateur intégré ; ce contrôle ponctuel ne valide pas tous les navigateurs ni
les reprises depuis le cache de navigation.

## 10. Tests et niveau de vérification

### 10.1 Suite automatisée

La suite s’exécute avec le lanceur natif `node:test`. Les résultats de la
v0.1.6 figurent en section 10.4. Le résultat historique du 30 octobre 2026 était de
**37 tests passants** pour la v0.1.5 : 14 pour le lecteur XML, 11 pour le paiement,
10 pour l’application et 2 pour la synchronisation des versions. Les commandes reproductibles se
trouvent dans la section exploitation.

| Groupe | Couverture présente |
| --- | --- |
| Facture de référence | Parties, deux lignes, quantités et montants attendus indépendants |
| Note de crédit | Nature du document, quantité créditée et montant d’origine |
| Ajustements | Remises, frais, acompte, plusieurs catégories TVA |
| Documents complémentaires | Référence seule sans avertissement, fichiers/liens comptés séparément, champs vides ou namespace étranger ignorés, métadonnées rendues comme texte |
| Devises et exonération | GBP, montant TVA nul et motif d’exonération |
| Namespaces | Préfixes renommés, URI incorrecte refusée |
| TVA comptable distincte | Un total USD ne remplace pas la TVA EUR de facture |
| Formatage | Grande précision décimale, valeur négative, zéro et valeur absente |
| Communications belges | Clé modulo 97, clé `97`, zéros initiaux, séparateurs usuels, références libres ou invalides conservées |
| Bulletin | Codes admis, contexte belge du code `1` ou absent, montant exact, priorité du bénéficiaire et de son adresse |
| Exclusions du bulletin | Avoirs, devises, montants non admissibles, IBAN invalide, mandats même vides, cartes même avec code de virement, groupes de comptes ou identifiants bancaires multiples |
| Cardinalités du bulletin | Blocs de totaux, montants à payer sur leur chemin complet et communications multiples ; éléments vides ou identiques comptés, préfixes renommés, namespaces étrangers ignorés, virement explicite sans communication conservé |
| Gabarit Febelfin | Limites 26/27 caractères, 34/35 caractères, huit chiffres euros, BIC, caractères incompatibles, composants d’adresse et absence de mutation d’un modèle gelé |
| Entrées refusées | Vide, XML mal formé, format inconnu, profil différent, DTD, dépassement de taille |
| Encodages | UTF-8, UTF-16 LE, ISO-8859-1 déclaré et octets invalides |
| Données incomplètes | Total payable absent et bloc de totaux absent |
| Application | Outil enregistré, aperçu mis à jour, entrée invalide sans remplacement |
| Rendu du bulletin | Communication cohérente avec le bloc paiement, bulletin en fin de document, suppression lors d’un remplacement, données non interprétées comme balises |
| Injection | Balises dans le fournisseur et le nom de fichier restant du texte |
| Événements | Dépôt simulé, refus de plusieurs fichiers, délégation de l’impression |

Les fixtures et leur provenance sont documentées dans
[tests/fixtures/README.md](../tests/fixtures/README.md). Quatre fichiers XML
proviennent de l’archive OpenPeppol de mai 2026 ; `payment-cardinality.xml` est
une fixture fictive dédiée au contrôle du bulletin. Aucun document personnel n’est
nécessaire à l’exécution des tests.

L’adaptateur de `tests/app.test.mjs` fournit un DOM minimal et simule des méthodes
comme `focus`, `click` et `window.print`. Le parseur de test traite les erreurs
différemment du `DOMParser` natif. Ces tests vérifient le code applicatif, pas la
compatibilité réelle de toutes les API navigateur.

### 10.2 Vérifications manuelles restantes

Les contrôles suivants restent à réaliser et à consigner avec la version du
navigateur, le document utilisé et le résultat obtenu :

1. Sélection native et glisser-déposer réels, réouverture du même fichier,
   annulation, erreur après un aperçu et ouvertures rapprochées.
2. Lisibilité avec noms longs, descriptions multilignes, montants élevés,
   plusieurs taux et codes inconnus.
3. Navigation clavier, annonces d’erreur au lecteur d’écran et zoom à 200 %.
4. Étendre le contrôle mobile de l’exemple 07 aux autres documents et au
   défilement des tableaux larges sans perte d’information.
5. Compléter le contrôle PDF natif des 48 lignes consigné en section 8 avec des
   factures courtes, une exonération, des avertissements, une note de crédit et
   des descriptions très longues, dans les navigateurs visés.
6. Étendre l’ouverture directe en `file://` aux navigateurs de bureau visés,
   notamment par double-clic, et compléter les parcours HTTP local et Sites.
   Le parcours automatisé Chromium sous Windows est consigné en section 10.5.
7. Étendre le contrôle WebMCP natif à d’autres navigateurs compatibles et aux
   reprises depuis le cache de navigation.
8. Charge près des limites de taille/lignes et XML fortement imbriqué.
9. Taille physique 210 × 101,6 mm du bulletin à 100 %, positions des données,
   couleurs et absence de rognage avec les imprimantes visées. Les mesures du
   fichier PDF v0.1.8 ne remplacent pas cette vérification sur papier.
10. Reconnaissance du bulletin dans les applications bancaires visées, en
    comparant montant, bénéficiaire, IBAN et communication au XML sans valider
    de paiement. Consigner application, version, appareil et résultat.

La suite ne couvre pas exhaustivement les encodages, la limite exacte de 2 000
lignes, les courses asynchrones ou chaque branche d’erreur. Un build réussi ou les
tests passants ne remplacent pas ces vérifications.

### 10.3 Contrôles réalisés pour la v0.1.5

Contrôles du **30 octobre 2026**, en complément des 37 tests automatisés :

| Contrôle | Résultat et portée |
| --- | --- |
| Écran sur ordinateur | Exemple `07-bulletin-virement.xml` ouvert et inspecté dans le navigateur intégré ; bulletin présent en fin de document |
| Largeur mobile | Même exemple avec un viewport de 390 × 844 pixels ; `clientWidth` et `scrollWidth` mesurés à 375 pixels, sans débordement horizontal |
| Accessibilité | L’arbre d’accessibilité expose les valeurs complètes ; les cases décoratives sont masquées par `aria-hidden`. Aucun audit complet avec lecteur d’écran n’a été effectué |
| WebMCP natif | Ouverture de l’exemple 07 réussie dans le navigateur intégré |
| Facture privée | Vérification locale par le parseur de la communication, du montant, du bénéficiaire et du BIC ; aucune copie partagée |
| Distribution | Archive ZIP créée et vérifiée : six fichiers dans la structure `index.html` / `assets`, identiques au build ; empreinte SHA-256 de l’archive calculée |
| PDF natif | PDF privé fourni par l’utilisateur, trois pages A4 portrait produites par Microsoft Print To PDF : seize lignes sur les pages 1–2, bulletin entier en page 3, aucune coupure ni superposition observée |

Après une tentative d’impression automatisée sans résultat exploitable,
l’utilisateur a fourni son PDF natif le 30 octobre 2026. Les trois pages ont été
rendues en images et inspectées. L’en-tête du tableau est répété en page 2 ; les
totaux, le paiement et les notes restent lisibles. Le bulletin occupe seul le haut
de la page 3, sans coupure, avec fond saumon, repères rouges et police monospace.
L’espace libre de la page 2 ne permettait pas d’y placer le bulletin entier.
La numérotation « Page 1 / 3 » à « Page 3 / 3 » est correcte. Le montant, le
bénéficiaire, l’IBAN, le BIC, l’échéance et la communication structurée du bulletin
correspondent au XML source.

Les métadonnées indiquent Microsoft Print To PDF, mais pas la version du
navigateur ni ses réglages exacts. L’extraction du texte par `pypdf` ne produit
pas de texte sur cet exemplaire ; le contrôle du rendu est donc visuel. Ce
résultat valide cette facture multipage, pas tous les documents ou navigateurs.
Les contrôles historiques de la v0.1.2 en section 8 gardent leur portée propre.

Les constats ci-dessus portent sur les documents contrôlés, sans validation générale des
navigateurs. La vérification de la facture privée porte sur la restitution des
valeurs, pas sur une authentification du bénéficiaire ou des coordonnées bancaires.
Ni son XML, ni un PDF ou une capture contenant ses données ne sont ajoutés au
dépôt, à une distribution ou à une publication. Les tests partagés utilisent des
données fictives ou des exemples publics.

### 10.4 Vérifications de la v0.1.6

La v0.1.6 a été préparée à partir de la dernière version GitHub alors publiée,
la v0.1.5, et conserve
les contrôles antérieurs comme historique. Les résultats ci-dessous concernent
le nouveau gabarit ; aucune compatibilité bancaire n’est déduite du seul respect
des dimensions CSS ou du passage des tests Node.

Contrôles du **31 octobre 2026**, après le centrage de tous les champs dans leurs
cases, la suppression des deux paragraphes sous le bulletin et les compléments
sur les raisons d’exclusion et le comptage commun des caractères accentués :

| Contrôle | Résultat et portée |
| --- | --- |
| Tests automatisés | **57 tests sur 57 passent** : 14 lecteur XML, 21 paiement, 20 application et 2 construction/version |
| Construction | Build réussi après les derniers compléments ; contrôle `git diff --check` sans erreur |
| Conservation des valeurs | Tests ajoutés sur un modèle gelé, les accents, les entités littérales, les limites de champs et l’association du bénéficiaire à sa propre adresse |
| Centrage par case | Position de chaque graphème comparée au centre du rectangle correspondant ; débuts des rangées, alignement du montant à droite, nom de 26 caractères, communication de 34 caractères, code `02` et IBAN étranger de 22 caractères vérifiés |
| Accents décomposés | Une lettre et son accent combinant en NFD restent dans la même case, sans modification de la source |
| Exclusions et limites dans le navigateur | **16 scénarios supplémentaires sur 16 réussissent** : messages d’exclusion présents, valeurs intégrales conservées, nom admis à 26 caractères affichés et refusé à 27 en NFC/NFD, adresse de 26 caractères en NFD, cellules exactes, absence d’erreur et de débordement horizontal |
| Remplacement du document | Le motif d’indisponibilité disparaît au retour à une facture admissible |
| Écran sur ordinateur | Exemple `07-bulletin-virement.xml` réouvert et inspecté avec le centrage par case ; aucun paragraphe de commentaire sous le bulletin |
| Largeur mobile | Même exemple réinspecté à 390 × 844 pixels ; `clientWidth = scrollWidth = 375` pixels, proportions conservées sans débordement horizontal ; aucun paragraphe de commentaire sous le bulletin |
| XML privé | Contrôle local d’un document de 16 lignes : gabarit admissible, fichier et modèle comparés inchangés ; les textes littéraux `&apos;` restent tels quels ; aucune donnée de facture partagée |
| PDF natif et taille réelle | La commande Imprimer / PDF du navigateur intégré n’a pas produit de PDF exploitable. Dimensions 210 × 101,6 mm, positions et absence de coupure restent à vérifier sur une sortie native de la v0.1.6 |
| Impression papier | À vérifier à 100 % avec mesure physique, couleurs et recto uniquement |
| Reconnaissance bancaire | Non testée ; aucun paiement exécuté |

Les contrôles écran ne valident pas la taille physique sur papier. Le PDF natif,
l’impression à 100 % et le scan bancaire restent les vérifications nécessaires
avant d’annoncer ces usages comme validés. L’absence de résultat exploitable dans
le navigateur intégré ne démontre pas un échec de l’impression dans les autres
navigateurs.

Les fichiers de facture privés restent locaux. Les exemples, captures et
éventuels documents partagés doivent utiliser uniquement des données fictives
ou les spécimens publics déjà documentés.

### 10.5 Vérifications de la v0.1.8

#### Contrôles initiaux du 4 décembre 2026

Contrôles du **4 décembre 2026**, sur une branche issue de `main` GitHub
au commit `df30addb111d157ec115d01d940c49a4f4f6ff7a` (v0.1.7) :

| Contrôle | Résultat et portée |
| --- | --- |
| Tests automatisés | **75 tests sur 75 passent** : 19 lecteur XML, 30 paiement, 24 application et 2 construction/version ; même résultat avec les scripts extraits du HTML autonome |
| Plaques | Libellés reconnus, valeurs absentes ou vides, plusieurs véhicules, plusieurs occurrences, namespaces, notes de crédit et valeurs conservées sans second décodage |
| HTML autonome | Build réussi, scripts et styles embarqués, empreintes CSP vérifiées ; bulletin conservé |
| Cardinalités | Tests des trois compteurs, des doublons identiques ou vides et des namespaces ; motifs d’exclusion et consultation préservés |
| Écran | Exemple 13 ouvert par sélection de fichier dans le navigateur intégré depuis le HTML construit servi localement : plaques sous les deux véhicules, aucune mention sous la troisième ligne, bulletin présent |
| Bulletin dans le navigateur | Via HTTP local, bulletin témoin observé avec 42 EUR et `DEMO-1` ; exclusion observée pour le cas 02 (montants multiples) et le cas 05 (montants et communications multiples dans l’ordre inverse) |
| Remplacement des factures | Séquence normal → ambigu → normal vérifiée en DOM simulé, avec suppression de l’ancien bulletin et retour du bulletin ; la séquence complète avec les cinq XML n’a pas été vérifiée dans un vrai navigateur |
| Facture fournie | Contrôle local de la plaque attendue ; toutes les autres données du modèle restent identiques à celles extraites par la v0.1.7 ; empreinte du fichier XML inchangée |
| Impression | Le test applicatif vérifie que la commande d’impression reçoit le même contenu de facture, avec les plaques ; la classe `line-detail` garde ses styles d’impression existants |
| PDF natif | La commande Imprimer / PDF a expiré dans le navigateur intégré, sans PDF exploitable. Le rendu PDF natif de cette version reste à vérifier ; le test de contenu ne valide pas la pagination |
| `file://` hors ligne | À cette date, ouverture refusée par le contrôle automatique d’autorisation de l’environnement ; parcours hors ligne non exécuté dans un vrai navigateur |
| Console, CSP et réseau | Empreintes CSP contrôlées par les tests de build. À cette date, l’absence d’erreurs JavaScript/CSP et de requêtes HTTP(S) sur le parcours complet hors ligne n’avait pas été vérifiée |

Aucune facture privée ni donnée issue de celle-ci n’est ajoutée au dépôt ou au
fichier distribué. L’exemple 13 utilise exclusivement les données fictives et le
spécimen public documentés dans le guide des exemples.

#### Export PDF Chromium sous Windows — 5 décembre 2026

L’utilisateur a exécuté un kit de contrôle distinct de l’application sur son
poste Windows, en modes normal puis strict. Les douze PDF reçus ont été relus
avec PyMuPDF et leurs empreintes comparées aux deux rapports. Les contrôles,
la géométrie, les pages et les verdicts de cette réanalyse correspondent aux
résultats reçus. Les douze pages du passage normal ont également été rendues
avec Poppler et inspectées visuellement ; les rendus normal et strict sont
identiques page par page lors d’une comparaison raster à 72 ppp.

| Élément | Configuration contrôlée |
| --- | --- |
| Application | HTML officiel `Peppol-Viewer-0.1.8.html`, publié depuis le commit `a898286b6ba572434eeefe2b3bb5ccb6302147a1` |
| SHA-256 du HTML | `e432cbe1b96407aef8991ed779f983716c72728b1d552e0e6dcae84b091838a5` |
| XML fictifs | Exemples 05, 07, 13, 14, 15 et 16 du commit `d9399707415924bec7d06c8d6b3f3c60741208ca` ; les exemples 14 à 16 ont été ajoutés après la publication du HTML |
| Environnement | Windows AMD64, Python 3.12.16, Playwright 1.62.0, Chromium 151.0.7922.34, PyMuPDF 1.26.6 |
| Chargement | HTML ouvert en `file://`, contexte navigateur hors ligne, service workers bloqués ; XML importés par le sélecteur de fichiers de l’application |
| Export | `page.pdf()`, média `print`, A4 portrait, échelle 1, fonds imprimés, règles CSS de page prioritaires, en-têtes/pieds automatiques du navigateur désactivés |

Le kit intercepte `window.print()` et vérifie que le bouton l’appelle une fois,
puis exporte avec le moteur PDF de Chromium. Ce résultat
porte sur **l’export PDF automatisé**, pas sur la boîte de dialogue, l’aperçu
natif Windows ou Microsoft Print To PDF. Les paramètres du kit ne modifient
ni le CSS du Viewer ni les données XML.

| Exemple | Résultat observé dans le PDF |
| --- | --- |
| 05 — facture longue | 5 pages ; lignes 1–9, 10–23, 24–37 et 38–48 sur les pages 1 à 4, sans ligne scindée ni manquante ; en-têtes répétés, TVA et totaux en page 4 ; paiement, notes et exclusion IBAN en page 5 ; montant à payer de 2 163,48 EUR |
| 07 — bulletin témoin | 2 pages ; facture de 292,82 EUR sur la première, bulletin unique sur la seconde ; valeurs et placement des caractères dans les cases conformes aux attentes du spécimen |
| 13 — véhicules | 2 pages ; `DEMO-A` sous la description du véhicule A, `DEMO-B` sous celle du véhicule B, aucune plaque sous les frais ; bulletin conservé sur la seconde page |
| 14 — blocs de totaux multiples | 1 page ; facture consultable avec 292,82 EUR, aucun bulletin, motif propre aux blocs de totaux répétés |
| 15 — montants à payer multiples | 1 page ; première valeur de 292,82 EUR consultable, aucun bulletin, motif propre aux montants à payer répétés |
| 16 — communications multiples | 1 page ; première communication conservée, aucun bulletin, motif propre aux communications répétées dans un moyen de paiement |

Les motifs des exemples 14 à 16 ont été vérifiés dans le véritable bloc
d’exclusion : leur citation dans les notes fictives ne suffit pas à faire
réussir le contrôle. Les plaques sont associées aux coordonnées de leur ligne.
L’inspection visuelle n’a relevé ni texte coupé, ni chevauchement ni page blanche
ajoutée. L’espace libre de la dernière page du 05 reste présent, avec son
contenu de paiement, de notes et d’exclusion.

Le passage normal se termine avec **`REUSSI_AVEC_RESERVE` (code 0)** : les six PDF
passent leurs contrôles usuels. Le passage strict se termine avec **`ECHEC`
(code 1)** uniquement pour le fond blanc des bulletins 07 et 13.

| Mesure des bulletins 07 et 13 | Valeur observée |
| --- | --- |
| Dimensions vectorielles | **209,9965 × 101,5983 mm**, pour une cible de 210 × 101,6 mm et une tolérance de ±0,10 mm par axe |
| Origine dans la page | x = 0 ; y = 29,8988 mm |
| Largeur effectivement visible du fond blanc | 209,8887 mm |
| Débordement du fond blanc à droite | **0,1078 mm**, au-delà du seuil strict de 0,10 mm ; le mode normal tolère cette seule frange blanche jusqu’à 0,40 mm |
| Débordement du contenu utile | **0 mm** ; les caractères et le décor restent dans la zone visible |
| Marge droite du contenu utile | 1,6221 mm |

La réserve reproduit celle du PDF Linux v0.1.7 fourni comme référence. Elle ne
justifie pas de réduire le bulletin ou de modifier les seuils pour faire passer
le mode strict. Aucune modification du gabarit n’a été effectuée.

Les deux rapports enregistrent le parcours **07 → 14 → 07 → 15 → 07 → 16 → 07**
complet : disparition du bulletin et apparition du motif pour chaque document
ambigu, puis retour du bulletin et disparition du motif pour le témoin. Les
journaux reçus ne signalent aucune erreur JavaScript ou de console, aucun
message CSP détecté par le contrôleur, ni aucune requête HTTP(S) observée dans le
contexte Playwright. Ce constat ne porte pas sur tout le trafic du système et
ne constitue pas une nouvelle capture réalisée pendant la réanalyse des PDF.

Les **12 contre-épreuves sur 12** ont détecté les défauts introduits sur des
copies temporaires des vrais PDF Windows : réduction à 95 %, translation de
1 mm, rognage du décor, case de communication masquée, page blanche ajoutée,
page de facture supprimée, description tronquée, bouton d’impression visible,
plaque du véhicule A supprimée et chacun des trois vrais motifs d’exclusion
supprimé tout en conservant sa citation dans les notes. Les originaux sont
restés inchangés. Ces essais s’ajoutent aux **28 tests du kit** sur données
simulées ; ils sont distincts des **75 tests de l’application**.

Les pièces sources (`mesures-normal`, `mesures-strict`, `journal-test.txt`) et
les résultats de la réanalyse (`audit-independant-pdf-et-empreintes.json`,
`contre-epreuves-etendues-12.json`) sont conservés localement, hors du dépôt.
Ce compte rendu documentaire n’ajoute aucune dépendance à l’application et ne
remplace pas les fichiers de la version publiée.

**Restent à vérifier :** la boîte de dialogue et l’aperçu d’impression natifs
Windows, l’impression à 100 % avec mesure sur papier, les autres combinaisons
de navigateurs et d’imprimantes, et la reconnaissance dans les applications
bancaires. Les contrôles du kit ne constituent ni une certification bancaire
ni une validation Peppol complète.

## 11. Exploitation, construction et publication

### 11.1 Exécution locale

Pour l’usage direct, ouvrir le fichier HTML de la version téléchargée avec un
navigateur moderne. Le fichier de cette version est `Peppol-Viewer-0.1.8.html`.
Depuis les sources, le même fichier se trouve sous `dist/index.html` après le build.
Node et pnpm servent au développement.

Pour démarrer le serveur de développement, depuis le dossier du projet :

```powershell
Set-Location -LiteralPath 'V:\Peppol Viewer'
node scripts/serve.mjs
```

Ouvrir [l’aperçu local](http://127.0.0.1:4173). Le serveur reste actif jusqu’à Ctrl+C.
Il écoute exclusivement sur `127.0.0.1:4173` ; le port n’est pas configurable dans
cette version. Une erreur `EADDRINUSE` signifie qu’un autre processus utilise déjà
ce port : identifier cette instance avant de décider de l’arrêter ou de la réutiliser.

Le serveur lit les fichiers sources à chaque requête, sans rechargement automatique
de la page. Les réponses utilisent `Cache-Control: no-store`, un type MIME explicite
et `X-Content-Type-Options: nosniff`. Un chemin absent de la liste des six fichiers
autorisés retourne 404. `docs/`, les fixtures et les fichiers de configuration ne
sont pas servis. Il ne s’agit pas d’un serveur de production.

### 11.2 Installation de développement et contrôles

Base documentée : Node.js **22 ou ultérieur** et pnpm disponible. Les chemins
d’installation des outils propres au poste ne sont pas nécessaires au projet.

```powershell
pnpm install --frozen-lockfile
pnpm test
pnpm build
```

Après installation, les commandes directes équivalentes sont :

```powershell
node --test tests/*.test.mjs
node scripts/build.mjs
```

`pnpm dev` lance le même serveur local. Il n’y a actuellement ni linter déclaré,
ni contrôle de types, ni pipeline CI configuré dans le dépôt.

### 11.3 Livrable statique

Le build lit la version depuis `package.json`, la reporte dans le pied de page
et génère `dist/index.html`. Il intègre `styles.css` dans un élément `style` et
`parser.js` puis `app.js` dans deux éléments `script` placés après le contenu
de la page. Il encode `favicon.svg` et `mascot.png` en base64 et insère leurs
données dans le lien de l’icône et la règle CSS de la mascotte. Les règles
d’impression et le dessin du bulletin sont inclus dans ce fichier.

Le fichier peut être ouvert localement ou servi par un hébergeur statique.
Pour modifier l’application, éditer les sources du dépôt et relancer le build
afin de recalculer les empreintes de la politique de contenu (section 7.2).

### 11.4 Publication du code sur GitHub

Le dépôt contient les six fichiers de l’application, les scripts, le lockfile,
les tests, les exemples fictifs, le README et la documentation technique.
Les fichiers locaux de configuration d’hébergement (`.openai/`), les dépendances
installées, les archives et les factures personnelles ne font pas partie du dépôt.

Avant une distribution, exécuter les tests, renseigner la version dans
`package.json` et les changements dans `CHANGELOG.md`, puis construire `dist/`.
Pour la v0.1.8, le fichier distribué est une copie de `dist/index.html`
nommée `Peppol-Viewer-0.1.8.html`. Les exemples et leur guide se trouvent dans le
dossier `exemples/` du dépôt.

Un changement exclusivement documentaire n’exige pas de redistribuer l’application :
le document technique est destiné au dépôt, pas aux fichiers ouverts dans le navigateur.

### 11.5 Retour arrière

Identifier le commit ou la version précédemment fonctionnelle. Pour une utilisation
locale, préparer un checkout distinct de ce commit et reconstruire une sortie
statique propre. Cette méthode conserve les travaux en cours sans réinitialisation
destructive. Avec Sites, republier la version enregistrée retenue selon les règles
d’accès applicables. Il n’y a aucune migration de base de données à inverser.

## 12. Maintenance et limites connues

### 12.1 Ajouter un champ ou corriger un mapping

1. Identifier un cas réel anonymisé ou un exemple public et le chemin UBL précis.
2. Définir le comportement attendu lorsque le champ manque ou apparaît plusieurs fois.
3. Compléter l’extraction dans `parser.js`, puis le rendu textuel dans `app.js`.
4. Ajouter un test portant sur la valeur attendue et le cas limite qui motive le changement.
5. Vérifier l’écran et l’impression si la présentation change.
6. Actualiser le mapping de ce document et le périmètre du README si nécessaire.

Pour un nouveau profil ou format, réexaminer explicitement la reconnaissance et
les différences sémantiques. Assouplir seulement le contrôle de `CustomizationID`
ne démontre pas la prise en charge du nouveau format.

### 12.2 Points à connaître avant d’étendre

| Limite actuelle | Conséquence pratique |
| --- | --- |
| Pas de validation XSD/Schematron ni de contrôle exhaustif des cardinalités | Des erreurs métier peuvent rester invisibles ; seuls les contrôles ciblés du bulletin sont réalisés |
| Première occurrence pour beaucoup de champs simples | Les répétitions inattendues ne sont pas toutes restituées |
| Mapping synthétique | Certaines informations de livraison, propriétés d’articles autres que les plaques reconnues, détails de prix et identifiants restent hors aperçu |
| Devise seulement reconnue par sa forme | Un code de trois lettres n’est pas nécessairement une devise valide |
| Date et nombre formatés sans validation métier | Des valeurs invalides peuvent rester visibles telles quelles |
| `ChargeIndicator` interprété comme remise sauf `true`/`1` | Une valeur manquante ou incorrecte n’est pas signalée spécifiquement |
| Traitement synchrone après lecture du fichier | Une entrée volumineuse peut bloquer temporairement l’interface |
| CSS d’impression sans moteur de pagination dédié | Le PDF peut varier selon le navigateur |
| Gabarit reconstruit et couleurs RVB | Pas de fichier maître ni d’homologation Febelfin ; lecture bancaire et impression matérielle à vérifier |
| Documentation et tests non inclus dans `dist/` | Consultation technique via le dépôt, pas par une URL de l’application |

La priorité de maintenance est la justesse de l’extraction et la lisibilité sur
les factures utilisées, avant l’ajout de formats, de persistance ou de fonctions
de validation. Les limites relevées ici sont documentées ; elles ne sont pas des
correctifs déjà implémentés ni des évolutions automatiquement engagées.

## 13. Références

- [Documentation OpenPeppol BIS Billing 3.0](https://docs.peppol.eu/poacc/billing/3.0/).
- [Syntaxe UBL Invoice](https://docs.peppol.eu/poacc/billing/3.0/syntax/ubl-invoice/).
- [Syntaxe UBL CreditNote](https://docs.peppol.eu/poacc/billing/3.0/syntax/ubl-creditnote/).
- [Febelfin — Conditions pour proposer des virements](https://febelfin.be/fr/themes/numerisation-et-innovation/regelgeving-voorwaarden/conditions-pour-proposer-des-virements).
- [Febelfin — Directives pour la personnalisation et l’impression d’un formulaire pour un ordre de virement européen, version 1.3](https://febelfin.be/media/pages/publicaties/2021/het-formulier-voor-een-europese-overschrijvingsopdracht/2262359393-1731507689/copy-formulaire-pour-un-ordre-de-virement-europeen.pdf).
- [Febelfin — Fichiers techniques d’impression](https://febelfin.be/fr/themes/numerisation-et-innovation/regelgeving-voorwaarden/fichiers-techniques-d-impression).
- [CTAN — OCR-B Outline, source du repère d’alignement vectoriel](https://ctan.org/tex-archive/fonts/ocr-b-outline).
- [Provenance des fixtures conservées dans le dépôt](../tests/fixtures/README.md).
- [DOMParser — documentation MDN](https://developer.mozilla.org/en-US/docs/Web/API/DOMParser/parseFromString).

Les pages officielles non datées peuvent évoluer. Pour reproduire les tests de
cette version, utiliser les fichiers effectivement versionnés et le lockfile du
commit retenu. Mettre à jour la date de ce document lorsque le comportement décrit
change ; garder le README comme point d’entrée et cette conception comme référence
technique détaillée.
