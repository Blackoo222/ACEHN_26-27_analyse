# ACEHN_26-27_analyse
### Projets pour le cours Méthodes et outils d'analyse

<div align="center">

## Bonjour à tous ! 👋 Moi, c'est Drifa.

</div>


<div align="center">

# 🌳 Ex2a — All the Things You Do

<div align="center">

<img src="https://img.shields.io/badge/Cartographie%20et%20analyse%20des%20r%C3%A9ponses%20au%20questionnaire-DB2777?style=for-the-badge&labelColor=DB2777" />

</div>

#### Cartographie et analyse des réponses au questionnaire

Ce diagramme synthétise les réponses recueillies auprès de quatre répondants au questionnaire *« All the Things You Do »*.

Il met en évidence leurs profils, leurs activités quotidiennes, le temps consacré aux tâches, les activités qu'ils apprécient ainsi que les raisons qui les conduisent à reporter certaines tâches.

</div>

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

# 📊 2. Dashboard analytique – Synthèse des réponses

### ⏱ Répartition du temps consacré aux tâches

```mermaid
%%{init: {"theme":"base","themeVariables":{"pie1":"#2563EB","pie2":"#10B981","pie3":"#EF4444","pieTitleTextColor":"#FFFFFF","pieLegendTextColor":"#FFFFFF","pieSectionTextColor":"#FFFFFF","pieStrokeColor":"#FFFFFF","pieOuterStrokeColor":"#FFFFFF","pieOuterStrokeWidth":"3px","pieOpacity":"1","background":"#172554","fontFamily":"Arial"}}}%%
pie showData
    title Temps quotidien consacré aux activités
    "1 à 3 heures" : 1
    "3 à 5 heures" : 2
    "Plus de 5 heures" : 1
```

## 📊 Fréquence des observations

```mermaid
%%{init: {"theme":"base","themeVariables":{"xyChart":{"backgroundColor":"#FFFFFF","titleColor":"#172554","xAxisLabelColor":"#172554","yAxisLabelColor":"#172554","xAxisLineColor":"#64748B","yAxisLineColor":"#64748B","plotColorPalette":"#2563EB,#10B981,#EF4444"}}}}%%
xychart-beta
    title "Fréquence des observations"
    x-axis ["Tâches quotidiennes", "Manque de temps", "Report de tâches"]
    y-axis "Nombre de répondants" 0 --> 4
    bar [4, 3, 4]
```

## 📉 Comparaison des profils

```mermaid
---
config:
  theme: base
  themeVariables:
    xyChart:
      backgroundColor: "#FFFFFF"
      titleColor: "#172554"
      xAxisLabelColor: "#172554"
      yAxisLabelColor: "#172554"
      plotColorPalette: "#2563EB,#10B981,#EF4444"
---
xychart-beta
    title "Temps consacré par profil"
    x-axis ["Étudiante", "Enseignante", "Développeur", "Communication"]
    y-axis "Durée estimée (heures)" 0 --> 6
    bar [2, 6, 4, 4]
```

---

#  4. Conclusion générale

L'analyse des quatre réponses met en évidence des habitudes de travail à la fois communes et différentes. Malgré la diversité des profils et des activités, le report de certaines tâches apparaît chez tous les répondants.

Le manque de temps et les autres priorités constituent les principaux facteurs évoqués, tandis que la motivation et la complexité des tâches jouent également un rôle.

Ce travail m'a permis de passer de réponses individuelles à une représentation structurée des données, puis d'en extraire des tendances grâce à la visualisation et à l'analyse.

**En définitive, les données ne prennent tout leur sens que lorsqu'on les organise, les compare et les interprète.**

*Analyse réalisée dans le cadre du cours Méthodes et outils d'analyse – Master ACEHN, Université Paris 8.*
