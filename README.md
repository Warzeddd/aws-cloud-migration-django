# AWS Cloud Migration — Application Métier Critique "Cirrus"

Étude de cadrage technico-stratégique, planification FinOps et scripts d'automatisation CLI pour la migration sécurisée et scalable d'une stack applicative on-premise (Django, PostgreSQL, Redis) vers une infrastructure managée (PaaS/Serverless) sur AWS (Région `eu-west-3`).

---

## 🏗️ Architecture Cible (PaaS & Multi-AZ)

La topologie cible élimine tout point unique de défaillance (*SPOF*) et maximise l'efficacité opérationnelle :
* **Réseau** : VPC hautement disponible s'étendant sur 2 Zones de Disponibilité (AZ). Découpage en sous-réseaux isolés : Public (ALB, NAT Gateways), Compute Privé (Tâches ECS) et Data Privée (RDS, ElastiCache).
* **Calcul & Conteneurs (Serverless)** : AWS Fargate (ECS) orchestrant des conteneurs basés sur l'architecture ARM64 (puces AWS Graviton) pour optimiser les coûts de calcul.
* **Persistance & Cache** : Amazon RDS PostgreSQL (Multi-AZ) avec stockage SSD gp3 et cluster Amazon ElastiCache pour Redis (cache applicatif à haute performance).

---

## 🛡️ Spécifications de Sécurité (Zero-Trust)

* **Isolation des Flux** : Les bases de données et caches sont confinés dans des sous-réseaux privés avec strictement aucune adresse IP publique.
* **Sécurité Périmétrique** : L'Application Load Balancer (ALB) est protégé par des listes de contrôle d'accès réseau (NACL) et des Security Groups n'acceptant que l'adresse IP publique du siège et du tunnel VPN d'entreprise.
* **Chiffrement de bout en bout** :
  * *In-Transit* : Chiffrement TLS 1.3 strict déchargé au niveau de l'ALB via des certificats gérés par AWS Certificate Manager (ACM)[cite: 2].
  * *At-Rest* : Chiffrement intégral des volumes EBS, RDS et ElastiCache via l'algorithme AES-256 avec gestion centralisée des clés d'accès sur AWS Key Management Service (KMS)[cite: 2].
* **Traçabilité** : Export immuable des flux de logs système et applicatifs vers Amazon CloudWatch Logs avec rétention de 12 mois pour conformité réglementaire[cite: 2].

---

## 📊 Planification Budgétaire & FinOps (SLA 99.9%)

* **Optimisation Hybride** : Pour éviter l'explosion des coûts d'OpEx, le stockage de masse historique (12 To d'archives clients) est maintenu localement sur le NAS existant amorti[cite: 2]. Seule la base de données transactionnelle active (198 Go) est migrée sur AWS RDS[cite: 2].
* **Orchestration des Environnements** : Automatisation de la disponibilité des couches de calcul Fargate et Redis via EventBridge Scheduler, coupant l'infrastructure hors des heures ouvrées contractuelles (arrêt la nuit et le week-end)[cite: 2].
* **Évaluation des Coûts** : Budget récurrent de 423,91 USD / mois validé via l'estimateur officiel AWS Calculator[cite: 2].

---

## 📂 Organisation des Livrables

```text
.
├── docs/
│   ├── business_needs_analysis_and_sla.pdf     # Matrice de cadrage, SLA, RPO/RTO et matrice des risques
│   ├── target_cloud_architecture.png           # Schéma logique détaillé de l'architecture Multi-AZ
│   ├── cloud_migration_feasibility_study.pdf   # Étude de veille comparative (AWS vs Azure vs OVHcloud)
│   ├── technical_security_specifications.pdf    # Spécifications d'infrastructure, IAM et Security Groups
│   └── aws_pricing_estimate.pdf                # Rapport officiel de tarification AWS Calculator
└── scripts/
    ├── 01_creation_reseau_vpc.sh               # CLI de provisionnement du VPC et de la topologie réseau
    ├── 02_configuration_security_groups.sh     # Script d'isolation et de chaînage des Security Groups
    ├── 03_deploiement_rds_postgre.sh           # Initialisation CLI de l'instance PostgreSQL managée
    ├── 04_push_image_ecr.sh                    # Pipeline locale de compilation et push d'image sur AWS ECR
    ├── 05_deploiement_ecs_fargate.sh           # Initialisation du cluster ECS et des tâches Fargate
    └── 06_nettoyage_lab.sh                     # Procédure de suppression rapide des ressources (FinOps)
