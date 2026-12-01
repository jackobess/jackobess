# 🤖 P13 – AskJack : mon parcours et mes projets IA

Projet technique personnel de fin de parcours *Data Scientist Machine Learning* (OpenClassrooms).

AskJack est un assistant RAG qui répond aux questions des recruteurs sur mon parcours, mes compétences et mes 13 projets de formation. Il s'appuie sur mon CV, mes fiches projets, mes présentations de soutenance et les README de mes dépôts.

**Stack :** Python · FAISS · Mistral (embeddings + LLM) · Streamlit · Streamlit Community Cloud · GitHub

**Statut :** v1 en ligne, évolutions prévues après la formation.

## 🔗 Liens

- 🚀 [Tester l'application AskJack](https://askjack.streamlit.app/?src=github)
- 💻 [Code source (dépôt OC_Projet13)](https://github.com/jackobess/OC_Projet13)
- 📄 [Rapport de conduite de projet (PDF)](Rapport%20de%20conduite%20de%20projet.pdf)

## 📝 Évaluation

**Validé le 30 novembre 2026**

### Notes de l'évaluateur

- **Apporter un appui stratégique et méthodologique pour faciliter la prise de décision** : Schémas d'architecture et tableaux de risques et de résultats qui rendent les choix compréhensibles. Modèle intermédiaire recommandé après comparaison des réponses, de la latence et du coût. Confidentialité du CV, transparence sur le rôle de l'assistant et limites d'un corpus autodéclaratif traitées.
- **Auditer la solution data afin d'en déterminer l'adéquation avec des besoins identifiés** : AskJack confronté aux exigences de fidélité aux sources, d'abstention, de coût, de délai et de confidentialité. Contrôle des extractions vides ou courtes et relecture du texte ; latence et tokens instrumentés. Le jeu de 6 questions constitue une première vérification et révèle des limites sur les réponses transversales.
- **Collecter les besoins métiers et analyser le contexte de l'organisation** : Candidat et recruteurs identifiés, analyse d'offres, besoins hiérarchisés avec MoSCoW (citation des sources et abstention prioritaires). Contraintes de délai, de coût et de confidentialité documentées.
- **Contrôler et analyser le projet data en termes de délais, coûts, livrables et performance** : CRISP-DM déclinée en jalons et en heures, suivie dans un tableau de bord et un backlog. Écart entre la cible de 40 h et la projection d'environ 50 h expliqué par l'élargissement du périmètre. Plafond API, dépense relevée et coûts estimés distingués ; exemples d'optimisation (profilage de l'API du P8, comparaisons de modèles sur AskJack).
- **Identifier une solution technique afin de répondre aux besoins** : Comparaison du contexte complet, de la recherche par mots-clés et de plusieurs architectures RAG (coût, latence, qualité des sources, effort). Usages priorisés par valeur et effort, écarts entre architecture cible et version réalisée explicités. Choix d'un RAG avec citations et abstention cohérent avec le périmètre.

### Points forts

- Portfolio étayé : fiches projets, liens vers les réalisations et carte mentale permettent de retrouver les preuves derrière les compétences annoncées.
- Arbitrages chiffrés : choix de modèle et de récupération des documents reliés aux résultats observés, aux délais et au coût par question.
- Suivi transparent : dépassement prévisionnel signalé, deux résultats distincts présentés (5/6 en ligne, 4/6 en local, avec des notations différentes).

### Axes d'amélioration

- Confirmer le besoin auprès de recruteurs : leur faire essayer quelques scénarios et ajuster la priorisation selon leurs retours.
- Consolider la mesure de qualité : élargir le jeu d'évaluation (questions transversales et hors corpus), appliquer la même grille aux essais comparés, préciser les effectifs et ce que couvre le taux d'abstention.
- Renforcer la stabilité des réponses transversales.

### Remarques sur la soutenance

- Présentation claire d'AskJack et de ses fonctionnalités principales. Portfolio bien structuré et cohérent, qui permet de savoir ce que je sais faire et d'en retrouver les preuves dans les projets. AskJack ajoute une dimension très utile et originale au portfolio.
