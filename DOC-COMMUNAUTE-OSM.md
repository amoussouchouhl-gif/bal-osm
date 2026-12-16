# BAL–OSM — dossier de consultation communautaire (projet, non approuvé)

Statut : **brouillon pour consultation**. Aucune autorisation de publication OSM n'est acquise. Ce document ne constitue pas un accord de la communauté.

## Objet et périmètre
Outil web libre, côté navigateur, comparant des filaires GeoJSON de Base Adresse Locale (BAL) publiés par les communes avec les voies OpenStreetMap. Première phase envisagée : **corrections de noms uniquement** sur des ways `highway=*` existants, à forte correspondance, après revue humaine. Pas de modification géométrique, de création de voies, ni de suppression dans ce pilote. Les propositions de géométrie sont documentées séparément et hors périmètre.

Dépôt et code source : https://github.com/amoussouchouhl-gif/bal-osm
Application : https://amoussouchouhl-gif.github.io/bal-osm/

## Données et droits — provenance réelle du fichier préparé

**Précision du producteur du fichier :** le GeoJSON analysé n'est pas une exportation brute d'un filaire BAL officiel. Il s'agit d'un **fichier préparé par l'utilisateur** : le filaire BAL sert de référence pour identifier les voies et les tronçons ; des entités géométriques issues de la **BD TOPO de l'IGN** sont **fusionnées pour reconstituer chaque tronçon**. La géométrie du fichier final est donc issue de cette reconstitution.

Cette méthode doit être décrite comme une **transformation de données sources** et non comme une publication officielle de la commune ou une géométrie BAL native. La validation de la justesse géométrique est revendiquée par le préparateur, mais les rapprochements avec OSM restent à contrôler.

**À documenter avant toute contribution :**
- Version et lien exact du filaire BAL utilisé comme référence, producteur, date et licence.
- **Origine confirmée : flux WFS officiel de la BD TOPO de l’IGN.** URL du service, couche WFS, date d’extraction et édition : **à renseigner**. La fiche officielle BD TOPO indique la Licence Ouverte Etalab 2.0 ; vérifier les métadonnées de la couche utilisée. Source : https://www.data.gouv.fr/datasets/bd-topo-r
- Nature des entités BD TOPO sélectionnées et règles de fusion, découpage et reconstitution des tronçons.
- Origine des noms des voies (BAL, autre source, corrections manuelles) et transformations éventuelles.
- Provenance et date du GeoJSON final, auteur de la préparation, éventuelles sources tierces.
- Conditions d'attribution, compatibilité avec les conditions de contribution OSM et l'ODbL : **à vérifier pour chacune des sources et pour le fichier dérivé**.

Il ne suffit donc **pas** de vérifier la licence de la BAL seule. La BD TOPO et le traitement de fusion doivent figurer dans le dossier. Le caractère officiel ou la qualité présumée des sources ne dispensent pas de consultation communautaire.

## Méthode de rapprochement
1. Charger un GeoJSON préparé à partir du filaire BAL de référence et d’entités BD TOPO fusionnées par le préparateur.
2. Récupérer les ways OSM de la zone ; comparer noms normalisés et proximité/couverture géométrique.
3. Distinguer correspondance sûre, ambiguë, absence de correspondance et conflit.
4. Ne retenir pour le pilote que des voies OSM existantes avec une correspondance non ambiguë et une proposition de correction de `name`.
5. Vérifier les objets et versions OSM à nouveau avant export ; conserver les autres tags et les références des nœuds.
6. Exclure individuellement les voies modifiées, déjà conformes, ambiguës ou en échec de contrôle.
7. Faire relire humainement le lot et le résultat dans JOSM.

Les seuils, les cas d'essai, les faux positifs, la taille et la zone du lot pilote doivent être publiés avant consultation finale. Le filaire BAL sert de référence pour l'adressage, mais ne remplace pas automatiquement les conventions OSM, les noms d'usage et la vérification terrain.

## Garde-fous et déroulement
- État actuel : simulations, exports JOSM et osmChange non téléversables ; **aucun envoi OSM**.
- Pilote envisagé : petit lot de noms, sur une seule commune, après consultation et accord sur le processus.
- Ne pas remplacer un `name` OSM sans contrôle des variantes, langues, usages et noms multiples.
- Respecter les contributeurs locaux, demandes d'exclusion (« opt out »), changements récents et objections.
- Documenter les identifiants OSM, anciennes/nouvelles valeurs, versions, exclusions, date, commentaire et source.
- Prévoir le suivi des changesets et un plan de correction / retour arrière avant publication.
- Si l'opération est qualifiée d'**import** : suivre les Import Guidelines, documenter le plan sur le wiki, solliciter l'accord local, déposer la proposition de revue avec les étiquettes requises, attendre au moins 14 jours après le message de revue **et résoudre les préoccupations**, puis utiliser un compte dédié à l'import.
- Si elle relève des **modifications automatisées/mécaniques** : documenter et discuter préalablement le procédé, identifier les modifications, appliquer les recommandations de tags de changeset et respecter les demandes d'exclusion.
- Une confirmation cochée dans l'application ne vaut **ni permission juridique ni accord communautaire**.

## Consultation — questions à soumettre
1. Les corrections semi-automatiques de noms BAL sur ways existants relèvent-elles de la procédure d'import dans ce périmètre ?
2. La licence et la provenance du jeu pilote permettent-elles la réutilisation OSM ?
3. Quels seuils de rapprochement et quels contrôles humains la communauté locale recommande-t-elle ?
4. Quels noms OSM doivent être conservés malgré un libellé BAL différent ?
5. Quel compte, quels tags de changeset et quelle taille de pilote sont adaptés ?
6. Comment gérer les exclusions, les signalements et les retours arrière ?

## Suivi des validations (à compléter)
- Lien vers la discussion communautaire : **non renseigné**.
- Lien vers la page wiki OSM : **non renseigné**.
- Date de publication de la proposition de revue : **non renseignée**.
- Résultat des échanges / objections résolues : **non renseigné**.
- Compte de contribution approprié : **à confirmer selon qualification de l'opération**.
- Décision de lancement : **non prise**.

## Références
- https://wiki.openstreetmap.org/wiki/Import/Guidelines
- https://wiki.openstreetmap.org/wiki/Automated_Edits/Code_of_Conduct
- https://www.data.gouv.fr/pages/legal/licences/etalab-2-0
