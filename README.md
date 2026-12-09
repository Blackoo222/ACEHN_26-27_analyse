# ACEHN_26-27_analyse
### Projets pour le cours Méthodes et outils d'analyse

# Bonjour à tous ! 👋 Moi, c'est Drifa.

# 🌳 Ex2a — All the Things You Do
### Cartographie et analyse des réponses au questionnaire

Ce diagramme synthétise les réponses recueillies auprès de quatre répondants au questionnaire *« All the Things You Do »*.

Il met en évidence leurs profils, leurs activités quotidiennes, le temps consacré aux tâches, les activités qu'ils apprécient ainsi que les raisons qui les conduisent à reporter certaines tâches.

```mermaid
flowchart TB
    A(["📊 ALL THE THINGS YOU DO<br/>4 répondants"]) 

    A --> B["👥 PROFILS DES RÉPONDANTS"]

    B --> C["🎓 Étudiante"]
    B --> D["📚 Enseignante"]
    B --> E["💻 Développeur informatique"]
    B --> F["📢 Chargée de communication"]

    C --> C1["🔎 Recherches, études<br/>et problèmes informatiques"]
    C1 --> C2["⏱ Tous les jours<br/>1 à 3 heures"]
    C2 --> C3["💚 Apprécie : la pratique<br/>🔄 Report : fréquemment"]
    C3 --> C4["⚠ Manque de temps<br/>Autres priorités"]

    D --> D1["📖 Préparer les cours,<br/>enseigner et évaluer"]
    D1 --> D2["⏱ Tous les jours<br/>Plus de 5 heures"]
    D2 --> D3["💚 Expliquer et<br/>accompagner les élèves<br/>🔄 Report : parfois"]
    D3 --> D4["⚠ Manque de temps<br/>Autres priorités"]

    E --> E1["⚙ Développer, tester<br/>et corriger des bugs"]
    E1 --> E2["⏱ Tous les jours<br/>3 à 5 heures"]
    E2 --> E3["💚 Créer des fonctionnalités<br/>et résoudre des problèmes<br/>🔄 Report : parfois"]
    E3 --> E4["⚠ Manque de motivation<br/>Complexité"]

    F --> F1["✍ Rédiger, créer des visuels<br/>et gérer les réseaux sociaux"]
    F1 --> F2["⏱ Tous les jours<br/>3 à 5 heures"]
    F2 --> F3["💚 Créer des contenus<br/>et imaginer des campagnes<br/>🔄 Report : fréquemment"]
    F3 --> F4["⚠ Manque de temps<br/>Autres priorités"]

    C4 --> G["🔍 ANALYSE TRANSVERSALE"]
    D4 --> G
    E4 --> G
    F4 --> G

    G --> H["🤝 POINTS COMMUNS"]
    G --> I["🔀 DIFFÉRENCES"]

    H --> H1["4/4 réalisent leurs tâches<br/>principales tous les jours"]
    H --> H2["3/4 évoquent le manque de temps<br/>et les autres priorités"]
    H --> H3["4/4 reportent certaines tâches<br/>au moins parfois"]

    I --> I1["⏱ Durée : de 1 à 3 heures<br/>à plus de 5 heures"]
    I --> I2["Les activités appréciées<br/>varient selon les métiers"]
    I --> I3["Les raisons du report<br/>ne sont pas identiques"]

    classDef root fill:#172554,stroke:#0F172A,color:#FFFFFF,stroke-width:3px
    classDef profiles fill:#E0E7FF,stroke:#6366F1,color:#312E81,stroke-width:2px
    classDef student fill:#DBEAFE,stroke:#3B82F6,color:#1E3A8A
    classDef teacher fill:#D1FAE5,stroke:#10B981,color:#064E3B
    classDef developer fill:#F3E8FF,stroke:#A855F7,color:#581C87
    classDef communication fill:#FFEDD5,stroke:#F97316,color:#7C2D12
    classDef analysis fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:3px
    classDef common fill:#CCFBF1,stroke:#0D9488,color:#134E4A
    classDef differences fill:#FCE7F3,stroke:#EC4899,color:#831843

    class A root
    class B profiles
    class C,C1,C2,C3,C4 student
    class D,D1,D2,D3,D4 teacher
    class E,E1,E2,E3,E4 developer
    class F,F1,F2,F3,F4 communication
    class G analysis
    class H,H1,H2,H3 common
    class I,I1,I2,I3 differences

    linkStyle default stroke:#94A3B8,stroke-width:2px
```

---

## 🔎 Analyse des résultats

### 1. Des profils et des activités variés

Les quatre répondants exercent des activités différentes, mais partagent un point commun : leurs tâches principales sont réalisées quotidiennement.

Les activités varient selon les domaines professionnels :
- **Étudiante :** recherches, apprentissage et résolution de problèmes.
- **Enseignante :** préparation pédagogique, transmission et évaluation.
- **Développeur :** conception, développement et résolution de bugs.
- **Chargée de communication :** création de contenus et gestion des réseaux sociaux.

### 2. Une charge de travail différente

Le temps consacré aux activités varie sensiblement :
- 1 à 3 heures pour l'étudiante.
- Plus de 5 heures pour l'enseignante.
- 3 à 5 heures pour le développeur et la chargée de communication.

Cela montre que la durée consacrée aux tâches dépend notamment du profil et de la nature des activités.

### 3. Le report des tâches : des raisons communes

Le manque de temps et les autres priorités constituent les principales raisons évoquées.

Cependant, d'autres facteurs apparaissent, notamment le manque de motivation et la complexité de certaines tâches.

### 4. Synthèse

Les réponses montrent que, malgré la diversité des profils, le report de certaines tâches concerne l'ensemble des répondants.

Le manque de temps semble être un facteur important, mais il n'explique pas à lui seul tous les comportements observés. Les habitudes de travail, la motivation et la nature des activités jouent également un rôle.

*Cette analyse repose sur un échantillon de quatre répondants. Les résultats permettent d'identifier des tendances exploratoires, mais ne peuvent pas être généralisés à une population plus large.*


---

# 📈 2. Dashboard analytique – Synthèse des réponses

Cette visualisation permet de comparer les réponses des quatre participants et de mettre en évidence les principales tendances observées.

## Répartition du temps consacré aux tâches

```mermaid
pie showData
    title Temps quotidien consacré aux activités
    "1 à 3 heures" : 1
    "3 à 5 heures" : 2
    "Plus de 5 heures" : 1
```

## Les principales tendances observées

```mermaid
xychart-beta
    title "Fréquence des observations"
    x-axis ["Tâches quotidiennes", "Manque de temps / priorités", "Report de tâches"]
    y-axis "Nombre de répondants" 0 --> 4
    bar [4, 3, 4]
```

## Comparaison des profils

| Profil | Temps consacré | Report des tâches |
|---|---|---|
| Étudiante | 1 à 3 heures | Fréquemment |
| Enseignante | Plus de 5 heures | Parfois |
| Développeur | 3 à 5 heures | Parfois |
| Chargée de communication | 3 à 5 heures | Fréquemment |

---

# 🔎 3. Analyse et interprétation

### Des activités quotidiennes communes

Les quatre participants déclarent réaliser leurs principales activités tous les jours. Cependant, le temps consacré varie selon leur profil et leurs responsabilités.

### Le manque de temps comme facteur important

Trois répondants sur quatre évoquent le manque de temps et les autres priorités. Cela suggère que l'organisation du temps constitue un enjeu commun.

### Des motivations différentes

Les activités appréciées dépendent des domaines professionnels : pratique et apprentissage, transmission, création technique ou production de contenus.

### Conclusion

Malgré des profils différents, les quatre répondants présentent un point commun : ils reportent certaines tâches. Les raisons sont toutefois variées et dépendent à la fois de leur organisation, de leur motivation et de la complexité des activités.

**Limite de l'analyse :** les résultats reposent sur quatre réponses uniquement. Ils permettent d'identifier des tendances exploratoires, mais ne sont pas représentatifs d'une population générale.



---

# 📊 2. Dashboard analytique – Synthèse des réponses

### Répartition du temps consacré aux tâches

```mermaid
flowchart TB
    A(["⏱ TEMPS QUOTIDIEN<br/>4 répondants"])

    A --> B["1 à 3 heures"]
    A --> C["3 à 5 heures"]
    A --> D["Plus de 5 heures"]

    B --> B1["1 répondant · 25 %"]
    C --> C1["2 répondants · 50 %"]
    D --> D1["1 répondant · 25 %"]

    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef green fill:#D1FAE5,stroke:#059669,color:#064E3B,stroke-width:2px
    classDef red fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px
    classDef root fill:#172554,stroke:#1D4ED8,color:#FFFFFF,stroke-width:3px

    class A root
    class B,B1 blue
    class C,C1 green
    class D,D1 red

    linkStyle default stroke:#94A3B8,stroke-width:2px
```

### Les principales tendances observées

```mermaid
flowchart LR
    A(["📈 OBSERVATIONS"])

    A --> B["Tâches quotidiennes"]
    A --> C["Manque de temps<br/>et priorités"]
    A --> D["Report de tâches"]

    B --> B1["4 / 4"]
    C --> C1["3 / 4"]
    D --> D1["4 / 4"]

    classDef blue fill:#DBEAFE,stroke:#2563EB,color:#1E3A8A,stroke-width:2px
    classDef green fill:#D1FAE5,stroke:#059669,color:#064E3B,stroke-width:2px
    classDef red fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px
    classDef root fill:#172554,stroke:#1D4ED8,color:#FFFFFF,stroke-width:3px

    class A root
    class B,B1 blue
    class C,C1 green
    class D,D1 red

    linkStyle default stroke:#94A3B8,stroke-width:2px
```

### Comparaison des profils

| Profil | Temps consacré | Report |
|---|---|---|
| Étudiante | 1 à 3 heures | 🔴 Fréquemment |
| Enseignante | Plus de 5 heures | 🟢 Parfois |
| Développeur | 3 à 5 heures | 🟢 Parfois |
| Communication | 3 à 5 heures | 🔴 Fréquemment |

**Légende :** 🔵 Temps et activités · 🟢 Tendances communes · 🔴 Facteurs de difficulté




---

# 📊 2. Dashboard analytique – Synthèse des réponses

## ⏱ Répartition du temps consacré aux tâches

```mermaid
%%{init: {"theme":"base","themeVariables":{"pie1":"#2563EB","pie2":"#10B981","pie3":"#EF4444","pieTitleTextColor":"#172554","pieSectionTextColor":"#FFFFFF","pieLegendTextColor":"#172554","pieStrokeColor":"#FFFFFF","pieOuterStrokeWidth":"3px","pieOpacity":"1"}}}%%
pie showData
    title Temps quotidien consacré aux activités
    "1 à 3 heures" : 1
    "3 à 5 heures" : 2
    "Plus de 5 heures" : 1
```

## 📊 Fréquence des observations

```mermaid
%%{init: {"theme":"base","themeVariables":{"xyChart":{"backgroundColor":"#FFFFFF","titleColor":"#172554","xAxisLabelColor":"#334155","xAxisLineColor":"#94A3B8","xAxisTickColor":"#94A3B8","yAxisLabelColor":"#334155","yAxisLineColor":"#94A3B8","yAxisTickColor":"#94A3B8","plotColorPalette":["#2563EB","#10B981","#EF4444"],"plotColor0":"#2563EB","plotColor1":"#10B981","plotColor2":"#EF4444"}}}}%%
xychart-beta
    title "Fréquence des observations"
    x-axis ["Tâches quotidiennes", "Manque de temps", "Report de tâches"]
    y-axis "Répondants" 0 --> 4
    bar [4, 3, 4]
```

## 📉 Comparaison des profils

```mermaid
%%{init: {"theme":"base","themeVariables":{"xyChart":{"backgroundColor":"#FFFFFF","titleColor":"#172554","xAxisLabelColor":"#334155","yAxisLabelColor":"#334155","plotColorPalette":["#2563EB","#10B981","#EF4444"]}}}}%%
xychart-beta
    title "Temps consacré par profil"
    x-axis ["Étudiante", "Enseignante", "Développeur", "Communication"]
    y-axis "Durée (heures, estimation)" 0 --> 6
    bar [2, 6, 4, 4]
```

**Remarque :** les durées représentées dans le dernier graphique sont des valeurs approximatives utilisées pour visualiser les catégories : 1–3 h = 2 h, 3–5 h = 4 h et plus de 5 h = 6 h. Elles ne constituent pas des durées exactes.
