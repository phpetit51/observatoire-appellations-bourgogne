# Les appellations de Bourgogne : 84 AOC, leurs textes et leur hiérarchie

Jeu de données de l'**Observatoire VITACEAE** (Reims, France), version 1.5 (décembre 2026). Pour chacune des 84 appellations d'origine contrôlée de Bourgogne, il donne la date de reconnaissance, le cahier des charges de 2011, le dernier texte en vigueur et l'adresse du document. État des textes au 22 décembre 2026.

- **Étude complète** (méthode, 6 cartes, lecture des résultats, questions fréquentes) : [vitaceae.fr, Observatoire](https://vitaceae.fr/observatoire/droit-rural-du-foncier-viticole/appellations-bourgogne/)
- **Version de référence (PDF et données)** : [DOI 10.5281/zenodo.25579880](https://doi.org/10.5281/zenodo.25579880)
- **Version anglaise de l'étude** : [DOI 10.5281/zenodo.25579892](https://doi.org/10.5281/zenodo.25579892)
- **Aperçu des tables en ligne** : [Hugging Face](https://huggingface.co/datasets/phpetit/observatoire-appellations-bourgogne)

## Résultats principaux

- 84 appellations : 33 grands crus, 44 appellations de niveau village et 7 régionales. 36 ont été reconnues par des décrets du même jour, le 31 juillet 1937.
- 53 cahiers des charges n'ont pas changé depuis leur homologation de 2011 ; 31 ont été modifiés ou remplacés, dont 11 en 2026.
- 31 appellations de niveau village comportent des premiers crus, avec 668 noms de climats inscrits.
- 22 cahiers prévoient des mesures transitoires, surtout pour des vignes plantées sous d'anciennes règles.
- La liste publiée par l'Union européenne en 2009 donne pour 21 appellations une date différente de celle du cahier des charges.

## Fichiers

| Fichier | Lignes | Contenu |
|---|---|---|
| `VITACEAE_Etude_Appellations_Bourgogne_v1.5_T1_table_datee.csv` | 84 | Une ligne par appellation : niveau, secteur, date de reconnaissance, décret de 2011, dernier texte en vigueur, date de la liste UE de 2009, couleurs, rendement butoir, surfaces délimitées, adresse du cahier des charges |
| `VITACEAE_Etude_Appellations_Bourgogne_v1.5_T2_chronologie.csv` | 45 | Textes parus depuis 2012 : appellation, date du texte, date au Journal officiel, nature |
| `VITACEAE_Etude_Appellations_Bourgogne_v1.5_T3_climats.csv` | 699 | Noms de climats inscrits dans les cahiers des charges, par appellation, niveau et couleur |
| `VITACEAE_Etude_Appellations_Bourgogne_v1.5_T4_regles.csv` | 77 | Appellations de niveau village et grand cru : communes, délimitation, cépages, densité, charge maximale, élevage, mise en marché |
| `VITACEAE_Etude_Appellations_Bourgogne_v1.5_T5_mesures_transitoires.csv` | 119 | Mesures transitoires des cahiers en vigueur : vignes visées, date de référence, règle maintenue, fin |

CSV en UTF-8, séparateur point-virgule, virgule décimale.

## Sources

- Fiches produits de l'INAO et Journal officiel (Légifrance), consultés le 22/12/2026.
- Cahiers des charges homologués, Bulletin officiel du ministère de l'Agriculture, consultés le 22/12/2026.
- Liste des vins de qualité produits dans des régions déterminées, JOUE C 187 du 8 août 2009 (EUR-Lex), consultée le 23/12/2026.
- INAO, aire parcellaire des AOC viticoles (Géoplateforme IGN), extraction du 22/12/2026.

## Limites

- Les tables résument les cahiers des charges ; seuls le cahier lui-même et les plans officiels font foi.
- Les surfaces sont calculées sur des contours arrondis au mètre et peuvent différer légèrement des surfaces officielles.
- La couche de l'INAO ne contient pas encore les premiers crus de Pouilly-Loché et de Pouilly-Vinzelles.
- Une modification ancienne, déjà remplacée, peut manquer dans la chronologie.
- Les mesures transitoires propres aux arrêtés d'homologation n'ont pas été recherchées.

## English summary

Dataset of the VITACEAE Observatory (Reims, France), version 1.5, December 2026. For each of the 84 Burgundy AOCs it gives the date of recognition, the 2011 product specification, the latest text in force and the address of the document. There are 33 grands crus, 44 village-level and 7 regional appellations; 36 were recognised by decrees of 31 July 1937. 53 specifications are unchanged since 2011 and 31 have been amended or replaced, 11 of them in 2026. The village-level specifications list 668 premier cru climat names, and 22 specifications contain transitional measures. Texts as of 22 December 2026. Column names and values are in French; CSV files use semicolons and decimal commas. English study: [DOI 10.5281/zenodo.25579892](https://doi.org/10.5281/zenodo.25579892).

## Citation

Petit, Philippe (2026). *Les appellations de Bourgogne : 84 AOC, leurs textes et leur hiérarchie* (version 1.5). Observatoire VITACEAE. Zenodo. https://doi.org/10.5281/zenodo.25579880

Licence : CC BY 4.0. Auteur : Philippe Petit, VITACEAE, ORCID [0009-0000-9388-6370](https://orcid.org/0009-0000-9388-6370).
