# Moteurs et outils VR

Les moteurs de jeu actuels intègrent des fonctionnalités pour la réalité virtuelle (VR). Unity, par exemple, propose l’initiative **Unity XR** (XR Plug-in Management, XR Interaction Toolkit, etc.), tandis que Godot dispose d’outils OpenXR/XR intégrés. Ces frameworks fournissent la base multiplateforme du développement VR (détection casque, entrées spatiales, déploiement). Cependant, la conception « immersive » des jeux VR va au-delà des moteurs classiques : elle nécessite des interfaces de création où le développeur agit *dans* l’espace 3D.

## Interfaces immersives de conception

Plusieurs travaux récents explorent des éditeurs VR permettant de modéliser et programmer directement en immersion. Par exemple, **FlowMatic** (Zhang & Oney, 2020) est un outil immersif basé sur une notation graphique *dataflow* en VR : les utilisateurs y composent visuellement le comportement des objets par des blocs reliés, en manipulant directement les primitives de programmation dans l’espace [1](https://github.com/miel-uqac/TheHandExperiment/wiki/_new?wiki%5Bname%5D=_Footer#user-content-fn-1).

D’autres projets combinent bureau et VR. Holm *et al.* (2013) ont conçu un outil hybride où un auteur assemble la scène sur PC (avec programmation visuelle) tandis qu’un second la teste simultanément en réalité virtuelle [2](https://github.com/miel-uqac/TheHandExperiment/wiki/_new?wiki%5Bname%5D=_Footer#user-content-fn-2).

Dans la même veine, **BlenderCAVE** (Katz, 2013) étend le moteur Blender à la VR : il sert de « graphe de scène » stéréoscopique multi-utilisateur, permettant aux concepteurs de tirer profit de l’éditeur Blender (scène, logique, physique) *depuis* un casque VR [3](https://github.com/miel-uqac/TheHandExperiment/wiki/_new?wiki%5Bname%5D=_Footer#user-content-fn-3).

Enfin, des études se penchent sur des interfaces immersives simplifiées : Eroglu *et al.* (2024) proposent le **modulation mapping**, une programmation visuelle immersive allégée où l’on relie des sources d’entrée aux propriétés d’objets (valeurs modulables) par simple tracé de connexion dans la scène [4](https://github.com/miel-uqac/TheHandExperiment/wiki/_new?wiki%5Bname%5D=_Footer#user-content-fn-4).

Ces travaux montrent que l’édition en VR favorise des interactions naturelles (voix, gestes, manipulation d’objets) et ouvre la voie à des outils de création plus intuitifs. De plus, l’intégration de l’IA générative est explorée : Vachha (2024) décrit **Dreamcrafter**, un système d’édition de scènes 3D en VR combinant IA (NeRF, 3D Gaussian Splatting) et multiples modes d’entrée (langage naturel, gestuelle, *proxy* pour réduire la latence) [5](https://github.com/miel-uqac/TheHandExperiment/wiki/_new?wiki%5Bname%5D=_Footer#user-content-fn-5).

## Programmation immersive en VR

D’autres recherches ciblent la partie codage et logique de jeu en VR. L’idée est de développer un jeu VR « entièrement dans la VR » : éditer les scripts, configurer la logique de jeu et tester sans retour à l’écran plat.

Par exemple, Kao *et al.* (2020) présentent **Hack.VR**, un jeu pédagogique en VR qui illustre plusieurs approches de programmation immersive (notation par blocs, choix multiples de snippets, visualisation de code) en environnement gamifié [6](https://github.com/miel-uqac/TheHandExperiment/wiki/_new?wiki%5Bname%5D=_Footer#user-content-fn-6).

Geier *et al.* (2022) ont mis au point un prototype d’IDE « VR-native » à retour continu : le programmeur écrit du code (Smalltalk), voit le monde VR se mettre à jour immédiatement, et manipule classes/méthodes par simple déplacement d’objets 3D [7](https://github.com/miel-uqac/TheHandExperiment/wiki/_new?wiki%5Bname%5D=_Footer#user-content-fn-7).

Plus récemment, Giannaccari *et al.* (2025) étudient la maintenance de code en VR. Ils représentent classes et méthodes comme des « glyphes » 3D dans un espace VR, utilisant une métaphore de ville : le programmeur peut saisir et déplacer des glyphes (objets) pour effectuer des refactorings dans le monde virtuel [8](https://github.com/miel-uqac/TheHandExperiment/wiki/_new?wiki%5Bname%5D=_Footer#user-content-fn-8).

Incarnation et perspectives utilisateur

Une autre dimension clé de l'expérience en VR concerne l'incarnation et la perspective utilisateur. Une étude récente (2025) explore l’impact de la vue à la première personne vs troisième personne sur la navigation et le sentiment d’incarnation. Les auteurs comparent trois niveaux de réalisme des avatars (abstrait, générique, réaliste en nuage de points). Ils concluent que la première personne reste la plus efficace pour les tâches de navigation, sauf si la vue à la troisième personne est accompagnée d’un avatar très réaliste. Cela souligne l’importance de la représentation de soi pour renforcer la présence et la performance dans les environnements immersifs [9](https://github.com/miel-uqac/TheHandExperiment/wiki/_new?wiki%5Bname%5D=_Footer#user-content-fn-9).

## Synthèse et perspectives

Ces travaux illustrent les pistes explorées pour un développement de jeux VR entièrement immersif. Les technologies clefs incluent :

* **Programmation visuelle en 3D** (flux de données, glyphes manipulables à la main)
* **Interfaces directes** (manipulation d’objets, commandes vocales et gestuelles)
* **Compatibilité XR** avec les moteurs de jeu actuels (Unity, Godot, etc.)

### Enseignements clés

* La VR apporte un *environnement élargi* propice à l’exploration (disposition libre des éléments).
* Les retours immédiats sont très appréciés des développeurs.
* Les interactions immersives sont intuitives mais encore limitées en précision et en productivité.
* La perspective à la première personne est souvent préférable en VR : comme le montrent Medeiros et al. (2018), la vue à la troisième personne nuit à la navigation naturelle et à la perception spatiale en immersion
* L'édition VR combinée au bureau reste, pour l’instant, la solution la plus viable.

---

## Références

1: Zhang, A., & Oney, S. (2020). FlowMatic: An Immersive Visual Programming System for VR. *UIST 2020*.

2: Holm, J., et al. (2013). Collaboration in Mixed Reality Environments for Game Development. *ICSE Workshop on Games*.

3: Katz, B. (2013). BlenderCAVE: Immersive editing in Blender. *IEEE VR*.

4: Eroglu, E., et al. (2024). Modulation Mapping for Immersive Interaction. *ACM CHI EA*.

5: Vachha, A. (2024). Dreamcrafter: VR world creation using AI. *IEEE VR*.

6: Kao, C. Y., et al. (2020). Hack.VR: Teaching programming in virtual reality. *CHI Extended Abstracts*.

7: Geier, D., et al. (2022). Immersive Smalltalk: Live coding in VR. *IEEE Software*.

8: Giannaccari, C., et al. (2025). VR Glyph Cities: Visual code maintenance in immersive environments. *ICSE SEIS*.

9: Medeiros, D., dos Anjos, R. K., Mendes, D., Pereira, J. M., Raposo, A., & Jorge, J. (2018). Keep my head on my shoulders! Why third-person is bad for navigation in VR. VRST 2018, Article 16, 1–10. ACM.