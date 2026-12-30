# Viabilité d'une délocalisation ostréicole partielle : Étang de Thau vs Mer ouverte

Étude de cas quantitative et financière analysant la pertinence d'un modèle hybride **80 % étang de Thau / 20 % mer ouverte** (11 tonnes sur 2 filières équipées) pour une exploitation ostréicole moyenne de **55 t/an**.

## Contexte & Problématique
Face aux crises lagunaires (malaïgues, variations extrêmes de salinité et températures estivales élevées), délocaliser 20 % de la production en mer ouverte permet-il de sécuriser le chiffre d'affaires tout en restant viable économiquement sur 10 ans ?

## Données & Sources
* **Données environnementales (2022–2026) :** Ifremer / Quadrige — Réseau REPHY (mesures validées en surface 0–1 m).
  * Lagune : `104-P-001` — Bouzigues (a) (203 mesures de température, 203 de salinité).
  * Mer ouverte : `102-P-118` — Marseillan plage-est (129 mesures de température, 129 de salinité).
* **Hypothèses technico-économiques :** calibrées à partir d'Agreste GraphAgri 2025, FranceAgriMer, Cépralmar, Ifremer et du dispositif FEAMPA (mesure M9).

## Principaux résultats

### 1. Comparaison environnementale (2022–2026)
![Comparaison température et salinité Thau vs Mer](figures/comparaison_thau_vs_mer.png)

* **Salinité :** plus stable en mer ouverte (max **38,7** contre **41,8** à Bouzigues en période d'évaporation estivale). Les deux sites subissent toutefois de forts épisodes de dessalure (27,2–27,5).
* **Température :** effet tampon de la mer en hiver (min **8,6 °C** vs **5,3 °C** en lagune ; écart-type 5,27 °C vs 6,03 °C), mais pics estivaux quasi identiques (**28,2 °C** vs **28,3 °C**, franchissant régulièrement le seuil des 25 °C).

### 2. Modélisation financière sur 10 ans (taux d'actualisation 5 %)
![Trésorerie différentielle actualisée sur 10 ans](figures/rentabilite_3_scenarios_10ans.png)

| Scénario | Gain espéré (B − A) | CAPEX net (après FEAMPA) | VAN 10 ans (5 %) |
| :--- | :---: | :---: | :---: |
| Défavorable à la mer | −42 343 €/an | 60 000 € | −386 961 € |
| Central | −20 775 €/an | 27 000 € | −187 417 € |
| Favorable à la mer | +18 443 €/an | 18 000 € | +124 411 € |

**Conclusion :** la délocalisation de 20 % en mer n'est **pas rentable par défaut**. Dans le scénario central, les surcoûts logistiques et la croissance plus lente en mer l'emportent sur la baisse de mortalité. Elle ne devient viable que lorsque le risque de crise lagunaire est élevé, couplé à un soutien public fort (subvention FEAMPA) et à une prime de valorisation commerciale.

## Structure du projet
* `data/raw/` : exports bruts Ifremer (non modifiés) et fichier des fermetures sanitaires.
* `data/processed/` : jeux de données nettoyés et filtrés en surface (0–1 m).
* `notebooks/01_cleaning.ipynb` : chargement, typage, contrôle qualité et export.
* `notebooks/02_visualization.ipynb` : courbes comparatives température & salinité.
* `notebooks/03_modeling.ipynb` : simulation financière des 3 scénarios et calcul de la VAN.
* `figures/` : graphiques exportés en haute résolution (300 dpi).

## Reproduire l'analyse
```bash
pip install pandas numpy matplotlib jupyter
