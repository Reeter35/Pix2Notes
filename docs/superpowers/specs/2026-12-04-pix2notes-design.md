# Pix2Notes — Document de conception

*Date : 2026-12-04 · Statut : en attente d'approbation*

## 1. Intention

Pix2Notes transforme les photos des pages d'un cours (notes manuscrites ou dactylographiées, avec schémas et images) en une **fiche de révision** propre au format Markdown, exportable en PDF.

L'utilisateur est **une seule personne** (le propriétaire du projet) qui révise ses propres cours. Le risque principal est d'**apprendre quelque chose de faux** : un mot mal lu, une date ou une formule erronée dans les notes d'origine. L'outil doit donc :

1. lire fidèlement, sans jamais deviner un mot ;
2. faire compléter par l'utilisateur ce qui est incertain, et marquer explicitement ce qui reste illisible ;
3. vérifier les faits clés contre des sources fiables et signaler les écarts, sans jamais corriger de lui-même.

## 2. Objectifs, non-objectifs, anti-objectifs

### Objectifs

- Prendre en entrée **plusieurs photos qui sont les pages successives d'un même cours**, et produire **un seul document**.
- Redimensionner chaque image avant traitement (côté le plus long entre 1080 et 1440 px, ratio conservé).
- Extraire texte, formules, listes, schémas et images, avec un **niveau de confiance de lecture** par passage : clair, incertain, illisible.
- **Human in the loop** : chaque passage incertain est soumis à l'utilisateur. Ce qui ne peut pas être complété est marqué `[illisible]` dans la fiche.
- **Vérification des faits clés** (dates, définitions, formules, chiffres, noms) : verdict ✅ confirmé, ⚠️ contredit ou ❔ non vérifié, avec les liens vers les sources.
- Sources autorisées uniquement : académiques, gouvernementales, encyclopédies en ligne (Wikipedia).
- Schémas : proposition redessinée en Mermaid quand c'est possible, original découpé toujours conservé, choix validé par l'utilisateur.
- Export : archive `.zip` (`fiche.md`, `images/`, `annexes/`) et PDF généré à côté.

### Non-objectifs

- Multi-utilisateurs, partage, édition collaborative.
- Modèle de vision local (prévu par l'architecture, pas implémenté en v1).
- Application mobile native. La page d'import est utilisable sur téléphone, mais l'écran de validation est pensé pour un ordinateur.
- Vérification de chaque phrase : seuls les faits vérifiables sont contrôlés.

### Anti-objectifs (échec même si « ça marche »)

- L'outil **invente ou complète un mot** sans validation humaine.
- L'outil **corrige un fait** de lui-même, même quand une source le contredit.
- Une source hors du périmètre autorisé (blog, forum, site commercial) apparaît dans la fiche.
- Un traitement en cours (et déjà facturé) est perdu à cause d'un redémarrage.
- Une phrase coupée entre deux pages est découpée ou dupliquée dans la fiche.

## 3. Contraintes

Issues de `CLAUDE.md` :

- Backend Python 3, front React.js servi par Node.js.
- Hébergement k8s/k3s, déploiement via Helm.
- Connexions chiffrées (TLS), dépendances à jour, suivi des CVE.
- PEP 8 / PEP 20, eslint, Clean Code, commentaires expliquant les algorithmes sur chaque fonction, nommage explicite.
- Développement piloté par les tests (TDD), code modulaire.
- `README.md` (structure, build, déploiement) et documentation d'utilisation en Markdown.

Autres :

- Modèle de vision : **API dans le cloud** (décision de l'utilisateur). L'utilisateur disposera d'un GPU léger, à exploiter éventuellement plus tard.
- Les photos sont envoyées à un fournisseur externe : acceptable pour des notes de cours personnelles (décision de l'utilisateur).
- **Accès uniquement local** (réseau domestique), jamais exposé sur Internet (décision de l'utilisateur).
- **PostgreSQL et Redis intégrés à la chart Helm** (décision de l'utilisateur).
- **Pas de GitHub Actions** (décision de l'utilisateur) : les contrôles qualité tournent en local.

## 4. Approches envisagées

| Approche | Description | Compromis |
|---|---|---|
| 1. Application simple | FastAPI avec tâches de fond dans le même processus, SQLite, fichiers sur volume | Le plus simple, mais un traitement long est perdu si le pod redémarre |
| **2. API + worker + file de tâches** ✅ | FastAPI pour l'API, worker Python, file Redis (arq), PostgreSQL, fichiers sur volume, front React servi par Node | Reprise après redémarrage et interface fluide. Étapes testables séparément. Deux services de plus à déployer |
| 3. Microservices | Un service par étape (lecture, vérification, schémas, export) | Écartée : complexité injustifiée pour un seul utilisateur |

**Choix de l'utilisateur : approche 2.** Un traitement de plusieurs minutes, qui facture des appels d'API, doit survivre aux redémarrages de pods. Le découpage colle aux étapes du traitement.

## 5. Décisions prises avec l'utilisateur

| Sujet | Décision |
|---|---|
| Usage | Notes de cours à réviser, pour l'utilisateur seul |
| Fiabilité | Option B : confiance de lecture **et** vérification des faits clés |
| Faits contredits | Signalés avec la source, jamais corrigés automatiquement : l'utilisateur tranche |
| Modèle | API cloud, derrière une interface interchangeable |
| Schémas | Option C : Mermaid quand c'est possible, original toujours conservé, validation par l'utilisateur. Repli sur l'original seul quand le schéma n'est pas transposable |
| Livrable | Archive `.zip` (`fiche.md`, `images/`, `annexes/`) et PDF |
| Écran de validation | Option C « fiche annotée » : la fiche finale avec les problèmes surlignés et numérotés, les corrections en marge, et un bouton pour afficher la photo d'origine. Maquettes : https://claude.ai/artifact/JWGduxuZoay43tUWuDzmPT |
| Architecture | Approche 2 |
| Entrée | Les photos sont les **pages successives d'un même cours** |
| Accès | Uniquement sur le réseau local |
| PostgreSQL / Redis | Intégrés à la chart Helm |
| CI | Pas de GitHub Actions |

## 6. Fonctionnement

### 6.1 Parcours utilisateur

1. **Nouveau cours** : titre et matière.
2. **Import des pages** : glisser-déposer de plusieurs photos. Vignettes dans l'ordre d'import, **réordonnables par glisser-déposer**, suppression possible. L'outil peut *suggérer* un ordre si des numéros de page sont visibles, sans jamais réordonner seul.
3. **Lancement du traitement** : suivi de l'avancement par page et par étape.
4. **Validation** (écran « fiche annotée ») : l'utilisateur traite les points dans l'ordre de la fiche : lectures incertaines, mots non lus, faits contredits ou non vérifiés, schémas.
5. **Corrections libres** *(choix du concepteur)* : en plus des points signalés, l'utilisateur peut corriger **n'importe quel passage** de la fiche, y compris un passage lu « clair ». La correction est enregistrée à côté de la lecture d'origine (traçabilité), et un fait modifié est revérifié.
6. **Export** : téléchargement du `.zip` et du PDF. Possible à tout moment ; les points non traités apparaissent alors marqués dans la fiche.

### 6.2 Traitement (pipeline du worker)

Chaque étape est un module indépendant, testé séparément, dont le résultat est enregistré en base. Si une étape échoue ou si le worker redémarre, le traitement **reprend à l'étape interrompue**.

1. **Préparation des images**
   - Correction de l'orientation EXIF, prise en charge de JPEG, PNG, WebP et **HEIC** (photos d'iPhone).
   - Redimensionnement : côté le plus long ramené à 1440 px s'il dépasse, ratio conservé. Une image dont le côté le plus long est sous 1080 px est agrandie à 1080 px, avec un avertissement de qualité affiché.
   - L'original est conservé pour les découpes de figures.
2. **Lecture page par page** (modèle de vision)
   - **Ordre verrouillé** *(choix du concepteur)* : une fois le traitement lancé, l'ordre des pages ne peut plus changer. On peut seulement **ajouter des pages à la fin**, lues avec le contexte de la dernière page. Pour réordonner, on duplique le cours et on relance (avec un avertissement sur le coût).
   - Les pages sont lues **dans l'ordre**. Chaque appel reçoit en contexte la fin du texte de la page précédente et le titre de la section en cours, pour les phrases coupées et la continuité des sections.
   - Sortie structurée (JSON validé par schéma) : blocs (titre, paragraphe, liste, formule, schéma, image, tableau) avec leur position sur l'image ; pour chaque passage, un niveau de confiance (`clair`, `incertain`, `illisible`) et, si incertain, la lecture proposée.
   - Consigne au modèle : **ne jamais compléter ni deviner**. Ce qui n'est pas lisible est rendu comme `illisible`, sans proposition.
   - Les pages difficiles (beaucoup de passages incertains) sont relues avec le modèle le plus puissant avant d'être soumises à l'utilisateur.
3. **Assemblage du cours**
   - Fusion des pages en un seul document : une phrase ou une liste coupée en bas de page est raccordée au début de la suivante ; la hiérarchie des titres reste continue d'une page à l'autre.
   - Chaque passage garde son origine (page, position) pour pouvoir afficher la photo d'origine.
4. **Figures**
   - Découpe des schémas et images depuis l'original, à partir des positions données par la lecture.
   - Pour chaque schéma, tentative de conversion en Mermaid. Si le schéma n'est pas transposable (croquis, courbe, dessin), seul l'original est proposé.
5. **Vérification des faits**
   - Extraction des affirmations vérifiables sur **le document assemblé**, avec dédoublonnage.
   - Recherche de sources dans le périmètre autorisé : API Wikipedia (français d'abord, anglais ensuite), OpenAlex ou Crossref pour les publications, et recherche web limitée à une **liste blanche de domaines** (gouvernementaux, universitaires, encyclopédies).
   - *(Choix du concepteur)* La recherche web passe par l'**outil de recherche web de l'API Claude** avec le paramètre `allowed_domains` (pas de clé supplémentaire). Le code **revérifie** que chaque URL retenue appartient à la liste blanche avant de l'enregistrer.
   - Comparaison de l'affirmation avec l'extrait de la source → ✅ confirmé, ⚠️ contredit (avec la valeur trouvée) ou ❔ non vérifié.
   - Les affirmations contenant un passage encore incertain sont vérifiées **après** la validation de ce passage.
6. **Génération**
   - Markdown : titres, listes, formules en LaTeX (`$…$`), schémas en blocs ```` ```mermaid ```` avec l'original en lien, images dans `images/`, sources en notes de bas de page, passages illisibles marqués `[illisible]`.
   - PDF : rendu du Markdown, avec les schémas Mermaid convertis en SVG.
   - Annexes (`annexes/`) : photos d'origine des pages et rapport de vérification (liste des faits, verdicts, sources).

### 6.3 Règles « ne jamais deviner »

- Une lecture incertaine n'entre dans la fiche finale **que** validée par l'utilisateur. Sinon elle est affichée comme incertaine dans l'export.
- États d'un passage : `clair` → (`corrigé`) ; `incertain` → `validé` | `corrigé` | `illisible` ; `non lu` → `complété` | `illisible`.
- Un passage que le modèle n'a pas pu lire (`non lu`, sans proposition) est **quand même soumis** à l'utilisateur, qui peut le compléter ou confirmer qu'il est illisible *(choix du concepteur)*. « Illisible » est l'état final quand personne ne peut le lire.
- Un fait contredit garde la valeur des notes tant que l'utilisateur ne la corrige pas. La décision est enregistrée.
- Un schéma redessiné n'entre dans la fiche qu'après validation. À défaut, c'est l'original qui est utilisé.

## 7. Architecture technique

```
[Navigateur] ──TLS──▶ [Ingress] ──▶ [front : Node.js + React]
                                          │ proxy /api
                                          ▼
                                    [api : FastAPI] ──▶ [PostgreSQL]
                                          │                 ▲
                                          ▼                 │
                                     [Redis / arq] ──▶ [worker Python] ──▶ API Claude, Wikipedia, OpenAlex…
                                                            │
                                                     [Volume : images, exports]
```

- **api** (Python, FastAPI) : cours, pages, upload, ordre, état du traitement, validations, export.
- **worker** (Python, arq) : les étapes du pipeline, une tâche par étape et par page, avec reprise.
- **front** (React servi par un serveur Node.js) : import, suivi, écran de validation, export. Le serveur Node sert les fichiers du front et relaie `/api` vers FastAPI.
- **PostgreSQL** : cours, pages, blocs, passages, figures, faits, sources, décisions de l'utilisateur.
- **Volume persistant** : images originales, images redimensionnées, découpes, exports.
- **Accès au modèle** : une interface `VisionModel` / `LanguageModel` avec une seule implémentation en v1 (API Claude). Un modèle local pourra être branché plus tard sans toucher au pipeline.
- **Helm** : une chart pour `api`, `worker`, `front`, **PostgreSQL et Redis**. Clé d'API dans un Secret, Ingress en TLS.
  - *(Choix du concepteur)* PostgreSQL et Redis sont déployés depuis leurs **images officielles**, chacun dans son propre StatefulSet écrit dans la chart (une instance chacun). Les sous-charts Bitnami ne sont plus une option gratuite fiable.
  - *(Choix du concepteur)* Une sauvegarde quotidienne de la base (`pg_dump`, CronJob) est écrite sur le volume, avec une rétention configurable.
  - *(Choix du concepteur)* Cible : **k3s à un seul nœud** avec le stockage `local-path` par défaut. L'API et le worker partagent le volume sur ce nœud. Si le cluster passe à plusieurs nœuds, il faudra un stockage objet (MinIO), et l'accès aux fichiers est isolé dans un module pour rendre ce changement simple.
- **Accès local** *(choix du concepteur)* : pas de connexion utilisateur en v1. L'Ingress n'est joignable que depuis le réseau local, et une NetworkPolicy limite les flux internes. TLS par un certificat d'une autorité interne (émetteur auto-signé de cert-manager). Un **plafond de dépense quotidien** sur l'API (configurable) protège contre un usage accidentel.
- **Images de conteneur** *(choix du concepteur)* : construites en local et importées directement dans k3s (`k3s ctr images import`) ; le dépôt d'images est configurable dans les valeurs Helm pour passer à un registre plus tard.

## 8. Qualité et sécurité

- TDD sur chaque module. Les appels aux API externes sont simulés dans les tests unitaires à partir de réponses enregistrées. Un petit jeu de photos de test sert aux tests de bout en bout.
- Contrôles qualité **en local, sans GitHub Actions** *(choix du concepteur)* : un `Makefile` (`make lint`, `make test`, `make audit`, `make build`) et des hooks `pre-commit` exécutent lint (ruff/PEP 8, eslint), tests, audit des dépendances (`pip-audit`, `npm audit`) et scan des images de conteneur pour les CVE (Trivy).
- Suivi des CVE : un rapport `make audit` horodaté est conservé dans `docs/securite/`. Les alertes Dependabot de GitHub (service indépendant des Actions) peuvent être activées en complément.
- TLS sur l'Ingress ; aucune clé dans le code ni dans les images.

## 9. Laissé au constructeur

- Choix précis des bibliothèques (ORM, migrations, glisser-déposer, rendu Markdown et PDF, conversion Mermaid → SVG), dans le respect des contraintes ci-dessus.
- Format exact des prompts et des schémas JSON de sortie du modèle.
- Seuils de « page difficile » déclenchant la relecture avec le modèle le plus puissant.
- Liste blanche initiale des domaines de sources (modifiable par configuration).
- Organisation interne des modules et des tests, découpage des tâches arq.
