# Interface de collaboration — Ismail / Ilyass

Source : HAPT UCI, DOI 10.24432/C54G7M (CC BY 4.0).
- hapt_features_raw.csv : 80 features originales + métadonnées.
- hapt_standardized.csv : features standardisées sur train + métadonnées.
- feature_names.json : colonnes exactes à utiliser dans les modèles.
- participants.json : splits disjoints par participant.
- comparison_ids.csv : IDs du benchmark commun (max 1800 par split), NE PAS modifier.
- embeddings_pca.csv : projection PCA 2D, ajustée sur train, pour M3/M4.
- embeddings_pca95.csv : extension PCA 95 %, hors benchmark principal 2D.
- experiment_config.json : paramètres et identifiant SHA-256 du benchmark.

À retourner dans shared/ :
1. embeddings_tsne.csv et embeddings_umap.csv, colonnes observation_id,split,dim_1,dim_2,
   avec tous les IDs du benchmark, sans doublons. Conserver exactement les IDs/splits.
2. reduction_timings.csv (facultatif) : representation,split,reduction_time_s
   (representation = TSNE ou UMAP). Préciser le protocole de mesure ; ne pas assimiler
   un temps d'entraînement sur train à un temps de transformation seul.
3. dbscan_metrics.csv, avec une ligne par pipeline et split (validation/test) :
   pipeline,representation,split,silhouette_original,ari,coverage,stability,clustering_time_s,
   benchmark_sha256. Pipelines M2/M4/M6/M8. Consulter les colonnes supplémentaires du
   fichier kmeans_metrics.csv dans results/ismail après une exécution de la section 8.
   Coverage = fraction non bruitée (0-1). ARI sur tous les points (bruit = -1).
   Silhouette_original = silhouette sur les non-bruités dans l'espace original standardisé ;
   publier séparément la couverture. Stabilité = ARI moyen des assignations sur les mêmes
   observations (si estimation possible) ; ne pas inventer de score si non calculable.
   clustering_time_s = temps de clustering seul, moyenne par répétition, hors métriques.

Le benchmark principal est transductif. Paramètres choisis sur développement/validation,
puis fixés sur test. La stabilité K-Means est conditionnelle aux embeddings fixes ;
DBSCAN étant déterministe, utiliser un protocole documenté de perturbation/rééchantillonnage.
Le classement global ne doit pas masquer cette différence de protocoles de stabilité.
Les labels réels servent à l'évaluation externe, jamais au fitting.
Les fichiers collectés doivent provenir d'expériences réelles ; pas de métriques fictives.
