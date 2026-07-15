# AWS Cloud Migration — Application Métier Critique "Cirrus"

## 📑 Présentation du Projet
Ce dépôt contient le dossier complet d'analyse, de veille et de cadrage technique pour la migration de l'application interne **Cirrus** (Framework Django, persistance PostgreSQL, cache Redis) de l'entreprise **Nimbus Corp** vers une infrastructure cloud managée **AWS**.

L'objectif de cette étude est de pallier la saturation de l'infrastructure physique actuelle (*on-premise*), de sécuriser la croissance de la charge utilisateur (+60 % à 3 ans), tout en assurant un **SLA de 99,9 %** sur les horaires ouvrés.

---

## 🏗️ Architecture Cible Réseau & Applicative
La solution logicielle repose entièrement sur un modèle **PaaS (Platform as a Service) / Serverless** pour éliminer la charge d'infogérance des OS au sein d'une équipe technique restreinte.

*   **Région :** Europe (Paris) `eu-west-3` pour garantir la stricte conformité **RGPD**[cite: 2].
*   **Réseau :** VPC dédié étanche (`10.0.0.0/16`) découpé en 3 couches (Public, Compute Privé, Data Privé) sur 2 Zones de Disponibilité pour éliminer tout point unique de défaillance (SPOF)[cite: 2].
*   **Compute :** AWS Fargate (ECS) exploitant des tâches conteneurisées basées sur des puces ARM64 (Graviton), garantissant un excellent ratio performance/coût[cite: 2].
*   **Data & Persistance :** Amazon RDS PostgreSQL (`db.r6g.large` / 450 Go SSD gp3) et Amazon ElastiCache pour Redis 7 (`cache.t4g.medium`) agissant en tant que tampon applicatif (Hit Rate cible de 75 %)[cite: 2].

---

## 🔒 Hardening & Spécifications Cybersécurité
L'infrastructure cible intègre les principes fondamentaux du **Zero-Trust** et de la **Défense en Profondeur** :

1. **Isolation Hermétique de la Data :** Les couches RDS et Redis possèdent zéro adresse IP publique et sont confinées dans des sous-réseaux privés[cite: 2].
2. **Chaînage Strict des Security Groups :** `sg-cirrus-rds` et `sg-cirrus-redis` rejettent tout flux réseau qui ne provient pas exclusivement du groupe source applicatif `sg-cirrus-ecs`[cite: 2].
3. **Contrôle d'Accès Périmétrique :** L'Application Load Balancer (ALB) est configuré via des restrictions de sources strictes pour n'accepter que l'adresse IP publique du siège social de Nimbus Corp et l'IP dédiée de sortie du pare-feu/VPN Fortigate d'entreprise[cite: 2].
4. **Chiffrement Systématique :** Chiffrement de bout en bout des flux via **TLS 1.3 Strict** déchargé au niveau de l'ALB via AWS Certificate Manager (ACM)[cite: 2]. Chiffrement du stockage au repos via **AES-256** piloté par clés KMS personnalisées[cite: 2].
5. **Traçabilité & Audit :** Centralisation immuable des journaux d'événements et d'accès vers Amazon CloudWatch Logs avec une politique de rétention glissante de **12 mois** (Conformité réglementaire)[cite: 2].

---

## 📈 FinOps & Planification Budgétaire sur 3 ans
Pour garantir la viabilité économique de la migration, l'étude intègre une stratégie de réduction drastique de l'OpEx récurrent :

*   **Architecture Hybride :** Exclusion du stockage de masse (12 To de documents clients archivés) qui reste localisé *on-premise* sur le NAS existant amorti, évitant une dérive budgétaire majeure[cite: 2]. Seule la base transactionnelle (198 Go) migre dans le cloud[cite: 2].
*   **Orchestration FinOps :** Automatisation de la disponibilité des couches de calcul Fargate et Redis via *EventBridge Scheduler*, coupant l'infrastructure la nuit et le week-end (Hors heures ouvrées contractuelles 7h-20h)[cite: 2].
*   **Facturation Cible :** Coût récurrent de **423,91 USD / mois**, soit **5 086,92 USD / an** (générant une économie brute de 1 263,48 USD/an par rapport au maintien du run physique sur site).

---

## 📂 Organisation des Livrables dans ce Dépôt

```text
.
├── docs/
│   ├── analyse_besoins_cirrus.pdf            # Matrice de cadrage, SLA, RPO/RTO et gestion des risques
│   ├── architecture_cible_cirrus.png          # Schéma d'architecture réseau 3-Tiers Multi-AZ de la solution
│   ├── rapport_veille_cloud.pdf               # Étude comparative approfondie (AWS vs Azure vs OVHcloud)
│   ├── specifications_techniques_securite.pdf # Descriptif détaillé des briques PaaS et Security Groups
│   └── aws_pricing_estimate.pdf               # Export officiel AWS Calculator validant le coût de 423.91 USD
└── scripts/
    ├── 01_creation_reseau_vpc.sh              # CLI / IaC de déploiement de la topologie réseau privée
    ├── 02_configuration_security_groups.sh    # Scripts de configuration des règles de filtrage étanche
    ├── 03_deploiement_rds_postgre.sh          # Commandes d'initialisation du moteur PostgreSQL managé
    ├── 04_push_image_ecr.sh                   # Pipeline locale de build et push de l'image Docker Django
    ├── 05_deploiement_ecs_fargate.sh          # Commandes de build du cluster serverless et du service ECS
    └── 06_nettoyage_lab.sh                    # Procédure d'effacement rapide des ressources (Contrôle des coûts)
```
## 4. Push final vers ton GitHub distant

Exécute la séquence de commandes Git pour lier ton dépôt local à ton compte GitHub et pousser tes fichiers :
```bash
# Ajout de l'intégralité des fichiers respectant le .gitignore
git add .

# Enregistrement du commit initial (Signature technique de ton travail)
git commit -m "feat: initial commit documentation and deployment scripts for AWS cloud migration"

# Liaison avec ton dépôt distant GitHub (Remplace par l'URL de ton dépôt réel)
git remote add origin https://github.com/ton-username/aws-cloud-migration-cirrus.git

# Push du code vers la branche principale
# -u : configure la branche distante comme branche de suivi par défaut pour les prochains 'git push'
git push -u origin main
```
