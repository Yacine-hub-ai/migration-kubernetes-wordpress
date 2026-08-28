# ☸️ Migration d'une Application Legacy vers Kubernetes

## 📋 Description
Migration d'une application **WordPress monolithique** vers **Kubernetes** en intégrant une observabilité complète et une automatisation CI/CD moderne avec **Jenkins X** (pipelines) et **ArgoCD** (GitOps).

## 🎯 Objectifs
- Conteneuriser et déployer WordPress sur Kubernetes
- Mettre en place une observabilité complète (métriques, logs, alertes)
- Automatiser le pipeline CI/CD avec Jenkins X et ArgoCD
- Sécuriser l'infrastructure (RBAC, NetworkPolicies, Velero)

## 🛠️ Technologies utilisées
| Technologie | Rôle |
|---|---|
| Kubernetes | Orchestration de conteneurs |
| Docker | Conteneurisation |
| Helm / Kustomize | Gestion des déploiements |
| Jenkins X | Pipeline CI (Build, Test, Scan, Push) |
| ArgoCD | Déploiement GitOps (CD) |
| Prometheus + Grafana | Monitoring et métriques |
| Loki + Promtail | Centralisation des logs |
| WordPress | Application migrée |

## 📐 Architecture
```
┌────────────────────────────────────────────────────┐
│                  Cluster Kubernetes                │
│                                                    │
│  ┌──────────────┐      ┌───────────────────────┐  │
│  │  Jenkins X   │      │       ArgoCD           │  │
│  │  (CI - Build)│─────▶│  (CD - GitOps Deploy) │  │
│  └──────────────┘      └───────────────────────┘  │
│         │                        │                 │
│         ▼                        ▼                 │
│  ┌─────────────────────────────────────────────┐  │
│  │         WordPress + MySQL (StatefulSet)      │  │
│  │         PersistentVolumes + PVC              │  │
│  └─────────────────────────────────────────────┘  │
│         │                                          │
│         ▼                                          │
│  ┌───────────────────────────────────────────┐    │
│  │  Prometheus │ Grafana │ Loki │ AlertManager│    │
│  └───────────────────────────────────────────┘    │
└────────────────────────────────────────────────────┘
```

## 🔧 Fonctionnalités
### 1. Conteneurisation & Déploiement
- Dockerfile pour WordPress
- Déploiement Helm avec StatefulSets pour MySQL
- PersistentVolumes pour la persistance des données

### 2. Observabilité
- kube-prometheus-stack (Prometheus + Grafana)
- ServiceMonitors pour l'application et la BDD
- AlertManager pour les alertes
- Loki + Promtail pour la centralisation des logs

### 3. CI/CD
- **Jenkins X** : Build → Test → Scan Trivy → Push Docker Hub → Staging
- **ArgoCD** : Sync Git → Deploy (dev/staging/prod) via ApplicationSet

### 4. Sécurité
- **Velero** : Backup des PersistentVolumes
- **RBAC** : Contrôle d'accès par rôles Kubernetes
- **NetworkPolicies** : Isolation des namespaces

## 🎓 Contexte académique
Module : Virtualisation, conteneurisation et cloud computing — Master 2 RETEL, UCAD — 2025  
Formateur : Cheikh DIENG

---
*Mame Yacine Ndiaye — Master 2 RETEL, Université Cheikh Anta Diop*
