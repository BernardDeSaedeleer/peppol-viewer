# Peppol Viewer

Visionneuse française de factures et notes de crédit XML **Peppol BIS Billing 3.0 / UBL**.
Un outil local pour déposer un XML, afficher une facture lisible et l’imprimer,
avec une architecture KISS.

## Télécharger et démarrer

**[Télécharger Peppol Viewer 0.1.8 (fichier HTML autonome)](https://github.com/BernardDeSaedeleer/peppol-viewer/releases/download/v0.1.8/Peppol-Viewer-0.1.8.html)** · [Notes de la préversion du 4 décembre 2026](https://github.com/BernardDeSaedeleer/peppol-viewer/releases/tag/v0.1.8)

Double-cliquez sur `Peppol-Viewer-0.1.8.html` pour l’ouvrir dans votre navigateur.
Déposez votre facture XML dans la zone prévue ou cliquez dans cette zone pour la
choisir. Ce fichier contient toute l’application et fonctionne hors ligne. Pour
l’utiliser sur un autre poste, copiez simplement le fichier HTML.

Pour vérifier les mises à jour, cliquez sur **GitHub · Versions** dans le pied de
page et comparez les versions publiées au numéro de votre copie. Cette consultation
nécessite Internet ; aucune vérification automatique n’est effectuée.

Cette **préversion** est destinée aux premiers essais et retours utilisateurs.
L’export PDF Chromium sous Windows a été vérifié sur six exemples le 5 décembre
2026 ; les résultats et leur portée figurent dans la
[section de vérification v0.1.8](docs/technical-design.md#105-vérifications-de-la-v018).
L’aperçu d’impression natif, les autres configurations et le papier restent à contrôler.

La **v0.1.8, publiée en préversion le 4 décembre 2026**, ajoute les plaques d’immatriculation présentes dans
les propriétés des articles XML, sous la description de chaque véhicule à l’écran
et à l’impression. Elle exclut aussi le bulletin lorsque le XML contient plusieurs
blocs de totaux, montants à payer ou communications dans un même moyen de paiement.
La facture reste consultable et les données XML restent inchangées.

La **v0.1.5, publiée le 30 octobre 2026**, ajoute un bulletin
d’aide au paiement en fin de facture lorsque les informations permettent de
présenter un virement sans ambiguïté, ainsi que le formatage des communications
structurées belges valides.

La **v0.1.6, publiée le 31 octobre 2026**, remplace
ce bulletin adaptatif par un gabarit inspiré des directives Febelfin, avec des
dimensions d’impression fixes de **210 × 101,6 mm**. Cette préversion ajoute les
raisons d’exclusion du bulletin et un comptage commun des caractères accentués
pour leur placement dans les cases, sans modifier les données XML. À cette date,
les dimensions dans le PDF et sur papier ainsi que la reconnaissance bancaire
restaient à vérifier.

Auteur : [Bernard De Saedeleer](https://www.linkedin.com/in/bernard-de-saedeleer-059070aa).
© 2026 Bernard De Saedeleer.

Code source : [BernardDeSaedeleer/peppol-viewer](https://github.com/BernardDeSaedeleer/peppol-viewer).

La [documentation technique détaillée](docs/technical-design.md) décrit
l’architecture, le mapping UBL, les règles de restitution, la sécurité, les tests
et les procédures d’exploitation.

## Utilisation locale

Ouvrir le fichier autonome dans un navigateur moderne. Depuis les sources,
`node scripts/build.mjs` génère ce fichier sous le nom `dist/index.html`.

Pour un aperçu servi en HTTP avec Node.js 22 ou ultérieur :

```powershell
node scripts/serve.mjs
```

Ouvrir http://127.0.0.1:4173. Le serveur ne distribue que six fichiers publics et
n’accepte aucun téléversement. Arrêt : Ctrl+C.

Déposer **un seul XML** (5 Mo et 2 000 lignes maximum), ou cliquer dans la zone de dépôt
pour choisir un fichier. Cette zone reste accessible au clavier avec Tab, puis Entrée ou Espace.
« Fermer » efface l’aperçu et revient à la zone de dépôt pour ouvrir une autre facture.
Déposer un fichier pendant la consultation remplace le document après lecture réussie.
Une erreur conserve l’aperçu précédent et le signale explicitement.
« Imprimer / PDF » utilise la boîte de dialogue du navigateur : sélectionner
« Enregistrer au format PDF ». Choisir **A4**, **portrait**, une échelle de **100 %**
ou **Taille réelle**, et les **marges par défaut** pour laisser agir la feuille de
style. Ne pas sélectionner « Ajuster à la page ». Pour le bulletin, imprimer en
**couleur**, en **recto uniquement**. Désactiver les en-têtes/pieds de page automatiques
du navigateur : la feuille de style prévoit son propre « Page x / y » dans les
navigateurs compatibles. Les lignes d’un tableau large défilent horizontalement sur mobile.

## Exemples de démonstration

Le dossier [`exemples`](exemples/README.md) contient seize documents de démonstration
et deux fichiers volontairement invalides. Les données sont fictives, sauf l’IBAN
du spécimen public Febelfin utilisé dans l’exemple de bulletin : aucun paiement ne
doit être effectué. Le guide précise les montants attendus et les fonctionnalités
à tester. Les exemples 08 à 12 permettent de comparer les accents précomposés et
décomposés, les limites de 26/27 caractères, une communication trop longue et un
IBAN invalide. [L’exemple 13](exemples/13-plaques-immatriculation.xml) présente deux véhicules avec leur plaque et une ligne
sans plaque. Les exemples [14](exemples/14-plusieurs-blocs-totaux.xml),
[15](exemples/15-plusieurs-montants-a-payer.xml) et
[16](exemples/16-plusieurs-communications.xml) introduisent volontairement des
blocs de totaux, montants à payer ou communications multiples : la facture reste
consultable, avec un motif d’exclusion du bulletin. Ces fichiers sont exclus de
la publication statique. L’archive v0.1.6 ci-dessous ne contient pas les exemples
13 à 16, disponibles dans le dépôt.

[Télécharger les exemples fictifs et leur guide](https://github.com/BernardDeSaedeleer/peppol-viewer/releases/download/v0.1.6/Exemples-Peppol-Viewer-0.1.6.zip).

## Périmètre

- Factures `Invoice` et notes de crédit `CreditNote` déclarant exactement
  `urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0`.
- Fournisseur, client, références, lignes, base du prix unitaire, remises/frais de
  ligne et globaux, ventilation TVA, totaux, acompte, arrondi et paiement.
- Plaque d’immatriculation sous la description de la ligne concernée, lorsque la
  propriété d’article `Plaque`, `Plaque d’immatriculation` ou `Immatriculation`
  contient une valeur. Une ligne sans plaque n’affiche aucun libellé vide.
- Montants et signes repris du XML, sans calcul comptable et sans conversion de devise.
  Les décimales sont formatées comme des chaînes, sans perte liée aux nombres flottants.
- Namespaces XML reconnus indépendamment des préfixes choisis par le fournisseur.
- UTF-8, UTF-16 et encodages déclarés reconnus par `TextDecoder`.
- Les références et descriptions des documents complémentaires sont affichées.
  Un avertissement distinct signale les pièces jointes incluses et les liens externes,
  dont le contenu n’est pas affiché ni ouvert. Une simple référence ne déclenche pas cet avertissement.

Il s’agit d’un **aperçu synthétique**, pas d’une restitution exhaustive de chaque champ
UBL, d’un validateur XSD/Schematron, d’un logiciel comptable ou d’une connexion au réseau
Peppol. Les enveloppes de transport, CII/Factur-X et autres profils Peppol sont hors périmètre.
Les données manquantes sont affichées par un tiret avec avertissement pour les totaux clés.
Les prix affichés sont les prix nets fournis par le XML ; le détail d’une remise déjà
intégrée au prix n’est pas développé. Le XML original reste la référence.

### Bulletin d’aide au paiement

Le bulletin reprend le montant restant à payer, le bénéficiaire, l’IBAN et la
communication à la fin de la facture. Il apparaît uniquement pour une facture en
EUR avec un montant strictement positif représentable exactement en euros et
centimes, un seul moyen de paiement, un seul IBAN dont la clé de contrôle est
valide et un bénéficiaire identifié. Aucun arrondi ni recalcul du solde n’est effectué.

Les moyens de paiement `30`, `58` et `42` sont retenus. Le code `1` ou un code
absent n’est admis que pour un compte belge accompagné d’une communication belge
structurée valide. Les avoirs, prélèvements, mandats, cartes, espèces, factures
soldées, autres devises et comptes multiples n’affichent pas ce bulletin. La présence
d’une carte exclut aussi le bulletin si le code indique un virement ; plusieurs
identifiants bancaires dans un seul compte sont également refusés.
Depuis la v0.1.8, plusieurs blocs `LegalMonetaryTotal`, plusieurs `PayableAmount`
sur ce chemin ou plusieurs `PaymentID` dans un même `PaymentMeans` empêchent aussi
le bulletin, même si les éléments sont identiques ou vides. Le lecteur ne choisit
pas une valeur pour composer le bulletin : la consultation conserve les
premières valeurs extraites, sans modifier le XML. Ces contrôles ciblés ne sont
pas une validation complète Peppol.
Dans chaque cas d’exclusion, une explication concise accompagne la mention
« Bulletin de virement indisponible ». Cela concerne aussi les avoirs, les
paiements en espèces et les autres devises : la facture reste affichée et n’est
pas déclarée invalide pour autant. Si plusieurs conditions empêchent le bulletin,
seule la première raison rencontrée est indiquée.
Une communication de douze chiffres avec une clé modulo 97 valide est présentée
sous la forme `+++ddd/dddd/ddddd+++` dans le contexte d’un compte belge ; les
autres références conservent leur texte.

Le gabarit vectoriel conserve la disposition du formulaire belge : fond saumon,
repères rouges, données noires en police monospace et zones du donneur d’ordre.
Il mesure **210 × 101,6 mm à l’impression** et commence sur une page séparée,
après la facture. À l’écran, l’ensemble est réduit proportionnellement sans
déplacer les champs. Les zones du donneur d’ordre, de signature et de date
d’exécution restent vierges ; l’échéance de facture figure hors du formulaire.

Chaque caractère est centré dans sa case. L’IBAN occupe les cases sans espaces
de séparation ; les espaces des noms, adresses et communications réservent une
case vide. La communication conserve ses `+` et `/` et commence dans la première
case de sa ligne. Les consignes d’impression et les références restent dans la
documentation et le mode d’emploi ; aucun paragraphe d’instructions n’est ajouté
sous le bulletin à l’écran ou dans le PDF.

Les données sont présentées en majuscules dans le bulletin, avec leurs accents.
Le XML et les valeurs extraites ne sont pas modifiés. Une entité doublement
échappée, telle que `&amp;apos;` dans le XML, n’est pas réparée par l’application.
Si un nom ou une ligne d’adresse dépasse 26 caractères affichés, une communication libre
34 caractères, ou si un autre champ ne peut pas être représenté dans les zones
prévues, un message explique l’absence du bulletin. Aucune valeur n’est coupée,
abrégée ou imprimée avec une police réduite pour la faire entrer. Les informations
de facture et de paiement restent consultables.

Une lettre et ses accents combinants comptent comme un seul caractère affiché,
dans une seule case. Une ligne de 26 lettres accentuées tient donc de la même
façon, que le XML contienne des lettres accentuées précomposées ou des lettres
suivies d’un accent combinant ; une ligne de 27 caractères est refusée. Le texte
source conserve son encodage et sa représentation Unicode.

Cette adaptation suit l’option de remplissage par cases prévue par le guide
public Febelfin ; son décor est reconstruit d’après le modèle publié et ses
couleurs sont des approximations RVB. Ce n’est pas le fichier maître d’impression de Febelfin, ni un formulaire
homologué. La lecture par les applications bancaires **reste à tester** : après
un scan, toujours vérifier les champs reconnus. L’application ne transmet aucun
ordre et le contrôle de l’IBAN ne vérifie ni l’existence du compte ni son titulaire.
Les règles détaillées et les références Febelfin figurent dans la
[conception technique](docs/technical-design.md#65-bulletin-daide-au-paiement).

## Confidentialité

Le contenu de la facture reste en mémoire dans l’onglet : aucun envoi, stockage
persistant, compte applicatif, analytics ou service tiers. Fermer le document ou
recharger la page efface l’aperçu. L’impression et l’enregistrement PDF sont commandés par l’utilisateur.
Les DTD/entités personnalisées sont refusées. Les valeurs importées sont insérées
uniquement comme texte. La politique CSP interdit les connexions depuis l’application.

Le navigateur peut proposer le WebMCP expérimental : `open_peppol_xml` reçoit un XML
fourni par l’utilisateur et utilise le même lecteur. Aucune dépendance ni polyfill
n’est chargé si cette API est absente.

Ne pas placer de vraies factures dans Git. Utiliser `private/` (ignoré) pour des essais
personnels ; seuls les exemples publics OpenPeppol et les documents fictifs du
dossier `exemples/` sont versionnés.

## Développement et vérification

Application : HTML, CSS et JavaScript natif ; aucune dépendance à l’exécution.
La seule dépendance de développement est un DOM XML pour les tests Node.js.

```powershell
pnpm install --frozen-lockfile
pnpm test
pnpm build
```

`node scripts/build.mjs` synchronise le numéro de version du pied de page et
produit `dist/index.html`. Il y intègre les deux scripts, la feuille de style,
l’icône SVG et la mascotte PNG. La politique de sécurité du fichier autorise
les scripts et les styles intégrés par leur empreinte SHA-256.
`parser.js` lit et normalise le XML ; `app.js` gère les interactions et crée les éléments
HTML avec `textContent`. `styles.css` contient les styles écran, mobile et A4.

`mascot.png` contient les quatre expressions du robot-document géométrique :
accueil, attention au survol ou au focus, invitation au dépôt et interrogation
en cas d’erreur. Le coin de feuille, l’écran à pixels et les lignes de registre
rappellent le XML et la lecture comptable. Cette image est chargée localement,
sans service externe. Les mouvements restent discrets, sans animation en boucle,
et sont désactivés si le navigateur demande de réduire les animations.

Le **4 décembre 2026**, les **75 tests de la v0.1.8** passent sur les sources puis
sur les scripts extraits du HTML autonome. Le **5 décembre**, l’utilisateur a
exécuté le kit PDF séparé sous Windows avec Chromium 151.0.7922.34 : les six
exemples 05, 07 et 13 à 16 passent les contrôles usuels, et les **12 contre-épreuves**
détectent les défauts introduits sur des copies des PDF. Les empreintes et analyses
des douze PDF des passages normal et strict ont été revérifiées indépendamment.

Le résultat normal est **réussi avec réserve**. Le mode strict échoue uniquement
sur un débordement de **0,1078 mm du fond blanc** des bulletins 07 et 13 ; le décor
et les données ne débordent pas. Le kit intercepte `window.print()` puis exporte
avec `page.pdf()` : il ne valide pas l’aperçu natif Windows, le papier ni la
reconnaissance bancaire. Les mesures et le parcours de remplacement sont détaillés
en [section 10.5](docs/technical-design.md#105-vérifications-de-la-v018).

La suite couvre la précision décimale, les exclusions du bulletin, les entrées
refusées, l’injection de balises, la conservation de l’aperçu après erreur et la
délégation de l’impression. Pour la v0.1.6, elle vérifie aussi les limites du
gabarit et l’absence de mutation des données. Les résultats de cette version
et les contrôles visuels sont consignés dans la
[section de vérification v0.1.6](docs/technical-design.md#104-vérifications-de-la-v016).

Le 31 octobre 2026, la suite complète compte **57 tests sur 57 passants** :
14 lecteur XML, 21 paiement, 20 application et 2 construction/version. Les tests
comparent notamment la position de chaque graphème au centre de sa case, les
limites de champs et la conservation des accents. Le build et le contrôle du
diff réussissent après ces compléments. L’exemple 07 a été réinspecté
sur ordinateur et à une largeur mobile de 390 pixels, sans débordement horizontal
et sans les deux paragraphes sous le bulletin. Un contrôle local d’un XML privé a
confirmé la conservation du fichier et des valeurs extraites, sans publication
de ses données.

Dans le navigateur intégré, **16 scénarios supplémentaires sur 16 réussissent** :
raisons d’exclusion visibles, valeurs conservées intégralement, limites de
26 et 27 caractères en NFC/NFD, cases exactes et disparition du message au retour
à une facture admissible. Aucune erreur ni débordement horizontal n’a été observé.

La tentative d’impression du **31 octobre 2026** dans le navigateur intégré
n’avait pas produit de PDF exploitable. Le contrôle PDF de la v0.1.8 décrit
ci-dessus complète cet historique. Le rendu papier à 100 % et la reconnaissance
bancaire restent à vérifier avant de considérer ces usages comme validés.
Une imprimante qui n’imprime pas jusqu’aux bords peut rogner le décor, situé à
environ 2,17 mm du bord ; l’option « Ajuster à la page » ne doit pas servir à
compenser ce rognage, car elle réduit aussi le gabarit.

Les **37 tests passants** et les contrôles écran/PDF du 30 octobre 2026 concernent
la v0.1.5 : ils restent documentés comme historique, sans valider le nouveau
gabarit de la v0.1.6. Aucun essai de reconnaissance par une application bancaire
n’a encore été réalisé.

## Versionnement et publication

Le badge « Version installée » indique la version de la copie ouverte, y compris
hors ligne. `package.json` est la source unique du numéro : ne pas modifier le badge
manuellement. Il est synchronisé dans `index.html` au lancement du serveur local et
à chaque build, puis inclus dans `dist/index.html`. Aucune connexion ni
vérification de mise à jour n’est nécessaire à son affichage.

Numérotation `MAJEURE.MINEURE.CORRECTIF` :

- `0.1.4` : zone de dépôt simplifiée et corrections TVA/PDF conservées.
- `0.1.5` : préversion du 30 octobre 2026 ; bulletin d’aide au paiement et présentation des communications structurées belges.
- `0.1.6` introduit le gabarit Febelfin à dimensions fixes, les exclusions explicites et les accents combinants (31 octobre 2026).
- `0.1.7` regroupe l’application dans un seul fichier HTML, publié en préversion le 14 novembre 2026.
- `0.1.8` : préversion du 4 décembre 2026 ; plaques d’immatriculation par ligne à l’écran et dans le PDF, et exclusion du bulletin en présence de totaux ou de communications multiples, sans modification du XML.
- `0.2.0` : ajout de fonctionnalités pendant la phase de préparation.
- `1.0.0` : première version stable ; ensuite, changement majeur pour une évolution
  incompatible, mineur pour une fonction compatible, correctif pour une réparation.

Pour préparer une distribution : modifier `version` dans `package.json`, décrire les
changements dans [`CHANGELOG.md`](CHANGELOG.md), exécuter les tests puis
`node scripts/build.mjs`. Pour la v0.1.8, le fichier distribué est une copie de `dist/index.html`
nommée `Peppol-Viewer-0.1.8.html`. Conserver chaque version
déjà distribuée sans en remplacer les fichiers ; attribuer un nouveau numéro à la
distribution suivante. `node scripts/version.mjs` permet aussi de synchroniser
uniquement le pied de page avant d’ouvrir le fichier source `index.html` directement.

Le dépôt GitHub contient le code source, la documentation, les tests et les exemples
fictifs. Les dépendances installées, `dist/`, les archives de build, les réglages
d’hébergement locaux et le dossier `private/` restent exclus du dépôt.
La publication du code sur GitHub ne change pas le fonctionnement hors ligne de
l’application. Le livrable reste utilisable chez tout hébergeur statique.
Retour arrière : restaurer un commit précédent dans une copie distincte et
reconstruire `dist/`. Aucune migration de données n’est nécessaire.

Référence : https://docs.peppol.eu/poacc/billing/3.0/
