# gcms-virtuelle
Simulateur pédagogique interactif de chromatographie en phase gazeuse couplée à la spectrométrie de masse (GC-MS) en HTML/JS autonome. Conçu pour former les étudiants (Licenc# 🧪 GC-MS Virtuelle — Simulateur Pédagogique d'Analyse Instrumentale

[![License: MIT](https://shields.io)](https://opensource.org)
[![HTML5 / JS](https://shields.io)]()
[![Open Science](https://shields.io)]()

**GC-MS Virtuelle** est un poste de travail interactif et autonome (100 % côté client, sans installation ni serveur requis) simulant un système complet de **Chromatographie en Phase Gazeuse couplée à la Spectrométrie de Masse (GC-MS)**.

Ce projet a été développé pour offrir aux étudiants de **Licence et Master en chimie analytique** une véritable pratique expérimentale du pilotage d'instrument, de l'optimisation de méthodes et du diagnostic de pannes, particulièrement dans les universités et régions où l'accès à un parc analytique réel est limité par les coûts d'achat et de maintenance.

---

## 🎯 Objectifs pédagogiques

* **Comprendre l'architecture instrumentale :** Visualisation dynamique du trajet des analytes (injecteur Split/Splitless, four programmable, colonne capillaire, ligne de transfert, source d'ionisation EI/CI, analyseur quadripolaire et détecteur).
* **Maîtriser le développement de méthode :** Étude de l'impact du gaz vecteur ($\text{He}$, $\text{H}_2$, $\text{N}_2$), des dimensions de colonne, du débit et des rampes de température sur la résolution ($R_s$), le nombre de plateaux théoriques ($N$) et le facteur d'asymétrie.
* **Exploiter les données analytiques :** Lecture de chromatogrammes (TIC / EIC), intégration de pics, calcul des indices de rétention (**Kováts** et **LRI**), interprétation des spectres de masse (ion moléculaire, fragments caractéristiques) et quantification par étalonnage interne/externe.
* **Diagnostiquer les pannes réelles :** Accordage et contrôle qualité avec le **PFTBA** (*perfluorotributylamine*), détection de fuites d'air/eau ($m/z\ 18, 28, 32$), contamination de liner, saignement de colonne (*column bleed*) ou vieillissement du filament.

---

## ✨ Fonctionnalités principales

* **Moteur physico-chimique temps réel :** Simulation des temps de rétention, élargissement des pics (équation de Van Deemter), séparation d'isomères critiques (ex. *p*-xylène / *m*-xylène) et profils de masse avec résolution FWHM.
* **Schéma synoptique animé (SVG) :** Suivi en direct de la température du four, de la pression en tête de colonne ($P_{in}$), de l'état du filament et du signal TIC pendant l'acquisition.
* **Module de contrôle et diagnostic PFTBA :** Mode normal et **mode panne aléatoire (défi)** permettant aux étudiants d'identifier une défaillance instrumentale à partir des ratios isotopiques et des ions témoins ($m/z\ 69, 219, 502$).
* **Physique du quadripôle :** Visualisation interactive du diagramme de stabilité de Mathieu (résolution numérique RK4) illustrant le filtrage des ions en modes *Full Scan* et *SIM*.
* **Interopérabilité et bibliothèques :** Import/export de spectres aux formats standards **MSP** et **JSON**, et export du journal d'essais.
* **Modes d'enseignement intégrés :**
  * *Vue guidée (TP)*, *Mode libre*, et *Mode Examen* (masquage des aides et génération de défis partageables via paramètre d'URL `?defi=...`).
  * QCM d'auto-évaluation intégrés.

---

## 🚀 Utilisation rapide (Zéro installation)

L'application est entièrement contenue dans un fichier HTML autonome :

1. **Téléchargez** le fichier `.html` depuis la section [Releases](../../releases) ou clonez ce dépôt :
   ```bash
   git clone https://github.com
   ```
2. **Ouvrez** simplement le fichier `.html` par un double-clic dans n'importe quel navigateur moderne (Chrome, Firefox, Edge, Safari).
3. **Aucune connexion internet** ni dépendance externe n'est requise pour faire fonctionner le simulateur en salle de TP.

---

## 🗺️ Feuille de route (Roadmap)

* [x] Moteur chromatographique complet (isotherme & gradient, Kováts/LRI, Van Deemter)
* [x] Module d'accordage PFTBA et scénarios de pannes aléatoires
* [x] Diagramme de stabilité de Mathieu pour l'analyseur quadripolaire
* [x] Interface type poste de travail analytique multi-colonnes
* [ ] **Technicien de laboratoire virtuel (IA) :** Intégration d'un assistant conversationnel socratique (via API LLM) capable de lire l'état de l'instrument et de guider l'étudiant pas à pas lors des séances de dépannage.
* [ ] **Extension LC-MS / HPLC-MS :** Déploiement du module dédié à la chromatographie liquide et aux sources d'ionisation à pression atmosphérique (ESI / APCI).

---

## 🤝 Contribution et utilisation académique

Ce projet est diffusé sous **licence MIT** afin de faciliter son adoption libre par les enseignants, chercheurs et étudiants du monde entier.

* **Enseignants :** Vous êtes libres d'utiliser, modifier et déployer ce simulateur sur les postes de vos salles de travaux pratiques ou sur votre plateforme Moodle/ENT.
* **Contributeurs :** Les suggestions d'amélioration scientifique (nouvelles phases stationnaires, matrices complexes, scénarios de pannes supplémentaires) sont les bienvenues via les *Issues* ou *Pull Requests*.

---

## 📝 Citation

```bibtex
@software{gcms_virtuelle_2026,
  author = {Abdelmounaim SAFER},
  title = {GC-MS Virtuelle : Simulateur pédagogique interactif pour l'enseignement de la chromatographie en phase gazeuse et de la spectrométrie de masse},
  year = {2026},
  url = {https://github.com}
}
```
e/Master) au pilotage instrumental, à l'optimisation de méthode, à l'accordage PFTBA et au diagnostic de pannes dans les environnements dépourvus d'équipements coûteux.
