# ACEHN_26-27_analyse
### Projets pour le cours Méthodes et outils d'analyse

<div align="center">

## Bonjour à tous !👋 C'est Drifa :)

</div>


<div align="center">

# 🌳 Ex2a — All the Things You Do

<div align="center">

<img src="https://img.shields.io/badge/Cartographie%20et%20analyse%20des%20r%C3%A9ponses%20au%20questionnaire-DB2777?style=for-the-badge&labelColor=DB2777" />


Ce diagramme synthétise les réponses recueillies auprès de quatre répondants au questionnaire *«All the Things You Do»*

Il met en évidence leurs profils, leurs activités quotidiennes, le temps consacré aux tâches, les activités qu'ils apprécient ainsi que les raisons qui les conduisent à reporter certaines tâches.

</div>

```mermaid
mindmap
  root((📊 Ex2a<br/>All the Things You Do))
    👥 Profils des répondants
      🎓 Étudiante
        Recherches et études
        1 à 3 heures par jour
        Apprécie la pratique
        Report fréquent
      📚 Enseignante
        Préparer et enseigner
        Plus de 5 heures par jour
        Aime accompagner les élèves
        Report occasionnel
      💻 Développeur
        Développer et tester
        3 à 5 heures par jour
        Aime créer et résoudre
        Report occasionnel
      📢 Communication
        Rédiger et créer des visuels
        3 à 5 heures par jour
        Aime créer des contenus
        Report fréquent
    🔍 Analyse transversale
      🤝 Points communs
        4 sur 4 tâches quotidiennes
        4 sur 4 reportent certaines tâches
        3 sur 4 manque de temps et priorités
      🔀 Différences
        Temps consacré
        Activités appréciées
        Raisons du report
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
