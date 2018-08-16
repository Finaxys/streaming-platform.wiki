# Un nouveau départ

## Contexte

De 2013 à 2015, le Lab de Finaxys a su se positionner comme référence du Big Data en finance de marché en identifiant et évaluant sans relâche le meilleur des technologies émergentes dans le contexte bien particulier de nos clients. Hadoop, HBase, Spark, Kafka, Flink, Akka, Camel, Elastic et bien d'autres frameworks open-source ont été, chacun leur tour, passés au crible de nos tests construits autour de cas d'usage métiers.

Ce travail a permis de construire une communauté Big Data vibrante, de créer une base de connaissance partagée sur le wiki Finaxys et des démonstrateurs technologiques sous github. Ses études nous ont également permis de valider nos convictions sur les architectures Big Data à mettre en oeuvre (streaming/event-driven/kappa). 

Cette recherche a été la fondation de nos succès des deux dernières années (2016-2017) avec de belles réussites pour les projets majeurs de nos clients et ainsi démontrent la pertinence de nos choix et de nos méthodes. Kafka comme source de données primaires d'événéments et leur traitement au fil de l'eau avec Spark ou Flink pour réaliser des analyses complexes de la donnée. 

La technologie n'a pas pour autant cessé d'évoluer et le Big Data en 2018 vit une nouvelle accélération avec la maturité des technologies comme les orchestrateurs (Kubernetes, Mesos, YARN), la containeurisation (Docker) et les architectures reactive (message driven / event sourcing / CQRS comme le framework Akka).

Des champs d'études restent encore non couvertes par notre Lab: graph processing, l'usage des GPU pour le machine learning distribués, l'évaluation d'autres bases de données NoSQL (FoundationDB, AntidoteDb, InfluxDB, Cassandra, Couchbase), les technologies OLAP (Kylin / Druid), le streaming SQL (KSQL, Table API) ou l'interactive SQL (*Presto*, Drill, Impala) et les outils de Data Pipeline (*Airflow*, Luigi, Pipeline). N'oublions pas également la partie utilisateur et des travaux sur la DataViz avec des Analytics à la demande temps-réel  (ZoomData / Arcadia Data), la Data Prep (Trifacta) ou encore la Data Governance @Scale (décentralisation-fédération de data lake) sont tout autant des thèmes cruciaux à intégrer dans nos travaux.

Dernier sujet majeur puisqu'il s'agit de pratiques fondamentale de Finaxys, le CI/CD (pipeline de développement), le DevOps (automatisation des socles, des environnements et des déploiements applicatifs) et le Cloud qui doivent à présent inclure intégralement les technologies Big Data et leurs spécificités (continuité de services, distribution du traitement et de la donnée). Ceci couvre la partie mise en oeuvre des environnements (poste de développement / environnement d'intégration / cluster de production), construction des applications (binaires/livrables), automatisation des tests, déploiements (gestion de version multiple en // sur un même environnement d'un même data-pipeline), réplication de la donnée inter-environnement, anonymisation, encryption, sécurisation des accès. Les technologies Cloud permettent l'émergence de nouveau paradigme de traitement massif de la donnée comme la mise en oeuvre de cluster transient n'existant que le temps des traitements. 

Les architectures Big Data, autrefois reposant principalement sur un socle hadoop (HDFS/YARN), tendent à présent à s'en dissocier de plus en plus (cf architecture SMACK Spark Mesos Akka Cassandra Kafka - Flink ayant remplacer Spark pour le processing - Spark est pour le moment incontournable pour la partie Machine Learning). Hadoop reste néammoins un  composant essentiel pour l'analyse de la donnée froide ou historique et ne sort pas pour autant de l'écosystème. L'usage d'autre solution de stockage sur le cloud comme S3 d'AWS explique cette tendance. Nos travaux vont donc également se décoreller des distributions Hadoop qui était autrefois la base de nos déploiements (Hortonwork en particulier mais aussi Cloudera ou Mapr)

2018 est le bon moment pour remettre à plat certain de nos travaux afin de maintenir notre leadership. La Finaxys Academy a bien évidement été la clef de notre réussite, nous mettrons à nouveau à contribution les jeunes talents motivés pour batir un succès mutuel.

Pour ce nouveau départ, 3 axes vont être addressés:
* Développement d'un Pipeline de Dev Big Data via Jenkins et autres outils de CI/CD (Github, maven, etc..)
* Automatisation de la mise à disposition des environnements de développement via kubernetes et des socles Big Data sur baremetal ou cloud
* Réarchitecture de l'application démo streaming-platform (data-pipeline) sur une architecture 100% kappa / Streaming

Nous appelerons ce programme "Streaming as a Service"

## Streaming as a Service

Les 3 sujets sont abordés de façon parallèle et de manière itérative afin d'avoir un cas concret à mettre en oeuvre sur l'ensemble de la chaine.

Le projet doit durer 4 mois environ, le dernier mois devant servir de capitalisation et partage des connaissances au travers des démos et des ateliers.

Il est demandé de réaliser le projet par "sprint" scrum de 3 semaines à la fin desquels un ensemble de livrables cohérents et démontrables seront présentés. Ce projet ne se fait pas dans un cadre "expérimental", il est bien demandé de faire un travail professionnel, bien pensé, utilisable par des collègues sur de vrais projets clients. La seule incertitude dans ce cadre est l'usage de kubernetes pour le déploiement des composants comme Kafka ou Flink en lieu est place d'une distribution Hadoop. Mais cette fonctionnalité est proposée par les éditeurs des solutions sus-citées (dataArtistans ou Confluent). 

Il est demandé aux personnes réalisant ce projet de se rapprocher des experts de ces domaines, souvent anciens de la Finaxys Accademy (Mehdi, Slim, Rafik, Moncef, Jérôme, Anais, Ines, etc...) ou leaders technique (Amjad, Thomas, Mohamed, Erwan, ...) afin d'éviter des travaux ou des errances inutiles. 

A noter qu'un projet parallèle est en cours de réalisation au sein du Lab sur la gestion des workflows métiers des data pipeline.

Les livrables attendus pour le projet:
* Une usine de dev "Big Data compliant" opérationnelle, documentée, administrable, fiable et facilement réutilisable (déployable dans un contexte client). L'usine doit donc pouvoir être reconstruite quasi-automatiquement "from scratch".
 * un socle de déploiement big data kubernetes/mesos disponible dans github et réutilisable (doc/code/scripts) sur des projets
* Une mise à jour du data pipeline de streaming-platform réarchitecturé en kappa dans github et opérationnel (build/déploiement/runnable) utilisant toujours Atom comme source de donnée. L'ensemble de la construction/architecture/démonstration doit être exhaustivement documenté afin d'assurer la continuité des travaux. (wiki). Le data pipeline doit être opérationnel ainsi que les use cases de test. Celui-ci doit garder ses caractéristiques de distributions des calculs, haute-performance et tolérant haut panne.
Ce data pipeline doit utiliser le socle de déploiement sur kubernetes que ce soit en local (poste de développement) ou cluster de test (environnement multi-noeud).
 * Une mise à jour des tutoriels hadoop-training sur github (code + tutoriel sur le wiki) avec les nouvelles technologies et architectures streaming (flink/streaming/kafka/elastic)
 * Chaque phase du projet (itération) doivent être documenté (questions posées/décisions prises et leurs explications) afin de construire une base de connaissance commune
 * Un rapport et une présentation finale est demandé (soutenance) expliquant la méthodologie mise en oeuvre pour les projets, les difficultés rencontrées, les solutions choisies, les points non encore résolus.
 * Nous demandons un travail de data engineer Big Data "Full stack", ceci demande de la rigueur et de la méthodologie. Les choix d'architecture pris doivent être expliqués et justifiés accompagnés de document et de diagramme technique. 

Le projet s'organisera de la façon suivante:
* 1 mois - Montée en compétence sur les bons principes de développement (code quality, DevOps) 
  * --> phase d'incubation Finaxys Accademy
  * --> il est attendu à ce que le data engineer à la fin de cette phase, aient acquis les compétences d'agilité (notamment Scrum), une culture crafteuse, les bons principes de développement (clean code, TDD, refactoring, SOLID, YAGNI, DRY, KISS, etc..), CI/CD et DevOps
* 2-3 semaines de montée en compétence spécifique (1 mois maximum) avec des mises en pratique / compréhension des enjeux du projet / construction du plan de l'étude incluant:
  * montée en compétence sur l'architecture kappa
    * --> voir référence a lire (Kafka - Jay Kreps - Kafka, Martin Kleppmann - kappa, Tyler Akidau - Apache Beam, Stephan Ewen - Flink)
    * --> lire les REX de nos projets Big DAta (Flink, AMF, AWS, ...) + reprise du code et les executer
    * --> Voir les supports de formation Big Data de Finaxys (niveau débutant et avancée)
    * --> Livres obligatoires
      *  I <3 Log
      * Making Sense of Stream Processing
    * --> Livres recommandés (must read in data engineer life)
 -- HBase in Action
 -- Designing Data Intensive Applications
 -- High Performance Spark
 -- Hadoop Definitive Guilde
 -- Stream processing with apache Flink
    * Montée en compétence/Autoformation sur les technologies Big Data: Zookeeper, Kafka, Akka, Flink, Elastic (serving layer), Kibana (dashboard) / Note : HBase/Spark/Apache Camel pourront être intégrés dans un 2nd temps selon l'avancée du projet.
      * --> possibilité de prendre en main certains composant via hadoop-tutoriel / streaming-platform
    *  Etude rapide des plateformes daPlatform et kafka Operator pour voir les possibilités d'intégration de ces outils à kubernetes
    *  Montée en compétence sur les technologies DevOps : kubernetes / DC-OS / Marathon
    *  Montée en compétence sur les technologies CI/CD si encore nécessaire (GitHub, Jenkins, Nexus, Maven, Ansible, HADeploy...)
    *  Montée en compétence sur le mode de fonctionnement d'Atom (simulateur de données financière)
    *  Montée en compétence et reprise des précédents projets de la communauté (Flink - Demo AMF - streaming platform - hadoop tutorial)
    * Prise en main du minibig ou se fera le projet
    * Echange régulierement avec les sachants de Finaxys (tribu big data/cdev) pour maitriser les outils, faire les bons choix et valider les hypothèses
    * Réflexion et constitution des traitements de données (transformation) à mettre en oeuvre et des rapports (dashboard) de visualisation (reprendre projets précédents) - reprendre projet précédent 
    * Bien penser la décomposition data pipeline / spécifique métier (voir ce qui a été fait à l'AMF + réflexion avec sachant Big Data)

Une fois les outils et les enjeux compris et maîtrisé, un plan projet itératif sera proposé et validé par les responsables du projet (Pierre / Mehdi / Amjad). Les livrables intérmédiaires et finaux devront être clairement identifiés et justifiés.

### Sources:

**Finaxys Streaming Platform**
https://github.com/Finaxys/streaming-platform/
https://drive.google.com/open?id=1yvHGatdXgaBU0PZLzQNEiz2I9Hq_20CH

**Hadoop Tutorial**
https://github.com/Finaxys/hadoop-tutorial/wiki

**AMF ICY POC**
https://github.com/Finaxys/amf-icy-poc
https://drive.google.com/drive/folders/1ZW0zvmprau9h_gTflJ10MSDj6MCds2lA?usp=sharing

**CACIB POC Big Data**
https://github.com/Finaxys/Poc-Big-Data-CACIB

**Hadoop Tutorial Big Data Roadmap**
https://github.com/Finaxys/hadoop-tutorial/wiki/RoadMap


### Livres
I <3 Logs
https://drive.google.com/open?id=0B0rbIHmianecUXM5ZXRQeGE1Mm8

Hbase in Action
https://drive.google.com/open?id=0B_2ONt49EMdLWnIwUndUT3NzWjg

Making Sense of Stream Processing
https://drive.google.com/open?id=0B0rbIHmianecT0pSemhjZmxoN1k

Designing Data Intensive Application
https://drive.google.com/open?id=0B0rbIHmianecX192anpycWdFaFE

### Références:

**Flink - dataArtisans Training**
http://training.data-artisans.com
Flink meetup @ Finaxys https://drive.google.com/open?id=1s3TAaobhG3VDICF189qdQmSz41WTvcHA

**Confluent Training (slides)**
https://drive.google.com/drive/folders/1ZW0zvmprau9h_gTflJ10MSDj6MCds2lA?usp=sharing

**Kappa architecture / Fast Data**
Questioning the Lambda Architecture (Jay Kreps – Confluent)
https://www.oreilly.com/ideas/questioning-the-lambda-architecture

The Log: What every software engineer should know about real-time data's unifying abstraction (Jay Kreps – Confluent)
https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying

The world beyond batch (Tyler Akidau - Google)
https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-101
https://www.oreilly.com/ideas/the-world-beyond-batch-streaming-102

Say Goodbye to Batch (Tyler Akidau - Google)
https://docs.google.com/presentation/d/1zNVrvtLlT1UbnVrxiUNRuzn21vWnjB9svm9B8ge7nqc/present?slide=id.g298f7e182_10_0

Batch is a special case of streaming (Kostas Tzoumas – dataArtisans)
http://data-artisans.com/batch-is-a-special-case-of-streaming/

“Turning the database inside out with Apache Samza” (Martin Kleppmann)
https://www.youtube.com/watch?v=fU9hR3kiOK0

You can’t sacrifice Partition Tolerance
https://codahale.com/you-cant-sacrifice-partition-tolerance/

How to beat the CAP Theorem (Nathan Marz)
http://nathanmarz.com/blog/how-to-beat-the-cap-theorem.html

CAP Twelve Years Later: How the "Rules" Have Changed (Eric Brewer)
https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed

**Streaming SQL & Table API**
Streaming SQL Foundations: Why I ❤Streams+Tables
https://www.infoq.com/presentations/beam-model-stream-table=theory

**Exactly Once / Event Sourcing**
An Overview of End-to-End Exactly-Once Processing in Apache Flink® (with Apache Kafka, too!)
https://getpocket.com/a/read/2096799334
Event sourcing using Kafka
https://blog.softwaremill.com/event-sourcing-using-kafka-53dfd72ad45d

**Kubernetes & Big Data**
Spark Streaming Checkpointing on Kubernetes
https://banzaicloud.com/blog/spark-checkpointing/
Introducing the Confluent Operator: Apache Kafka® on Kubernetes Made Simple
https://www.confluent.io/blog/introducing-the-confluent-operator-apache-kafka-on-kubernetes/
Youtube: Kafka in Containers in Docker in Kubernetes in The Cloud (Shopify) Kafka Summit 2018
https://www.youtube.com/watch?v=l3UZZ8_KKLQ