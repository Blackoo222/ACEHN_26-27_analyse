# ACEHN_26-27_analyse
Projets pour le cours Methode et outil d'analyse


# Bonjour a tous ! 👋 Moi c'est Drifa


## Diagramme des réponses – Ex2a

Ce diagramme synthétise les réponses recueillies
au questionnaire « All the Things You Do ».
Il présente les profils des répondants, leurs
activités quotidiennes, le temps consacré aux tâches,
les tâches appréciées et les raisons du report.

```mermaid
flowchart TD
    A["Ex2a – All the Things You Do<br/>4 réponses"] --> B["Profil des répondants"]

    B --> C["Étudiante<br/>Éducation et formation"]
    B --> D["Enseignante<br/>Éducation et formation"]
    B --> E["Développeur informatique<br/>Informatique et numérique"]
    B --> F["Chargée de communication<br/>Communication et marketing"]

    C --> C1["Tâches : recherches,<br/>études et problèmes informatiques"]
    C1 --> C2["Fréquence : tous les jours<br/>Durée : 1 à 3 heures"]
    C2 --> C3["Apprécie : la pratique<br/>Report : fréquemment"]
    C3 --> C4["Raisons : manque de temps<br/>et autres priorités"]

    D --> D1["Tâches : préparer les cours,<br/>enseigner et évaluer"]
    D1 --> D2["Fréquence : tous les jours<br/>Durée : plus de 5 heures"]
    D2 --> D3["Apprécie : expliquer<br/>et accompagner les élèves"]
    D3 --> D4["Report : parfois<br/>Manque de temps et priorités"]

    E --> E1["Tâches : développer,<br/>tester et corriger des bugs"]
    E1 --> E2["Fréquence : tous les jours<br/>Durée : 3 à 5 heures"]
    E2 --> E3["Apprécie : créer des fonctionnalités<br/>et résoudre des problèmes"]
    E3 --> E4["Report : parfois<br/>Manque de motivation et complexité"]

    F --> F1["Tâches : rédiger,<br/>créer des visuels et gérer les réseaux"]
    F1 --> F2["Fréquence : tous les jours<br/>Durée : 3 à 5 heures"]
    F2 --> F3["Apprécie : créer des contenus<br/>et imaginer des campagnes"]
    F3 --> F4["Report : fréquemment<br/>Manque de temps et priorités"]

    C4 --> G["Enseignements transversaux"]
    D4 --> G
    E4 --> G
    F4 --> G

    G --> H["Points communs"]
    G --> I["Différences"]

    H --> H1["4/4 : réalisent leurs tâches principales tous les jours"]
    H --> H2["3/4 : citent le manque de temps et les autres priorités"]
    H --> H3["4/4 : reportent certaines tâches, au moins parfois"]

    I --> I1["Durée : de 1 à 3 heures à plus de 5 heures"]
    I --> I2["Les tâches appréciées varient selon les métiers"]
    I --> I3["Les raisons du report ne sont pas toutes identiques"]

"]
    G --> J["Les raisons du report<br/>varient selon les profils"]
```
