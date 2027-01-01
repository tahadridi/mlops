# Rapport — Lab 7 : monitoring du modèle de scoring

## 1. Architecture déployée

Architecture de supervision du service de scoring :

```text
Client / Générateur de trafic
          |
          v
API FastAPI instrumentée (KServe / Knative)
          |
          +---- /metrics
          |       |
          |       v
          |    PodMonitor
          |       |
          |       v
          |    Prometheus ------> Alertmanager ------> Slack
          |       |
          |       +-------------> Grafana
          |
          +---- Logs des prédictions
          |       |
          |       v
          |      Alloy -------> Loki -------> Grafana
          |
          +---- Métriques de prédiction
                  |
                  v
             CronJob scoring-drift
                  |
             Référence DVC / S3
                  |
             Analyse Evidently
                  |
             Pushgateway ------> Prometheus
                  |
             Rapport HTML dans S3

Alerte ScoringDataDrift --> Webhook CT (Lab 6) --> KFP / MLflow
                                               --> Staging
                                               --> Argo CD / Production
```

Les composants sont déployés dans le cluster kind-mlops-lab5, principalement dans le namespace `monitoring`. Le service de scoring est dans le namespace `scoring`.

Prometheus collecte les métriques de l'API grâce au PodMonitor. Alloy collecte les journaux des pods et les transmet à Loki. Grafana centralise la visualisation des métriques et des logs.

Le CronJob `scoring-drift` compare les données de référence avec les prédictions récentes. Il publie les résultats dans Pushgateway et archive les rapports dans le stockage S3.

## 2. Instrumentation et dashboard

L'API expose ses métriques au format Prometheus sur `/metrics`.

Principales métriques observées :

| Métrique | Type | Utilité |
|---|---|---|
| `http_requests_total` | Counter | Nombre de requêtes HTTP, par handler et code |
| `ml_predictions_total` | Counter | Nombre de prédictions par résultat |
| `ml_prediction_score_count` | Counter d'histogramme | Nombre de scores produits |
| `ml_prediction_score_sum` | Counter d'histogramme | Somme des scores pour calculer leur moyenne |
| `ml_prediction_score_bucket` | Histogramme | Distribution des scores |
| `ml_inference_latency_seconds` | Histogramme | Durée des inférences et calcul du P95 |
| `ml_model_info` | Gauge | Informations sur le modèle déployé |
| `ml_predictions_by_group_total` | Counter | Analyse des décisions par groupe |
| `ml_drift_score` | Gauge | Score de dérive par variable |

Les métriques comportent notamment des labels permettant de distinguer le modèle, sa version, la révision, le résultat et le handler.

Le dashboard Grafana `scoring-overview` est provisionné et accessible. Son UID est `scoring-overview`. Il regroupe les indicateurs de trafic, les décisions, les scores, la latence, le drift, l'infrastructure et les logs.

La disponibilité du dashboard a été vérifiée via l'API Grafana (`/api/search?query=scoring-overview`).

Le trafic de validation sur la révision instrumentée 00009 a produit :
- 2 387 requêtes ;
- 0 erreur ;
- 58,5 % de décisions `bad` ;
- score moyen : 0,416.

Les métriques métier correspondantes ont été retrouvées dans Prometheus.

Les captures d'écran du dashboard en trafic normal et pendant une dérive restent à ajouter à ce rapport si elles sont requises pour la livraison visuelle.

## 3. Alertes

Les règles Prometheus sont définies dans `monitoring/scoring-alerts.yaml`.

| Alerte | Condition | Sévérité | Runbook |
|---|---|---|---|
| ScoringHighLatency | P95 > 200 ms pendant 5 min | warning | `monitoring/runbooks.md#scoringhighlatency` |
| ScoringErrorBudgetBurn | Burn rate > 14,4 sur 1 h et 5 min, ou > 6 sur 6 h et 30 min | critical | `monitoring/runbooks.md#scoringerrorbudgetburn` |
| ScoringDataDrift | `ml_drift_detected == 1`, avec partage des variables en dérive | warning | `monitoring/runbooks.md#scoringdatadrift` |
| ScoringPositiveRateShift | Écart du taux de décisions positives > 10 points | warning | `monitoring/runbooks.md#scoringpositiverateshift` |
| ScoringNoReplicaAvailable | Aucune réplique disponible | critical | `monitoring/runbooks.md#scoringnoreplicaavailable` |
| ScoringDriftJobStale | Aucune publication du job depuis 45 min | warning | `monitoring/runbooks.md#scoringdriftjobstale` |

Le burn rate est préférable à un seuil brut sur le taux d'erreur car il mesure la vitesse à laquelle le budget d'erreur du SLO est consommé.

La combinaison de fenêtres courtes et longues permet de détecter rapidement un incident important tout en évitant de déclencher une alerte pour une anomalie ponctuelle. Le SLO de disponibilité défini est de 99,5 %.

Les règles ont été chargées et leur état de santé a été vérifié dans Prometheus. La configuration Alertmanager et l'AlertmanagerConfig `scoring-slack` sont également présents.

## 4. Démo drift → alerte → ré-entraînement

Le scénario de détection compare les données de référence stockées dans S3 avec les requêtes récentes récupérées depuis Loki.

| Événement | Résultat observé |
|---|---|
| Génération de trafic | 2 387 prédictions validées sur l'API instrumentée |
| Analyse de drift précédente | 800 lignes de référence comparées à 5 000 requêtes Loki |
| Résultat Evidently | 0 variable en dérive sur 20 ; PSI inférieur au seuil de 0,25 |
| Publication | Métriques envoyées à Pushgateway et rapport HTML sauvegardé dans S3 |
| Pipeline CT | Un run KFP réussi a été observé dans l'historique : `0f74c16e-...`, avec promotion de la version 7 |

Le scénario de détection a été validé techniquement. Toutefois, cette exécution n'a pas démontré une alerte ScoringDataDrift en état Firing suivie d'une notification Slack et d'un lancement KFP automatique.

Le déclenchement complet de cette chaîne reste donc un scénario à démontrer séparément.

## 5. Analyse du canary

Le rapport `reports/m7/canary-analysis.md` documente le test négatif du 1er janvier 2027.

Révisions comparées :
- Stable : `scoring-model-predictor-00006`.
- Canary : `scoring-model-predictor-00008`.
- Trafic canary configuré : 10 %.
- Fenêtre d'analyse : 5 minutes.

| Garde-fou | Résultat | Interprétation |
|---|---|---|
| Observabilité | FAIL | Canary non scrapé (`up=0`) |
| Volume | WAIT | 0 requête sur les deux révisions |
| Erreurs | WAIT | Volume insuffisant pour conclure |
| Latence | WAIT | P95 indisponible |
| Scores | WAIT | Histogramme indisponible |
| Décisions | WAIT | Données insuffisantes |

Décision : `ROLLBACK`, car l'observabilité du canary n'était pas assurée.

Commande de rollback exécutée :

```bash
uv run python monitoring/canary_analysis.py --apply --push
```

Le rollback a été commité et poussé. L'environnement de production a ensuite été restauré avec l'image instrumentée :

```text
Image : ghcr.io/tahadridi/mlops/scoring-api:2.1.15
Révision : scoring-model-predictor-00009
model_version : 8
Trafic : 100 %
```

La cible Prometheus de la production a ensuite été vérifiée avec `up=1`. Les métriques métier ont également été retrouvées après génération de trafic.

Le test a donc validé le mécanisme de protection et de retour à une version stable, mais ne constitue pas une validation positive des performances d'un canary.

## 6. Améliorations à prévoir

1. **Améliorer les fenêtres de burn rate** : adapter les fenêtres et seuils aux volumes réels du service afin de limiter les faux positifs.
2. **Automatiser et sécuriser le ré-entraînement** : valider systématiquement les données, les métriques du modèle et les tests avant toute promotion en production.
3. **Améliorer le suivi des labels réels** : intégrer les résultats métier retardés pour mesurer la qualité réelle des prédictions et détecter la dérive conceptuelle.
4. **Enrichir les dashboards** : proposer des vues par équipe, version de modèle et révision Knative.
5. **Optimiser la rétention des logs** : définir des politiques de conservation et de stockage adaptées au volume des prédictions.
6. **Renforcer les tests canary** : garantir un volume minimal de requêtes sur les deux révisions avant de prendre une décision de promotion.
7. **Tester la chaîne d'alerte de bout en bout** : provoquer une dérive contrôlée et vérifier successivement Prometheus, Alertmanager, Slack, webhook CT et KFP.
