# 🔐 Sécurité Cloud AWS — Déploiement Headwind MDM

> Déploiement et sécurisation d'une plateforme de gestion d'appareils mobiles (MDM) sur AWS, avec mise en place d'une supervision sécurité complète.

**Auteure :** Fawzia Aboubakar — Mastère Expert Informatique & SI, EPSI Lyon
**Date :** Juin 2026

---

## 🎯 Objectif du projet

Déployer une solution MDM (Mobile Device Management) open-source sur une infrastructure AWS sécurisée, et mettre en place une chaîne de supervision permettant de détecter et d'être alerté en cas d'activité suspecte.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────┐
│                  AWS Cloud                   │
│                                               │
│  ┌─────────────┐      ┌──────────────────┐  │
│  │  EC2 Ubuntu │      │  IAM Identity     │  │
│  │  22.04      │      │  Center           │  │
│  │             │      └──────────────────┘  │
│  │  ┌────────┐ │                             │
│  │  │ Docker │ │      ┌──────────────────┐  │
│  │  │ Compose│ │      │  CloudTrail       │  │
│  │  │        │ │─────▶│  + S3 + KMS       │  │
│  │  │ Headwind│ │      └──────────────────┘  │
│  │  │ MDM     │ │                             │
│  │  └────────┘ │      ┌──────────────────┐  │
│  │             │      │  GuardDuty        │  │
│  │  HTTPS      │      └──────────────────┘  │
│  │  (Let's     │              │              │
│  │  Encrypt)   │              ▼              │
│  └─────────────┘      ┌──────────────────┐  │
│                        │ EventBridge      │  │
│                        │   ↓              │  │
│                        │ SNS (alertes)    │  │
│                        └──────────────────┘  │
└─────────────────────────────────────────────┘
```

## 🛠️ Stack technique

| Catégorie | Technologies |
|---|---|
| **Infrastructure** | AWS EC2 (Ubuntu 22.04), Docker, Docker Compose |
| **Sécurité réseau** | HTTPS / Let's Encrypt (certificat RSA) |
| **IAM & Accès** | AWS IAM Identity Center, permission sets |
| **Supervision** | CloudTrail, S3, KMS (chiffrement) |
| **Détection de menaces** | Amazon GuardDuty |
| **Alerting** | Amazon SNS, EventBridge |
| **Application** | Headwind MDM (Tomcat / PostgreSQL) |

## 📋 Ce qui a été réalisé

- ✅ Déploiement de Headwind MDM via Docker Compose (PostgreSQL + Tomcat)
- ✅ Configuration HTTPS avec certificat Let's Encrypt (résolution d'un problème de type de clé ECDSA → RSA)
- ✅ Création d'une politique MDM et enrôlement d'un appareil
- ✅ Mise en place d'IAM Identity Center (permission set + groupe dédié)
- ✅ Activation de CloudTrail avec stockage S3 chiffré KMS
- ✅ Activation de GuardDuty pour la détection de menaces
- ✅ Configuration d'alertes automatiques (EventBridge → SNS → email)

## 🧩 Problèmes rencontrés & résolus

| Problème | Solution |
|---|---|
| VPC créé sans sous-réseaux | Recréation en mode "VPC and more" |
| Certbot ne s'enregistrait pas | Migration vers `certbot/certbot:latest` |
| Certificat ECDSA incompatible | Régénération en RSA (`--key-type rsa`) |
| Symlinks Let's Encrypt non résolus dans le container | Copie directe des fichiers réels et montage dans Tomcat |

## 💡 Compétences développées

- Administration Linux & conteneurisation Docker
- Sécurisation d'une application web (HTTPS, certificats)
- Gestion des identités et accès cloud (IAM)
- Supervision et détection de menaces (CloudTrail, GuardDuty)
- Architecture d'alerting événementiel (EventBridge, SNS)

---

📄 Le rapport complet est disponible dans ce dépôt : [`tp_emm_b01_report.pdf`](./tp_emm_b01_report.pdf)

📫 **Contact :** [LinkedIn](https://www.linkedin.com/in/fawzia-aboubakar) · aboubakararike22@gmail.com
