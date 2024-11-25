![](https://raw.githubusercontent.com/giak/design-patterns-typescript/refs/heads/main/src/docs/article/errorHandlers/steampunk.jpg)

# 🛡️ Maîtriser la Gestion des Erreurs en TypeScript : De la Théorie à l'Architecture

## 🎯 Introduction à la Gestion des Erreurs

Dans le développement d'applications modernes en TypeScript, la gestion d'erreurs n'est pas simplement une option ou une bonne pratique - c'est un élément fondamental et stratégique de l'architecture logicielle.
En tant que Senior Web Developer spécialisé en TypeScript, j'ai constaté que la différence entre une application robuste et une application fragile réside souvent dans la qualité de sa gestion d'erreurs.


> **Aparté personnelle** 
> Entre-nous, je n'aime pas la gestion d'erreur. Qui aime les bugs ?
> Le nombre de fois ou j'ai voulu jeter l'ordinateur car je m'arrachais les cheveux pour trouver une implémentation transverse et transparente ...
> C'est en travaillant sur un projet lourd, complexe et compliqué avec la Clean Architecture que j'ai compris qu'il y a plusieurs solutions possibles, chacune en fonction de son contexte.

### 🏗️ La gestion d'erreurs comme couche architecturale


<table style="width: 100%; border: 0;">
<tr>
<td style="
    background: white;
    border-left: 4px solid #e25c4a;
    border-radius: 4px;
    padding: 20px;
    box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
">
Mon expérience m'a fait prendre conscience que la gestion d'erreurs doit être considérée comme une couche architecturale distincte qui se superpose au code métier.
</td>
</tr>
</table>

![](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/architecture.svg)

Cette approche présente plusieurs avantages :
1. **Séparation des préoccupations** 🔄
   - Le code métier reste focalisé sur sa logique principale
   - La gestion d'erreurs devient une responsabilité isolée
   - Meilleure maintenabilité et testabilité

2. **Application systématique** 📝
   - Approche cohérente à travers l'application
   - Patterns réutilisables
   - Documentation implicite des cas d'erreur

3. **Évolution indépendante** 🛡️
   - Modification des stratégies de gestion sans impacter le code métier
   - Ajout de nouveaux types d'erreurs facilité
   - Amélioration continue des mécanismes de récupération

Cette vision de "calque" ou de "couche" implique que :
- La gestion d'erreurs est une préoccupation transverse
- Elle doit être pensée en parallèle du développement des fonctionnalités
- Elle nécessite sa propre stratégie architecturale




### 🏗️ Les fondamentaux de la gestion d'erreurs

La gestion d'erreurs est une discipline à part entière.
Cette couche architecturale s'applique sur le code et doit être appliqué méthodiquement.

Cette approche repose sur plusieurs principes fondamentaux :

![](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/fondamentaux.svg)

1. **La distinction entre erreurs attendues et inattendues** 🔄
   - Les erreurs attendues doivent être gérées via des patterns comme Result/Either
   - Les erreurs inattendues justifient l'utilisation d'exceptions

2. **La préservation du contexte** 📝
   - Conservation de la stack trace
   - Enrichissement avec des métadonnées pertinentes
   - Messages d'erreur constants et significatifs

3. **L'approche défensive** 🛡️
   - Validation rigoureuse des entrées
   - Utilisation de type guards
   - Structures de données immuables
   - Préconditions explicites




### 🎯 Impact sur la qualité logicielle

Une gestion d'erreurs robuste influence directement plusieurs aspects critiques du développement :

![](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/impact.svg)

#### 1. Fiabilité et Résilience 💪
- Détection précoce des problèmes potentiels
- Récupération gracieuse des situations d'erreur
- Maintien de la cohérence des données
- Prévention des états invalides du système

#### 2. Maintenabilité et Débogage 🔧
- Traçabilité claire des erreurs
- Contexte riche pour le diagnostic
- Séparation des préoccupations
- Documentation implicite du comportement attendu

#### 3. Expérience Utilisateur 👥
- Messages d'erreur clairs et actionnables
- Gestion appropriée des cas limites
- Feedback immédiat et pertinent
- Prévention de la frustration utilisateur

#### 4. Performance et Monitoring 📊
- Identification rapide des goulots d'étranglement
- Métriques précises sur les erreurs
- Optimisation basée sur des données réelles
- Alertes proactives sur les problèmes

#### 5. Sécurité et Conformité 🔒
- Protection contre les comportements malveillants
- Validation rigoureuse des entrées
- Audit trail des erreurs critiques
- Respect des normes de sécurité



### 💪 Le Rôle du Typage Fort

TypeScript apporte une dimension supplémentaire à la gestion d'erreurs grâce à son système de types :
- ✨ Détection des erreurs à la compilation
- 🎯 Typage discriminé des états d'erreur
- 🧩 Patterns fonctionnels type-safe
- 📚 Meilleure documentation du code

![](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/typing.svg)

### 🧪 Intégration avec le TDD (Test-Driven Development)

Le Test-Driven Development n'est pas qu'une simple méthodologie de test, c'est une approche fondamentale qui s'intègre parfaitement avec une gestion d'erreurs robuste. Cette synergie renforce la qualité et la fiabilité du code.

![](./tdd.svg)

#### 1. Cycle TDD et Gestion d'Erreurs
- **Red** : Écriture des tests d'erreurs attendues
  - Tests des cas limites
  - Validation des messages d'erreur
  - Vérification des types de retour
- **Green** : Implémentation de la gestion d'erreurs
  - Mise en place des mécanismes de récupération
  - Validation des entrées
  - Gestion des cas d'erreur
- **Refactor** : Optimisation et patterns
  - Extraction des patterns communs
  - Amélioration de la lisibilité
  - Renforcement de la réutilisabilité

#### 2. Bonnes Pratiques de Test
- **Tests Unitaires**
  - Isolation des cas d'erreur
  - Mocking des dépendances
  - Couverture des scénarios d'échec
- **Tests d'Intégration**
  - Propagation des erreurs
  - Comportement des middlewares
  - Récupération système
- **Tests de Bout en Bout**
  - Expérience utilisateur
  - Feedback visuel
  - Récupération applicative

#### 3. Patterns de Test Spécifiques
- **Error Boundaries Testing**
  - Capture des erreurs
  - Fallback UI
  - Logging et monitoring
- **Validation Testing**
  - Schémas de validation
  - Types personnalisés
  - Guards et assertions
- **Recovery Testing**
  - Stratégies de retry
  - Circuit breakers
  - État du système



### 🎯 Domaines Critiques de la Gestion d'Erreurs

La gestion d'erreurs s'étend bien au-delà du TDD et impacte de nombreux aspects critiques du développement moderne :


![](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/domaines.svg)

#### 1. Architecture Distribuée et Microservices
- **Communication Inter-services**
  - Gestion des timeouts
  - Retry patterns
  - Circuit breakers
- **Résilience Système**
  - Fallback strategies
  - Service discovery
  - Load balancing
- **Monitoring Distribué**
  - Tracing distribué
  - Agrégation des logs
  - Métriques de santé

#### 2. Sécurité Applicative
- **Validation des Entrées**
  - Sanitization des données
  - Protection XSS/CSRF
  - Validation des tokens
- **Gestion des Accès**
  - Authentication errors
  - Authorization failures
  - Rate limiting
- **Audit et Traçabilité**
  - Logging sécurisé
  - Détection d'intrusion
  - Conformité RGPD

#### 3. Performance et Scalabilité
- **Optimisation des Ressources**
  - Memory leaks
  - Connection pooling
  - Cache invalidation
- **Gestion de la Charge**
  - Throttling
  - Graceful degradation
  - Queue management
- **Monitoring Performance**
  - Profiling
  - Métriques temps réel
  - Alerting

#### 4. Expérience Utilisateur (UX)
- **Feedback Utilisateur**
  - Messages contextuels
  - États de chargement
  - Récupération interactive
- **Accessibilité**
  - Messages d'erreur ARIA
  - Navigation keyboard
  - Screen reader support
- **Offline Support**
  - Synchronisation
  - État hors-ligne
  - Recovery data

#### 5. DevOps et CI/CD
- **Pipeline de Déploiement**
  - Tests automatisés
  - Quality gates
  - Rollback strategies
- **Monitoring Production**
  - Logging centralisé
  - APM (Application Performance Monitoring)
  - Alerting intelligent
- **Infrastructure as Code**
  - Configuration validation
  - Infrastructure testing
  - Disaster recovery

## 📊 Les Approches de Gestion d'Erreurs en TypeScript

Avant d'explorer les différents moyens de gérer les erreurs, examinons en détail chaque approche disponible en TypeScript.

### 📊 Vue d'Ensemble des Approches

| Approche | Description | Avantages | Inconvénients | Support TypeScript | Cas d'utilisation |
|----------|-------------|-----------|---------------|-------------------|------------------|
| Try/Catch traditionnel | Blocs try/catch natifs avec support TypeScript 5 | • Simple et familier<br>• Natif au langage<br>• Capture automatique des erreurs<br>• Compatible async/await<br>• Performance optimale V8 | • Peut masquer des erreurs<br>• Pas de vérification de type sur les erreurs<br>• Rompt le flux d'exécution<br>• Tests complexes à écrire | Basique - pas de typage fort des erreurs | • Code legacy<br>• Scripts simples<br>• Prototypes rapides<br>• APIs asynchrones |
| Result/Option Pattern | Types encapsulant succès/échec inspirés de Rust/Scala | • Type-safe<br>• Explicite<br>• Prévisible<br>• Force le traitement des erreurs<br>• Robuste pour code critique | • Plus verbeux<br>• Courbe d'apprentissage<br>• Nécessite plus de code initial<br>• Concepts FP à maîtriser | Excellent - typage complet et inférence | • Applications critiques<br>• Code complexe<br>• APIs publiques<br>• Validation de données |
| Either Pattern | Type union Left/Right avec support fonctionnel | • Type-safe<br>• Explicite<br>• Composable<br>• Fonctionnel<br>• Chaînable | • Verbeux<br>• Concepts FP nécessaires<br>• Courbe d'apprentissage<br>• Setup initial complexe | Excellent - typage discriminé | • Code fonctionnel<br>• Validation complexe<br>• Chaînes d'opérations<br>• Transformations de données |
| Nullable Values | Utilisation de null/undefined avec strictNullChecks | • Simple<br>• Direct<br>• Bien supporté<br>• Performance optimale | • Pas de contexte d'erreur<br>• Risque de null pointer<br>• Difficile de différencier les types d'erreurs<br>• Limité en expressivité | Bon - avec strictNullChecks | • Cas simples<br>• Valeurs optionnelles<br>• Petits projets<br>• Prototypes |
| Callbacks (style Node.js) | Premier paramètre pour l'erreur (style Node.js) | • Standard Node.js<br>• Explicite<br>• Bon pour l'async<br>• Compatible legacy | • Callback hell<br>• Verbeux<br>• Moins pertinent avec Promises<br>• Difficile à composer | Moyen - typage des callbacks possible | • Code Node.js legacy<br>• APIs callback-based<br>• Intégrations anciennes |
| Décorateurs TypeScript | Gestion déclarative des erreurs avec metadata | • Séparation des préoccupations<br>• Réutilisable<br>• Élégant<br>• Aspect-oriented | • Configuration nécessaire<br>• Peut masquer la complexité<br>• Support expérimental<br>• Setup complexe | Très bon - avec metadata reflection | • Applications Angular<br>• Code orienté aspect<br>• Frameworks déclaratifs |
| DI Error Handler | Gestionnaire d'erreurs centralisé avec DI | • Centralisé<br>• Testable<br>• Flexible<br>• Séparation des responsabilités<br>• Extensible | • Setup complexe<br>• Sur-architecturé pour petits projets<br>• Dépendance au DI<br>• Courbe d'apprentissage | Excellent - avec decorators et DI | • Applications enterprise<br>• Grands projets<br>• Code modulaire<br>• Systèmes complexes |
| Custom Error Classes | Hiérarchie d'erreurs typées et extensibles | • Hiérarchie claire<br>• Contexte riche<br>• Extensible<br>• Type-safe<br>• Héritage puissant | • Peut devenir complexe<br>• Nécessite maintenance<br>• Possible sur-engineering<br>• Documentation importante | Excellent - héritage et typage fort | • Domaines métier<br>• APIs complexes<br>• Systèmes distribués<br>• Applications critiques |
| Error Cause Chain | Chaînage des causes d'erreurs avec ES2022+ | • Traçabilité complète<br>• Context riche<br>• Standard ECMAScript<br>• Debug facilité | • Peut être verbeux<br>• Nécessite ES2022+<br>• Possible sur-utilisation<br>• Overhead mémoire | Excellent - avec types natifs | • Debug avancé<br>• Logging détaillé<br>• Monitoring<br>• Diagnostics |
| Codes de retour | Valeurs numériques/énums typées | • Simple<br>• Performant<br>• Explicite<br>• Léger en mémoire | • Pas de contexte<br>• Difficile à maintenir<br>• Propice aux erreurs<br>• Documentation cruciale | Bon - avec enums et const | • Systèmes embarqués<br>• Performance critique<br>• Interfaces C/C++<br>• Protocoles binaires |


### 📊 Comparaison et évaluation des approches

| Approche | Lisibilité | Sécurité du typage | Verbosité | Performance | Maintenabilité | Testabilité | Complexité d'implémentation | Cas d'usage idéal |
|----------|------------|-------------------|------------|-------------|----------------|-------------|---------------------------|------------------|
| Try/Catch traditionnel | 🟡 Moyenne | 🔴 Faible | 🟢 Faible | 🟡 Moyenne | 🔴 Faible | 🔴 Difficile | 🟢 Simple | Scripts simples, prototypes |
| Result/Option Pattern | 🟢 Bonne | 🟢 Excellente | 🟡 Moyenne | 🟢 Excellente | 🟢 Bonne | 🟢 Facile | 🟡 Moyenne | Applications critiques |
| Either Pattern | 🟢 Bonne | 🟢 Excellente | 🔴 Élevée | 🟢 Bonne | 🟢 Excellente | 🟢 Facile | 🔴 Complexe | Code fonctionnel, validation complexe |
| Nullable Values | 🟢 Bonne | 🟡 Moyenne | 🟢 Faible | 🟢 Excellente | 🔴 Faible | 🟡 Moyenne | 🟢 Simple | Petits projets, cas simples |
| Callbacks (style Node.js) | 🔴 Faible | 🟡 Moyenne | 🔴 Élevée | 🟡 Moyenne | 🔴 Faible | 🔴 Difficile | 🟡 Moyenne | Code legacy Node.js |
| Décorateurs TypeScript | 🟢 Excellente | 🟢 Bonne | 🟡 Moyenne | 🟡 Moyenne | 🟢 Bonne | 🟢 Facile | 🔴 Complexe | Applications Angular, AOP |
| DI Error Handler | 🟢 Excellente | 🟢 Excellente | 🟡 Moyenne | 🟡 Moyenne | 🟢 Excellente | 🟢 Excellente | 🔴 Complexe | Applications enterprise |
| Custom Error Classes | 🟢 Excellente | 🟢 Excellente | 🟡 Moyenne | 🟢 Excellente | 🟢 Excellente | 🟢 Excellente | 🟡 Moyenne | APIs complexes, domaine métier |
| Error Cause Chain | 🟢 Excellente | 🟢 Bonne | 🟡 Moyenne | 🟢 Excellente | 🟢 Bonne | 🟢 Bonne | 🟡 Moyenne | Debug, logging avancé |
| Codes de retour | 🟡 Moyenne | 🟡 Moyenne | 🟡 Moyenne | 🟢 Excellente | 🔴 Faible | 🟡 Moyenne | 🟢 Simple | Systèmes embarqués, performances critiques |

**Critères d'évaluation:**
- **Lisibilité**: Facilité à comprendre le code et son intention
- **Sécurité du typage**: Niveau de support TypeScript et détection d'erreurs à la compilation
- **Verbosité**: Quantité de code nécessaire pour implémenter la solution
- **Performance**: Impact sur les performances de l'application
- **Maintenabilité**: Facilité à maintenir et faire évoluer le code
- **Testabilité**: Facilité à écrire des tests unitaires et d'intégration
- **Complexité d'implémentation**: Effort nécessaire pour mettre en place l'approche
- **Cas d'usage idéal**: Contexte où l'approche est la plus pertinente


## 🤔 Guide de Sélection des Approches de Gestion d'Erreurs

Le choix d'une approche de gestion d'erreurs dépend de plusieurs facteurs clés. Voici un guide décisionnel pour vous aider à choisir la meilleure approche selon votre contexte.

### 🌳 Analyse Décisionnelle


```mermaid
---
config:
  look: classic
  layout: dagre
  theme: default
---
graph TD
    Start[Projet TypeScript] --> Q1{Type de Projet?}
    
    %% Branche Applications Critiques
    Q1 -->|Critique| C1{Domaine?}
    C1 -->|Finance| CF[🔄 Either Pattern]
    C1 -->|Médical| CM[🔄 Either + Domain Errors]
    C1 -->|Temps Réel| CT{Performance?}
    CT -->|Ultra-Haute| CT1[🔢 Codes de retour]
    CT -->|Standard| CT2[✅ Result Pattern]
    C1 -->|Applications Robustes| CR[✅ Result Pattern]
    
    %% Branche Applications Enterprise
    Q1 -->|Enterprise| E1{Architecture?}
    E1 -->|Monolithique| E2{Complexité?}
    E2 -->|Haute| E2H[🔄 Either + Domain Errors]
    E2 -->|Moyenne| E2M[✅ Result Pattern]
    E1 -->|Microservices| E3{Scale?}
    E3 -->|Large| E3L[💉 DI Error Handler]
    E3 -->|Medium| E3M[✅ Result Pattern]
    E3 -->|Distribué| E3D[🏗️ Custom Error Classes]
    E1 -->|Event-Driven| E4[⛓️ Error Cause Chain]
    
    %% Branche Applications Web
    Q1 -->|Web| W1{Frontend/Backend?}
    W1 -->|Frontend| W2{Framework?}
    W2 -->|React| W3{Complexité?}
    W3 -->|Simple| W3S[✅ Error Boundaries + Result]
    W3 -->|Complexe| W3C[🏗️ Custom Error Classes]
    W2 -->|Angular| W4[🎭 Décorateurs TypeScript]
    W2 -->|Vue| W5{Complexité?}
    W5 -->|Simple| W5S[✅ Error Boundaries + Result]
    W5 -->|Complexe| W5C[🏗️ Custom Error Classes]
    W1 -->|Backend| W6{Type API?}
    W6 -->|REST| W7[✅ Result Pattern]
    W6 -->|GraphQL| W8[🏗️ Custom Error Classes]
    W6 -->|RPC| W9[⛓️ Error Cause Chain]
    
    %% Branche Debug/Monitoring
    Q1 -->|Debug| D1{Focus Principal?}
    D1 -->|Monitoring| D2[⛓️ Error Cause Chain]
    D1 -->|Traçabilité| D3[🏗️ Custom Error Classes]
    D1 -->|Performance| D4[🔢 Codes de retour]
    D1 -->|Logging| D5[⛓️ Error Cause Chain]
    D1 -->|Systèmes Distribués| D6[🏗️ Custom Error Classes]
    
    %% Branche Legacy
    Q1 -->|Legacy| L1{Contexte?}
    L1 -->|Node.js| L2{Migration?}
    L2 -->|Progressive| L2P[✅ Result Pattern]
    L2 -->|Maintenance| L2M[↩️ Callbacks]
    L2 -->|Debug| L2D[⛓️ Error Cause Chain]
    L1 -->|Browser| L3[🎣 Try/Catch]
    L1 -->|Modernisation| L4[✅ Result Pattern]
    
    %% Branche Applications Simples
    Q1 -->|Simple| S1{Contrainte Principale?}
    S1 -->|Performance| S2[🔢 Codes de retour]
    S1 -->|Maintenance| S3[🚫 Nullable Values]
    S1 -->|Time-to-Market| S4[🎣 Try/Catch]
    S1 -->|Équipe Junior| S5[✅ Result Pattern]
    S1 -->|Équipe Mixte| S6[✅ Result + Custom Errors]
    
    %% Légende des approches
    subgraph Légende
        L_EP[🔄 Either Pattern]
        L_RP[✅ Result Pattern]
        L_DI[💉 DI Error Handler]
        L_EC[⛓️ Error Cause Chain]
        L_DT[🎭 Décorateurs TypeScript]
        L_CE[🏗️ Custom Error Classes]
        L_TC[🎣 Try/Catch]
        L_NV[🚫 Nullable Values]
        L_CB[↩️ Callbacks]
        L_CR[🔢 Codes de retour]
    end
```


### 🏆 Classification des Approches

| Niveau | Approche | Score | Cas d'Usage | Points Forts | Points Faibles | Coût |
|--------|----------|--------|-------------|--------------|----------------|-------|
| 🏆 Tier S | Either Pattern | 95/100 | • Applications critiques<br>• Code fonctionnel<br>• Validation complexe<br>• Transformations de données | • Type-safety maximale<br>• Composable<br>• Fonctionnel<br>• Chaînable | • Courbe d'apprentissage<br>• Concepts FP requis<br>• Setup initial complexe | $$$ |
| 🥇 Tier A+ | Result/Option Pattern | 90/100 | • Applications robustes<br>• APIs publiques<br>• Code type-safe<br>• Validation de données | • Type-safety maximale<br>• Explicite<br>• Prévisible<br>• Force le traitement | • Plus verbeux<br>• Setup initial<br>• Apprentissage | $$$ |
| 🥈 Tier A | DI Error Handler | 85/100 | • Applications enterprise<br>• Grands projets<br>• Code modulaire<br>• Systèmes complexes | • Centralisé<br>• Testable<br>• Flexible<br>• Séparation des responsabilités | • Setup complexe<br>• Sur-architecturé<br>• Dépendance DI | $$$ |
| 🥉 Tier B+ | Error Cause Chain | 80/100 | • Debug<br>• Logging avancé<br>• Traçabilité<br>• Monitoring | • Contexte riche<br>• Stack trace complète<br>• Standard ES2022+<br>• Debug facilité | • Verbeux<br>• Overhead mémoire<br>• Complexité | $$ |
| 🏅 Tier B | Custom Error Classes | 75/100 | • Domaines métier<br>• APIs complexes<br>• Systèmes distribués<br>• Applications critiques | • Hiérarchie claire<br>• Contexte riche<br>• Type-safe<br>• Extensible | • Maintenance<br>• Documentation importante<br>• Possible sur-engineering | $$ |
| 🎖️ Tier B | Décorateurs TypeScript | 75/100 | • Angular<br>• AOP<br>• Code déclaratif<br>• Frameworks déclaratifs | • Séparation concerns<br>• Réutilisable<br>• Élégant<br>• Aspect-oriented | • Configuration<br>• Support expérimental<br>• Setup complexe | $$ |
| ⭐ Tier C+ | Try/Catch Traditionnel | 65/100 | • Code legacy<br>• Scripts simples<br>• Prototypes<br>• APIs asynchrones | • Simple<br>• Familier<br>• Natif<br>• Compatible async/await | • Pas type-safe<br>• Masque erreurs<br>• Flux rompu | $ |
| 🔶 Tier C | Nullable Values | 60/100 | • Cas simples<br>• Valeurs optionnelles<br>• Petits projets<br>• Prototypes | • Simple<br>• Direct<br>• Support TS<br>• Performance optimale | • Pas de contexte<br>• Null pointer<br>• Limité en expressivité | $ |
| 🔷 Tier C- | Callbacks (Node.js) | 55/100 | • Code Node.js legacy<br>• APIs callback-based<br>• Code async ancien<br>• Intégrations anciennes | • Standard Node<br>• Explicite<br>• Async<br>• Compatible legacy | • Callback hell<br>• Verbeux<br>• Obsolète<br>• Difficile à composer | $ |
| 💠 Tier D | Codes de retour | 50/100 | • Systèmes embarqués<br>• Performance critique<br>• Interfaces C/C++<br>• Protocoles binaires | • Simple<br>• Performant<br>• Léger en mémoire<br>• Prédictible | • Pas de contexte<br>• Documentation cruciale<br>• Propice aux erreurs | $ |

**Score basé sur :**
- Type-safety (25%)
- Maintenabilité (25%)
- Expressivité (20%)
- Facilité d'adoption (15%)
- Tooling support (15%)

**Coût d'implémentation :**
- $ : Faible (1-2 jours)
- $$ : Moyen (1-2 semaines)
- $$$ : Élevé (2+ semaines)


### 📊 Critères de Sélection

**Maturité de l'Équipe**

- Junior → Result Pattern
- Senior → Either Pattern
- Mixte → Result + Custom Errors

**Contraintes Techniques**

- Performance critique → Result + Codes
- Mémoire limitée → Custom Error Classes
- Haute disponibilité → Circuit Breaker

**Budget et Délais**

- Serré → Try/Catch + Custom
- Standard → Result Pattern
- Confortable → Either + Domain

**Maintenance Long Terme**

- Critique → Either Pattern
- Standard → Result Pattern
- Minimale → Custom Errors


### 🎲 Matrices de Décision

| Contexte | Approche Recommandée | Cas d'Usage | Avantages | Inconvénients | Prérequis |
|----------|---------------------|-------------|-----------|---------------|-----------|
| Applications Critiques | Either Pattern | • Systèmes financiers<br>• Applications médicales<br>• Systèmes temps réel<br>• Validation de données complexes | • Type-safety maximale<br>• Composable<br>• Traçabilité complète<br>• Robustesse | • Courbe d'apprentissage<br>• Complexité initiale<br>• Verbosité<br>• Setup complexe | • FP avancé<br>• TypeScript expert<br>• Architecture skills<br>• Design patterns FP |
| Applications Enterprise | DI Error Handler | • Applications large-scale<br>• Systèmes modulaires<br>• Architecture complexe<br>• Systèmes distribués | • Gestion centralisée<br>• Testabilité<br>• Séparation des concerns<br>• Monitoring avancé | • Setup complexe<br>• Overhead DI<br>• Configuration<br>• Maintenance | • DI patterns<br>• Architecture<br>• Testing avancé<br>• Patterns d'intégration |
| Applications Web Standard | Result/Option Pattern | • APIs REST<br>• Services web<br>• Applications CRUD<br>• Validation de données | • Explicite<br>• Prévisible<br>• Type-safe<br>• Maintenabilité | • Plus verbeux<br>• Setup initial<br>• Boilerplate<br>• Apprentissage | • TypeScript intermédiaire<br>• Patterns fonctionnels<br>• API design<br>• API RESTful |
| Applications Legacy | Try/Catch Traditionnel | • Code existant<br>• Migration progressive<br>• Prototypes rapides<br>• Debug et monitoring | • Familier<br>• Simple<br>• Compatible<br>• Compatibilité ES2022+ | • Pas type-safe<br>• Difficile à maintenir<br>• Peu flexible<br>• Risques d'erreurs | • JavaScript basique<br>• Error handling<br>• Debugging<br>• Patterns de migration |
| Applications Angular | Décorateurs TypeScript | • Applications Angular<br>• Projets AOP<br>• Enterprise Angular<br>• Frameworks déclaratifs | • Déclaratif<br>• Réutilisable<br>• Intégré Angular<br>• Aspect-oriented | • Metadata reflection<br>• Configuration TS<br>• Angular-specific<br>• Setup complexe | • Angular avancé<br>• Decorators<br>• TypeScript<br>• AOP patterns |
| Domaine Métier Complexe | Custom Error Classes | • Business logic<br>• Domain-driven<br>• APIs complexes<br>• Systèmes distribués | • Hiérarchie claire<br>• Contexte riche<br>• Extensible<br>• Type-safe | • Maintenance<br>• Complexité<br>• Documentation<br>• Over-engineering | • OOP avancé<br>• Domain modeling<br>• Error design<br>• Patterns DDD |
| Applications Debug-Heavy | Error Cause Chain | • Monitoring<br>• Debugging<br>• Logging<br>• Diagnostics | • Stack traces<br>• Contexte riche<br>• Standard ES2022<br>• Debug facilité | • Performance<br>• Complexité<br>• Verbosité<br>• Overhead mémoire | • ES2022<br>• Debugging avancé<br>• Logging<br>• APM tools |
| Applications Simples | Nullable Values | • Petits projets<br>• UI simple<br>• Prototypes<br>• MVPs | • Simple<br>• Léger<br>• Rapide<br>• Performance | • Limité<br>• Null issues<br>• Pas de contexte<br>• Maintenance | • TypeScript basique<br>• Null safety<br>• Optional types<br>• Clean code |
| Legacy Node.js | Callbacks (Node.js) | • Node.js ancien<br>• Code callback<br>• Migration<br>• APIs legacy | • Compatible<br>• Standard Node<br>• Simple<br>• Intégration facile | • Callback hell<br>• Maintenance<br>• Obsolète<br>• Dette technique | • Node.js<br>• Callbacks<br>• Async patterns<br>• Refactoring |
| Systèmes Embarqués | Codes de retour | • IoT<br>• Systèmes temps réel<br>• Performance critique<br>• Systèmes bas niveau | • Performance<br>• Léger<br>• Prédictible<br>• Optimisé | • Pas de contexte<br>• Maintenance<br>• Documentation<br>• Debugging complexe | • Systèmes embarqués<br>• Performance<br>• Low-level<br>• Optimisation |

## 🔍 Analyse détaillée de chaque approche

### 1. Try/Catch Traditionnel

Le try/catch est l'approche fondamentale de gestion d'erreurs en TypeScript, héritée de JavaScript. Bien que simple en apparence, son utilisation efficace en TypeScript moderne nécessite une compréhension approfondie des bonnes pratiques et des pièges potentiels.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
try {
  const data = JSON.parse(invalidJson);
  processData(data);
} catch (error: unknown) {  // TypeScript 5: typage explicite de l'erreur
  if (error instanceof Error) {
    console.error("Une erreur est survenue:", error.message);
    // Accès sécurisé aux propriétés de Error
  } else {
    console.error("Une erreur inconnue est survenue:", String(error));
  }
}
```

#### 🔄 Implémentation avancée avec gestion d'erreurs typée

```typescript
// Définition d'erreurs métier spécifiques
class BusinessError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly details?: Record<string, unknown>
  ) {
    super(message);
    this.name = "BusinessError";
    // Fix pour la chaîne de prototype en TypeScript
    Object.setPrototypeOf(this, BusinessError.prototype);
  }
}

// Gestionnaire d'erreurs typé
function handleError(error: unknown): never {
  // Erreurs métier
  if (error instanceof BusinessError) {
    console.error(`[${error.code}] ${error.message}`, error.details);
    throw error;
  }
  
  // Erreurs de syntaxe JSON
  if (error instanceof SyntaxError) {
    throw new BusinessError(
      "Format de données invalide",
      "INVALID_FORMAT",
      { originalError: error.message }
    );
  }
  
  // Erreurs réseau
  if (error instanceof TypeError) {
    throw new BusinessError(
      "Erreur de communication",
      "NETWORK_ERROR",
      { originalError: error.message }
    );
  }
  
  // Erreurs inconnues
  throw new BusinessError(
    "Erreur système inattendue",
    "SYSTEM_ERROR",
    { originalError: String(error) }
  );
}

// Utilisation dans une fonction async
async function fetchUserData(userId: string): Promise<User> {
  try {
    const response = await fetch(`/api/users/${userId}`);
    if (!response.ok) {
      throw new BusinessError(
        "Échec de récupération des données utilisateur",
        "API_ERROR",
        {
          status: response.status,
          statusText: response.statusText
        }
      );
    }
    return await response.json();
  } catch (error: unknown) {
    handleError(error);
  }
}
```

#### 🎯 Cas d'utilisation idéaux
- Gestion d'erreurs asynchrones avec async/await
- Intégration avec des APIs externes
- Validation de données d'entrée
- Conversion d'erreurs système en erreurs métier
- Logging et monitoring d'erreurs

#### ✅ Avantages détaillés
1. **Intégration native**
   - Support complet de TypeScript 5
   - Compatibilité avec async/await
   - Pas de dépendances externes
   - Performance optimale du moteur V8

2. **Flexibilité du typage**
   - Discrimination de type précise
   - Conversion d'erreurs typée
   - Inférence de type automatique
   - Support des unions de types

3. **Gestion contextuelle**
   - Capture du contexte d'exécution
   - Stack traces détaillées
   - Métadonnées personnalisables
   - Chaînage d'erreurs possible

#### ❌ Inconvénients détaillés
1. **Sécurité du typage**
   - Type `unknown` obligatoire depuis TS 4.4
   - Vérifications de type manuelles nécessaires
   - Risque d'oubli de vérification de type
   - Complexité accrue du code

2. **Gestion du flux**
   - Interruption du flux d'exécution
   - Difficile à composer
   - Nested try/catch problématiques
   - Difficile à tester exhaustivement

3. **Maintenance**
   - Code défensif nécessaire
   - Duplication possible des handlers
   - Documentation cruciale
   - Tests complexes à écrire

#### 🛠️ Bonnes pratiques modernes
1. **Typage strict des erreurs**
```typescript
// Définition d'une hiérarchie d'erreurs
interface ErrorDetails {
  code: string;
  timestamp: Date;
  context?: Record<string, unknown>;
}

class DomainError extends Error {
  constructor(
    message: string,
    public readonly details: ErrorDetails
  ) {
    super(message);
    this.name = this.constructor.name;
    Object.setPrototypeOf(this, DomainError.prototype);
  }
}

// Utilisation avec type guard
function isDomainError(error: unknown): error is DomainError {
  return error instanceof DomainError;
}
```

2. **Gestion asynchrone moderne**
```typescript
// Wrapper pour la gestion d'erreurs async
async function withErrorHandling<T>(
  operation: () => Promise<T>,
  context: Record<string, unknown> = {}
): Promise<T> {
  try {
    return await operation();
  } catch (error: unknown) {
    if (isDomainError(error)) {
      error.details.context = { ...error.details.context, ...context };
      throw error;
    }
    throw new DomainError("Erreur d'opération", {
      code: "OPERATION_ERROR",
      timestamp: new Date(),
      context: { ...context, originalError: error }
    });
  }
}

// Utilisation
const result = await withErrorHandling(
  () => fetchUserData(userId),
  { userId, operation: "fetchUserData" }
);
```

3. **Pattern de conversion d'erreurs**
```typescript
// Convertisseur d'erreurs typé
class ErrorConverter {
  static toDomainError(error: unknown, context?: Record<string, unknown>): DomainError {
    if (isDomainError(error)) {
      return error;
    }

    if (error instanceof TypeError) {
      return new DomainError("Erreur réseau", {
        code: "NETWORK_ERROR",
        timestamp: new Date(),
        context: { ...context, originalError: error.message }
      });
    }

    return new DomainError("Erreur système", {
      code: "SYSTEM_ERROR",
      timestamp: new Date(),
      context: { ...context, originalError: String(error) }
    });
  }
}
```

#### 📊 Métriques de qualité
- **Maintenabilité**: 🟡 Moyenne
  - Nécessite une discipline stricte
  - Documentation importante requise
  - Structure claire mais verbeuse

- **Testabilité**: 🟡 Moyenne
  - Tests unitaires possibles
  - Mocking complexe
  - Couverture difficile à garantir

- **Réutilisabilité**: 🟡 Moyenne
  - Patterns réutilisables
  - Duplication possible
  - Abstraction limitée

- **Évolutivité**: 🟡 Moyenne
  - Ajout facile de nouveaux types d'erreurs
  - Refactoring complexe
  - Risque de code spaghetti

#### 🔍 Conclusion
Le try/catch reste un outil fondamental en TypeScript, mais son utilisation efficace nécessite une approche structurée et des pratiques modernes. L'adoption de patterns comme la conversion d'erreurs typée et la gestion contextuelle permet de mitiger ses limitations intrinsèques. Pour les applications complexes, il est souvent préférable de le combiner avec d'autres approches comme Either ou Result.


### 2. Result/Option Pattern

Le Result/Option Pattern est une approche robuste et type-safe inspirée des langages fonctionnels comme Rust et Scala. Il offre une gestion d'erreurs explicite et prévisible, particulièrement adaptée aux applications critiques nécessitant une forte fiabilité.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
// Types de base pour Result
type Success<T> = { success: true; value: T };
type Failure<E> = { success: false; error: E };
type Result<T, E> = Success<T> | Failure<E>;

// Types d'erreurs métier
interface ValidationError {
  code: string;
  field: string;
  message: string;
}

// Fonction utilitaire de création
const Result = {
  success<T, E>(value: T): Result<T, E> {
    return { success: true, value };
  },
  failure<T, E>(error: E): Result<T, E> {
    return { success: false, error };
  }
};

// Exemple d'utilisation simple
function divide(a: number, b: number): Result<number, string> {
  if (b === 0) {
    return Result.failure("Division par zéro impossible");
  }
  return Result.success(a / b);
}
```

#### 🔄 Implémentation avancée avec utilitaires complets

```typescript
// Classe Result complète avec utilitaires
class ResultClass<T, E> {
  private constructor(
    private readonly value: T | null,
    private readonly error: E | null,
    private readonly isSuccess: boolean
  ) {}

  static success<T, E>(value: T): ResultClass<T, E> {
    return new ResultClass<T, E>(value, null, true);
  }

  static failure<T, E>(error: E): ResultClass<T, E> {
    return new ResultClass<T, E>(null, error, false);
  }

  // Transformation du succès
  map<U>(fn: (value: T) => U): ResultClass<U, E> {
    return this.isSuccess && this.value !== null
      ? ResultClass.success(fn(this.value))
      : ResultClass.failure(this.error as E);
  }

  // Transformation de l'erreur
  mapError<F>(fn: (error: E) => F): ResultClass<T, F> {
    return this.isSuccess
      ? ResultClass.success(this.value as T)
      : ResultClass.failure(fn(this.error as E));
  }

  // Chaînage de résultats
  flatMap<U>(fn: (value: T) => ResultClass<U, E>): ResultClass<U, E> {
    return this.isSuccess && this.value !== null
      ? fn(this.value)
      : ResultClass.failure(this.error as E);
  }

  // Récupération sécurisée des valeurs
  getOrElse(defaultValue: T): T {
    return this.isSuccess && this.value !== null ? this.value : defaultValue;
  }

  // Pattern matching
  match<U>(pattern: { success: (value: T) => U; failure: (error: E) => U }): U {
    return this.isSuccess && this.value !== null
      ? pattern.success(this.value)
      : pattern.failure(this.error as E);
  }
}

// Exemple d'utilisation avancée
interface UserData {
  email: string;
  password: string;
}

class UserService {
  validateUser(data: UserData): ResultClass<UserData, ValidationError[]> {
    const errors: ValidationError[] = [];

    if (!data.email.includes("@")) {
      errors.push({
        code: "INVALID_EMAIL",
        field: "email",
        message: "Format d'email invalide"
      });
    }

    if (data.password.length < 8) {
      errors.push({
        code: "INVALID_PASSWORD",
        field: "password",
        message: "Le mot de passe doit contenir au moins 8 caractères"
      });
    }

    return errors.length > 0
      ? ResultClass.failure(errors)
      : ResultClass.success(data);
  }

  async createUser(data: UserData): Promise<ResultClass<User, ValidationError[] | ApiError>> {
    return this.validateUser(data)
      .flatMap(async (validData) => {
        try {
          const response = await fetch("/api/users", {
            method: "POST",
            body: JSON.stringify(validData)
          });

          if (!response.ok) {
            return ResultClass.failure([{
              code: "API_ERROR",
              field: "request",
              message: `Erreur API: ${response.status}`
            }]);
          }

          const user = await response.json();
          return ResultClass.success(user);
        } catch (error) {
          return ResultClass.failure([{
            code: "NETWORK_ERROR",
            field: "request",
            message: "Erreur réseau"
          }]);
        }
      });
  }
}
```

#### 🎯 Cas d'utilisation idéaux
- Applications critiques avec besoin de fiabilité élevée
- Validation de données complexe avec feedback détaillé
- APIs publiques nécessitant une gestion d'erreurs prévisible
- Opérations en chaîne avec transformations de données
- Services métier avec logique de validation sophistiquée

#### ✅ Avantages détaillés
1. **Sécurité du typage** (🟢 Excellente)
   - Typage fort des succès et erreurs
   - Discrimination de type automatique
   - Détection des erreurs à la compilation
   - Impossible d'oublier de gérer un cas

2. **Maintenabilité** (🟢 Bonne)
   - Structure claire et prévisible
   - Séparation des cas de succès et d'échec
   - Facilité d'extension et d'évolution
   - Documentation implicite du comportement

3. **Testabilité** (🟢 Facile)
   - Tests unitaires simples à écrire
   - Cas d'erreurs facilement simulables
   - Comportement déterministe
   - Mocking simplifié

#### ❌ Inconvénients détaillés
1. **Verbosité** (🟡 Moyenne)
   - Plus de code initial nécessaire
   - Définitions de types additionnelles
   - Wrappers pour les opérations standards
   - Utilitaires à maintenir

2. **Courbe d'apprentissage** (🟡 Moyenne)
   - Concepts fonctionnels à maîtriser
   - Patterns de transformation à comprendre
   - Changement de paradigme nécessaire
   - Documentation à maintenir

3. **Complexité d'implémentation** (🟡 Moyenne)
   - Setup initial conséquent
   - Intégration avec code existant
   - Gestion des cas complexes
   - Surcharge cognitive initiale

#### 🛠️ Bonnes pratiques
1. **Types génériques réutilisables**
```typescript
// Types d'erreurs standards
type ApiError = {
  code: string;
  message: string;
  details?: unknown;
};

// Alias de types communs
type ValidationResult<T> = Result<T, ValidationError[]>;
type ApiResult<T> = Result<T, ApiError>;

// Utilitaires de conversion
function fromPromise<T>(promise: Promise<T>): Promise<Result<T, Error>> {
  return promise
    .then((value) => Result.success<T, Error>(value))
    .catch((error) => Result.failure<T, Error>(error));
}
```

2. **Combinateurs de résultats**
```typescript
// Combinaison de plusieurs résultats
function combine<T, E>(results: Result<T, E>[]): Result<T[], E> {
  const values: T[] = [];
  for (const result of results) {
    if (!result.success) {
      return result; // Retourne la première erreur
    }
    values.push(result.value);
  }
  return { success: true, value: values };
}

// Parallélisation de résultats asynchrones
async function parallel<T, E>(
  results: Promise<Result<T, E>>[]
): Promise<Result<T[], E>> {
  try {
    const resolved = await Promise.all(results);
    return combine(resolved);
  } catch (error) {
    return Result.failure(error as E);
  }
}
```

3. **Intégration avec API existante**
```typescript
// Wrapper pour les fonctions pouvant throw
function tryCatch<T, E>(fn: () => T): Result<T, E> {
  try {
    return Result.success(fn());
  } catch (error) {
    return Result.failure(error as E);
  }
}

// Conversion de callbacks en Result
function fromCallback<T, E>(
  fn: (callback: (error: E | null, result?: T) => void) => void
): Promise<Result<T, E>> {
  return new Promise((resolve) => {
    fn((error, result) => {
      if (error) {
        resolve(Result.failure(error));
      } else {
        resolve(Result.success(result as T));
      }
    });
  });
}
```

#### 📊 Métriques de qualité détaillées
- **Lisibilité**: 🟢 Bonne
  - Code auto-documenté
  - Intentions claires
  - Structure cohérente
  - Patterns reconnaissables

- **Sécurité du typage**: 🟢 Excellente
  - Typage complet
  - Inférence de type
  - Exhaustivité vérifiée
  - Erreurs à la compilation

- **Verbosité**: 🟡 Moyenne
  - Setup initial conséquent
  - Utilitaires nécessaires
  - Boilerplate modéré
  - Réutilisation possible

- **Performance**: 🟢 Excellente
  - Overhead minimal
  - Optimisation possible
  - Pas d'allocation excessive
  - GC-friendly

- **Maintenabilité**: 🟢 Bonne
  - Structure claire
  - Extensions faciles
  - Refactoring sûr
  - Tests robustes

- **Testabilité**: 🟢 Facile
  - Tests unitaires simples
  - Comportement prévisible
  - Mocking facile
  - Couverture complète

- **Complexité d'implémentation**: 🔴 Moyenne
  - Setup initial
  - Concepts à maîtriser
  - Documentation nécessaire
  - Courbe d'apprentissage

#### ��� Conclusion
Le Result/Option Pattern offre un excellent compromis entre sécurité du typage et maintenabilité, particulièrement adapté aux applications critiques nécessitant une gestion d'erreurs robuste. Bien que nécessitant un investissement initial en termes de setup et d'apprentissage, il apporte une valeur significative en termes de fiabilité et de maintenabilité du code. Son adoption est particulièrement recommandée pour les projets nécessitant une gestion d'erreurs prévisible et type-safe.


### 3. Either Pattern

Le Either Pattern est une approche fonctionnelle sophistiquée qui représente une valeur pouvant être de deux types différents : Left (généralement pour les erreurs) ou Right (pour les succès). Cette approche, issue de la programmation fonctionnelle, offre une gestion d'erreurs élégante et type-safe avec une grande composabilité.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
// Types de base pour Either
type Left<L> = { readonly _tag: "Left"; readonly left: L };
type Right<R> = { readonly _tag: "Right"; readonly right: R };
type Either<L, R> = Left<L> | Right<R>;

// Constructeurs
const Either = {
  left<L, R>(value: L): Either<L, R> {
    return { _tag: "Left", left: value };
  },
  right<L, R>(value: R): Either<L, R> {
    return { _tag: "Right", right: value };
  },
  isLeft<L, R>(either: Either<L, R>): either is Left<L> {
    return either._tag === "Left";
  },
  isRight<L, R>(either: Either<L, R>): either is Right<R> {
    return either._tag === "Right";
  }
};

// Exemple d'utilisation simple
function divide(a: number, b: number): Either<string, number> {
  return b === 0
    ? Either.left("Division par zéro impossible")
    : Either.right(a / b);
}
```

#### 🔄 Implémentation avancée avec Monade

```typescript
class EitherClass<L, R> {
  private constructor(
    private readonly value: L | R,
    private readonly _tag: "Left" | "Right"
  ) {}

  static left<L, R>(value: L): EitherClass<L, R> {
    return new EitherClass<L, R>(value, "Left");
  }

  static right<L, R>(value: R): EitherClass<L, R> {
    return new EitherClass<L, R>(value, "Right");
  }

  // Transformation du Right
  map<T>(fn: (r: R) => T): EitherClass<L, T> {
    return this.isRight()
      ? EitherClass.right(fn(this.value as R))
      : EitherClass.left(this.value as L);
  }

  // Transformation du Left
  mapLeft<T>(fn: (l: L) => T): EitherClass<T, R> {
    return this.isLeft()
      ? EitherClass.left(fn(this.value as L))
      : EitherClass.right(this.value as R);
  }

  // Chaînage (bind)
  flatMap<T>(fn: (r: R) => EitherClass<L, T>): EitherClass<L, T> {
    return this.isRight()
      ? fn(this.value as R)
      : EitherClass.left(this.value as L);
  }

  // Pattern matching
  fold<T>(leftFn: (l: L) => T, rightFn: (r: R) => T): T {
    return this.isLeft()
      ? leftFn(this.value as L)
      : rightFn(this.value as R);
  }

  // Utilitaires
  isLeft(): boolean {
    return this._tag === "Left";
  }

  isRight(): boolean {
    return this._tag === "Right";
  }

  // Récupération sécurisée des valeurs
  getOrElse(defaultValue: R): R {
    return this.isRight() ? (this.value as R) : defaultValue;
  }

  // Conversion en string pour le debug
  toString(): string {
    return this.isLeft()
      ? `Left(${String(this.value)})`
      : `Right(${String(this.value)})`;
  }
}

// Exemple d'utilisation avancée
interface ValidationError {
  field: string;
  message: string;
}

class UserValidator {
  private validateEmail(email: string): EitherClass<ValidationError, string> {
    return email.includes("@")
      ? EitherClass.right(email)
      : EitherClass.left({
          field: "email",
          message: "Format d'email invalide"
        });
  }

  private validatePassword(password: string): EitherClass<ValidationError, string> {
    return password.length >= 8
      ? EitherClass.right(password)
      : EitherClass.left({
          field: "password",
          message: "Le mot de passe doit contenir au moins 8 caractères"
        });
  }

  validateUser(email: string, password: string): EitherClass<ValidationError, { email: string; password: string }> {
    return this.validateEmail(email).flatMap(validEmail =>
      this.validatePassword(password).map(validPassword => ({
        email: validEmail,
        password: validPassword
      }))
    ));
  }
}

// Utilisation avec gestion d'erreurs asynchrone
class UserService {
  async createUser(
    email: string,
    password: string
  ): Promise<EitherClass<ValidationError | Error, User>> {
    try {
      const validationResult = new UserValidator().validateUser(email, password);
      
      if (validationResult.isLeft()) {
        return validationResult as EitherClass<ValidationError, User>;
      }

      const response = await fetch("/api/users", {
        method: "POST",
        body: JSON.stringify(validationResult.getOrElse({ email: "", password: "" }))
      });

      if (!response.ok) {
        return EitherClass.left(new Error(`HTTP error! status: ${response.status}`));
      }

      const user = await response.json();
      return EitherClass.right(user);
    } catch (error) {
      return EitherClass.left(error instanceof Error ? error : new Error(String(error)));
    }
  }
}
```

#### 🎯 Cas d'utilisation idéaux
- Applications avec traitement fonctionnel des données
- Validation complexe avec transformations en chaîne
- APIs avec gestion d'erreurs sophistiquée
- Opérations composables avec effets de bord contrôlés
- Systèmes avec besoin de traçabilité des erreurs

#### ✅ Avantages d��taillés
1. **Sécurité du typage** (🟢 Excellente)
   - Discrimination de type complète
   - Gestion exhaustive des cas
   - Inférence de type puissante
   - Composition type-safe

2. **Composabilité** (🟢 Excellente)
   - Chaînage naturel des opérations
   - Transformations type-safe
   - Combinaison d'opérations
   - Réutilisation des patterns

3. **Maintenabilité** (🟢 Excellente)
   - Structure prévisible
   - Code déclaratif
   - Séparation des préoccupations
   - Facilité de refactoring

#### ❌ Inconvénients détaillés
1. **Verbosité** (🔴 Élevée)
   - Boilerplate initial important
   - Définitions de types complexes
   - Setup des utilitaires
   - Documentation nécessaire

2. **Complexité conceptuelle** (🔴 Complexe)
   - Concepts fonctionnels avancés
   - Courbe d'apprentissage raide
   - Paradigme différent
   - Abstractions sophistiquées

3. **Adoption par l'équipe** (🔴 Difficile)
   - Formation nécessaire
   - Résistance possible
   - Documentation importante
   - Temps d'adaptation

#### 🛠️ Bonnes pratiques
1. **Utilitaires de transformation**
```typescript
// Utilitaires pour la composition
const EitherUtils = {
  // Séquence d'opérations
  sequence<L, R>(eithers: Array<Either<L, R>>): Either<L, R[]> {
    const results: R[] = [];
    for (const either of eithers) {
      if (Either.isLeft(either)) {
        return either;
      }
      results.push(either.right);
    }
    return Either.right(results);
  },

  // Transformation de Promise en Either
  fromPromise<L, R>(promise: Promise<R>): Promise<Either<L, R>> {
    return promise
      .then((value) => Either.right<L, R>(value))
      .catch((error) => Either.left<L, R>(error));
  },

  // Combinaison de deux Either
  combine<L, A, B>(
    eitherA: Either<L, A>,
    eitherB: Either<L, B>
  ): Either<L, [A, B]> {
    if (Either.isLeft(eitherA)) return eitherA;
    if (Either.isLeft(eitherB)) return eitherB;
    return Either.right([eitherA.right, eitherB.right]);
  }
};
```

2. **Pattern Matching type-safe**
```typescript
// Type helper pour le pattern matching
type Pattern<L, R, T> = {
  Left: (left: L) => T;
  Right: (right: R) => T;
};

// Fonction de pattern matching
function match<L, R, T>(
  either: Either<L, R>,
  pattern: Pattern<L, R, T>
): T {
  return Either.isLeft(either)
    ? pattern.Left(either.left)
    : pattern.Right(either.right);
}

// Utilisation
const result = match(divide(10, 2), {
  Left: (error) => `Erreur: ${error}`,
  Right: (value) => `Résultat: ${value}`
});
```

3. **Gestion des effets de bord**
```typescript
// Wrapper pour les effets de bord
function tryCatch<L, R>(f: () => R): Either<L, R> {
  try {
    return Either.right(f());
  } catch (error) {
    return Either.left(error as L);
  }
}

// Gestion des effets asynchrones
async function tryCatchAsync<L, R>(
  f: () => Promise<R>
): Promise<Either<L, R>> {
  try {
    const result = await f();
    return Either.right(result);
  } catch (error) {
    return Either.left(error as L);
  }
}
```

#### 📊 Métriques de qualité détaillées
- **Lisibilité**: 🟢 Bonne
  - Code déclaratif
  - Intentions claires
  - Flux de données visible
  - Structure cohérente

- **Sécurité du typage**: 🟢 Excellente
  - Typage discriminé
  - Exhaustivité vérifiée
  - Composition type-safe
  - Inférence puissante

- **Verbosité**: 🔴 Élevée
  - Setup conséquent
  - Boilerplate nécessaire
  - Types complexes
  - Utilitaires nombreux

- **Performance**: 🟢 Excellente
  - Optimisations possibles
  - Allocation contrôlée
  - GC-friendly
  - Pas de surcoût majeur

- **Maintenabilité**: 🟢 Excellente
  - Code prévisible
  - Refactoring sûr
  - Tests robustes
  - Documentation claire

- **Testabilité**: 🟢 Facile
  - Tests unitaires simples
  - Comportement prévisible
  - Mocking facile
  - Couverture complète

- **Complexité d'implémentation**: 🔴 Simple
  - Concept basique
  - Setup minimal
  - Pas d'abstraction
  - Documentation simple

#### 🔍 Conclusion
Le Either Pattern représente l'approche la plus sophistiquée et robuste pour la gestion d'erreurs en TypeScript. Bien qu'il nécessite un investissement initial important en termes d'apprentissage et de setup, il offre des garanties uniques en termes de type-safety et de composabilité. Son adoption est particulièrement recommandée pour les projets complexes nécessitant une gestion d'erreurs rigoureuse et une maintenance à long terme. La principale difficulté réside dans la formation de l'équipe et l'acceptation du paradigme fonctionnel, mais les bénéfices en termes de qualité de code et de maintenabilité justifient largement cet investissement.


### 4. Nullable Values

L'approche Nullable Values utilise les valeurs `null` ou `undefined` natives de TypeScript pour signaler l'absence de valeur ou une erreur. Bien que simple, cette approche nécessite une attention particulière avec l'option `strictNullChecks` de TypeScript pour garantir la sécurité des types.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
// Types de base pour les valeurs nullables
type Nullable<T> = T | null;
type Optional<T> = T | undefined;
type Maybe<T> = T | null | undefined;

// Exemple simple de fonction retournant une valeur nullable
function findUserById(id: string): Nullable<User> {
  const user = database.get(id);
  return user || null;
}

// Utilisation avec vérification de null
const user = findUserById("123");
if (user !== null) {
  console.log(user.name); // TypeScript sait que user est non-null ici
} else {
  console.log("Utilisateur non trouvé");
}
```

#### 🔄 Implémentation avancée avec utilitaires

```typescript
// Utilitaires pour les valeurs nullables
class NullableUtils {
  // Transformation sécurisée
  static map<T, U>(value: Nullable<T>, fn: (value: T) => U): Nullable<U> {
    return value === null ? null : fn(value);
  }

  // Chaînage de transformations
  static flatMap<T, U>(
    value: Nullable<T>,
    fn: (value: T) => Nullable<U>
  ): Nullable<U> {
    return value === null ? null : fn(value);
  }

  // Valeur par défaut
  static getOrElse<T>(value: Nullable<T>, defaultValue: T): T {
    return value === null ? defaultValue : value;
  }

  // Vérification de présence
  static isPresent<T>(value: Nullable<T>): value is T {
    return value !== null;
  }

  // Filtrage
  static filter<T>(
    value: Nullable<T>,
    predicate: (value: T) => boolean
  ): Nullable<T> {
    return value !== null && predicate(value) ? value : null;
  }
}

// Exemple d'utilisation avancée
interface UserRepository {
  findById(id: string): Nullable<User>;
  findByEmail(email: string): Nullable<User>;
}

class UserService {
  constructor(private repository: UserRepository) {}

  // Exemple de chaînage avec nullable
  findUserWithDetails(id: string): Nullable<UserDetails> {
    return NullableUtils.flatMap(
      this.repository.findById(id),
      user => this.enrichUserData(user)
    );
  }

  private enrichUserData(user: User): Nullable<UserDetails> {
    const preferences = this.loadUserPreferences(user.id);
    if (!preferences) return null;

    const lastLogin = this.getLastLoginDate(user.id);
    if (!lastLogin) return null;

    return {
      ...user,
      preferences,
      lastLogin
    };
  }

  // Exemple avec multiple nullable
  async updateUserEmail(
    userId: string,
    newEmail: string
  ): Promise<Nullable<User>> {
    const user = this.repository.findById(userId);
    if (!user) return null;

    const existingUserWithEmail = this.repository.findByEmail(newEmail);
    if (existingUserWithEmail) return null;

    try {
      user.email = newEmail;
      await this.repository.save(user);
      return user;
    } catch {
      return null;
    }
  }
}
```

#### 🎯 Cas d'utilisation idéaux
- Petits projets avec logique simple
- Prototypes et POCs
- Intégration avec APIs retournant null
- Cas où la performance est critique
- Validation simple de données

#### ✅ Avantages détaillés
1. **Simplicité** (🟢 Excellente)
   - Concept natif du langage
   - Pas de setup nécessaire
   - Facile à comprendre
   - Documentation abondante

2. **Performance** (🟢 Excellente)
   - Pas d'overhead mémoire
   - Optimisations du moteur JS
   - Pas d'allocations supplémentaires
   - GC-friendly

3. **Support natif** (🟢 Bon)
   - Intégré à TypeScript
   - Opérateurs dédiés (?., ??, !)
   - Inférence de type automatique
   - Compatibilité totale

#### ❌ Inconvénients détaillés
1. **Sécurité du typage** (🟡 Moyenne)
   - Risques de null pointer
   - Vérifications constantes nécessaires
   - Pas de contexte d'erreur
   - Confusion null/undefined

2. **Maintenabilité** (🔴 Faible)
   - Code défensif nécessaire
   - Tests complexes
   - Debug difficile
   - Évolution limitée

3. **Évolutivité** (🔴 Faible)
   - Difficile d'ajouter du contexte
   - Pas de distinction des cas d'erreur
   - Refactoring risqué
   - Extension limitée

#### 🛠️ Bonnes pratiques
1. **Configuration TypeScript stricte**
```typescript
// tsconfig.json
{
  "compilerOptions": {
    "strictNullChecks": true,
    "strictFunctionTypes": true,
    "noImplicitAny": true,
    "noImplicitThis": true,
    "useUnknownInCatchVariables": true
  }
}

// Exemple d'utilisation sécurisée
function processUser(user: Nullable<User>): string {
  // TypeScript force la vérification
  if (user === null) {
    return "Utilisateur non disponible";
  }
  // TypeScript sait que user est non-null ici
  return user.name;
}
```

2. **Utilitaires de chaînage**
```typescript
// Utilitaires pour le chaînage sécurisé
class Optional<T> {
  private constructor(private value: T | null) {}

  static of<T>(value: T | null): Optional<T> {
    return new Optional(value);
  }

  map<U>(fn: (value: T) => U): Optional<U> {
    return this.value === null
      ? Optional.of(null)
      : Optional.of(fn(this.value));
  }

  flatMap<U>(fn: (value: T) => Optional<U>): Optional<U> {
    return this.value === null
      ? Optional.of(null)
      : fn(this.value);
  }

  getOrElse(defaultValue: T): T {
    return this.value === null ? defaultValue : this.value;
  }
}

// Utilisation
const userOptional = Optional.of(findUserById("123"))
  .map(user => user.email)
  .map(email => email.toLowerCase());
```

3. **Gestion des cas nullables multiples**
```typescript
// Helper pour combiner des nullables
function combine<T1, T2, R>(
  value1: Nullable<T1>,
  value2: Nullable<T2>,
  fn: (v1: T1, v2: T2) => R
): Nullable<R> {
  if (value1 === null || value2 === null) {
    return null;
  }
  return fn(value1, value2);
}

// Exemple d'utilisation
const result = combine(
  findUserById("123"),
  findUserPreferences("123"),
  (user, prefs) => ({
    name: user.name,
    theme: prefs.theme
  })
);
```

#### 📊 Métriques de qualité détaillées
- **Lisibilité**: 🟢 Bonne
  - Syntaxe simple
  - Concepts familiers
  - Code concis
  - Intention claire

- **Sécurité du typage**: 🟡 Moyenne
  - Dépend de strictNullChecks
  - Risques de runtime
  - Vérifications manuelles
  - Pas de contexte d'erreur

- **Verbosité**: 🟢 Faible
  - Syntaxe concise
  - Peu de boilerplate
  - Opérateurs natifs
  - Setup minimal

- **Performance**: 🟢 Excellente
  - Pas d'overhead
  - Optimisations V8
  - Allocation minimale
  - GC efficace

- **Maintenabilité**: 🔴 Faible
  - Code défensif
  - Tests complexes
  - Debug difficile
  - Évolution limitée

- **Testabilité**: 🟡 Moyenne
  - Tests simples à écrire
  - Couverture difficile
  - Cas limites nombreux
  - Mocking simple

- **Complexité d'implémentation**: 🟢 Simple
  - Concept basique
  - Setup minimal
  - Pas d'abstraction
  - Documentation simple

#### 🔍 Conclusion
L'approche Nullable Values offre une solution simple et performante pour les cas basiques de gestion d'erreurs. Son principal avantage réside dans sa simplicité et son support natif par TypeScript. Cependant, elle montre rapidement ses limites dans des applications complexes, notamment en termes de maintenabilité et d'évolutivité. Elle est particulièrement adaptée aux petits projets et aux prototypes, mais devrait être évitée pour des applications critiques ou nécessitant une gestion d'erreurs sophistiquée.


### 5. Callbacks (style Node.js)

Le style callback de Node.js est une approche traditionnelle où le premier paramètre du callback est réservé pour les erreurs (error-first callbacks). Bien que moins utilisée avec les Promises modernes, cette approche reste importante pour la maintenance de code legacy et l'intégration avec des bibliothèques anciennes.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
// Types de base pour les callbacks
type ErrorCallback = (error: Error) => void;
type SuccessCallback<T> = (result: T) => void;
type NodeCallback<T> = (error: Error | null, result?: T) => void;

// Exemple simple de fonction avec callback
function readFileCallback(
  path: string,
  callback: NodeCallback<string>
): void {
  fs.readFile(path, "utf8", (error, data) => {
    if (error) {
      callback(error);
      return;
    }
    callback(null, data);
  });
}

// Utilisation basique
readFileCallback("config.json", (error, data) => {
  if (error) {
    console.error("Erreur de lecture:", error);
    return;
  }
  console.log("Données:", data);
});
```

#### 🔄 Implémentation avancée avec types personnalisés

```typescript
// Types avancés pour la gestion d'erreurs
interface BaseError {
  code: string;
  message: string;
  timestamp: Date;
}

interface ValidationError extends BaseError {
  field: string;
  value: unknown;
}

interface NetworkError extends BaseError {
  status: number;
  retryable: boolean;
}

// Types pour les callbacks typés
type TypedCallback<T, E extends BaseError = Error> = (
  error: E | null,
  result?: T
) => void;

// Classe utilitaire pour les opérations asynchrones
class AsyncOperation<T, E extends BaseError = Error> {
  constructor(
    private readonly operation: (
      callback: TypedCallback<T, E>
    ) => void
  ) {}

  execute(callback: TypedCallback<T, E>): void {
    this.operation(callback);
  }

  // Conversion en Promise
  toPromise(): Promise<T> {
    return new Promise((resolve, reject) => {
      this.operation((error, result) => {
        if (error) {
          reject(error);
          return;
        }
        resolve(result!);
      });
    });
  }

  // Chaînage d'opérations
  map<U>(fn: (value: T) => U): AsyncOperation<U, E> {
    return new AsyncOperation((callback) => {
      this.operation((error, result) => {
        if (error) {
          callback(error);
          return;
        }
        try {
          const mapped = fn(result!);
          callback(null, mapped);
        } catch (err) {
          callback(err as E);
        }
      });
    });
  }

  // Gestion des erreurs
  catch(handler: (error: E) => T): AsyncOperation<T, E> {
    return new AsyncOperation((callback) => {
      this.operation((error, result) => {
        if (error) {
          try {
            const recovered = handler(error);
            callback(null, recovered);
          } catch (err) {
            callback(err as E);
          }
          return;
        }
        callback(null, result);
      });
    });
  }
}

// Exemple d'utilisation avancée
class UserService {
  private validateUser(
    data: unknown,
    callback: TypedCallback<User, ValidationError>
  ): void {
    const errors: ValidationError[] = [];

    if (!data || typeof data !== "object") {
      callback({
        code: "INVALID_INPUT",
        message: "Données invalides",
        timestamp: new Date(),
        field: "data",
        value: data
      });
      return;
    }

    // Validation complexe...
    callback(null, data as User);
  }

  private saveUser(
    user: User,
    callback: TypedCallback<User, NetworkError>
  ): void {
    fetch("/api/users", {
      method: "POST",
      body: JSON.stringify(user)
    })
      .then(response => {
        if (!response.ok) {
          callback({
            code: "API_ERROR",
            message: "Erreur lors de la sauvegarde",
            timestamp: new Date(),
            status: response.status,
            retryable: response.status >= 500
          });
          return;
        }
        return response.json();
      })
      .then(savedUser => callback(null, savedUser))
      .catch(error => {
        callback({
          code: "NETWORK_ERROR",
          message: error.message,
          timestamp: new Date(),
          status: 0,
          retryable: true
        });
      });
  }

  // Utilisation combinée
  createUser(
    data: unknown,
    callback: TypedCallback<User, ValidationError | NetworkError>
  ): void {
    this.validateUser(data, (validationError, validUser) => {
      if (validationError) {
        callback(validationError);
        return;
      }

      this.saveUser(validUser!, (networkError, savedUser) => {
        if (networkError) {
          callback(networkError);
          return;
        }
        callback(null, savedUser);
      });
    });
  }
}
```

#### 🎯 Cas d'utilisation idéaux
- Maintenance de code Node.js legacy
- Intégration avec des bibliothèques basées sur les callbacks
- Migration progressive vers les Promises
- APIs avec opérations asynchrones simples
- Systèmes événementiels

#### ✅ Avantages détaillés
1. **Convention établie** (🟢 Bonne)
   - Pattern reconnu dans Node.js
   - Documentation abondante
   - Communauté expérimentée
   - Intégration facile

2. **Séparation des cas** (🟢 Bonne)
   - Gestion explicite des erreurs
   - Distinction claire succès/échec
   - Logging facilité
   - Débogage simplifié

3. **Flexibilité** (🟡 Moyenne)
   - Conversion vers Promises possible
   - Adaptation aux besoins spécifiques
   - Extensibilité
   - Personnalisation des types

#### ❌ Inconvénients détaillés
1. **Callback Hell** (🔴 Problématique)
   - Imbrication excessive
   - Code difficile à suivre
   - Maintenance complexe
   - Debug laborieux

2. **Verbosité** (🔴 Élevée)
   - Beaucoup de boilerplate
   - Répétition des patterns
   - Gestion d'erreurs verbeuse
   - Types complexes

3. **Gestion d'état** (🔴 Difficile)
   - État distribué
   - Synchronisation complexe
   - Fuites mémoire possibles
   - Race conditions

#### 🛠️ Bonnes pratiques
1. **Typage strict des callbacks**
```typescript
// Types génériques pour les callbacks
type AsyncCallback<T, E = Error> = (error: E | null, result?: T) => void;
type ErrorHandler<E = Error> = (error: E) => void;
type SuccessHandler<T> = (result: T) => void;

// Utilisation avec types spécifiques
interface DatabaseError extends Error {
  code: string;
  sqlState?: string;
}

function query<T>(
  sql: string,
  callback: AsyncCallback<T, DatabaseError>
): void {
  // Implémentation...
}
```

2. **Utilitaires de composition**
```typescript
// Composition de callbacks
class CallbackChain<T, E = Error> {
  constructor(
    private readonly operations: Array<
      (callback: AsyncCallback<T, E>) => void
    > = []
  ) {}

  add<U>(
    operation: (input: T, callback: AsyncCallback<U, E>) => void
  ): CallbackChain<U, E> {
    return new CallbackChain([
      ...this.operations,
      (callback) => {
        if (this.operations.length === 0) {
          operation(undefined as T, callback);
          return;
        }

        this.operations[this.operations.length - 1](
          (error, result) => {
            if (error) {
              callback(error);
              return;
            }
            operation(result!, callback);
          }
        );
      }
    ]);
  }

  execute(callback: AsyncCallback<T, E>): void {
    if (this.operations.length === 0) {
      callback(null);
      return;
    }

    this.operations[this.operations.length - 1](callback);
  }
}
```

3. **Gestion des timeouts**
```typescript
// Wrapper avec timeout
function withTimeout<T>(
  operation: (callback: AsyncCallback<T>) => void,
  timeoutMs: number
): (callback: AsyncCallback<T>) => void {
  return (callback) => {
    let completed = false;
    const timer = setTimeout(() => {
      if (!completed) {
        completed = true;
        callback(new Error(`Operation timed out after ${timeoutMs}ms`));
      }
    }, timeoutMs);

    operation((error, result) => {
      if (!completed) {
        completed = true;
        clearTimeout(timer);
        callback(error, result);
      }
    });
  };
}
```

#### 📊 Métriques de qualité détaillées
- **Lisibilité**: 🔴 Faible
  - Code imbriqué
  - Flux difficile à suivre
  - Logique dispersée
  - Intention masquée

- **Sécurité du typage**: 🟡 Moyenne
  - Types possibles
  - Vérifications manuelles
  - Inférence limitée
  - Erreurs potentielles

- **Verbosité**: 🔴 Élevée
  - Callbacks répétitifs
  - Gestion d'erreurs verbeuse
  - Boilerplate important
  - Types complexes

- **Performance**: 🟡 Moyenne
  - Overhead des callbacks
  - Pile d'appels profonde
  - Consommation mémoire
  - GC impact

- **Maintenabilité**: 🔴 Faible
  - Code fragile
  - Modifications risquées
  - Tests complexes
  - Documentation nécessaire

- **Testabilité**: 🔴 Difficile
  - Mocking complexe
  - Asynchronicité
  - Couverture difficile
  - Setup complexe

- **Complexité d'implémentation**: 🟡 Moyenne
  - Pattern simple
  - Gestion d'erreurs complexe
  - Types nécessaires
  - Composition difficile

#### 🔍 Conclusion
Le style callback de Node.js, bien qu'historiquement important et encore présent dans de nombreuses bibliothèques, présente des limitations significatives en termes de maintenabilité et de lisibilité. Son utilisation devrait être limitée à la maintenance de code legacy ou à l'intégration avec des bibliothèques anciennes. Pour les nouveaux développements, il est fortement recommandé d'utiliser des approches plus modernes comme les Promises ou async/await, qui offrent une meilleure expérience de développement et une maintenance plus aisée.


### 6. Décorateurs TypeScript

Les décorateurs TypeScript offrent une approche élégante et déclarative pour la gestion des erreurs, particulièrement adaptée aux applications orientées aspect (AOP) et aux frameworks modernes comme Angular ou NestJS. Cette approche permet une séparation claire des préoccupations entre la logique métier et la gestion des erreurs.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
// Types de base pour les décorateurs
type ErrorHandler = (error: Error, context: unknown) => void;
type MethodDecorator = (
  target: any,
  propertyKey: string,
  descriptor: PropertyDescriptor
) => PropertyDescriptor;

// Décorateur simple de gestion d'erreurs
function HandleError(handler?: ErrorHandler): MethodDecorator {
  return function(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
  ): PropertyDescriptor {
    const originalMethod = descriptor.value;

    descriptor.value = async function(...args: any[]) {
      try {
        return await originalMethod.apply(this, args);
      } catch (error) {
        if (handler) {
          handler(error as Error, {
            class: target.constructor.name,
            method: propertyKey,
            arguments: args
          });
        }
        throw error;
      }
    };

    return descriptor;
  };
}

// Exemple d'utilisation simple
class UserService {
  @HandleError((error, context) => {
    console.error(`Erreur dans ${context.method}:`, error);
  })
  async getUser(id: string): Promise<User> {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) {
      throw new Error(`User not found: ${id}`);
    }
    return response.json();
  }
}
```

#### 🔄 Implémentation avancée avec configuration

```typescript
// Types avancés pour la configuration des décorateurs
interface ErrorHandlerConfig {
  rethrow?: boolean;
  logLevel?: "error" | "warn" | "info";
  retry?: {
    attempts: number;
    delay: number;
  };
  transform?: (error: Error) => Error;
}

// Types d'erreurs personnalisés
class DomainError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly details?: Record<string, unknown>
  ) {
    super(message);
    this.name = "DomainError";
    Object.setPrototypeOf(this, DomainError.prototype);
  }
}

// Décorateur avancé avec configuration
function HandleError(config: ErrorHandlerConfig = {}): MethodDecorator {
  return function(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
  ): PropertyDescriptor {
    const originalMethod = descriptor.value;

    descriptor.value = async function(...args: any[]) {
      let attempts = 0;
      const maxAttempts = config.retry?.attempts ?? 1;

      while (attempts < maxAttempts) {
        try {
          const result = await originalMethod.apply(this, args);
          return result;
        } catch (error) {
          attempts++;
          const transformedError = config.transform
            ? config.transform(error as Error)
            : error;

          // Logging selon le niveau configuré
          const logMethod = console[config.logLevel ?? "error"];
          logMethod?.call(console, `[${target.constructor.name}.${propertyKey}]`, {
            error: transformedError,
            attempt: attempts,
            arguments: args
          });

          // Gestion des retries
          if (attempts < maxAttempts && config.retry) {
            await new Promise(resolve => 
              setTimeout(resolve, config.retry.delay)
            );
            continue;
          }

          // Propagation de l'erreur si configuré
          if (config.rethrow !== false) {
            throw transformedError;
          }
        }
      }
    };

    return descriptor;
  };
}

// Exemple d'utilisation avancée
class UserService {
  @HandleError({
    rethrow: true,
    logLevel: "error",
    retry: {
      attempts: 3,
      delay: 1000
    },
    transform: (error: Error) => {
      if (error instanceof TypeError) {
        return new DomainError(
          "Erreur réseau",
          "NETWORK_ERROR",
          { originalError: error.message }
        );
      }
      return error;
    }
  })
  async createUser(userData: UserInput): Promise<User> {
    const response = await fetch("/api/users", {
      method: "POST",
      body: JSON.stringify(userData)
    });

    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }

    return response.json();
  }

  @HandleError({
    logLevel: "warn",
    transform: (error: Error) => {
      return new DomainError(
        "Erreur de validation",
        "VALIDATION_ERROR",
        { originalError: error.message }
      );
    }
  })
  validateUser(user: unknown): User {
    // Logique de validation...
    return user as User;
  }
}

// Décorateur pour la validation des paramètres
function ValidateParams(schema: any): MethodDecorator {
  return function(
    target: any,
    propertyKey: string,
    descriptor: PropertyDescriptor
  ): PropertyDescriptor {
    const originalMethod = descriptor.value;

    descriptor.value = function(...args: any[]) {
      const validationResult = schema.validate(args[0]);
      if (validationResult.error) {
        throw new DomainError(
          "Validation des paramètres échouée",
          "INVALID_PARAMS",
          { details: validationResult.error }
        );
      }
      return originalMethod.apply(this, args);
    };

    return descriptor;
  };
}
```

#### 🎯 Cas d'utilisation idéaux
- Applications Angular ou NestJS
- Architecture orientée aspect (AOP)
- Gestion centralisée des erreurs
- Logging et monitoring transversal
- Validation des paramètres de méthodes

#### ✅ Avantages détaillés
1. **Séparation des préoccupations** (🟢 Excellente)
   - Logique d'erreur isolée
   - Code métier plus propre
   - Réutilisation facilitée
   - Configuration déclarative

2. **Maintenabilité** (🟢 Bonne)
   - Gestion centralisée
   - Configuration flexible
   - Code DRY
   - Documentation claire

3. **Extensibilité** (🟢 Excellente)
   - Facile à personnaliser
   - Composition possible
   - Paramétrage flexible
   - Évolution simple

#### ❌ Inconvénients détaillés
1. **Configuration nécessaire** (🔴 Complexe)
   - Setup TypeScript requis
   - Metadata reflection API
   - Compilation spécifique
   - Documentation importante

2. **Complexité cachée** (🔴 Élevée)
   - Logique d'erreur moins visible
   - Debug plus complexe
   - Stack traces modifiées
   - Effets de bord possibles

3. **Support expérimental** (🟡 Moyen)
   - Évolution des standards
   - Compatibilité à surveiller
   - Breaking changes possibles
   - Documentation limitée

#### 🛠️ Bonnes pratiques
1. **Configuration TypeScript**
```typescript
// tsconfig.json
{
  "compilerOptions": {
    "experimentalDecorators": true,
    "emitDecoratorMetadata": true,
    "target": "ES2022",
    "module": "ESNext"
  }
}

// Décorateur avec metadata
import "reflect-metadata";

function ValidateType(type: any): MethodDecorator {
  return function(target, propertyKey, descriptor) {
    const paramTypes = Reflect.getMetadata(
      "design:paramtypes",
      target,
      propertyKey
    );
    // Validation du type...
  };
}
```

2. **Composition de décorateurs**
```typescript
// Décorateurs composables
function Retry(config: RetryConfig): MethodDecorator {
  return function(target, propertyKey, descriptor) {
    // Logique de retry...
  };
}

function Log(level: LogLevel): MethodDecorator {
  return function(target, propertyKey, descriptor) {
    // Logique de logging...
  };
}

// Utilisation composée
class UserService {
  @HandleError()
  @Retry({ attempts: 3, delay: 1000 })
  @Log("error")
  async createUser(userData: UserInput): Promise<User> {
    // Implémentation...
  }
}
```

3. **Gestion du contexte**
```typescript
// Décorateur avec contexte
function WithContext(context: string): MethodDecorator {
  return function(target, propertyKey, descriptor) {
    const originalMethod = descriptor.value;
    descriptor.value = async function(...args: any[]) {
      const contextData = {
        timestamp: new Date(),
        context,
        method: propertyKey,
        args
      };
      
      try {
        const result = await originalMethod.apply(this, args);
        return result;
      } catch (error) {
        error.context = contextData;
        throw error;
      }
    };
    return descriptor;
  };
}
```

#### 📊 Métriques de qualité détaillées
- **Lisibilité**: 🟢 Excellente
  - Syntaxe déclarative
  - Intentions claires
  - Configuration lisible
  - Code métier propre

- **Sécurité du typage**: 🟢 Bonne
  - Support TypeScript
  - Metadata reflection
  - Validation possible
  - Types personnalisés

- **Verbosité**: 🟡 Moyenne
  - Configuration nécessaire
  - Décorateurs multiples
  - Setup initial
  - Documentation requise

- **Performance**: 🟡 Moyenne
  - Overhead des décorateurs
  - Reflection API
  - Proxies
  - Stack traces modifiées

- **Maintenabilité**: 🟢 Bonne
  - Centralisation
  - Configuration flexible
  - Réutilisation
  - Documentation claire

- **Testabilité**: 🟢 Facile
  - Isolation possible
  - Mocking simple
  - Configuration testable
  - Couverture claire

- **Complexité d'implémentation**: 🔴 Complexe
  - Setup élaboré
  - Concepts avancés
  - Configuration TypeScript
  - Metadata handling

#### 🔍 Conclusion
Les décorateurs TypeScript offrent une approche élégante et puissante pour la gestion des erreurs, particulièrement adaptée aux applications modernes et aux architectures orientées aspect. Bien que nécessitant un setup initial conséquent et une bonne compréhension des concepts avancés, ils permettent une séparation claire des préoccupations et une maintenance facilitée. Leur utilisation est recommandée pour les projets de taille moyenne à grande, particulièrement dans le contexte de frameworks comme Angular ou NestJS.


### 7. DI Error Handler

L'approche DI (Dependency Injection) Error Handler utilise l'injection de dépendances pour centraliser et standardiser la gestion des erreurs à travers l'application. Cette approche est particulièrement adaptée aux applications enterprise utilisant des frameworks modernes comme Angular ou NestJS.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
// Interface de base pour le gestionnaire d'erreurs
interface ErrorHandler {
  handleError(error: Error, context?: unknown): void;
  handleErrorWithContext<T extends object>(error: Error, context: T): void;
}

// Implémentation basique du gestionnaire d'erreurs
@Injectable()
class GlobalErrorHandler implements ErrorHandler {
  constructor(
    private readonly logger: LoggerService,
    private readonly metrics: MetricsService
  ) {}

  handleError(error: Error, context?: unknown): void {
    this.logger.error("Une erreur est survenue", { error, context });
    this.metrics.incrementErrorCount(error.constructor.name);
  }

  handleErrorWithContext<T extends object>(error: Error, context: T): void {
    this.handleError(error, {
      ...context,
      timestamp: new Date(),
      errorType: error.constructor.name
    });
  }
}

// Exemple d'utilisation simple
@Injectable()
class UserService {
  constructor(private readonly errorHandler: ErrorHandler) {}

  async getUser(id: string): Promise<User> {
    try {
      const response = await fetch(`/api/users/${id}`);
      if (!response.ok) {
        throw new Error(`User not found: ${id}`);
      }
      return response.json();
    } catch (error) {
      this.errorHandler.handleError(error as Error, { userId: id });
      throw error;
    }
  }
}
```

#### 🔄 Implémentation avancée avec stratégies

```typescript
// Types d'erreurs spécifiques
interface ErrorContext {
  timestamp: Date;
  source: string;
  operation: string;
  metadata?: Record<string, unknown>;
}

interface ErrorStrategy {
  canHandle(error: Error): boolean;
  handle(error: Error, context: ErrorContext): void;
}

// Stratégies spécifiques
@Injectable()
class ValidationErrorStrategy implements ErrorStrategy {
  constructor(private readonly logger: LoggerService) {}

  canHandle(error: Error): boolean {
    return error instanceof ValidationError;
  }

  handle(error: ValidationError, context: ErrorContext): void {
    this.logger.warn("Erreur de validation", {
      fields: error.fields,
      context
    });
  }
}

@Injectable()
class NetworkErrorStrategy implements ErrorStrategy {
  constructor(
    private readonly logger: LoggerService,
    private readonly metrics: MetricsService,
    private readonly notifier: NotificationService
  ) {}

  canHandle(error: Error): boolean {
    return error instanceof NetworkError;
  }

  handle(error: NetworkError, context: ErrorContext): void {
    this.logger.error("Erreur réseau", {
      status: error.status,
      context
    });
    this.metrics.incrementNetworkErrors();
    this.notifier.notify("ops", "Erreur réseau détectée");
  }
}

// Gestionnaire d'erreurs avancé
@Injectable()
class AdvancedErrorHandler implements ErrorHandler {
  constructor(
    private readonly strategies: ErrorStrategy[],
    private readonly logger: LoggerService,
    private readonly metrics: MetricsService
  ) {}

  handleError(error: Error, context?: unknown): void {
    const errorContext: ErrorContext = {
      timestamp: new Date(),
      source: "unknown",
      operation: "unknown",
      metadata: context as Record<string, unknown>
    };

    this.handleErrorWithContext(error, errorContext);
  }

  handleErrorWithContext<T extends ErrorContext>(error: Error, context: T): void {
    const strategy = this.strategies.find(s => s.canHandle(error));
    
    if (strategy) {
      strategy.handle(error, context);
    } else {
      this.handleUnknownError(error, context);
    }

    this.metrics.recordError({
      type: error.constructor.name,
      context
    });
  }

  private handleUnknownError(error: Error, context: ErrorContext): void {
    this.logger.error("Erreur non gérée", { error, context });
  }
}

// Configuration du module
@Module({
  providers: [
    {
      provide: ErrorHandler,
      useClass: AdvancedErrorHandler
    },
    ValidationErrorStrategy,
    NetworkErrorStrategy,
    LoggerService,
    MetricsService,
    NotificationService
  ]
})
class ErrorHandlingModule {}

// Exemple d'utilisation avancée
@Injectable()
class UserService {
  constructor(
    private readonly errorHandler: ErrorHandler,
    private readonly validator: ValidationService
  ) {}

  @Transactional()
  async createUser(userData: unknown): Promise<User> {
    try {
      // Validation
      const validationResult = this.validator.validate(userData);
      if (!validationResult.isValid) {
        throw new ValidationError("Données utilisateur invalides", validationResult.errors);
      }

      // Appel API
      const response = await fetch("/api/users", {
        method: "POST",
        body: JSON.stringify(userData)
      });

      if (!response.ok) {
        throw new NetworkError(
          "Erreur lors de la création de l'utilisateur",
          response.status
        );
      }

      return response.json();
    } catch (error) {
      this.errorHandler.handleErrorWithContext(error as Error, {
        timestamp: new Date(),
        source: "UserService",
        operation: "createUser",
        metadata: { userData }
      });
      throw error;
    }
  }
}
```

#### 🎯 Cas d'utilisation idéaux
- Applications enterprise
- Architectures microservices
- Systèmes avec monitoring avancé
- Applications avec besoins de traçabilité
- Systèmes avec multiples sources d'erreurs

#### ✅ Avantages détaillés
1. **Centralisation** (🟢 Excellente)
   - Gestion unifiée des erreurs
   - Configuration centralisée
   - Monitoring simplifié
   - Maintenance facilitée

2. **Flexibilité** (🟢 Excellente)
   - Stratégies personnalisables
   - Extension facile
   - Configuration par environnement
   - Adaptation aux besoins

3. **Séparation des responsabilités** (🟢 Excellente)
   - Code métier plus propre
   - Logique d'erreur isolée
   - Tests simplifiés
   - Maintenance facilitée

#### ❌ Inconvénients détaillés
1. **Complexité initiale** (🔴 Élevée)
   - Setup d'infrastructure
   - Configuration DI
   - Apprentissage nécessaire
   - Documentation importante

2. **Overhead** (🟡 Moyen)
   - Performance impactée
   - Mémoire supplémentaire
   - Complexité accrue
   - Stack traces modifiées

3. **Maintenance** (🟡 Moyenne)
   - Documentation nécessaire
   - Formation équipe
   - Évolution complexe
   - Debugging indirect

#### 🛠️ Bonnes pratiques
1. **Configuration modulaire**
```typescript
// Configuration par environnement
@Module({
  imports: [
    ConfigModule.forRoot(),
    LoggingModule,
    MetricsModule
  ],
  providers: [
    {
      provide: ErrorHandler,
      useFactory: (config: ConfigService) => {
        return config.get("NODE_ENV") === "production"
          ? new ProductionErrorHandler()
          : new DevelopmentErrorHandler();
      },
      inject: [ConfigService]
    },
    ...errorStrategies
  ]
})
export class ErrorHandlingModule {}
```

2. **Contexte riche**
```typescript
// Types pour le contexte d'erreur
interface ErrorContext {
  timestamp: Date;
  source: string;
  operation: string;
  user?: {
    id: string;
    role: string;
  };
  request?: {
    method: string;
    path: string;
    params: Record<string, unknown>;
  };
  metadata?: Record<string, unknown>;
}

// Utilisation du contexte
@Injectable()
class ContextualErrorHandler implements ErrorHandler {
  handleErrorWithContext(error: Error, context: ErrorContext): void {
    // Enrichissement du contexte
    const enrichedContext = {
      ...context,
      environment: process.env.NODE_ENV,
      version: process.env.APP_VERSION,
      host: os.hostname()
    };

    // Traitement avec contexte complet
    this.processError(error, enrichedContext);
  }
}
```

3. **Monitoring intégré**
```typescript
// Service de monitoring
@Injectable()
class ErrorMonitoringService {
  constructor(
    private readonly metrics: MetricsService,
    private readonly logger: LoggerService,
    private readonly alerting: AlertingService
  ) {}

  trackError(error: Error, context: ErrorContext): void {
    // Métriques
    this.metrics.incrementErrorCount({
      type: error.constructor.name,
      source: context.source
    });

    // Logging structuré
    this.logger.error("Error tracked", {
      error: {
        name: error.name,
        message: error.message,
        stack: error.stack
      },
      context
    });

    // Alerting si nécessaire
    if (this.shouldAlert(error)) {
      this.alerting.sendAlert({
        level: "error",
        message: `Error in ${context.source}: ${error.message}`,
        context
      });
    }
  }
}
```

#### 📊 Métriques de qualité détaillées
- **Lisibilité**: 🟢 Excellente
  - Structure claire
  - Responsabilités définies
  - Configuration explicite
  - Intentions visibles

- **Sécurité du typage**: 🟢 Excellente
  - Types stricts
  - Interfaces claires
  - Erreurs typées
  - Contexte typé

- **Verbosité**: 🟡 Moyenne
  - Configuration nécessaire
  - Boilerplate DI
  - Stratégies multiples
  - Documentation requise

- **Performance**: 🟡 Moyenne
  - Overhead DI
  - Résolution dynamique
  - Proxies
  - Monitoring impact

- **Maintenabilité**: 🟢 Excellente
  - Structure modulaire
  - Configuration centralisée
  - Évolution facilitée
  - Tests unitaires simples

- **Testabilité**: 🟢 Excellente
  - Injection simple
  - Mocking facile
  - Tests isolés
  - Couverture complète

- **Complexité d'implémentation**: 🔴 Complexe
  - Setup élaboré
  - Configuration DI
  - Stratégies multiples
  - Intégration complexe

#### 🔍 Conclusion
L'approche DI Error Handler offre une solution robuste et extensible pour la gestion des erreurs dans les applications enterprise. Bien que nécessitant un investissement initial important en termes de setup et de configuration, elle apporte des bénéfices significatifs en termes de maintenabilité, de testabilité et de monitoring. Cette approche est particulièrement recommandée pour les projets de grande envergure nécessitant une gestion d'erreurs sophistiquée et centralisée.


### 8. Custom Error Classes

Les classes d'erreur personnalisées permettent de créer une hiérarchie d'erreurs riche et typée, facilitant la gestion précise des différents types d'erreurs dans l'application. Cette approche est particulièrement utile pour les applications avec un domaine métier complexe nécessitant une gestion d'erreurs détaillée.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
// Classe de base pour les erreurs personnalisées
abstract class BaseError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly timestamp: Date = new Date()
  ) {
    super(message);
    this.name = this.constructor.name;
    // Fix pour la chaîne de prototype en TypeScript
    Object.setPrototypeOf(this, new.target.prototype);
  }

  toJSON(): Record<string, unknown> {
    return {
      name: this.name,
      message: this.message,
      code: this.code,
      timestamp: this.timestamp,
      stack: this.stack
    };
  }
}

// Erreurs spécifiques au domaine
class ValidationError extends BaseError {
  constructor(
    message: string,
    public readonly fields: Record<string, string[]>
  ) {
    super(message, "VALIDATION_ERROR");
  }

  static fromFieldErrors(errors: Record<string, string[]>): ValidationError {
    const message = Object.entries(errors)
      .map(([field, messages]) => `${field}: ${messages.join(", ")}`)
      .join("; ");
    return new ValidationError(message, errors);
  }
}

// Exemple d'utilisation simple
function validateUser(user: unknown): void {
  const errors: Record<string, string[]> = {};

  if (!user || typeof user !== "object") {
    throw new ValidationError("Invalid user data", {
      user: ["Must be an object"]
    });
  }

  // Validation spécifique...
}
```

#### 🔄 Implémentation avancée avec hiérarchie complète

```typescript
// Types pour les erreurs
interface ErrorMetadata {
  timestamp: Date;
  correlationId?: string;
  requestId?: string;
  userId?: string;
}

// Hiérarchie d'erreurs
abstract class DomainError extends BaseError {
  constructor(
    message: string,
    code: string,
    public readonly metadata: ErrorMetadata
  ) {
    super(message, code);
  }
}

class BusinessError extends DomainError {
  constructor(
    message: string,
    code: string,
    metadata: ErrorMetadata,
    public readonly domain: string
  ) {
    super(message, `BUS_${code}`, metadata);
  }
}

class TechnicalError extends DomainError {
  constructor(
    message: string,
    code: string,
    metadata: ErrorMetadata,
    public readonly component: string
  ) {
    super(message, `TECH_${code}`, metadata);
  }
}

// Erreurs spécifiques
class UserError extends BusinessError {
  constructor(
    message: string,
    code: string,
    metadata: ErrorMetadata,
    public readonly userId?: string
  ) {
    super(message, code, metadata, "USER");
  }

  static notFound(userId: string, metadata: ErrorMetadata): UserError {
    return new UserError(
      `User ${userId} not found`,
      "NOT_FOUND",
      metadata,
      userId
    );
  }

  static invalidCredentials(metadata: ErrorMetadata): UserError {
    return new UserError(
      "Invalid credentials",
      "INVALID_CREDENTIALS",
      metadata
    );
  }
}

class DatabaseError extends TechnicalError {
  constructor(
    message: string,
    code: string,
    metadata: ErrorMetadata,
    public readonly query?: string
  ) {
    super(message, code, metadata, "DATABASE");
  }

  static connectionFailed(
    details: string,
    metadata: ErrorMetadata
  ): DatabaseError {
    return new DatabaseError(
      `Database connection failed: ${details}`,
      "CONNECTION_FAILED",
      metadata
    );
  }
}

// Service utilisant les erreurs personnalisées
class UserService {
  private readonly logger = new Logger();
  private readonly metrics = new MetricsService();

  async createUser(userData: unknown): Promise<User> {
    const metadata: ErrorMetadata = {
      timestamp: new Date(),
      correlationId: generateCorrelationId()
    };

    try {
      // Validation
      if (!this.isValidUserData(userData)) {
        throw ValidationError.fromFieldErrors({
          userData: ["Invalid user data format"]
        });
      }

      // Vérification de l'existence
      const existingUser = await this.findByEmail(userData.email);
      if (existingUser) {
        throw new UserError(
          "User already exists",
          "ALREADY_EXISTS",
          metadata,
          existingUser.id
        );
      }

      // Création
      try {
        return await this.userRepository.create(userData);
      } catch (error) {
        if (error instanceof DatabaseError) {
          this.logger.error("Database error during user creation", error);
          this.metrics.incrementDatabaseErrors();
          throw error;
        }
        throw new TechnicalError(
          "Failed to create user",
          "CREATE_FAILED",
          metadata,
          "USER_REPOSITORY"
        );
      }
    } catch (error) {
      if (error instanceof DomainError) {
        this.logger.error("Domain error occurred", {
          error: error.toJSON(),
          metadata
        });
        throw error;
      }
      
      // Erreur inattendue
      const unexpectedError = new TechnicalError(
        "Unexpected error during user creation",
        "UNEXPECTED",
        metadata,
        "USER_SERVICE"
      );
      this.logger.error("Unexpected error", {
        originalError: error,
        wrappedError: unexpectedError.toJSON()
      });
      throw unexpectedError;
    }
  }
}
```

#### 🎯 Cas d'utilisation idéaux
- Applications avec domaine métier complexe
- APIs avec besoins de gestion d'erreurs détaillée
- Systèmes nécessitant une traçabilité précise
- Applications avec multiples types d'erreurs
- Systèmes avec besoins de monitoring avancé

#### ✅ Avantages détaillés
1. **Typage fort** (🟢 Excellente)
   - Hiérarchie d'erreurs claire
   - Discrimination de type précise
   - Contexte riche
   - Sérialisation contrôlée

2. **Maintenabilité** (🟢 Bonne)
   - Structure claire
   - Réutilisation facilitée
   - Documentation implicite
   - Tests simplifiés

3. **Traçabilité** (🟢 Excellente)
   - Contexte détaillé
   - Stack traces enrichies
   - Logging structuré
   - Monitoring précis

#### ❌ Inconvénients détaillés
1. **Complexité** (🟡 Moyenne)
   - Hiérarchie à maintenir
   - Types à gérer
   - Documentation nécessaire
   - Formation requise

2. **Verbosité** (🟡 Moyenne)
   - Classes nombreuses
   - Constructeurs multiples
   - Métadonnées à gérer
   - Sérialisation à implémenter

3. **Performance** (🟡 Moyenne)
   - Création d'objets
   - Sérialisation/désérialisation
   - Stack traces
   - Métadonnées

#### 🛠️ Bonnes pratiques
1. **Hiérarchie claire**
```typescript
// Hiérarchie d'erreurs organisée
abstract class AppError extends Error {
  abstract readonly code: string;
  abstract readonly category: string;
  
  constructor(
    message: string,
    public readonly metadata: ErrorMetadata = {}
  ) {
    super(message);
    this.name = this.constructor.name;
    Object.setPrototypeOf(this, new.target.prototype);
  }

  get fullCode(): string {
    return `${this.category}_${this.code}`;
  }
}

class ValidationError extends AppError {
  readonly category = "VAL";
  constructor(
    message: string,
    public readonly code: string,
    public readonly fields: Record<string, string[]>
  ) {
    super(message);
  }
}

class SecurityError extends AppError {
  readonly category = "SEC";
  constructor(
    message: string,
    public readonly code: string,
    public readonly userId?: string
  ) {
    super(message);
  }
}
```

2. **Factory methods**
```typescript
// Méthodes factory pour la création d'erreurs
class ApiError extends AppError {
  readonly category = "API";

  static notFound(
    resource: string,
    id: string,
    metadata?: ErrorMetadata
  ): ApiError {
    return new ApiError(
      `${resource} with id ${id} not found`,
      "NOT_FOUND",
      metadata
    );
  }

  static unauthorized(
    reason: string,
    metadata?: ErrorMetadata
  ): ApiError {
    return new ApiError(
      `Unauthorized: ${reason}`,
      "UNAUTHORIZED",
      metadata
    );
  }

  static badRequest(
    message: string,
    metadata?: ErrorMetadata
  ): ApiError {
    return new ApiError(
      message,
      "BAD_REQUEST",
      metadata
    );
  }
}
```

3. **Error utilities**
```typescript
// Utilitaires pour la gestion des erreurs
class ErrorUtils {
  static isAppError(error: unknown): error is AppError {
    return error instanceof AppError;
  }

  static toErrorResponse(error: Error): ErrorResponse {
    if (this.isAppError(error)) {
      return {
        code: error.fullCode,
        message: error.message,
        metadata: error.metadata,
        timestamp: new Date()
      };
    }

    return {
      code: "UNKNOWN_ERROR",
      message: error.message,
      timestamp: new Date()
    };
  }

  static enrichError<T extends AppError>(
    error: T,
    metadata: Partial<ErrorMetadata>
  ): T {
    error.metadata = {
      ...error.metadata,
      ...metadata
    };
    return error;
  }
}
```

#### 📊 Métriques de qualité détaillées
- **Lisibilité**: 🟢 Bonne
  - Hiérarchie claire
  - Intentions explicites
  - Types descriptifs
  - Structure logique

- **Sécurité du typage**: 🟢 Excellente
  - Types discriminés
  - Hiérarchie typée
  - Metadata typée
  - Conversion sûre

- **Verbosité**: 🟡 Moyenne
  - Classes nécessaires
  - Constructeurs explicites
  - Metadata requise
  - Sérialisation

- **Performance**: 🟡 Moyenne
  - Objets d'erreur
  - Sérialisation JSON
  - Stack traces
  - Metadata

- **Maintenabilité**: 🟢 Bonne
  - Structure claire
  - Extension facile
  - Tests simples
  - Documentation claire

- **Testabilité**: 🟢 Bonne
  - Création simple
  - Assertions faciles
  - Mocking possible
  - Tests unitaires

- **Complexité d'implémentation**: 🟡 Moyenne
  - Hiérarchie à définir
  - Types à gérer
  - Metadata à maintenir
  - Sérialisation

#### 🔍 Conclusion
Les classes d'erreur personnalisées offrent une solution robuste et typée pour la gestion des erreurs dans les applications complexes. Bien qu'elles nécessitent un investissement initial en termes de conception et de maintenance, elles apportent une grande valeur en termes de typage, de traçabilité et de maintenabilité. Cette approche est particulièrement recommandée pour les applications avec un domaine métier riche nécessitant une gestion d'erreurs précise et détaillée.


### 9. Error Cause Chain

Le chaînage des causes d'erreurs (Error Cause Chain) est une approche qui permet de créer une trace détaillée de l'origine et de la propagation des erreurs à travers l'application. Cette fonctionnalité, introduite en ECMAScript 2022 avec le paramètre `cause` du constructeur Error, offre une meilleure traçabilité des erreurs.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
// Types de base pour le chaînage d'erreurs
interface ErrorCause {
  cause?: Error;
  context?: Record<string, unknown>;
}

// Classe de base avec support du chaînage
class ChainableError extends Error {
  readonly cause?: Error;
  readonly context?: Record<string, unknown>;

  constructor(message: string, options?: ErrorCause) {
    super(message);
    this.name = this.constructor.name;
    this.cause = options?.cause;
    this.context = options?.context;
    Object.setPrototypeOf(this, new.target.prototype);
  }

  getCauseChain(): Error[] {
    const chain: Error[] = [this];
    let currentCause = this.cause;
    
    while (currentCause) {
      chain.push(currentCause);
      currentCause = (currentCause as ChainableError).cause;
    }
    
    return chain;
  }
}

// Exemple d'utilisation simple
try {
  throw new Error("Erreur de base");
} catch (error) {
  throw new ChainableError("Une erreur est survenue", {
    cause: error as Error,
    context: { operation: "exemple" }
  });
}
```

#### 🔄 Implémentation avancée avec contexte enrichi

```typescript
// Types pour le contexte d'erreur
interface ErrorContext {
  timestamp: Date;
  layer: "api" | "service" | "repository";
  operation: string;
  metadata?: Record<string, unknown>;
}

// Erreur avec contexte enrichi
class ContextualError extends ChainableError {
  constructor(
    message: string,
    public readonly context: ErrorContext,
    options?: ErrorCause
  ) {
    super(message, options);
  }

  getFullStack(): string {
    let stack = this.formatError(this);
    let currentCause = this.cause;

    while (currentCause) {
      stack += `\nCaused by: ${this.formatError(currentCause)}`;
      currentCause = (currentCause as ContextualError).cause;
    }

    return stack;
  }

  private formatError(error: Error): string {
    if (error instanceof ContextualError) {
      return `[${error.context.layer}] ${error.message} (${error.context.operation})`;
    }
    return error.message;
  }

  toJSON(): Record<string, unknown> {
    return {
      message: this.message,
      context: this.context,
      stack: this.getFullStack(),
      cause: this.cause instanceof Error ? {
        message: this.cause.message,
        name: this.cause.name
      } : undefined
    };
  }
}

// Service utilisant le chaînage d'erreurs
class UserService {
  async createUser(userData: unknown): Promise<User> {
    try {
      // Validation
      const validationResult = await this.validateUser(userData);
      if (!validationResult.success) {
        throw new ContextualError(
          "Validation échouée",
          {
            timestamp: new Date(),
            layer: "service",
            operation: "validateUser",
            metadata: { errors: validationResult.errors }
          }
        );
      }

      try {
        // Création en base de données
        const user = await this.userRepository.create(validationResult.data);
        return user;
      } catch (error) {
        throw new ContextualError(
          "Erreur lors de la création en base de données",
          {
            timestamp: new Date(),
            layer: "repository",
            operation: "createUser",
            metadata: { userData: validationResult.data }
          },
          { cause: error as Error }
        );
      }
    } catch (error) {
      // Capture et enrichissement de l'erreur
      throw new ContextualError(
        "Échec de la création d'utilisateur",
        {
          timestamp: new Date(),
          layer: "api",
          operation: "createUser",
          metadata: { originalData: userData }
        },
        { cause: error as Error }
      );
    }
  }
}

// Middleware de gestion d'erreurs
function errorHandler(error: unknown): void {
  if (error instanceof ContextualError) {
    console.error("Erreur détectée:");
    console.error(error.getFullStack());
    
    // Logging structuré
    const causes = error.getCauseChain().map(err => ({
      message: err.message,
      context: (err as ContextualError).context
    }));
    
    console.error("Chaîne de causes:", JSON.stringify(causes, null, 2));
  } else {
    console.error("Erreur inconnue:", error);
  }
}
```

#### 🎯 Cas d'utilisation idéaux
- Débogage d'erreurs complexes
- Systèmes distribués
- Logging avancé
- Analyse de cause racine
- Monitoring d'erreurs en production

#### ✅ Avantages détaillés
1. **Traçabilité complète** (🟢 Excellente)
   - Historique des erreurs
   - Contexte à chaque niveau
   - Stack traces enrichies
   - Analyse facilitée

2. **Contexte riche** (🟢 Excellente)
   - Métadonnées à chaque niveau
   - Information temporelle
   - Données structurées
   - Sérialisation JSON

3. **Standard ECMAScript** (🟢 Bon)
   - Support natif (ES2022+)
   - Interopérabilité
   - Performance optimisée
   - Maintenance simplifiée

#### ❌ Inconvénients détaillés
1. **Verbosité** (🔴 Élevée)
   - Stack traces longues
   - Données redondantes
   - Contexte verbeux
   - Sérialisation complexe

2. **Performance** (🟡 Moyenne)
   - Overhead mémoire
   - Sérialisation coûteuse
   - Stack traces longues
   - Objets complexes

3. **Compatibilité** (🟡 Moyenne)
   - Support ES2022+ requis
   - Polyfills nécessaires
   - Transpilation requise
   - Sérialisation limitée

#### 🛠️ Bonnes pratiques
1. **Gestion du contexte**
```typescript
// Helper pour enrichir le contexte
function withContext<T extends Error>(
  error: T,
  context: Partial<ErrorContext>
): ContextualError {
  return new ContextualError(
    error.message,
    {
      timestamp: new Date(),
      layer: "unknown",
      operation: "unknown",
      ...context
    },
    { cause: error }
  );
}

// Utilisation
try {
  await riskyOperation();
} catch (error) {
  throw withContext(error as Error, {
    layer: "service",
    operation: "riskyOperation"
  });
}
```

2. **Formatage personnalisé**
```typescript
// Classe avec formatage avancé
class FormattedError extends ContextualError {
  formatCause(cause: Error, level: number = 0): string {
    const indent = "  ".repeat(level);
    let result = `${indent}Caused by: ${cause.message}`;
    
    if (cause instanceof ContextualError) {
      result += ` (${cause.context.layer}:${cause.context.operation})`;
      if (cause.cause) {
        result += "\n" + this.formatCause(cause.cause, level + 1);
      }
    }
    
    return result;
  }

  getDetailedStack(): string {
    let result = `Error: ${this.message}`;
    result += `\nContext: ${JSON.stringify(this.context, null, 2)}`;
    
    if (this.cause) {
      result += "\n" + this.formatCause(this.cause);
    }
    
    return result;
  }
}
```

3. **Intégration avec le logging**
```typescript
// Service de logging avec support des causes
class ErrorLogger {
  private readonly logger: Logger;

  logError(error: unknown): void {
    if (error instanceof ContextualError) {
      this.logContextualError(error);
    } else {
      this.logger.error("Erreur non contextuelle", { error });
    }
  }

  private logContextualError(error: ContextualError): void {
    const errorChain = error.getCauseChain().map((err, index) => ({
      level: index,
      message: err.message,
      context: err instanceof ContextualError ? err.context : undefined,
      timestamp: new Date()
    }));

    this.logger.error("Erreur avec contexte", {
      error: error.toJSON(),
      chain: errorChain
    });
  }
}
```

#### 📊 Métriques de qualité détaillées
- **Lisibilité**: 🟢 Bonne
  - Structure claire
  - Contexte explicite
  - Chaînage visible
  - Format cohérent

- **Sécurité du typage**: 🟢 Bonne
  - Types stricts
  - Contexte typé
  - Chaînage typé
  - Conversion sûre

- **Verbosité**: 🔴 Élevée
  - Contexte détaillé
  - Stack traces longues
  - Métadonnées nombreuses
  - Sérialisation verbeuse

- **Performance**: 🟡 Moyenne
  - Overhead mémoire
  - Sérialisation JSON
  - Stack traces
  - Objets imbriqués

- **Maintenabilité**: 🟢 Bonne
  - Structure claire
  - Contexte organisé
  - Évolution simple
  - Debug facilité

- **Testabilité**: 🟢 Bonne
  - Assertions simples
  - Contexte vérifiable
  - Chaînage testable
  - Mocking facile

- **Complexité d'implémentation**: 🟡 Moyenne
  - Setup modéré
  - Contexte à gérer
  - Sérialisation
  - Compatibilité

#### 🔍 Conclusion
Le chaînage des causes d'erreurs offre une solution puissante pour la traçabilité et le débogage des erreurs dans les applications complexes. Bien que cette approche puisse être verbeuse et avoir un impact sur les performances, elle apporte une valeur significative en termes de diagnostic et de maintenance. Elle est particulièrement recommandée pour les systèmes distribués et les applications nécessitant une analyse approfondie des erreurs en production.


### 10. Codes de retour

L'approche par codes de retour est une méthode traditionnelle utilisant des valeurs numériques ou des énumérations pour signaler les différents états d'erreur. Cette approche, bien que simple, reste pertinente dans certains contextes, notamment pour les systèmes embarqués ou les interfaces avec du code natif.

#### 📝 Implémentation basique avec TypeScript 5

```typescript
// Énumération des codes d'erreur
enum StatusCode {
  SUCCESS = 0,
  NOT_FOUND = 1,
  INVALID_INPUT = 2,
  UNAUTHORIZED = 3,
  INTERNAL_ERROR = 4
}

// Type pour le résultat avec code
interface OperationResult<T> {
  code: StatusCode;
  data?: T;
  message?: string;
}

// Fonction simple retournant un code
function divide(a: number, b: number): OperationResult<number> {
  if (b === 0) {
    return {
      code: StatusCode.INVALID_INPUT,
      message: "Division par zéro impossible"
    };
  }
  return {
    code: StatusCode.SUCCESS,
    data: a / b
  };
}

// Utilisation
const result = divide(10, 2);
if (result.code === StatusCode.SUCCESS) {
  console.log("Résultat:", result.data);
} else {
  console.error("Erreur:", result.message);
}
```

#### 🔄 Implémentation avancée avec codes détaillés

```typescript
// Codes d'erreur organisés par domaine
const ErrorCodes = {
  VALIDATION: {
    REQUIRED_FIELD: "VAL_001",
    INVALID_FORMAT: "VAL_002",
    OUT_OF_RANGE: "VAL_003"
  },
  BUSINESS: {
    INSUFFICIENT_FUNDS: "BUS_001",
    ACCOUNT_LOCKED: "BUS_002",
    DUPLICATE_ENTRY: "BUS_003"
  },
  TECHNICAL: {
    DATABASE_ERROR: "TECH_001",
    NETWORK_ERROR: "TECH_002",
    TIMEOUT: "TECH_003"
  }
} as const;

// Types pour les codes d'erreur
type ErrorCode = typeof ErrorCodes[keyof typeof ErrorCodes][keyof typeof ErrorCodes[keyof typeof ErrorCodes]];
type ErrorDomain = keyof typeof ErrorCodes;

// Interface pour les résultats d'opération
interface OperationResult<T, E extends ErrorCode = ErrorCode> {
  success: boolean;
  data?: T;
  error?: {
    code: E;
    message: string;
    details?: Record<string, unknown>;
  };
}

// Classe utilitaire pour les résultats
class Result<T> {
  private constructor(
    private readonly success: boolean,
    private readonly data?: T,
    private readonly error?: {
      code: ErrorCode;
      message: string;
      details?: Record<string, unknown>;
    }
  ) {}

  static success<T>(data: T): Result<T> {
    return new Result(true, data);
  }

  static failure<T>(
    code: ErrorCode,
    message: string,
    details?: Record<string, unknown>
  ): Result<T> {
    return new Result(false, undefined, { code, message, details });
  }

  isSuccess(): this is Result<T> & { data: T } {
    return this.success;
  }

  isFailure(): this is Result<T> & { error: NonNullable<Result<T>["error"]> } {
    return !this.success;
  }

  getOrElse(defaultValue: T): T {
    return this.success ? this.data! : defaultValue;
  }

  map<U>(fn: (value: T) => U): Result<U> {
    return this.success
      ? Result.success(fn(this.data!))
      : Result.failure(this.error!.code, this.error!.message, this.error!.details);
  }
}

// Service utilisant les codes de retour
class UserService {
  validateUser(data: unknown): Result<User> {
    if (!data || typeof data !== "object") {
      return Result.failure(
        ErrorCodes.VALIDATION.INVALID_FORMAT,
        "Format de données invalide",
        { received: typeof data }
      );
    }

    const errors: Record<string, string[]> = {};
    // Validation détaillée...

    if (Object.keys(errors).length > 0) {
      return Result.failure(
        ErrorCodes.VALIDATION.REQUIRED_FIELD,
        "Champs requis manquants",
        { errors }
      );
    }

    return Result.success(data as User);
  }

  async createUser(data: unknown): Promise<Result<User>> {
    // Validation
    const validationResult = this.validateUser(data);
    if (validationResult.isFailure()) {
      return validationResult;
    }

    try {
      // Vérification des doublons
      const existingUser = await this.findByEmail(validationResult.data.email);
      if (existingUser) {
        return Result.failure(
          ErrorCodes.BUSINESS.DUPLICATE_ENTRY,
          "Un utilisateur avec cet email existe déjà"
        );
      }

      // Création
      const user = await this.userRepository.create(validationResult.data);
      return Result.success(user);
    } catch (error) {
      return Result.failure(
        ErrorCodes.TECHNICAL.DATABASE_ERROR,
        "Erreur lors de la création de l'utilisateur",
        { error: String(error) }
      );
    }
  }

  // Middleware de gestion des erreurs
  handleOperationResult<T>(result: Result<T>): void {
    if (result.isFailure()) {
      const { code, message, details } = result.error;
      
      // Logging structuré
      console.error("Erreur d'opération:", {
        code,
        message,
        details,
        timestamp: new Date()
      });

      // Métriques
      incrementErrorCount(code);
    }
  }
}
```

#### 🎯 Cas d'utilisation idéaux
- Systèmes embarqués
- Interfaces avec code natif
- Applications avec contraintes de performance
- Systèmes legacy
- APIs avec codes d'état standardisés

#### ✅ Avantages détaillés
1. **Performance** (🟢 Excellente)
   - Overhead minimal
   - Pas d'allocation d'objets
   - Stack traces simples
   - Consommation mémoire minimale

2. **Simplicité** (🟢 Bonne)
   - Concept facile à comprendre
   - Implémentation directe
   - Pas de dépendances
   - Documentation simple

3. **Portabilité** (🟢 Excellente)
   - Compatible avec tous les langages
   - Sérialisation simple
   - Interopérabilité
   - Standard universel

#### ❌ Inconvénients détaillés
1. **Contexte limité** (🔴 Faible)
   - Pas d'information détaillée
   - Pas de stack trace
   - Débogage difficile
   - Perte de contexte

2. **Maintenance** (🔴 Faible)
   - Codes à maintenir
   - Documentation nécessaire
   - Risque d'incohérence
   - Évolution complexe

3. **Type-safety** (🟡 Moyenne)
   - Vérification limitée
   - Codes magiques possibles
   - Erreurs silencieuses
   - Typage complexe

#### 🛠️ Bonnes pratiques
1. **Organisation des codes**
```typescript
// Constantes pour les codes d'erreur
const HTTP_STATUS = {
  OK: 200,
  BAD_REQUEST: 400,
  UNAUTHORIZED: 401,
  NOT_FOUND: 404,
  INTERNAL_ERROR: 500
} as const;

// Mapping des codes internes vers HTTP
const ERROR_TO_HTTP: Record<ErrorCode, number> = {
  [ErrorCodes.VALIDATION.REQUIRED_FIELD]: HTTP_STATUS.BAD_REQUEST,
  [ErrorCodes.BUSINESS.UNAUTHORIZED]: HTTP_STATUS.UNAUTHORIZED,
  [ErrorCodes.TECHNICAL.DATABASE_ERROR]: HTTP_STATUS.INTERNAL_ERROR
};

// Utilitaire de conversion
function toHttpStatus(code: ErrorCode): number {
  return ERROR_TO_HTTP[code] ?? HTTP_STATUS.INTERNAL_ERROR;
}
```

2. **Utilitaires de manipulation**
```typescript
// Helper pour la manipulation des résultats
class ResultUtils {
  static combine<T>(results: Result<T>[]): Result<T[]> {
    const failures = results.filter(r => r.isFailure());
    if (failures.length > 0) {
      return Result.failure(
        ErrorCodes.VALIDATION.INVALID_FORMAT,
        "Erreurs multiples détectées",
        {
          errors: failures.map(f => f.error)
        }
      );
    }
    return Result.success(results.map(r => r.data!));
  }

  static async parallel<T>(
    operations: Promise<Result<T>>[]
  ): Promise<Result<T[]>> {
    try {
      const results = await Promise.all(operations);
      return this.combine(results);
    } catch (error) {
      return Result.failure(
        ErrorCodes.TECHNICAL.NETWORK_ERROR,
        "Erreur lors des opérations parallèles",
        { error: String(error) }
      );
    }
  }
}
```

3. **Gestion des erreurs HTTP**
```typescript
// Middleware Express pour la gestion des erreurs
function errorMiddleware(
  result: Result<unknown>,
  req: Request,
  res: Response,
  next: NextFunction
): void {
  if (result.isFailure()) {
    const { code, message, details } = result.error;
    const status = toHttpStatus(code);

    // Logging
    console.error("Erreur API:", {
      code,
      status,
      message,
      details,
      path: req.path,
      method: req.method
    });

    // Réponse
    res.status(status).json({
      error: {
        code,
        message,
        details: process.env.NODE_ENV === "production" ? undefined : details
      }
    });
    return;
  }
  next();
}
```

#### 📊 Métriques de qualité détaillées
- **Lisibilité**: 🟡 Moyenne
  - Codes numériques
  - Intention masquée
  - Documentation nécessaire
  - Structure simple

- **Sécurité du typage**: 🟡 Moyenne
  - Énumérations possibles
  - Vérification limitée
  - Codes magiques
  - Type unions

- **Verbosité**: 🟢 Faible
  - Codes concis
  - Structure simple
  - Peu de boilerplate
  - Documentation requise

- **Performance**: 🟢 Excellente
  - Overhead minimal
  - Pas d'objets
  - Stack simple
  - Mémoire optimale

- **Maintenabilité**: 🔴 Faible
  - Codes à gérer
  - Documentation cruciale
  - Évolution difficile
  - Tests complexes

- **Testabilité**: 🟡 Moyenne
  - Tests simples
  - Couverture facile
  - Cas limites nombreux
  - Mocking simple

- **Complexité d'implémentation**: 🟢 Simple
  - Concept basique
  - Setup minimal
  - Peu d'abstraction
  - Documentation nécessaire

#### 🔍 Conclusion
L'approche par codes de retour, bien que limitée en termes de contexte et de maintenabilité, reste une solution viable pour des cas spécifiques nécessitant des performances optimales ou une compatibilité maximale. Elle est particulièrement adaptée aux systèmes embarqués, aux interfaces avec du code natif et aux applications avec des contraintes de performance strictes. Cependant, pour des applications modernes nécessitant une gestion d'erreurs riche et contextuelle, d'autres approches comme Either ou les classes d'erreur personnalisées sont généralement plus appropriées.


# 🔧 Gestion d'Erreurs dans les Frameworks Modernes

🏗️ La gestion des erreurs dans les frameworks modernes ne se limite plus à une simple capture d'exceptions, mais constitue une véritable couche architecturale qui s'intègre de manière transversale dans l'application.
🔄 Cette approche architecturale de la gestion d'erreurs permet de séparer clairement les préoccupations : le code métier se concentre sur sa logique fonctionnelle, tandis que la gestion d'erreurs forme une couche distincte qui observe, capture et traite les erreurs de manière cohérente.

🛠️ Les frameworks modernes adoptent généralement une approche hybride, combinant plusieurs stratégies de gestion d'erreurs pour répondre à différents besoins :

- 🧩 **Niveau Composant** : Error Boundaries et gestionnaires locaux
- 🔄 **Niveau Application** : Middleware et intercepteurs pour le traitement centralisé
- 🏢 **Niveau Infrastructure** : Gestion globale des erreurs non capturées
- 💼 **Niveau Métier** : Exceptions personnalisées et validation des données

🎯 Cette superposition de couches permet une gestion granulaire et contextuelle des erreurs, où chaque niveau peut traiter les erreurs de manière appropriée tout en maintenant une cohérence globale.

> 🤔 Cela ne vous rappelle pas la Clean Architecture ? 


![Gestion des erreurs dans les frameworks modernes](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/gestion-erreurs-frameworks.svg)

✨ Les avantages de cette approche architecturale sont nombreux :
- 🎯 Séparation claire des responsabilités
- 🔧 Meilleure maintenabilité du code
- 🔄 Traitement cohérent des erreurs
- 📈 Facilité d'évolution et d'adaptation
- 📊 Support du monitoring et du debugging

## 📊 Tableau des frameworks et leurs approches

Le tableau suivant présente un aperçu des différentes approches utilisées par les frameworks majeurs et leur correspondance avec les patterns fondamentaux de gestion d'erreurs :

| Framework | Approches Utilisées | Correspondance des approches |
|-----------|-------------------|-----------------------------------|
| 🅰️ Angular | - 🌍 Gestionnaire d'erreurs global (ErrorHandler)<br>- 🛡️ Error Boundaries<br>- 🔄 Intercepteurs HTTP<br>- ⚡ Signals pour état d'erreur | - 💉 DI Error Handler<br>- 📦 Custom Error Classes<br>- 🔍 Try/Catch traditionnel<br>- 🎯 Result/Option Pattern (avec Signals) |
| ⚡ Next.js | - 🛣️ App Router Error Boundaries<br>- 🎯 Server Actions avec validation<br>- 🔀 Route Handlers<br>- ✅ Validation avec Zod | - 🛡️ Error Boundaries (React)<br>- 🎯 Result/Option Pattern<br>- 📦 Custom Error Classes<br>- ✨ Validation Pattern |
| 🪺 NestJS | - 🔍 Filtres d'Exception<br>- 🔄 Intercepteurs<br>- ✅ Pipes de validation<br>- 💼 Business Exceptions | - 💉 DI Error Handler<br>- 📦 Custom Error Classes<br>- 🎭 Décorateurs TypeScript<br>- ⚖️ Either Pattern |
| 💚 Vue.js | - 🌍 Gestionnaire d'erreurs global<br>- 🛡️ Error Boundaries<br>- 🎣 Composables d'erreur<br>- 📊 State Management | - 🔍 Try/Catch traditionnel<br>- 📦 Custom Error Classes<br>- 🎯 Result/Option Pattern<br>- 💉 DI Error Handler |
| 🚂 Express.js | - ⚡ Middleware d'erreurs<br>- 🔄 Async Handler<br>- 📦 Error Classes<br>- 🔗 Error Chaining | - ⛓️ Error Cause Chain<br>- 📦 Custom Error Classes<br>- 🔍 Try/Catch traditionnel<br>- 📞 Callbacks (style Node.js) |
| 🏃 Fastify | - 🔌 Error Handler Plugin<br>- 🎣 Hooks d'erreur<br>- ✅ Schema Validation<br>- 💼 Business Errors | - 💉 DI Error Handler<br>- 📦 Custom Error Classes<br>- 🎯 Result/Option Pattern<br>- ✨ Validation Pattern |
| 🏛️ AdonisJS | - 🛡️ Exception Handler<br>- 📦 Custom Exceptions<br>- ✅ Validation Middleware<br>- 💼 Business Rules | - 💉 DI Error Handler<br>- 📦 Custom Error Classes<br>- 🎭 Décorateurs TypeScript<br>- ⚖️ Either Pattern |
| 💚 Nuxt.js | - 🔌 Error Plugin<br>- 🧩 Error Components<br>- 🔄 API Error Handling<br>- 📊 State Management | - 💉 DI Error Handler<br>- 📦 Custom Error Classes<br>- 🔍 Try/Catch traditionnel<br>- 🎯 Result/Option Pattern |

**🔍 Observations clés :**

🎯 La plupart des frameworks modernes utilisent une combinaison d'approches.

📈 Les patterns les plus utilisés sont :
- 📦 Custom Error Classes (tous les frameworks)
- 💉 DI Error Handler (frameworks avec DI)
- 🎯 Result/Option Pattern (frameworks modernes)
- 🔍 Try/Catch (base commune)

🚀 Les tendances émergentes :
- ✅ Validation forte avec des schémas (Zod, TypeBox)
- ⚡ Gestion d'état réactive des erreurs (Signals, Pinia)
- 🛡️ Error Boundaries pour l'isolation
- 📝 Logging structuré
- 🔷 Support natif de TypeScript

🎯 Les spécificités par type de framework :
- 🖥️ Frontend : accent sur les Error Boundaries et la gestion d'état
- 🔧 Backend : accent sur les filtres/middleware et la validation
- 🔄 Full-stack : approche hybride client/serveur


![Tableau des frameworks et leurs approches](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/tableau-frameworks.svg)

## 1. Angular (v19.x)

Angular 19 introduit de nouvelles fonctionnalités qui améliorent significativement la gestion des erreurs, notamment avec l'hydratation incrémentale, les Signals, et les Error Boundaries.

### 📝 Implémentation basique avec ErrorHandler

```typescript
// error-handler.service.ts
import { 
  ErrorHandler, 
  Injectable, 
  NgZone, 
  inject 
} from "@angular/core";
import { NotificationService } from "./notification.service";
import { LoggerService } from "./logger.service";
import { PendingTasks } from "@angular/core";
import { HttpErrorResponse } from "@angular/common/http";

@Injectable()
export class GlobalErrorHandler implements ErrorHandler {
  private readonly notificationService = inject(NotificationService);
  private readonly loggerService = inject(LoggerService);
  private readonly ngZone = inject(NgZone);
  private readonly pendingTasks = inject(PendingTasks);

  handleError(error: unknown): void {
    this.pendingTasks.run(() => {
      this.ngZone.run(() => {
        // Gestion spécifique des erreurs HTTP
        if (error instanceof HttpErrorResponse) {
          this.handleHttpError(error);
          return;
        }

        // Gestion des erreurs génériques
        const errorMessage = this.extractErrorMessage(error);
        this.logError(error, errorMessage);
        this.notifyUser(errorMessage);
      });
    });
  }

  private handleHttpError(error: HttpErrorResponse): void {
    let message: string;
    // Un Design Pattern pourrait mis en place ici
    switch (error.status) {
      case 401:
        message = "Session expirée, veuillez vous reconnecter";
        // Redirection vers la page de login
        break;
      case 403:
        message = "Accès non autorisé";
        break;
      case 404:
        message = "Ressource non trouvée";
        break;
      case 0:
        message = "Erreur de connexion au serveur";
        break;
      default:
        message = "Une erreur est survenue";
    }

    this.logError(error, message);
    this.notifyUser(message);
  }

  private extractErrorMessage(error: unknown): string {
    if (error instanceof Error) {
      return error.message;
    }
    return String(error);
  }

  private logError(error: unknown, message: string): void {
    this.loggerService.error(message, {
      error,
      timestamp: new Date().toISOString(),
      stack: error instanceof Error ? error.stack : undefined
    });
  }

  private notifyUser(message: string): void {
    this.notificationService.showError(message);
  }
}

// app.config.ts
import { ApplicationConfig } from "@angular/core";
import { provideRouter } from "@angular/router";
import { provideHttpClient, withInterceptors } from "@angular/common/http";
import { GlobalErrorHandler } from "./error-handler.service";
import { errorInterceptor } from "./error.interceptor";

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter([/* routes */]),
    provideHttpClient(
      withInterceptors([errorInterceptor])
    ),
    {
      provide: ErrorHandler,
      useClass: GlobalErrorHandler
    }
  ]
};
```

### 🔄 Implémentation avancée avec Error Boundaries et Signals

```typescript
// error.interceptor.ts
import { 
  HttpInterceptorFn, 
  HttpErrorResponse 
} from "@angular/common/http";
import { inject } from "@angular/core";
import { catchError, retry, throwError } from "rxjs";
import { ErrorHandlerService } from "./error-handler.service";

export const errorInterceptor: HttpInterceptorFn = (req, next) => {
  const errorHandler = inject(ErrorHandlerService);

  return next(req).pipe(
    retry({ count: 2, delay: 1000 }), // Réessaie 2 fois avec 1s de délai
    catchError((error: HttpErrorResponse) => {
      errorHandler.handleHttpError(error);
      return throwError(() => error);
    })
  );
};

// error-boundary.component.ts
import { 
  Component, 
  Input, 
  computed, 
  signal,
  effect,
  inject 
} from "@angular/core";
import { CommonModule } from "@angular/common";
import { ErrorHandlerService } from "./error-handler.service";

interface ErrorState {
  hasError: boolean;
  error: Error | null;
  retryCount: number;
}

@Component({
  selector: "app-error-boundary",
  standalone: true,
  imports: [CommonModule],
  template: `
    @defer (on interaction) {
      @if (!errorState().hasError) {
        <ng-content />
      } @else {
        <div class="error-container" role="alert">
          <h2>{{ getErrorTitle() }}</h2>
          <p>{{ errorState().error?.message }}</p>
          @if (canRetry()) {
            <button 
              (click)="retry()"
              [disabled]="isRetrying()"
            >
              {{ getRetryButtonText() }}
            </button>
          }
        </div>
      }
    } @placeholder {
      <div role="status">Chargement du composant...</div>
    } @error {
      <div class="error-fallback">
        {{ fallback || "Une erreur est survenue" }}
      </div>
    }
  `,
  styles: [`
    .error-container {
      padding: 1rem;
      border: 1px solid #ff0000;
      border-radius: 4px;
      margin: 1rem 0;
    }
    .error-fallback {
      color: #ff0000;
      padding: 0.5rem;
    }
  `]
})
export class ErrorBoundaryComponent {
  @Input() fallback?: string;
  @Input() maxRetries = 3;
  
  private readonly errorHandler = inject(ErrorHandlerService);
  
  protected errorState = signal<ErrorState>({
    hasError: false,
    error: null,
    retryCount: 0
  });

  protected canRetry = computed(() => 
    this.errorState().retryCount < this.maxRetries
  );

  protected isRetrying = signal(false);

  constructor() {
    // Effet pour logger les changements d'état d'erreur
    effect(() => {
      const state = this.errorState();
      if (state.hasError) {
        this.errorHandler.logError(
          state.error!, 
          `Error Boundary: Tentative ${state.retryCount}/${this.maxRetries}`
        );
      }
    });
  }

  protected getErrorTitle(): string {
    return this.canRetry() 
      ? "Une erreur est survenue" 
      : "Erreur critique";
  }

  protected getRetryButtonText(): string {
    return this.isRetrying() 
      ? "Nouvelle tentative..." 
      : "Réessayer";
  }

  handleError(error: Error): void {
    this.errorState.update(state => ({
      hasError: true,
      error,
      retryCount: state.retryCount + 1
    }));
  }

  async retry(): Promise<void> {
    this.isRetrying.set(true);
    
    try {
      await new Promise(resolve => setTimeout(resolve, 1000));
      this.errorState.set({
        hasError: false,
        error: null,
        retryCount: 0
      });
    } finally {
      this.isRetrying.set(false);
    }
  }
}
```

Les principales améliorations d'Angular 19 pour la gestion d'erreurs incluent :

1. **Hydratation Incrémentale** : Permet une meilleure gestion des erreurs pendant l'hydratation SSR avec `@defer`
2. **Signals et Effects** : Pour une gestion d'état réactive et des effets secondaires contrôlés
3. **Error Boundaries Améliorés** : Avec une meilleure intégration des Signals
4. **Intercepteurs Fonctionnels** : Nouvelle syntaxe plus concise pour les intercepteurs HTTP
5. **PendingTasks** : API stable pour la gestion des tâches asynchrones
6. **Meilleure Typisation** : Support TypeScript amélioré pour la gestion des erreurs

Cette implémentation suit les meilleures pratiques recommandées pour Angular 19 :
- Utilisation des nouveaux intercepteurs fonctionnels
- Gestion centralisée des erreurs
- Support complet de l'accessibilité
- Gestion intelligente des retries
- Logging structuré
- États d'erreur réactifs avec Signals
- Support du SSR avec l'hydratation incrémentale

## 2. Next.js (v15.0.3)

Next.js propose une approche moderne et robuste de la gestion d'erreurs avec le App Router, permettant une gestion granulaire des erreurs tant côté client que serveur.

### 📝 Gestion des erreurs avec le App Router

```typescript
// app/error.tsx - Gestion des erreurs au niveau segment
"use client";

import { useEffect } from "react";

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  useEffect(() => {
    // Log l'erreur vers un service externe
    console.error("Error:", error);
  }, [error]);

  return (
    <div className="error-container" role="alert">
      <h2>Une erreur est survenue</h2>
      {process.env.NODE_ENV === "development" && (
        <div className="error-details">
          <p>{error.message}</p>
          <pre>{error.stack}</pre>
        </div>
      )}
      <button
        className="reset-button"
        onClick={() => reset()}
      >
        Réessayer
      </button>
    </div>
  );
}
```

### 🔄 Gestion des erreurs avec Server Actions

```typescript
// app/actions.ts
"use server";

import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
import { z } from "zod";

const UserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(2)
});

export async function createUser(formData: FormData) {
  try {
    // Validation avec Zod
    const validatedData = UserSchema.parse({
      email: formData.get("email"),
      name: formData.get("name")
    });

    // Création de l'utilisateur
    const user = await db.user.create({
      data: validatedData
    });

    // Revalidation et redirection
    revalidatePath("/users");
    redirect("/users");
  } catch (error) {
    // Gestion spécifique des erreurs de validation
    if (error instanceof z.ZodError) {
      return {
        errors: error.errors.map(e => ({
          path: e.path.join("."),
          message: e.message
        }))
      };
    }

    // Gestion des autres erreurs
    throw error;
  }
}

// app/components/user-form.tsx
"use client";

import { useFormState, useFormStatus } from "react-dom";
import { createUser } from "@/app/actions";

function SubmitButton() {
  const { pending } = useFormStatus();
  
  return (
    <button 
      type="submit" 
      disabled={pending}
      aria-disabled={pending}
    >
      {pending ? "Création..." : "Créer"}
    </button>
  );
}

export function UserForm() {
  const [state, formAction] = useFormState(createUser, null);

  return (
    <form action={formAction}>
      <div className="form-group">
        <label htmlFor="email">Email</label>
        <input 
          type="email" 
          id="email" 
          name="email" 
          required 
          aria-describedby="emailError"
        />
        {state?.errors?.find(e => e.path === "email") && (
          <p 
            id="emailError" 
            className="error" 
            role="alert"
          >
            {state.errors.find(e => e.path === "email")?.message}
          </p>
        )}
      </div>
      <SubmitButton />
    </form>
  );
}
```

### 🔄 Gestion des erreurs API avec Route Handlers

```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from "next/server";
import { z } from "zod";

const UserSchema = z.object({
  email: z.string().email(),
  name: z.string().min(2)
});

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    const validatedData = UserSchema.safeParse(body);

    if (!validatedData.success) {
      return NextResponse.json(
        { 
          error: "Validation failed",
          issues: validatedData.error.issues 
        },
        { status: 400 }
      );
    }

    const user = await db.user.create({
      data: validatedData.data
    });

    return NextResponse.json(user, { status: 201 });
  } catch (error) {
    console.error("[API Error]:", error);
    
    return NextResponse.json(
      { error: "Internal Server Error" },
      { status: 500 }
    );
  }
}
```

Les principales nouveautés de Next.js 15 pour la gestion d'erreurs incluent :

1. **Error Boundaries Améliorés** : Gestion plus fine des erreurs par segment
2. **Server Actions Typés** : Meilleur support TypeScript pour les actions serveur
3. **Route Handlers Optimisés** : Nouvelle API pour les gestionnaires de route
4. **Validation Intégrée** : Support amélioré pour les bibliothèques de validation
5. **Streaming SSR** : Meilleure gestion des erreurs pendant le streaming

Cette implémentation suit les meilleures pratiques recommandées :
- Utilisation des Server Components et Server Actions
- Validation des données côté serveur
- Gestion granulaire des erreurs
- Support de l'accessibilité
- Optimisation pour le SEO
- Support du streaming et de l'hydratation progressive



## 3. NestJS (v10.x)

NestJS propose un système sophistiqué de gestion d'erreurs avec des filtres d'exception, des intercepteurs et des pipes de validation.

### 📝 Gestion des erreurs de base

```typescript
// exceptions/http-exception.filter.ts
import {
  ExceptionFilter,
  Catch,
  ArgumentsHost,
  HttpException,
  HttpStatus,
  Logger,
} from "@nestjs/common";
import { Request, Response } from "express";

@Catch()
export class GlobalExceptionFilter implements ExceptionFilter {
  private readonly logger = new Logger(GlobalExceptionFilter.name);

  catch(exception: unknown, host: ArgumentsHost) {
    const ctx = host.switchToHttp();
    const response = ctx.getResponse<Response>();
    const request = ctx.getRequest<Request>();

    const status = 
      exception instanceof HttpException
        ? exception.getStatus()
        : HttpStatus.INTERNAL_SERVER_ERROR;

    const message = 
      exception instanceof HttpException
        ? exception.getResponse()
        : "Internal server error";

    // Structure de réponse standardisée
    const errorResponse = {
      statusCode: status,
      timestamp: new Date().toISOString(),
      path: request.url,
      method: request.method,
      message: this.getErrorMessage(message),
      correlationId: request.headers["x-correlation-id"],
    };

    // Logging structuré
    this.logger.error({
      ...errorResponse,
      stack: exception instanceof Error ? exception.stack : undefined,
      user: request.user?.id, // Si authentification
    });

    response.status(status).json(errorResponse);
  }

  private getErrorMessage(message: unknown): string {
    if (typeof message === "string") {
      return message;
    }
    if (message && typeof message === "object" && "message" in message) {
      return Array.isArray(message.message)
        ? message.message[0]
        : String(message.message);
    }
    return "Internal server error";
  }
}
```

### 🔄 Implémentation avancée avec Business Exceptions

```typescript
// exceptions/business-exception.ts
import { HttpException, HttpStatus } from "@nestjs/common";

export type ErrorCode = 
  | "USER_NOT_FOUND"
  | "INVALID_CREDENTIALS"
  | "INSUFFICIENT_PERMISSIONS"
  | "RESOURCE_NOT_FOUND"
  | "VALIDATION_ERROR"
  | "BUSINESS_RULE_VIOLATION";

export interface BusinessExceptionOptions {
  code: ErrorCode;
  message: string;
  status: HttpStatus;
  details?: Record<string, unknown>;
}

export class BusinessException extends HttpException {
  public readonly code: ErrorCode;
  public readonly details?: Record<string, unknown>;

  constructor(options: BusinessExceptionOptions) {
    super(
      {
        message: options.message,
        code: options.code,
        details: options.details,
      },
      options.status
    );
    this.code = options.code;
    this.details = options.details;
  }

  static userNotFound(id: string): BusinessException {
    return new BusinessException({
      code: "USER_NOT_FOUND",
      message: `User with id ${id} not found`,
      status: HttpStatus.NOT_FOUND,
      details: { userId: id }
    });
  }

  static invalidCredentials(): BusinessException {
    return new BusinessException({
      code: "INVALID_CREDENTIALS",
      message: "Invalid email or password",
      status: HttpStatus.UNAUTHORIZED
    });
  }

  static insufficientPermissions(requiredRole: string): BusinessException {
    return new BusinessException({
      code: "INSUFFICIENT_PERMISSIONS",
      message: `Required role: ${requiredRole}`,
      status: HttpStatus.FORBIDDEN,
      details: { requiredRole }
    });
  }
}

// services/user.service.ts
@Injectable()
export class UserService {
  async findById(id: string): Promise<User> {
    const user = await this.userRepository.findOne(id);
    if (!user) {
      throw BusinessException.userNotFound(id);
    }
    return user;
  }
}
```

### 🔄 Validation et Transformation avec Pipes

```typescript
// pipes/validation.pipe.ts
import { 
  PipeTransform, 
  Injectable, 
  ArgumentMetadata, 
  BadRequestException 
} from "@nestjs/common";
import { validate } from "class-validator";
import { plainToInstance } from "class-transformer";

@Injectable()
export class ValidationPipe implements PipeTransform<any> {
  async transform(value: any, { metatype }: ArgumentMetadata) {
    if (!metatype || !this.toValidate(metatype)) {
      return value;
    }

    const object = plainToInstance(metatype, value);
    const errors = await validate(object);

    if (errors.length > 0) {
      const formattedErrors = this.formatErrors(errors);
      throw new BadRequestException({
        message: "Validation failed",
        errors: formattedErrors
      });
    }

    return object;
  }

  private toValidate(metatype: Function): boolean {
    const types: Function[] = [String, Boolean, Number, Array, Object];
    return !types.includes(metatype);
  }

  private formatErrors(errors: any[]) {
    return errors.reduce((acc, err) => {
      acc[err.property] = Object.values(err.constraints);
      return acc;
    }, {});
  }
}

// main.ts
async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  
  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true, // Supprime les propriétés non décorées
      forbidNonWhitelisted: true, // Rejette les requêtes avec des propriétés non décorées
      transform: true, // Active la transformation automatique
      transformOptions: {
        enableImplicitConversion: true
      }
    })
  );

  await app.listen(3000);
}
```

### 🔄 Intercepteur avec Logging et Métriques

```typescript
// interceptors/logging.interceptor.ts
import {
  Injectable,
  NestInterceptor,
  ExecutionContext,
  CallHandler,
  Logger
} from "@nestjs/common";
import { Observable, throwError } from "rxjs";
import { tap, catchError } from "rxjs/operators";

@Injectable()
export class LoggingInterceptor implements NestInterceptor {
  private readonly logger = new Logger(LoggingInterceptor.name);

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const { method, url, body, user } = request;
    const correlationId = request.headers["x-correlation-id"];
    const startTime = Date.now();

    return next.handle().pipe(
      tap((response) => {
        this.logger.log({
          correlationId,
          method,
          url,
          user: user?.id,
          duration: Date.now() - startTime,
          status: "success"
        });
      }),
      catchError(error => {
        this.logger.error({
          correlationId,
          method,
          url,
          user: user?.id,
          duration: Date.now() - startTime,
          status: "error",
          error: {
            name: error.name,
            message: error.message,
            stack: error.stack
          }
        });
        return throwError(() => error);
      })
    );
  }
}
```

Les principales fonctionnalités de gestion d'erreurs dans NestJS incluent :

1. **Filtres d'Exception Globaux** : Pour une gestion centralisée des erreurs
2. **Business Exceptions** : Pour des erreurs métier typées et structurées
3. **Validation Pipes** : Pour la validation et transformation des données entrantes
4. **Intercepteurs** : Pour le logging et les métriques
5. **Error Boundaries** : Pour une gestion granulaire des erreurs

Cette implémentation suit les meilleures pratiques recommandées :
- Gestion centralisée des erreurs
- Typage fort avec TypeScript
- Logging structuré
- Support des métriques
- Validation robuste des données
- Gestion des erreurs métier
- Traçabilité avec correlationId



## 4. Vue.js (v3.3+)

Vue.js propose une approche complète de la gestion des erreurs avec plusieurs niveaux de contrôle, du global au composant individuel.

### 📝 Configuration Globale des Erreurs

```typescript
// error-handler.ts
import { App, ComponentPublicInstance } from "vue";
import { Router } from "vue-router";
import { ErrorTracker } from "@/services/error-tracker";

interface ErrorInfo {
  component?: ComponentPublicInstance | null;
  props?: Record<string, unknown>;
  file?: string;
  info: string;
  timestamp: number;
}

export class GlobalErrorHandler {
  private errorTracker: ErrorTracker;
  private router: Router;

  constructor(errorTracker: ErrorTracker, router: Router) {
    this.errorTracker = errorTracker;
    this.router = router;
  }

  setupErrorHandler(app: App): void {
    // Gestionnaire d'erreurs global
    app.config.errorHandler = (error, instance, info) => {
      this.handleError(error, {
        component: instance,
        props: instance?.$props,
        info,
        timestamp: Date.now()
      });
    };

    // Gestionnaire d'avertissements (dev only)
    app.config.warnHandler = (msg, instance, trace) => {
      console.warn("[Vue Warning]", {
        message: msg,
        component: instance?.$.type.name,
        trace
      });
    };

    // Gestion des erreurs non capturées
    window.addEventListener("unhandledrejection", (event) => {
      this.handleError(event.reason, {
        info: "Unhandled Promise Rejection",
        timestamp: Date.now()
      });
    });
  }

  private handleError(error: unknown, context: ErrorInfo): void {
    // Log structuré de l'erreur
    console.error("[Vue Error]:", {
      error,
      context,
      url: window.location.href
    });

    // Tracking de l'erreur
    this.errorTracker.capture(error, {
      ...context,
      severity: this.getSeverity(error)
    });

    // Redirection vers la page d'erreur si nécessaire
    if (this.shouldRedirect(error)) {
      this.router.push({
        name: "error",
        params: { code: this.getErrorCode(error) }
      });
    }
  }

  private getSeverity(error: unknown): "low" | "medium" | "high" {
    if (error instanceof TypeError || error instanceof ReferenceError) {
      return "high";
    }
    return "medium";
  }

  private shouldRedirect(error: unknown): boolean {
    // Logique pour déterminer si une redirection est nécessaire
    return error instanceof Error && 
           !(error instanceof ValidationError);
  }

  private getErrorCode(error: unknown): string {
    return error instanceof HttpError ? 
      String(error.statusCode) : 
      "500";
  }
}
```

### 🔄 Composant Error Boundary

```typescript
// components/ErrorBoundary.vue
<script setup lang="ts">
import { ref, onErrorCaptured } from "vue";
import type { Component } from "vue";

interface Props {
  fallback?: Component;
  onError?: (error: unknown) => void;
}

const props = withDefaults(defineProps<Props>(), {
  fallback: () => import("./DefaultErrorFallback.vue")
});

const error = ref<Error | null>(null);
const errorInfo = ref<Record<string, unknown> | null>(null);

onErrorCaptured((err, instance, info) => {
  error.value = err instanceof Error ? err : new Error(String(err));
  errorInfo.value = {
    componentName: instance?.$options?.name,
    info,
    timestamp: Date.now()
  };

  props.onError?.(err);
  
  // Empêche la propagation de l'erreur
  return false;
});

const reset = () => {
  error.value = null;
  errorInfo.value = null;
};
</script>

<template>
  <component 
    :is="fallback" 
    v-if="error" 
    :error="error"
    :error-info="errorInfo"
    @retry="reset"
  />
  <slot v-else />
</template>
```

### 🔄 Composable pour la Gestion d'Erreurs

```typescript
// composables/useErrorHandling.ts
import { ref, watch } from "vue";
import type { Ref } from "vue";

interface ErrorState<T> {
  error: Error | null;
  loading: boolean;
  data: T | null;
}

interface UseErrorHandlingOptions {
  retryCount?: number;
  retryDelay?: number;
  onError?: (error: Error) => void;
}

export function useErrorHandling<T>(
  asyncFn: () => Promise<T>,
  options: UseErrorHandlingOptions = {}
) {
  const state = ref<ErrorState<T>>({
    error: null,
    loading: false,
    data: null
  });

  const retryAttempts = ref(0);
  const { retryCount = 3, retryDelay = 1000, onError } = options;

  const execute = async (): Promise<void> => {
    try {
      state.value.loading = true;
      state.value.error = null;
      state.value.data = await asyncFn();
    } catch (error) {
      state.value.error = error instanceof Error ? 
        error : 
        new Error(String(error));

      if (retryAttempts.value < retryCount) {
        retryAttempts.value++;
        await new Promise(resolve => 
          setTimeout(resolve, retryDelay)
        );
        return execute();
      }

      onError?.(state.value.error);
    } finally {
      state.value.loading = false;
    }
  };

  const reset = () => {
    state.value = {
      error: null,
      loading: false,
      data: null
    };
    retryAttempts.value = 0;
  };

  return {
    ...state,
    execute,
    reset,
    retryAttempts
  };
}

// Exemple d'utilisation
const MyComponent = defineComponent({
  setup() {
    const { error, loading, data, execute } = useErrorHandling(
      async () => {
        const response = await fetch("/api/data");
        if (!response.ok) {
          throw new Error("Failed to fetch data");
        }
        return response.json();
      },
      {
        retryCount: 3,
        onError: (error) => {
          console.error("Failed after 3 retries:", error);
        }
      }
    );

    onMounted(() => {
      execute();
    });

    return { error, loading, data };
  }
});
```

Les principales fonctionnalités de gestion d'erreurs dans Vue 3.3+ incluent :

1. **Gestionnaire d'Erreurs Global** : Configuration au niveau application
2. **Error Boundaries** : Isolation des erreurs par composant
3. **Composables** : Gestion d'erreurs réutilisable
4. **Intégration TypeScript** : Support complet du typage
5. **Retry Mechanism** : Gestion des tentatives de récupération

Cette implémentation suit les meilleures pratiques recommandées :
- Gestion hiérarchique des erreurs
- Support du développement et de la production
- Logging structuré
- Mécanisme de retry intelligent
- Typage strict avec TypeScript
- Composants réutilisables
- Support de l'accessibilité



## 5. Express.js (v4.18+)

Express.js nécessite une approche structurée de la gestion d'erreurs avec ses middlewares. La gestion d'erreurs dans Express est centralisée et permet une grande flexibilité dans le traitement des erreurs.

### 📝 Configuration du Gestionnaire d'Erreurs Global

```typescript
// types/error.types.ts
export interface AppError extends Error {
  status?: number;
  statusCode?: number;
  code?: string;
  details?: Record<string, unknown>;
  isOperational?: boolean;
}

// middleware/error.middleware.ts
import { Request, Response, NextFunction } from "express";
import { Logger } from "@/utils/logger";

export class ErrorMiddleware {
  private readonly logger = new Logger();

  public handle(
    error: AppError,
    req: Request,
    res: Response,
    next: NextFunction
  ): void {
    // Gestion des en-têtes déjà envoyés
    if (res.headersSent) {
      return next(error);
    }

    const statusCode = error.statusCode || error.status || 500;
    const isProduction = process.env.NODE_ENV === "production";

    // Structure de réponse standardisée
    const errorResponse = {
      success: false,
      status: statusCode,
      message: error.message || "Une erreur est survenue",
      ...(error.code && { code: error.code }),
      ...(error.details && { details: error.details }),
      ...(isProduction ? {} : { stack: error.stack })
    };

    // Log structuré de l'erreur
    this.logger.error("Request Error", {
      error: errorResponse,
      request: {
        method: req.method,
        url: req.url,
        params: req.params,
        query: req.query,
        body: req.body,
        headers: {
          correlationId: req.headers["x-correlation-id"],
          userAgent: req.headers["user-agent"]
        },
        user: req.user?.id
      }
    });

    res.status(statusCode).json(errorResponse);
  }
}

// middleware/async.middleware.ts
import { Request, Response, NextFunction } from "express";

type AsyncRequestHandler = (
  req: Request,
  res: Response,
  next: NextFunction
) => Promise<any>;

export const asyncHandler = 
  (fn: AsyncRequestHandler) => 
  (req: Request, res: Response, next: NextFunction): void => {
    Promise.resolve(fn(req, res, next)).catch(next);
  };
```

### 🔄 Gestion des Erreurs Spécifiques

```typescript
// errors/app-error.ts
export class AppError extends Error {
  constructor(
    message: string,
    public statusCode: number,
    public code?: string,
    public details?: Record<string, unknown>
  ) {
    super(message);
    this.name = this.constructor.name;
    this.isOperational = true;
    Error.captureStackTrace(this, this.constructor);
  }

  static badRequest(message: string, details?: Record<string, unknown>): AppError {
    return new AppError(message, 400, "BAD_REQUEST", details);
  }

  static unauthorized(message: string = "Non autorisé"): AppError {
    return new AppError(message, 401, "UNAUTHORIZED");
  }

  static forbidden(message: string = "Accès interdit"): AppError {
    return new AppError(message, 403, "FORBIDDEN");
  }

  static notFound(resource: string): AppError {
    return new AppError(
      `La ressource ${resource} n'existe pas`,
      404,
      "NOT_FOUND"
    );
  }

  static conflict(message: string, details?: Record<string, unknown>): AppError {
    return new AppError(message, 409, "CONFLICT", details);
  }

  static internal(message: string = "Erreur interne du serveur"): AppError {
    return new AppError(message, 500, "INTERNAL_ERROR");
  }
}

// middleware/not-found.middleware.ts
import { Request, Response, NextFunction } from "express";
import { AppError } from "@/errors/app-error";

export const notFoundHandler = (
  req: Request,
  _res: Response,
  next: NextFunction
): void => {
  next(AppError.notFound(`Route ${req.originalUrl}`));
};
```

### 🔄 Configuration de l'Application

```typescript
// app.ts
import express from "express";
import { ErrorMiddleware } from "./middleware/error.middleware";
import { notFoundHandler } from "./middleware/not-found.middleware";

export function createApp() {
  const app = express();
  const errorMiddleware = new ErrorMiddleware();

  // Middlewares de base
  app.use(express.json());
  app.use(express.urlencoded({ extended: true }));

  // Routes
  app.use("/api/v1", apiRoutes);

  // Gestion des routes non trouvées
  app.use(notFoundHandler);

  // Gestionnaire d'erreurs global
  app.use(errorMiddleware.handle.bind(errorMiddleware));

  return app;
}

// server.ts
import { createApp } from "./app";

const app = createApp();
const port = process.env.PORT || 3000;

// Gestion des erreurs non capturées
process.on("uncaughtException", (error: Error) => {
  console.error("Uncaught Exception:", error);
  process.exit(1);
});

process.on("unhandledRejection", (reason: unknown) => {
  console.error("Unhandled Rejection:", reason);
  process.exit(1);
});

const server = app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});

// Arrêt gracieux
process.on("SIGTERM", () => {
  console.log("SIGTERM signal reçu");
  server.close(() => {
    console.log("Serveur arrêté");
    process.exit(0);
  });
});
```

### 🔄 Exemple d'Utilisation dans les Routes

```typescript
// routes/user.routes.ts
import { Router } from "express";
import { asyncHandler } from "@/middleware/async.middleware";
import { AppError } from "@/errors/app-error";
import { validateUser } from "@/validators/user.validator";

const router = Router();

router.post(
  "/users",
  asyncHandler(async (req, res) => {
    const validationResult = await validateUser(req.body);
    
    if (!validationResult.success) {
      throw AppError.badRequest(
        "Données invalides",
        { errors: validationResult.errors }
      );
    }

    const existingUser = await UserService.findByEmail(req.body.email);
    if (existingUser) {
      throw AppError.conflict(
        "Un utilisateur avec cet email existe déjà",
        { email: req.body.email }
      );
    }

    const user = await UserService.create(req.body);
    res.status(201).json({
      success: true,
      data: user
    });
  })
);

export default router;
```

Les principales fonctionnalités de gestion d'erreurs dans Express.js incluent :

1. **Middleware d'Erreurs Global** : Gestion centralisée des erreurs
2. **Erreurs Typées** : Hiérarchie d'erreurs avec codes HTTP appropriés
3. **Gestion Async/Await** : Wrapper pour la gestion des erreurs asynchrones
4. **Logging Structuré** : Format standardisé pour les logs d'erreurs
5. **Arrêt Gracieux** : Gestion propre des signaux de terminaison

Cette implémentation suit les meilleures pratiques recommandées :
- Séparation des responsabilités
- Typage strict avec TypeScript
- Gestion des erreurs opérationnelles vs programmation
- Logging détaillé pour le débogage
- Support de la corrélation des requêtes
- Réponses d'erreur cohérentes
- Sécurité (pas de détails sensibles en production)



## 6. Fastify (v5.1.x)

Fastify propose une approche "all-or-nothing" pour la gestion des erreurs, avec un système robuste de hooks et de gestionnaires d'erreurs.

### 📝 Configuration du Gestionnaire d'Erreurs Global

```typescript
// plugins/error-handler.ts
import { 
  FastifyError, 
  FastifyInstance, 
  FastifyReply, 
  FastifyRequest 
} from "fastify";
import { ZodError } from "zod";
import { BusinessError } from "./errors/business-error";

interface ErrorResponse {
  statusCode: number;
  error: string;
  message: string;
  details?: unknown;
  code?: string;
}

export async function errorHandler(
  fastify: FastifyInstance
): Promise<void> {
  // Gestionnaire d'erreurs personnalisé
  fastify.setErrorHandler(async (
    error: FastifyError | Error,
    request: FastifyRequest,
    reply: FastifyReply
  ) => {
    request.log.error(error);

    // Gestion des erreurs de validation Zod
    if (error instanceof ZodError) {
      return reply.status(400).send({
        statusCode: 400,
        error: "Validation Error",
        message: "Les données fournies sont invalides",
        details: error.issues
      });
    }

    // Gestion des erreurs de validation Fastify
    if ("validation" in error) {
      return reply.status(400).send({
        statusCode: 400,
        error: "Validation Error",
        message: "Les données fournies sont invalides",
        details: error.validation
      });
    }

    // Gestion des erreurs métier
    if (error instanceof BusinessError) {
      const response: ErrorResponse = {
        statusCode: error.statusCode,
        error: error.name,
        message: error.message,
        code: error.code
      };

      if (error.details) {
        response.details = error.details;
      }

      return reply.status(error.statusCode).send(response);
    }

    // Erreur par défaut
    const statusCode = 
      "statusCode" in error ? error.statusCode : 500;

    return reply.status(statusCode).send({
      statusCode,
      error: "Internal Server Error",
      message: process.env.NODE_ENV === "production" 
        ? "Une erreur interne est survenue"
        : error.message
    });
  });

  // Hook pour les erreurs non gérées
  fastify.addHook("onError", async (request, reply, error) => {
    // Logging structuré
    request.log.error({
      err: error,
      requestId: request.id,
      url: request.url,
      method: request.method,
      params: request.params,
      query: request.query,
      body: request.body,
      headers: {
        correlationId: request.headers["x-correlation-id"]
      }
    });
  });
}
```

### 🔄 Erreurs Métier Personnalisées

```typescript
// errors/business-error.ts
export class BusinessError extends Error {
  public readonly statusCode: number;
  public readonly code: string;
  public readonly details?: Record<string, unknown>;
  public readonly isOperational = true;

  constructor(
    message: string,
    statusCode: number,
    code: string,
    details?: Record<string, unknown>
  ) {
    super(message);
    this.name = this.constructor.name;
    this.statusCode = statusCode;
    this.code = code;
    this.details = details;

    Error.captureStackTrace(this, this.constructor);
  }

  static notFound(
    resource: string,
    details?: Record<string, unknown>
  ): BusinessError {
    return new BusinessError(
      `${resource} non trouvé`,
      404,
      'RESOURCE_NOT_FOUND',
      details
    )
  }

  static unauthorized(
    message = "Non autorisé",
    details?: Record<string, unknown>
  ): BusinessError {
    return new BusinessError(
      message,
      401,
      'UNAUTHORIZED',
      details
    )
  }

  static forbidden(
    message = "Accès interdit",
    details?: Record<string, unknown>
  ): BusinessError {
    return new BusinessError(
      message,
      403,
      'FORBIDDEN',
      details
    )
  }
}
```

### 🔄 Configuration du Serveur avec Validation

```typescript
// app.ts
import Fastify, { FastifyInstance } from "fastify";
import { errorHandler } from "./plugins/error-handler";
import { TypeBoxTypeProvider } from "@fastify/type-provider-typebox";
import { Type } from "@sinclair/typebox";

export async function buildServer(): Promise<FastifyInstance> {
  const fastify = Fastify({
    logger: {
      level: process.env.LOG_LEVEL || "info",
      serializers: {
        req(request) {
          return {
            method: request.method,
            url: request.url,
            headers: {
              correlationId: request.headers["x-correlation-id"]
            },
            hostname: request.hostname,
            remoteAddress: request.ip,
            remotePort: request.socket.remotePort
          };
        }
      }
    },
    ajv: {
      customOptions: {
        removeAdditional: "all",
        coerceTypes: true,
        useDefaults: true
      }
    }
  }).withTypeProvider<TypeBoxTypeProvider>();

  // Enregistrement du gestionnaire d'erreurs
  await fastify.register(errorHandler);

  // Exemple de route avec validation
  const UserSchema = Type.Object({
    email: Type.String({ format: "email" }),
    name: Type.String({ minLength: 2 })
  });

  fastify.post("/users", {
    schema: {
      body: UserSchema,
      response: {
        201: Type.Object({
          id: Type.String(),
          email: Type.String(),
          name: Type.String()
        }),
        400: Type.Object({
          statusCode: Type.Number(),
          error: Type.String(),
          message: Type.String()
        })
      }
    }
  }, async (request, reply) => {
    try {
      const user = await createUser(request.body);
      return reply.status(201).send(user);
    } catch (error) {
      if (error.code === "P2002") { // Prisma unique constraint error
        throw new BusinessError(
          "Un utilisateur avec cet email existe déjà",
          409,
          "USER_EXISTS",
          { email: request.body.email }
        );
      }
      throw error;
    }
  });

  return fastify;
}

// server.ts
async function start(): Promise<void> {
  try {
    const server = await buildServer();
    
    await server.listen({ 
      port: Number(process.env.PORT) || 3000,
      host: "0.0.0.0"
    });

    // Gestion de l'arrêt gracieux
    const signals = ["SIGINT", "SIGTERM"];
    for (const signal of signals) {
      process.on(signal, async () => {
        try {
          await server.close();
          process.exit(0);
        } catch (error) {
          server.log.error(error);
          process.exit(1);
        }
      });
    }
  } catch (error) {
    console.error(error);
    process.exit(1);
  }
}

start();
```

Les principales fonctionnalités de gestion d'erreurs dans Fastify incluent :

1. **Gestionnaire d'Erreurs Global** : Pour une gestion centralisée des erreurs
2. **Hooks d'Erreur** : Pour le logging et le monitoring
3. **Validation de Schéma** : Validation automatique des entrées
4. **Erreurs Typées** : Support TypeScript complet
5. **Serialization d'Erreurs** : Formatage cohérent des réponses d'erreur

Cette implémentation suit les meilleures pratiques recommandées :
- Gestion centralisée des erreurs
- Validation des données entrantes
- Logging structuré
- Support de la corrélation des requêtes
- Typage fort avec TypeScript
- Sécurité en production
- Arrêt gracieux du serveur


## 7. AdonisJS (v6.x)

AdonisJS fournit un système sophistiqué de gestion d'erreurs avec des fonctionnalités avancées pour le formatage et le traitement des erreurs.

### 📝 Configuration du Gestionnaire d'Erreurs Global

```typescript
// app/exceptions/handler.ts
import app from '@adonisjs/core/services/app'
import { HttpContext, ExceptionHandler } from '@adonisjs/core/http'
import { LoggerService } from '@adonisjs/core/logger'

export default class Handler extends ExceptionHandler {
  constructor() {
    super(app.container.resolve(LoggerService))
  }

  /**
   * Gestion des erreurs HTTP
   */
  public async handle(error: unknown, ctx: HttpContext) {
    /**
     * Gestion des erreurs de validation
     */
    if (error.code === 'E_VALIDATION_FAILURE') {
      return ctx.response.status(422).send({
        status: 'error',
        code: 'VALIDATION_ERROR',
        message: 'Les données fournies sont invalides',
        errors: error.messages
      })
    }

    /**
     * Gestion des erreurs d'authentification
     */
    if (error.code === 'E_UNAUTHORIZED_ACCESS') {
      return ctx.response.status(401).send({
        status: 'error',
        code: 'UNAUTHORIZED',
        message: 'Authentification requise'
      })
    }

    /**
     * Gestion des erreurs de permission
     */
    if (error.code === 'E_FORBIDDEN_ACCESS') {
      return ctx.response.status(403).send({
        status: 'error',
        code: 'FORBIDDEN',
        message: 'Accès non autorisé'
      })
    }

    /**
     * Gestion des erreurs métier
     */
    if (error instanceof BusinessException) {
      return ctx.response.status(error.status).send({
        status: 'error',
        code: error.code,
        message: error.message,
        ...(error.details && { details: error.details })
      })
    }

    /**
     * Erreur par défaut en production
     */
    if (app.inProduction) {
      return ctx.response.status(500).send({
        status: 'error',
        code: 'INTERNAL_SERVER_ERROR',
        message: 'Une erreur interne est survenue'
      })
    }

    /**
     * Erreur détaillée en développement
     */
    return super.handle(error, ctx)
  }

  /**
   * Rapport d'erreur
   */
  public async report(error: unknown, ctx: HttpContext) {
    // Ne pas logger les erreurs métier
    if (error instanceof BusinessException) {
      return
    }

    // Logging structuré
    this.logger.error({
      error: error instanceof Error ? {
        name: error.name,
        message: error.message,
        stack: error.stack
      } : String(error),
      request: {
        url: ctx.request.url(),
        method: ctx.request.method(),
        headers: {
          correlationId: ctx.request.header('x-correlation-id')
        },
        body: ctx.request.all(),
        user: await ctx.auth.user
      },
      timestamp: new Date().toISOString()
    })
  }
}
```

### 🔄 Exceptions Personnalisées

```typescript
// app/exceptions/business.exception.ts
import { Exception } from '@adonisjs/core/exceptions'
import type { HttpContext } from '@adonisjs/core/http'

export type ErrorCode = 
  | 'RESOURCE_NOT_FOUND'
  | 'VALIDATION_ERROR'
  | 'BUSINESS_RULE_VIOLATION'
  | 'INSUFFICIENT_PERMISSIONS'
  | 'CONFLICT'

export class BusinessException extends Exception {
  constructor(
    message: string,
    public status: number = 400,
    public code: ErrorCode,
    public details?: Record<string, unknown>
  ) {
    super(message, { status, code })
  }

  /**
   * Méthodes de fabrique pour les erreurs courantes
   */
  static notFound(
    resource: string,
    details?: Record<string, unknown>
  ): BusinessException {
    return new BusinessException(
      `${resource} introuvable`,
      404,
      'RESOURCE_NOT_FOUND',
      details
    )
  }

  static validationError(
    message: string,
    details: Record<string, unknown>
  ): BusinessException {
    return new BusinessException(
      message,
      422,
      'VALIDATION_ERROR',
      details
    )
  }

  static businessRuleViolation(
    message: string,
    details?: Record<string, unknown>
  ): BusinessException {
    return new BusinessException(
      message,
      400,
      'BUSINESS_RULE_VIOLATION',
      details
    )
  }

  /**
   * Gestion contextuelle de l'erreur
   */
  public async handle(error: this, ctx: HttpContext) {
    return ctx.response.status(error.status).send({
      status: 'error',
      code: error.code,
      message: error.message,
      ...(error.details && { details: error.details })
    })
  }
}
```

### 🔄 Middleware de Validation

```typescript
// app/middleware/validate.ts
import { HttpContext } from '@adonisjs/core/http'
import { validator } from '@adonisjs/core/validator'
import { BusinessException } from '#exceptions/business.exception'

export default class ValidateMiddleware {
  public async handle(
    ctx: HttpContext,
    next: () => Promise<void>,
    schema: any
  ) {
    try {
      const validated = await validator.validate({
        schema: schema,
        data: ctx.request.all()
      })

      ctx.request.updateBody(validated)
      await next()
    } catch (error) {
      if (error.code === 'E_VALIDATION_FAILURE') {
        throw BusinessException.validationError(
          'Données invalides',
          { errors: error.messages }
        )
      }
      throw error
    }
  }
}

// Exemple d'utilisation dans une route
import { schema } from '@adonisjs/core/validator'

Route.post('users', async ({ request }) => {
  const userSchema = schema.create({
    email: schema.string({ trim: true }, [
      rules.email(),
      rules.unique({ table: 'users', column: 'email' })
    ]),
    password: schema.string({}, [
      rules.minLength(8)
    ])
  })

  await request.validate({ schema: userSchema })
  // ... logique de création d'utilisateur
})
```

Les principales fonctionnalités de gestion d'erreurs dans AdonisJS v6 incluent :

1. **Gestionnaire d'Exceptions Global** : Pour une gestion centralisée des erreurs
2. **Exceptions Personnalisées** : Pour des erreurs métier typées
3. **Validation Intégrée** : Système robuste de validation des données
4. **Logging Structuré** : Format standardisé pour les logs d'erreurs
5. **Gestion Contextuelle** : Traitement des erreurs adapté au contexte

Cette implémentation suit les meilleures pratiques recommandées :
- Séparation des responsabilités
- Typage fort avec TypeScript
- Validation robuste des données
- Logging structuré
- Support de la corrélation des requêtes
- Sécurité en production
- Messages d'erreur contextuels



## 8. Nuxt.js (v3.10+)

Nuxt.js combine la gestion d'erreurs de Vue.js avec des fonctionnalités avancées pour le SSR, le développement universel et les composants serveur.

### 📝 Configuration Globale des Erreurs

```typescript
// plugins/error-handler.ts
import { defineNuxtPlugin } from "#app";
import { useErrorStore } from "~/stores/error";
import { ErrorTracker } from "~/utils/error-tracker";

export default defineNuxtPlugin((nuxtApp) => {
  const errorStore = useErrorStore();
  const config = useRuntimeConfig();

  // Gestionnaire d'erreurs global
  nuxtApp.vueApp.config.errorHandler = (error, instance, info) => {
    const errorContext = {
      componentName: instance?.$options?.name,
      info,
      environment: process.client ? "client" : "server",
      timestamp: new Date().toISOString(),
      route: useRoute().fullPath
    };

    // Tracking des erreurs
    ErrorTracker.capture(error, {
      ...errorContext,
      severity: getSeverityLevel(error)
    });

    // Mise à jour du store d'erreurs
    errorStore.setError({
      message: error.message,
      code: error.code,
      context: errorContext
    });

    // Logging différencié client/serveur
    if (process.client) {
      console.error("[Client Error]", { error, context: errorContext });
    } else {
      console.error("[Server Error]", { error, context: errorContext });
    }
  };

  // Gestion des erreurs de rendu
  nuxtApp.hook("vue:error", (error, instance, info) => {
    console.error("[Vue Render Error]", error);
  });

  // Gestion des erreurs API
  nuxtApp.hook("app:error", (error) => {
    console.error("[App Error]", error);
  });
});

// utils/error-severity.ts
export function getSeverityLevel(error: unknown): "low" | "medium" | "high" {
  if (error instanceof TypeError || error instanceof ReferenceError) {
    return "high";
  }
  if (error instanceof HttpError) {
    return error.statusCode >= 500 ? "high" : "medium";
  }
  return "medium";
}
```

### 🔄 Composant d'Erreur Global

```typescript
// error.vue
<script lang="ts" setup>
import { useError } from "#app";
import { useErrorStore } from "~/stores/error";

interface ErrorProps {
  error: {
    statusCode: number;
    statusMessage?: string;
    message?: string;
    stack?: string;
    url?: string;
  };
}

const props = defineProps<ErrorProps>();
const errorStore = useErrorStore();

const handleError = async () => {
  // Réinitialisation de l'erreur
  await clearError({ redirect: "/" });
  errorStore.clearError();
};

// Tracking de l'erreur
onMounted(() => {
  if (props.error) {
    errorStore.trackError({
      code: props.error.statusCode,
      message: props.error.statusMessage || props.error.message,
      url: props.error.url
    });
  }
});
</script>

<template>
  <div class="error-page">
    <div class="error-content">
      <h1 v-if="error.statusCode === 404">
        Page non trouvée
      </h1>
      <h1 v-else>
        Une erreur est survenue
      </h1>

      <div class="error-details" v-if="error.statusCode !== 404">
        <p>{{ error.message || error.statusMessage }}</p>
        <pre v-if="isDev">{{ error.stack }}</pre>
      </div>

      <div class="error-actions">
        <button @click="handleError">
          Retour à l'accueil
        </button>
      </div>
    </div>
  </div>
</template>
```

### 🔄 Gestionnaire d'Erreurs API

```typescript
// server/middleware/error-handler.ts
import { H3Error } from "h3";
import { ErrorResponse } from "~/types/api";

export default defineEventHandler((event) => {
  return new Promise((resolve) => {
    event.handle().then(resolve).catch((error) => {
      console.error("[API Error]", error);

      // Construction de la réponse d'erreur
      const response: ErrorResponse = {
        statusCode: error.statusCode || 500,
        message: error.message || "Une erreur est survenue",
        timestamp: new Date().toISOString()
      };

      // Ajout des détails en développement
      if (process.dev) {
        response.stack = error.stack;
        response.details = error.details;
      }

      // Envoi de la réponse
      event.node.res.statusCode = response.statusCode;
      event.node.res.setHeader("Content-Type", "application/json");
      event.node.res.end(JSON.stringify(response));
    });
  });
});

// server/api/users.post.ts
export default defineEventHandler(async (event) => {
  try {
    const body = await readBody(event);
    
    // Validation avec Zod
    const validatedData = UserSchema.safeParse(body);
    if (!validatedData.success) {
      throw createError({
        statusCode: 400,
        message: "Données invalides",
        data: validatedData.error.issues
      });
    }

    // Création de l'utilisateur
    const user = await createUser(validatedData.data);
    return user;
  } catch (error) {
    if (error instanceof PrismaClientKnownRequestError) {
      if (error.code === "P2002") {
        throw createError({
          statusCode: 409,
          message: "Un utilisateur avec cet email existe déjà"
        });
      }
    }
    throw error;
  }
});
```

### 🔄 Store de Gestion d'Erreurs

```typescript
// stores/error.ts
import { defineStore } from "pinia";

interface ErrorState {
  current: ErrorInfo | null;
  history: ErrorInfo[];
}

interface ErrorInfo {
  message: string;
  code?: string | number;
  context?: Record<string, unknown>;
  timestamp: string;
}

export const useErrorStore = defineStore("error", {
  state: (): ErrorState => ({
    current: null,
    history: []
  }),

  actions: {
    setError(error: Omit<ErrorInfo, "timestamp">) {
      const errorInfo: ErrorInfo = {
        ...error,
        timestamp: new Date().toISOString()
      };

      this.current = errorInfo;
      this.history.push(errorInfo);

      // Limite l'historique à 10 erreurs
      if (this.history.length > 10) {
        this.history.shift();
      }
    },

    clearError() {
      this.current = null;
    },

    trackError(error: ErrorInfo) {
      // Intégration avec un service de tracking
      useErrorTracker().track(error);
    }
  },

  getters: {
    hasError: (state) => !!state.current,
    latestErrors: (state) => state.history.slice(-5)
  }
});
```

Les principales fonctionnalités de gestion d'erreurs dans Nuxt 3 incluent :

1. **Gestion Universelle** : Support des erreurs côté client et serveur
2. **Composants d'Erreur** : Pages d'erreur personnalisables
3. **Middleware d'Erreurs** : Gestion des erreurs API
4. **State Management** : Gestion d'état des erreurs avec Pinia
5. **Error Boundaries** : Isolation des erreurs par composant

Cette implémentation suit les meilleures pratiques recommandées :
- Architecture isomorphe
- Typage strict avec TypeScript
- Gestion d'état centralisée
- Logging structuré
- Support du SSR
- Tracking des erreurs
- Messages d'erreur contextuels

# 🏗️ Gestion d'Erreurs dans Différentes Architectures


� La gestion des erreurs varie considérablement selon l'architecture choisie, chaque approche architecturale apportant ses propres patterns et contraintes. Cette diversité reflète la nécessité d'adapter la gestion d'erreurs aux spécificités et aux objectifs de chaque style architectural.

🔄 Chaque architecture propose une façon unique d'organiser la gestion d'erreurs :
- 🏛️ **Couches et Responsabilités** : Séparation claire des préoccupations
- 🛡️ **Isolation des Erreurs** : Protection des différentes parties du système
- 🔌 **Communication** : Gestion des erreurs entre les composants
- 📊 **Traçabilité** : Suivi et monitoring des erreurs à travers l'architecture

![Gestion d'erreurs dans différentes architectures](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/different-architectures.svg)

✨ Les avantages d'une gestion d'erreurs adaptée à l'architecture :
- 🎯 Meilleure maintenabilité du code
- 🛡️ Isolation plus efficace des problèmes
- 📈 Facilité de debugging et monitoring
- 🔄 Cohérence dans le traitement des erreurs
- 💡 Clarté des responsabilités

![Avantages de la gestion d'erreurs dans différentes architectures](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/avantage-architectures.svg)

> 🤔 Chaque architecture apporte sa propre vision de la gestion d'erreurs, reflétant ses principes fondamentaux et ses objectifs spécifiques.


## 📊 Correspondance entre Approches et Architectures

| Architecture | Approches de Gestion d'Erreurs | Correspondance les approches |
|-------------|--------------------------------|-------------------------------------|
| MVC | • Erreurs par couche (Model/View/Controller)<br>• Validation dans le modèle<br>• Pattern Result/Either<br>• Middleware d'erreurs centralisé | • Custom Error Classes<br>• Try/Catch traditionnel<br>• Result/Option Pattern<br>• Error Cause Chain |
| Hexagonale | • Erreurs par couche (Domain/Application/Infrastructure)<br>• Ports & Adapters pour les erreurs<br>• Either pour les résultats<br>• Erreurs métier dans le domaine | • Either Pattern<br>• Custom Error Classes<br>• DI Error Handler<br>• Result/Option Pattern |
| Clean Architecture | • Erreurs spécifiques par couche<br>• Value Objects pour validation<br>• Pattern Result<br>• Use Cases avec Either | • Custom Error Classes<br>• Either Pattern<br>• Result/Option Pattern<br>• DI Error Handler |
| Event-Driven | • Erreurs événementielles<br>• Dead Letter Queue<br>• Retry Pattern<br>• Error Events | • Error Cause Chain<br>• Custom Error Classes<br>• Result/Option Pattern<br>• Callbacks (style Node.js) |
| CQRS | • Erreurs séparées Commands/Queries<br>• Validation des commandes<br>• Gestion de concurrence<br>• Cache pour les requêtes | • Custom Error Classes<br>• Result/Option Pattern<br>• DI Error Handler<br>• Validation Pattern |
| Microservices | • Circuit Breaker<br>• Bulkhead Pattern<br>• Retry avec backoff<br>• Distributed Tracing | • Error Cause Chain<br>• DI Error Handler<br>• Custom Error Classes<br>• Result/Option Pattern |
| Serverless | • Erreurs par fonction<br>• Dead Letter Queues<br>• Timeouts<br>• Cold Start Handling | • Custom Error Classes<br>• Try/Catch traditionnel<br>• Result/Option Pattern<br>• Error Cause Chain |
| DDD | • Erreurs dans le langage ubiquitaire<br>• Validation au niveau domaine<br>• Result pour les opérations<br>• Erreurs par contexte borné | • Custom Error Classes<br>• Either Pattern<br>• Result/Option Pattern<br>• DI Error Handler |
| Reactive | • Erreurs dans les flux<br>• Retry avec backoff<br>• Error Boundaries<br>• Error Streams | • Result/Option Pattern<br>• Error Cause Chain<br>• Custom Error Classes<br>• Either Pattern |


**🔍 Observations clés :**

Patterns Communs :
- Custom Error Classes est utilisé dans toutes les architectures
- Result/Option Pattern est très répandu
- Either Pattern est privilégié dans les architectures fonctionnelles
  

Spécificités par Architecture :
- MVC : Focus sur la séparation des responsabilités
- Hexagonale : Isolation du domaine
- Clean : Séparation stricte des couches
- Event-Driven : Gestion asynchrone
- CQRS : Séparation lecture/écriture
- Microservices : Résilience distribuée
- Serverless : Gestion des contraintes cloud
- DDD : Erreurs métier
- Reactive : Gestion des flux
  

Tendances :
- Combinaison de plusieurs approches
- Typage fort avec TypeScript
- Logging structuré
- Traçabilité des erreurs
- Gestion contextuelle

![Tendances de la gestion d'erreurs dans différentes architectures](https://raw.githubusercontent.com/giak/design-patterns-typescript/c8cb4e600ed325d3a9856434db5df7d8aa4bd7c9/src/docs/article/errorHandlers/tendances-architectures.svg)

## 1. Architecture MVC

Dans l'architecture MVC (Model-View-Controller), la gestion d'erreurs est stratifiée selon les responsabilités de chaque couche.

### 📝 Exemple Simple

```typescript
// types/errors.ts
export class ValidationError extends Error {
  constructor(public readonly errors: Record<string, string[]>) {
    super("Validation failed");
    this.name = "ValidationError";
  }
}

export class NotFoundError extends Error {
  constructor(resource: string) {
    super(`${resource} not found`);
    this.name = "NotFoundError";
  }
}

// models/user.model.ts
class UserModel {
  async findById(id: string): Promise<User> {
    const user = await db.users.findUnique({ where: { id } });
    if (!user) {
      throw new NotFoundError("User");
    }
    return user;
  }

  async create(data: CreateUserDTO): Promise<User> {
    // Validation simple
    if (!data.email || !data.password) {
      throw new ValidationError({
        email: ["Email is required"],
        password: ["Password is required"]
      });
    }

    return await db.users.create({ data });
  }
}

// controllers/user.controller.ts
class UserController {
  constructor(private userModel: UserModel) {}

  async getUser(req: Request, res: Response) {
    try {
      const user = await this.userModel.findById(req.params.id);
      res.json(user);
    } catch (error) {
      if (error instanceof NotFoundError) {
        res.status(404).json({ error: error.message });
      } else {
        res.status(500).json({ error: "Internal server error" });
      }
    }
  }

  async createUser(req: Request, res: Response) {
    try {
      const user = await this.userModel.create(req.body);
      res.status(201).json(user);
    } catch (error) {
      if (error instanceof ValidationError) {
        res.status(400).json({ errors: error.errors });
      } else {
        res.status(500).json({ error: "Internal server error" });
      }
    }
  }
}
```

### 🔄 Exemple Avancé

```typescript
// types/result.ts
export type Result<T, E = Error> = Success<T> | Failure<E>;

export class Success<T> {
  readonly isSuccess = true;
  readonly isFailure = false;
  constructor(readonly value: T) {}
}

export class Failure<E> {
  readonly isSuccess = false;
  readonly isFailure = true;
  constructor(readonly error: E) {}
}

// models/advanced-user.model.ts
interface UserValidationError {
  field: string;
  code: string;
  message: string;
}

class AdvancedUserModel {
  private validator: UserValidator;
  private repository: UserRepository;
  private eventEmitter: EventEmitter;

  constructor(
    validator: UserValidator,
    repository: UserRepository,
    eventEmitter: EventEmitter
  ) {
    this.validator = validator;
    this.repository = repository;
    this.eventEmitter = eventEmitter;
  }

  async create(data: CreateUserDTO): Promise<Result<User, UserValidationError[]>> {
    // Validation complexe
    const validationResult = await this.validator.validate(data);
    if (!validationResult.isSuccess) {
      return validationResult;
    }

    try {
      // Création avec hooks et événements
      const user = await this.repository.transaction(async (trx) => {
        const user = await this.repository.create(data, trx);
        
        // Événements post-création
        await this.eventEmitter.emit("user.created", user);
        
        return user;
      });

      return new Success(user);
    } catch (error) {
      // Log détaillé de l'erreur
      logger.error("User creation failed", {
        data,
        error,
        timestamp: new Date()
      });

      return new Failure([{
        field: "general",
        code: "CREATION_FAILED",
        message: "Failed to create user"
      }]);
    }
  }
}

// controllers/advanced-user.controller.ts
class AdvancedUserController {
  constructor(
    private userModel: AdvancedUserModel,
    private errorHandler: ErrorHandler
  ) {}

  async createUser(req: Request, res: Response, next: NextFunction) {
    const correlationId = req.headers["x-correlation-id"];
    const requestContext = {
      correlationId,
      userId: req.user?.id,
      timestamp: new Date()
    };

    try {
      const result = await this.userModel.create(req.body);

      if (result.isSuccess) {
        // Métriques et logging
        metrics.increment("user.creation.success");
        logger.info("User created successfully", {
          userId: result.value.id,
          context: requestContext
        });

        return res.status(201).json({
          success: true,
          data: result.value
        });
      }

      // Gestion structurée des erreurs de validation
      metrics.increment("user.creation.validation_error");
      logger.warn("User validation failed", {
        errors: result.error,
        context: requestContext
      });

      return res.status(400).json({
        success: false,
        errors: result.error.map(err => ({
          field: err.field,
          message: err.message
        }))
      });
    } catch (error) {
      // Gestion centralisée des erreurs avec contexte
      return this.errorHandler.handle(error, {
        req,
        res,
        next,
        context: {
          operation: "createUser",
          ...requestContext
        }
      });
    }
  }
}

// middleware/error-handler.middleware.ts
class ErrorHandler {
  handle(error: unknown, context: ErrorContext) {
    const { req, res, next, context: errorContext } = context;

    // Log structuré de l'erreur
    logger.error("Request failed", {
      error,
      context: errorContext
    });

    // Métriques
    metrics.increment("error", {
      type: error.constructor.name
    });

    // Réponse appropriée selon le type d'erreur
    if (error instanceof ValidationError) {
      return res.status(400).json({
        success: false,
        errors: error.errors
      });
    }

    if (error instanceof NotFoundError) {
      return res.status(404).json({
        success: false,
        error: error.message
      });
    }

    // Erreur par défaut
    return res.status(500).json({
      success: false,
      error: "An unexpected error occurred"
    });
  }
}
```

Cette implémentation MVC montre :

**Exemple Simple :**
- Gestion basique des erreurs avec types d'erreurs personnalisés
- Validation simple dans le modèle
- Gestion des erreurs HTTP dans le contrôleur

**Exemple Avancé :**
- Pattern Result pour une gestion type-safe des erreurs
- Validation complexe avec règles métier
- Gestion transactionnelle
- Événements et hooks
- Logging structuré
- Métriques
- Gestion du contexte de requête
- Middleware d'erreurs centralisé

## 2. Architecture Hexagonale (Ports & Adapters)

L'architecture hexagonale (ou "Ports & Adapters") propose une approche élégante de la gestion d'erreurs en séparant clairement les erreurs par couche et en utilisant des ports pour définir les contrats d'erreur.

### 📝 Exemple Simple

```typescript
// domain/errors/domain-errors.ts
export namespace DomainErrors {
  export class ValidationError extends Error {
    constructor(message: string) {
      super(message);
      this.name = "ValidationError";
    }
  }

  export class BusinessRuleError extends Error {
    constructor(message: string) {
      super(message);
      this.name = "BusinessRuleError";
    }
  }
}

// domain/models/user.ts
export class User {
  private constructor(
    public readonly email: string,
    public readonly name: string
  ) {}

  static create(data: { email: string; name: string }): Either<DomainErrors.ValidationError, User> {
    if (!this.isValidEmail(data.email)) {
      return Left(new DomainErrors.ValidationError("Email invalide"));
    }
    
    if (!data.name || data.name.length < 2) {
      return Left(new DomainErrors.ValidationError("Le nom doit contenir au moins 2 caractères"));
    }

    return Right(new User(data.email, data.name));
  }

  private static isValidEmail(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }
}

// ports/user-repository.port.ts
export interface UserRepositoryPort {
  save(user: User): Promise<Either<RepositoryError, User>>;
  findByEmail(email: string): Promise<Either<RepositoryError, User | null>>;
}

// adapters/postgres-user-repository.ts
export class PostgresUserRepository implements UserRepositoryPort {
  async save(user: User): Promise<Either<RepositoryError, User>> {
    try {
      const result = await this.client.query(
        "INSERT INTO users (email, name) VALUES ($1, $2) RETURNING *",
        [user.email, user.name]
      );
      return Right(this.toDomain(result.rows[0]));
    } catch (error) {
      return Left(new RepositoryError("Erreur lors de la sauvegarde", error));
    }
  }
}
```

### 🔄 Exemple Avancé

```typescript
// application/ports/primary/create-user.port.ts
interface CreateUserPort {
  execute(command: CreateUserCommand): Promise<Either<ApplicationError, User>>;
}

// application/ports/secondary/user-repository.port.ts
interface UserRepositoryPort {
  save(user: User): Promise<Either<RepositoryError, User>>;
  findByEmail(email: string): Promise<Either<RepositoryError, User | null>>;
}

// application/ports/secondary/email-service.port.ts
interface EmailServicePort {
  sendWelcomeEmail(user: User): Promise<Either<EmailError, void>>;
}

// application/errors/application-errors.ts
export namespace ApplicationErrors {
  export class UserAlreadyExistsError extends Error {
    constructor(email: string) {
      super(`Un utilisateur avec l'email ${email} existe déjà`);
      this.name = "UserAlreadyExistsError";
    }
  }

  export class EmailServiceError extends Error {
    constructor(message: string, public readonly cause: Error) {
      super(message);
      this.name = "EmailServiceError";
    }
  }
}

// application/use-cases/create-user.use-case.ts
export class CreateUserUseCase implements CreateUserPort {
  constructor(
    private readonly userRepository: UserRepositoryPort,
    private readonly emailService: EmailServicePort,
    private readonly logger: LoggerPort
  ) {}

  async execute(command: CreateUserCommand): Promise<Either<ApplicationError, User>> {
    // Logging de la commande
    this.logger.info("Création d'utilisateur", { command });

    // Validation du domaine
    const userOrError = User.create({
      email: command.email,
      name: command.name
    });

    if (userOrError.isLeft()) {
      return Left(userOrError.value);
    }

    // Vérification de l'unicité
    const existingUserOrError = await this.userRepository.findByEmail(command.email);
    
    if (existingUserOrError.isRight() && existingUserOrError.value) {
      return Left(new ApplicationErrors.UserAlreadyExistsError(command.email));
    }

    // Sauvegarde de l'utilisateur
    const savedUserOrError = await this.userRepository.save(userOrError.value);
    
    if (savedUserOrError.isLeft()) {
      return Left(savedUserOrError.value);
    }

    // Envoi de l'email de bienvenue
    const emailResult = await this.emailService.sendWelcomeEmail(savedUserOrError.value);
    
    if (emailResult.isLeft()) {
      this.logger.warn("Échec de l'envoi de l'email de bienvenue", {
        userId: savedUserOrError.value.id,
        error: emailResult.value
      });
      // On continue malgré l'erreur d'email
    }

    return Right(savedUserOrError.value);
  }
}

// infrastructure/adapters/postgres-user-repository.adapter.ts
export class PostgresUserRepositoryAdapter implements UserRepositoryPort {
  constructor(
    private readonly client: Pool,
    private readonly logger: LoggerPort
  ) {}

  async save(user: User): Promise<Either<RepositoryError, User>> {
    const trx = await this.client.connect();
    
    try {
      await trx.query('BEGIN');
      
      const result = await trx.query(
        `INSERT INTO users (email, name) 
         VALUES ($1, $2) 
         RETURNING *`,
        [user.email, user.name]
      );

      await trx.query('COMMIT');
      
      return Right(this.toDomain(result.rows[0]));
    } catch (error) {
      await trx.query('ROLLBACK');
      
      this.logger.error("Erreur lors de la sauvegarde de l'utilisateur", {
        error,
        user
      });

      return Left(new RepositoryError(
        "Erreur lors de la sauvegarde",
        error
      ));
    } finally {
      trx.release();
    }
  }
}

// infrastructure/adapters/rest-api/controllers/create-user.controller.ts
export class CreateUserController {
  constructor(private readonly createUser: CreateUserPort) {}

  async handle(req: Request, res: Response): Promise<void> {
    const result = await this.createUser.execute({
      email: req.body.email,
      name: req.body.name
    });

    if (result.isLeft()) {
      const error = result.value;

      switch (error.constructor) {
        case DomainErrors.ValidationError:
          res.status(400).json({
            type: "VALIDATION_ERROR",
            message: error.message
          });
          break;
        
        case ApplicationErrors.UserAlreadyExistsError:
          res.status(409).json({
            type: "CONFLICT",
            message: error.message
          });
          break;
        
        default:
          res.status(500).json({
            type: "SERVER_ERROR",
            message: "Une erreur interne est survenue"
          });
      }
      return;
    }

    res.status(201).json(result.value);
  }
}
```

Cette implémentation hexagonale montre :

**Points Clés :**
- 🎯 Séparation claire des erreurs par couche (domaine, application, infrastructure)
- 🔄 Utilisation du pattern Either pour la gestion type-safe des erreurs
- 🔌 Ports définissant les contrats d'erreur
- 🛡️ Adapters implémentant la gestion d'erreurs spécifique
- 📝 Logging contextuel des erreurs
- 🔍 Traçabilité des erreurs à travers les couches

**Avantages :**
- ✨ Code plus maintenable et testable
- 🎯 Erreurs typées et prévisibles
- 🔄 Gestion cohérente des erreurs
- 🛡️ Isolation des préoccupations
- 📊 Facilité de monitoring et debugging

**Bonnes Pratiques :**
1. Définir des types d'erreurs spécifiques par couche
2. Utiliser Either pour la gestion fonctionnelle des erreurs
3. Logger les erreurs avec contexte
4. Implémenter une stratégie de rollback cohérente
5. Centraliser la transformation des erreurs en réponses HTTP

## 3. Clean Architecture

La Clean Architecture exige une séparation stricte des responsabilités et une gestion d'erreurs spécifique à chaque couche.

### 📝 Exemple Simple

```typescript
// domain/errors/domain-error.ts
export abstract class DomainError extends Error {
  constructor(message: string) {
    super(message);
    this.name = this.constructor.name;
  }
}

export class InvalidEmailError extends DomainError {
  constructor(email: string) {
    super(`L'email "${email}" n'est pas valide`);
  }
}

export class InvalidPasswordError extends DomainError {
  constructor() {
    super("Le mot de passe doit contenir au moins 8 caractères");
  }
}

// domain/entities/user.entity.ts
export class User {
  private constructor(
    public readonly email: string,
    public readonly password: string
  ) {}

  static create(params: {
    email: string;
    password: string;
  }): Either<DomainError, User> {
    if (!this.isValidEmail(params.email)) {
      return Left(new InvalidEmailError(params.email));
    }

    if (!this.isValidPassword(params.password)) {
      return Left(new InvalidPasswordError());
    }

    return Right(new User(params.email, params.password));
  }

  private static isValidEmail(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  private static isValidPassword(password: string): boolean {
    return password.length >= 8;
  }
}

// application/use-cases/create-user.use-case.ts
export class CreateUserUseCase {
  constructor(private userRepository: UserRepository) {}

  async execute(request: CreateUserRequest): Promise<Either<Error, User>> {
    const userOrError = User.create(request);

    if (userOrError.isLeft()) {
      return Left(userOrError.value);
    }

    return await this.userRepository.save(userOrError.value);
  }
}
```

### 🔄 Exemple Avancé

```typescript
// domain/errors/index.ts
export namespace DomainErrors {
  export class ValidationError extends Error {
    constructor(message: string) {
      super(message);
      this.name = "ValidationError";
    }
  }

  export class BusinessRuleError extends Error {
    constructor(message: string) {
      super(message);
      this.name = "BusinessRuleError";
    }
  }

  export class EntityNotFoundError extends Error {
    constructor(entity: string, id: string) {
      super(`${entity} with id ${id} not found`);
      this.name = "EntityNotFoundError";
    }
  }
}

// application/errors/index.ts
export namespace ApplicationErrors {
  export class UseCaseError extends Error {
    constructor(message: string, public readonly cause?: Error) {
      super(message);
      this.name = "UseCaseError";
    }
  }

  export class AuthorizationError extends Error {
    constructor(message: string) {
      super(message);
      this.name = "AuthorizationError";
    }
  }
}

// infrastructure/errors/index.ts
export namespace InfrastructureErrors {
  export class DatabaseError extends Error {
    constructor(message: string, public readonly cause: Error) {
      super(message);
      this.name = "DatabaseError";
    }
  }

  export class ExternalServiceError extends Error {
    constructor(service: string, message: string, public readonly cause: Error) {
      super(`${service}: ${message}`);
      this.name = "ExternalServiceError";
    }
  }
}

// domain/value-objects/email.vo.ts
export class Email {
  private constructor(private readonly value: string) {}

  static create(email: string): Either<DomainErrors.ValidationError, Email> {
    if (!this.isValid(email)) {
      return Left(new DomainErrors.ValidationError(
        `L'email "${email}" n'est pas valide`
      ));
    }
    return Right(new Email(email));
  }

  private static isValid(email: string): boolean {
    return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
  }

  toString(): string {
    return this.value;
  }
}

// application/use-cases/register-user/register-user.use-case.ts
interface RegisterUserDTO {
  email: string;
  password: string;
  name: string;
}

export class RegisterUserUseCase implements UseCase<RegisterUserDTO, User> {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly passwordHasher: PasswordHasher,
    private readonly emailService: EmailService,
    private readonly logger: Logger
  ) {}

  async execute(request: RegisterUserDTO): Promise<Either<Error, User>> {
    this.logger.info("Début de l'inscription utilisateur", { email: request.email });

    // Création de l'email (Value Object)
    const emailOrError = Email.create(request.email);
    if (emailOrError.isLeft()) {
      return Left(emailOrError.value);
    }

    // Vérification de l'unicité de l'email
    const existingUser = await this.userRepository.findByEmail(emailOrError.value);
    if (existingUser.isRight() && existingUser.value) {
      return Left(new ApplicationErrors.UseCaseError(
        "Un utilisateur avec cet email existe déjà"
      ));
    }

    // Création de l'entité utilisateur
    const userOrError = User.create({
      email: emailOrError.value,
      password: await this.passwordHasher.hash(request.password),
      name: request.name
    });

    if (userOrError.isLeft()) {
      return Left(userOrError.value);
    }

    // Sauvegarde de l'utilisateur
    const savedUserOrError = await this.userRepository.save(userOrError.value);
    if (savedUserOrError.isLeft()) {
      return Left(new ApplicationErrors.UseCaseError(
        "Erreur lors de la sauvegarde de l'utilisateur",
        savedUserOrError.value
      ));
    }

    // Envoi de l'email de bienvenue
    const emailResult = await this.emailService.sendWelcomeEmail(savedUserOrError.value);
    if (emailResult.isLeft()) {
      this.logger.warn("Échec de l'envoi de l'email de bienvenue", {
        userId: savedUserOrError.value.id,
        error: emailResult.value
      });
      // On continue malgré l'erreur d'email
    }

    this.logger.info("Inscription utilisateur réussie", {
      userId: savedUserOrError.value.id
    });

    return Right(savedUserOrError.value);
  }
}

// infrastructure/http/controllers/register-user.controller.ts
export class RegisterUserController {
  constructor(
    private readonly registerUser: RegisterUserUseCase,
    private readonly presenter: RegisterUserPresenter
  ) {}

  async handle(req: Request, res: Response): Promise<void> {
    try {
      const result = await this.registerUser.execute({
        email: req.body.email,
        password: req.body.password,
        name: req.body.name
      });

      if (result.isLeft()) {
        const error = result.value;
        
        switch (error.constructor) {
          case DomainErrors.ValidationError:
            res.status(400).json(this.presenter.validationError(error));
            break;

          case ApplicationErrors.UseCaseError:
            if (error.message.includes("existe déjà")) {
              res.status(409).json(this.presenter.conflict(error));
            } else {
              res.status(400).json(this.presenter.useCaseError(error));
            }
            break;

          case InfrastructureErrors.DatabaseError:
            res.status(503).json(this.presenter.serviceUnavailable(error));
            break;

          default:
            res.status(500).json(this.presenter.internalError(error));
        }
        return;
      }

      res.status(201).json(this.presenter.success(result.value));
    } catch (error) {
      res.status(500).json(this.presenter.internalError(error));
    }
  }
}
```

Cette implémentation Clean Architecture montre :

**Points Clés :**
- 🎯 Erreurs spécifiques à chaque couche (Domain, Application, Infrastructure)
- 🔄 Utilisation de Value Objects pour la validation
- 🛡️ Gestion des erreurs métier dans le domaine
- 📝 Logging contextuel à chaque étape
- 🔌 Interfaces claires pour les dépendances externes

**Avantages :**
- ✨ Séparation claire des responsabilités
- 🎯 Erreurs typées et prévisibles
- 🔄 Flux de données unidirectionnel
- 🛡️ Domaine protégé des détails d'implémentation
- 📊 Facilité de test et de maintenance

**Bonnes Pratiques :**
1. Validation au niveau du domaine
2. Erreurs spécifiques par couche
3. Logging contextuel
4. Gestion des cas d'erreur explicite
5. Présentation des erreurs adaptée au client

## 4. Event-Driven Architecture

Dans une architecture événementielle, la gestion d'erreurs doit tenir compte des événements asynchrones et des différents patterns de communication entre les services.

### 📝 Exemple Simple

```typescript
// types/events.ts
interface BaseEvent {
  id: string;
  timestamp: Date;
  type: string;
}

interface ErrorEvent extends BaseEvent {
  type: "error.occurred";
  error: {
    name: string;
    message: string;
    stack?: string;
    code?: string;
  };
  context: {
    service: string;
    operation: string;
    correlationId?: string;
  };
}

// handlers/error-event.handler.ts
class ErrorEventHandler {
  constructor(
    private readonly logger: Logger,
    private readonly metrics: MetricsService
  ) {}

  async handle(event: ErrorEvent): Promise<void> {
    // Log l'erreur
    this.logger.error("Erreur détectée", {
      error: event.error,
      context: event.context,
      timestamp: event.timestamp
    });

    // Incrémente les métriques
    await this.metrics.increment(`errors.${event.context.service}`, {
      errorType: event.error.name,
      operation: event.context.operation
    });
  }
}
```

### 🔄 Exemple Avancé

```typescript
// domain/errors/domain-events.ts
type ErrorSeverity = "low" | "medium" | "high" | "critical";

interface ErrorContext {
  service: string;
  operation: string;
  correlationId?: string;
  userId?: string;
  metadata?: Record<string, unknown>;
}

interface ErrorEventPayload {
  name: string;
  message: string;
  stack?: string;
  code?: string;
  severity: ErrorSeverity;
  context: ErrorContext;
  timestamp: Date;
  retryCount?: number;
}

// services/error-event.service.ts
class ErrorEventService {
  constructor(
    private readonly eventBus: EventBus,
    private readonly logger: Logger,
    private readonly metrics: MetricsService,
    private readonly notifier: NotificationService
  ) {}

  async publishError(payload: ErrorEventPayload): Promise<void> {
    try {
      // Publication de l'événement d'erreur
      await this.eventBus.publish("error.occurred", {
        id: crypto.randomUUID(),
        ...payload
      });

      // Métriques
      this.metrics.increment("error_events", {
        service: payload.context.service,
        severity: payload.severity
      });

      // Notification si erreur critique
      if (payload.severity === "critical") {
        await this.notifier.alert({
          title: `Erreur Critique: ${payload.name}`,
          message: payload.message,
          context: payload.context
        });
      }
    } catch (error) {
      // Fallback logging si la publication échoue
      this.logger.error("Échec de publication de l'événement d'erreur", {
        error,
        originalError: payload
      });
    }
  }
}

// handlers/dead-letter-queue.handler.ts
class DeadLetterQueueHandler {
  constructor(
    private readonly errorEventService: ErrorEventService,
    private readonly logger: Logger
  ) {}

  async handle(failedEvent: any): Promise<void> {
    const errorPayload: ErrorEventPayload = {
      name: "MessageProcessingError",
      message: "Échec du traitement du message",
      severity: "high",
      context: {
        service: "message-processor",
        operation: "processMessage",
        correlationId: failedEvent.correlationId,
        metadata: {
          originalEvent: failedEvent,
          queue: "dead-letter"
        }
      },
      timestamp: new Date(),
      retryCount: failedEvent.retryCount || 0
    };

    await this.errorEventService.publishError(errorPayload);
  }
}

// middleware/error-event.middleware.ts
class ErrorEventMiddleware {
  constructor(
    private readonly errorEventService: ErrorEventService
  ) {}

  async handleError(error: Error, context: ErrorContext): Promise<void> {
    const severity = this.determineSeverity(error);
    
    await this.errorEventService.publishError({
      name: error.name,
      message: error.message,
      stack: error.stack,
      code: error instanceof CustomError ? error.code : undefined,
      severity,
      context,
      timestamp: new Date()
    });
  }

  private determineSeverity(error: Error): ErrorSeverity {
    if (error instanceof BusinessError) {
      return "low";
    }
    if (error instanceof ValidationError) {
      return "medium";
    }
    if (error instanceof DatabaseError) {
      return "high";
    }
    return "critical";
  }
}

// services/retry.service.ts
class RetryService {
  private readonly maxRetries = 3;
  private readonly backoffMs = 1000;

  constructor(
    private readonly errorEventService: ErrorEventService
  ) {}

  async withRetry<T>(
    operation: () => Promise<T>,
    context: ErrorContext
  ): Promise<T> {
    let lastError: Error;
    
    for (let attempt = 1; attempt <= this.maxRetries; attempt++) {
      try {
        return await operation();
      } catch (error) {
        lastError = error;
        
        await this.errorEventService.publishError({
          name: error.name,
          message: error.message,
          severity: "medium",
          context: {
            ...context,
            metadata: {
              attempt,
              maxRetries: this.maxRetries
            }
          },
          timestamp: new Date(),
          retryCount: attempt
        });

        if (attempt < this.maxRetries) {
          await this.delay(this.backoffMs * attempt);
          continue;
        }
      }
    }

    throw lastError;
  }

  private delay(ms: number): Promise<void> {
    return new Promise(resolve => setTimeout(resolve, ms));
  }
}

// Exemple d'utilisation
class OrderService {
  constructor(
    private readonly retryService: RetryService,
    private readonly errorEventService: ErrorEventService
  ) {}

  async processOrder(order: Order): Promise<void> {
    const context: ErrorContext = {
      service: "order-service",
      operation: "processOrder",
      correlationId: order.id,
      userId: order.userId
    };

    try {
      await this.retryService.withRetry(
        async () => {
          // Logique de traitement de la commande
          await this.validateOrder(order);
          await this.processPayment(order);
          await this.updateInventory(order);
        },
        context
      );
    } catch (error) {
      // Erreur finale après tous les essais
      await this.errorEventService.publishError({
        name: "OrderProcessingError",
        message: `Échec du traitement de la commande: ${error.message}`,
        severity: "critical",
        context,
        timestamp: new Date()
      });

      throw error;
    }
  }
}
```

Cette implémentation Event-Driven montre :

**Points Clés :**
- 🎯 Gestion centralisée des événements d'erreur
- 🔄 Mécanisme de retry avec backoff exponentiel
- 🛡️ Dead Letter Queue pour les messages non traités
- 📝 Logging et métriques détaillés
- 🚨 Système de notification pour les erreurs critiques

**Avantages :**
- ✨ Traçabilité complète des erreurs
- 🎯 Classification des erreurs par sévérité
- 🔄 Gestion des retries automatisée
- 🛡️ Isolation des erreurs par service
- 📊 Monitoring et alerting intégrés

**Bonnes Pratiques :**
1. Centralisation des événements d'erreur
2. Classification des erreurs par sévérité
3. Contexte riche pour chaque erreur
4. Mécanisme de retry intelligent
5. Support de la corrélation des requêtes

## 5. CQRS (Command Query Responsibility Segregation)

CQRS nécessite une gestion d'erreurs distincte et spécialisée pour les commandes et les requêtes, avec des types d'erreurs spécifiques à chaque cas d'utilisation.

### 📝 Exemple Simple

```typescript
// types/errors.ts
export namespace CommandErrors {
  export class ValidationError extends Error {
    constructor(message: string, public readonly details: Record<string, string[]>) {
      super(message);
      this.name = "ValidationError";
    }
  }

  export class ConcurrencyError extends Error {
    constructor(message: string) {
      super(message);
      this.name = "ConcurrencyError";
    }
  }
}

export namespace QueryErrors {
  export class NotFoundError extends Error {
    constructor(resource: string, id: string) {
      super(`${resource} with id ${id} not found`);
      this.name = "NotFoundError";
    }
  }

  export class InvalidQueryError extends Error {
    constructor(message: string) {
      super(message);
      this.name = "InvalidQueryError";
    }
  }
}

// commands/create-user.command.ts
interface CreateUserCommand {
  email: string;
  password: string;
  name: string;
}

class CreateUserCommandHandler {
  async execute(command: CreateUserCommand): Promise<Either<CommandErrors.ValidationError, void>> {
    // Validation
    if (!command.email || !command.password) {
      return Left(new CommandErrors.ValidationError("Invalid data", {
        email: ["Email is required"],
        password: ["Password is required"]
      }));
    }

    // Exécution
    await this.userRepository.save({
      email: command.email,
      password: command.password,
      name: command.name
    });

    return Right(undefined);
  }
}

// queries/get-user.query.ts
interface GetUserQuery {
  id: string;
}

class GetUserQueryHandler {
  async execute(query: GetUserQuery): Promise<Either<QueryErrors.NotFoundError, User>> {
    const user = await this.userRepository.findById(query.id);
    
    if (!user) {
      return Left(new QueryErrors.NotFoundError("User", query.id));
    }

    return Right(user);
  }
}
```

### 🔄 Exemple Avancé

```typescript
// types/command-result.ts
interface CommandResult<TError = Error> {
  success: boolean;
  error?: TError;
  validationErrors?: ValidationError[];
  metadata?: {
    correlationId: string;
    timestamp: Date;
    version: number;
  };
}

// types/query-result.ts
interface QueryResult<TData, TError = Error> {
  success: boolean;
  data?: TData;
  error?: TError;
  metadata?: {
    correlationId: string;
    timestamp: Date;
    cacheHit?: boolean;
    source?: "cache" | "database";
  };
}

// commands/update-user-profile.command.ts
interface UpdateUserProfileCommand {
  userId: string;
  version: number;  // Pour la gestion de concurrence optimiste
  updates: {
    email?: string;
    name?: string;
    preferences?: UserPreferences;
  };
}

class UpdateUserProfileCommandHandler {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly validator: UserProfileValidator,
    private readonly eventBus: EventBus,
    private readonly logger: Logger
  ) {}

  async execute(
    command: UpdateUserProfileCommand
  ): Promise<CommandResult<UpdateUserProfileError>> {
    const correlationId = crypto.randomUUID();
    
    try {
      // Validation
      const validationResult = await this.validator.validate(command.updates);
      if (!validationResult.isValid) {
        return {
          success: false,
          validationErrors: validationResult.errors,
          metadata: {
            correlationId,
            timestamp: new Date(),
            version: command.version
          }
        };
      }

      // Vérification de la concurrence
      const currentUser = await this.userRepository.findById(command.userId);
      if (!currentUser) {
        return {
          success: false,
          error: new CommandErrors.NotFoundError("User", command.userId),
          metadata: {
            correlationId,
            timestamp: new Date(),
            version: command.version
          }
        };
      }

      if (currentUser.version !== command.version) {
        return {
          success: false,
          error: new CommandErrors.ConcurrencyError(
            "User profile has been modified by another process"
          ),
          metadata: {
            correlationId,
            timestamp: new Date(),
            version: currentUser.version
          }
        };
      }

      // Mise à jour
      const updatedUser = await this.userRepository.update(
        command.userId,
        command.updates,
        command.version
      );

      // Publication des événements
      await this.eventBus.publish("UserProfileUpdated", {
        userId: command.userId,
        changes: command.updates,
        version: updatedUser.version,
        correlationId
      });

      return {
        success: true,
        metadata: {
          correlationId,
          timestamp: new Date(),
          version: updatedUser.version
        }
      };

    } catch (error) {
      // Logging structuré
      this.logger.error("Failed to update user profile", {
        error,
        command,
        correlationId
      });

      return {
        success: false,
        error: new CommandErrors.UnexpectedError(
          "Failed to update user profile",
          error
        ),
        metadata: {
          correlationId,
          timestamp: new Date(),
          version: command.version
        }
      };
    }
  }
}

// queries/get-user-profile.query.ts
interface GetUserProfileQuery {
  userId: string;
  includePreferences?: boolean;
  includeSensitiveData?: boolean;
}

class GetUserProfileQueryHandler {
  constructor(
    private readonly userRepository: UserRepository,
    private readonly cacheService: CacheService,
    private readonly logger: Logger
  ) {}

  async execute(
    query: GetUserProfileQuery
  ): Promise<QueryResult<UserProfile, GetUserProfileError>> {
    const correlationId = crypto.randomUUID();

    try {
      // Tentative de récupération depuis le cache
      const cacheKey = this.buildCacheKey(query);
      const cachedProfile = await this.cacheService.get<UserProfile>(cacheKey);

      if (cachedProfile) {
        return {
          success: true,
          data: cachedProfile,
          metadata: {
            correlationId,
            timestamp: new Date(),
            cacheHit: true,
            source: "cache"
          }
        };
      }

      // Récupération depuis la base de données
      const user = await this.userRepository.findById(
        query.userId,
        {
          includePreferences: query.includePreferences,
          includeSensitiveData: query.includeSensitiveData
        }
      );

      if (!user) {
        return {
          success: false,
          error: new QueryErrors.NotFoundError("User", query.userId),
          metadata: {
            correlationId,
            timestamp: new Date(),
            source: "database"
          }
        };
      }

      // Mise en cache du résultat
      await this.cacheService.set(cacheKey, user, { ttl: 300 }); // 5 minutes

      return {
        success: true,
        data: user,
        metadata: {
          correlationId,
          timestamp: new Date(),
          cacheHit: false,
          source: "database"
        }
      };

    } catch (error) {
      this.logger.error("Failed to get user profile", {
        error,
        query,
        correlationId
      });

      return {
        success: false,
        error: new QueryErrors.UnexpectedError(
          "Failed to get user profile",
          error
        ),
        metadata: {
          correlationId,
          timestamp: new Date()
        }
      };
    }
  }

  private buildCacheKey(query: GetUserProfileQuery): string {
    return `user:${query.userId}:profile:${
      query.includePreferences ? 1 : 0
    }:${
      query.includeSensitiveData ? 1 : 0
    }`;
  }
}
```

Cette implémentation CQRS montre :

**Points Clés :**
- 🎯 Séparation claire des erreurs pour les commandes et les requêtes
- 🔄 Gestion de la concurrence optimiste
- 🛡️ Validation riche des commandes
- 📝 Logging contextuel
- 🔍 Cache pour les requêtes
- 🎭 Métadonnées pour le traçage

**Avantages :**
- ✨ Séparation claire des responsabilités
- 🎯 Erreurs spécifiques au contexte
- 🔄 Gestion de cache optimisée
- 🛡️ Traçabilité complète
- 📊 Facilité de monitoring

**Bonnes Pratiques :**
1. Types d'erreurs distincts pour commandes et requêtes
2. Gestion de la concurrence
3. Mise en cache des requêtes
4. Logging détaillé
5. Métadonnées de traçage

## 6. Microservices Architecture

Dans une architecture microservices, la gestion d'erreurs doit prendre en compte la communication inter-services, la résilience et les différents patterns de tolérance aux pannes.

### 📝 Exemple Simple

```typescript
// types/errors.ts
export class ServiceError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly service: string,
    public readonly correlationId?: string
  ) {
    super(message);
    this.name = "ServiceError";
  }
}

// services/circuit-breaker.ts
class CircuitBreaker {
  private failures = 0;
  private lastFailure?: Date;
  private readonly threshold = 5;
  private readonly resetTimeout = 60000; // 1 minute

  async execute<T>(
    operation: () => Promise<T>,
    context: { service: string; operation: string }
  ): Promise<Either<ServiceError, T>> {
    if (this.isOpen()) {
      return Left(new ServiceError(
        "Service temporairement indisponible",
        "CIRCUIT_OPEN",
        context.service
      ));
    }

    try {
      const result = await operation();
      this.reset();
      return Right(result);
    } catch (error) {
      this.recordFailure();
      return Left(new ServiceError(
        "Erreur d'appel service",
        "SERVICE_ERROR",
        context.service
      ));
    }
  }

  private isOpen(): boolean {
    if (this.failures >= this.threshold) {
      const now = new Date();
      if (this.lastFailure && 
          (now.getTime() - this.lastFailure.getTime()) > this.resetTimeout) {
        this.reset();
        return false;
      }
      return true;
    }
    return false;
  }

  private reset(): void {
    this.failures = 0;
    this.lastFailure = undefined;
  }

  private recordFailure(): void {
    this.failures++;
    this.lastFailure = new Date();
  }
}
```

### 🔄 Exemple Avancé

```typescript
// types/resilience.ts
interface ResilienceConfig {
  timeout: number;
  retries: number;
  backoff: {
    initial: number;
    max: number;
    multiplier: number;
  };
  circuitBreaker: {
    threshold: number;
    resetTimeout: number;
  };
  bulkhead: {
    maxConcurrent: number;
    maxQueue: number;
  };
}

// services/resilience.service.ts
class ResilienceService {
  constructor(
    private readonly config: ResilienceConfig,
    private readonly logger: Logger,
    private readonly metrics: MetricsService
  ) {}

  async executeWithResilience<T>(
    operation: () => Promise<T>,
    context: {
      service: string;
      operation: string;
      correlationId?: string;
    }
  ): Promise<Either<ServiceError, T>> {
    const bulkhead = this.createBulkhead(context);
    const circuitBreaker = this.createCircuitBreaker(context);
    const retry = this.createRetry(context);

    return await bulkhead.execute(async () => {
      return await circuitBreaker.execute(async () => {
        return await retry.execute(operation);
      });
    });
  }

  private createBulkhead(context: { service: string; operation: string }) {
    return new Bulkhead(
      this.config.bulkhead.maxConcurrent,
      this.config.bulkhead.maxQueue,
      {
        onReject: () => {
          this.metrics.increment("bulkhead.rejection", {
            service: context.service,
            operation: context.operation
          });
        }
      }
    );
  }

  private createCircuitBreaker(context: { service: string; operation: string }) {
    return new CircuitBreaker({
      ...this.config.circuitBreaker,
      onStateChange: (state: "open" | "closed" | "half-open") => {
        this.logger.info(`Circuit breaker state changed to ${state}`, {
          service: context.service,
          operation: context.operation
        });
        this.metrics.gauge("circuit_breaker.state", {
          service: context.service,
          operation: context.operation,
          state
        });
      }
    });
  }

  private createRetry(context: { service: string; operation: string }) {
    return new RetryWithBackoff({
      ...this.config.backoff,
      onRetry: (attempt: number, error: Error) => {
        this.logger.warn(`Retry attempt ${attempt}`, {
          service: context.service,
          operation: context.operation,
          error
        });
        this.metrics.increment("retry.attempt", {
          service: context.service,
          operation: context.operation,
          attempt
        });
      }
    });
  }
}

// services/user.service.ts
class UserService {
  constructor(
    private readonly resilience: ResilienceService,
    private readonly httpClient: HttpClient
  ) {}

  async getUser(id: string): Promise<Either<ServiceError, User>> {
    return await this.resilience.executeWithResilience(
      async () => {
        const response = await this.httpClient.get(`/users/${id}`);
        if (!response.ok) {
          throw new Error(`Failed to fetch user: ${response.statusText}`);
        }
        return response.json();
      },
      {
        service: "user-service",
        operation: "getUser",
        correlationId: id
      }
    );
  }
}

// middleware/error-handler.middleware.ts
class ErrorHandlerMiddleware {
  constructor(
    private readonly logger: Logger,
    private readonly metrics: MetricsService
  ) {}

  async handle(
    error: Error,
    req: Request,
    res: Response,
    next: NextFunction
  ): Promise<void> {
    if (error instanceof ServiceError) {
      // Log et métriques
      this.logger.error("Service Error", {
        error,
        request: {
          path: req.path,
          method: req.method,
          correlationId: req.headers["x-correlation-id"]
        }
      });

      this.metrics.increment("service.error", {
        service: error.service,
        code: error.code
      });

      // Réponse appropriée
      res.status(this.getStatusCode(error)).json({
        error: {
          message: error.message,
          code: error.code,
          correlationId: error.correlationId
        }
      });
      return;
    }

    next(error);
  }

  private getStatusCode(error: ServiceError): number {
    switch (error.code) {
      case "CIRCUIT_OPEN":
        return 503; // Service Unavailable
      case "TIMEOUT":
        return 504; // Gateway Timeout
      case "VALIDATION_ERROR":
        return 400; // Bad Request
      default:
        return 500; // Internal Server Error
    }
  }
}

// services/dead-letter-queue.service.ts
class DeadLetterQueueService {
  constructor(
    private readonly messageQueue: MessageQueue,
    private readonly logger: Logger
  ) {}

  async handleFailedMessage(
    message: any,
    error: Error,
    context: {
      service: string;
      operation: string;
      correlationId?: string;
    }
  ): Promise<void> {
    // Log l'erreur
    this.logger.error("Message processing failed", {
      error,
      message,
      context
    });

    // Envoie le message dans la DLQ
    await this.messageQueue.sendToDLQ({
      originalMessage: message,
      error: {
        name: error.name,
        message: error.message,
        stack: error.stack
      },
      context,
      timestamp: new Date()
    });
  }

  async processDeadLetterQueue(): Promise<void> {
    const messages = await this.messageQueue.readFromDLQ();
    
    for (const message of messages) {
      try {
        // Tentative de retraitement
        await this.messageQueue.reprocess(message);
      } catch (error) {
        this.logger.error("Failed to reprocess DLQ message", {
          error,
          message
        });
      }
    }
  }
}
```

Cette implémentation microservices montre :

**Points Clés :**
- 🎯 Patterns de résilience (Circuit Breaker, Bulkhead, Retry)
- 🔄 Gestion des erreurs distribuées
- 🛡️ Dead Letter Queue pour les messages échoués
- 📝 Logging et métriques détaillés
- 🔍 Traçabilité avec correlationId

**Avantages :**
- ✨ Gestion robuste des erreurs
- 🎯 Réponses HTTP cohérentes
- 🔄 Retraitement des messages échoués
- 🛡️ Validation des entrées
- 📊 Observabilité complète

**Bonnes Pratiques :**
1. Utilisation de middlewares pour la gestion d'erreurs
2. Logging contextuel
3. Support des DLQ pour les messages asynchrones
4. Validation des entrées
5. Métriques et traçabilité

Cette architecture prend en compte les spécificités du serverless :
- Gestion des timeouts
- Contraintes de mémoire
- Invocations asynchrones
- Cold starts
- Retries automatiques

## 7. Serverless Architecture

La gestion d'erreurs dans une architecture serverless doit être adaptée aux contraintes spécifiques des fonctions cloud, notamment les timeouts, la gestion de la mémoire et les invocations asynchrones.

### 📝 Exemple Simple

```typescript
// types/errors.ts
export class LambdaError extends Error {
  constructor(
    message: string,
    public readonly statusCode: number,
    public readonly errorCode: string,
    public readonly details?: Record<string, unknown>
  ) {
    super(message);
    this.name = "LambdaError";
  }

  static badRequest(message: string, details?: Record<string, unknown>): LambdaError {
    return new LambdaError(message, 400, "BAD_REQUEST", details);
  }

  static notFound(resource: string): LambdaError {
    return new LambdaError(`${resource} not found`, 404, "NOT_FOUND");
  }

  static internal(message: string): LambdaError {
    return new LambdaError(message, 500, "INTERNAL_ERROR");
  }
}

// handlers/user.handler.ts
import { APIGatewayProxyHandler } from "aws-lambda";
import { Logger } from "@/utils/logger";

const logger = new Logger();

export const handler: APIGatewayProxyHandler = async (event, context) => {
  try {
    // Configuration du timeout
    context.callbackWaitsForEmptyEventLoop = false;

    logger.info("Processing request", { event });

    const user = await processUser(event);
    
    return {
      statusCode: 200,
      body: JSON.stringify(user)
    };
  } catch (error) {
    if (error instanceof LambdaError) {
      return {
        statusCode: error.statusCode,
        body: JSON.stringify({
          error: error.errorCode,
          message: error.message,
          details: error.details
        })
      };
    }

    logger.error("Unhandled error", { error, event });
    
    return {
      statusCode: 500,
      body: JSON.stringify({
        error: "INTERNAL_ERROR",
        message: "An unexpected error occurred"
      })
    };
  }
};
```

### 🔄 Exemple Avancé

```typescript
// middleware/error-handler.middleware.ts
import middy from "@middy/core";
import { APIGatewayProxyEvent, APIGatewayProxyResult } from "aws-lambda";
import { Logger } from "@/utils/logger";
import { Metrics } from "@/utils/metrics";
import { ErrorTracker } from "@/utils/error-tracker";

interface ErrorHandlerOptions {
  logger: Logger;
  metrics: Metrics;
  errorTracker: ErrorTracker;
}

export const errorHandler = (
  options: ErrorHandlerOptions
): middy.MiddlewareObj<APIGatewayProxyEvent, APIGatewayProxyResult> => {
  const { logger, metrics, errorTracker } = options;

  return {
    onError: async (handler) => {
      const { error, event, context } = handler;

      // Logging structuré
      logger.error("Lambda execution failed", {
        error,
        event,
        requestId: context.awsRequestId,
        functionName: context.functionName,
        remainingTime: context.getRemainingTimeInMillis()
      });

      // Métriques
      metrics.increment("lambda.error", {
        functionName: context.functionName,
        errorType: error.name
      });

      // Tracking des erreurs
      await errorTracker.capture(error, {
        requestId: context.awsRequestId,
        functionName: context.functionName,
        event
      });

      // Réponse appropriée
      if (error instanceof LambdaError) {
        handler.response = {
          statusCode: error.statusCode,
          body: JSON.stringify({
            error: error.errorCode,
            message: error.message,
            details: error.details,
            requestId: context.awsRequestId
          })
        };
      } else {
        handler.response = {
          statusCode: 500,
          body: JSON.stringify({
            error: "INTERNAL_ERROR",
            message: "An unexpected error occurred",
            requestId: context.awsRequestId
          })
        };
      }
    }
  };
};

// handlers/async-user.handler.ts
import middy from "@middy/core";
import { SQSEvent, SQSRecord } from "aws-lambda";
import { DLQService } from "@/services/dlq.service";

class AsyncUserHandler {
  constructor(
    private readonly logger: Logger,
    private readonly dlqService: DLQService
  ) {}

  async processRecord(record: SQSRecord): Promise<void> {
    try {
      const message = JSON.parse(record.body);
      await this.processUserMessage(message);
    } catch (error) {
      // Envoi vers la DLQ pour retraitement ultérieur
      await this.dlqService.sendToDLQ(record, error);
      throw error; // Permet à SQS de gérer le retry
    }
  }

  async handleEvent(event: SQSEvent): Promise<void> {
    const results = await Promise.allSettled(
      event.Records.map(record => this.processRecord(record))
    );

    // Analyse des résultats
    const failures = results.filter(
      (result): result is PromiseRejectedResult => 
      result.status === "rejected"
    );

    if (failures.length > 0) {
      this.logger.error("Some records failed processing", {
        totalRecords: event.Records.length,
        failedRecords: failures.length,
        errors: failures.map(f => f.reason)
      });
    }
  }
}

// services/dlq.service.ts
export class DLQService {
  constructor(
    private readonly sqs: AWS.SQS,
    private readonly logger: Logger,
    private readonly dlqUrl: string
  ) {}

  async sendToDLQ(
    record: SQSRecord,
    error: Error
  ): Promise<void> {
    try {
      await this.sqs.sendMessage({
        QueueUrl: this.dlqUrl,
        MessageBody: JSON.stringify({
          originalMessage: record.body,
          error: {
            name: error.name,
            message: error.message,
            stack: error.stack
          },
          metadata: {
            timestamp: new Date().toISOString(),
            messageId: record.messageId,
            retryCount: this.getRetryCount(record)
          }
        })
      }).promise();

      this.logger.info("Message sent to DLQ", {
        messageId: record.messageId,
        error: error.message
      });
    } catch (dlqError) {
      this.logger.error("Failed to send message to DLQ", {
        originalError: error,
        dlqError,
        messageId: record.messageId
      });
      throw dlqError;
    }
  }

  private getRetryCount(record: SQSRecord): number {
    try {
      const attributes = record.attributes;
      return Number(attributes.ApproximateReceiveCount) || 0;
    } catch {
      return 0;
    }
  }
}

// handlers/api.handler.ts
import middy from "@middy/core";
import httpJsonBodyParser from "@middy/http-json-body-parser";
import validator from "@middy/validator";
import { APIGatewayProxyHandler } from "aws-lambda";

const baseHandler: APIGatewayProxyHandler = async (event, context) => {
  const { body } = event;
  
  // Logique métier ici
  const result = await processBusinessLogic(body);
  
  return {
    statusCode: 200,
    body: JSON.stringify(result)
  };
};

// Configuration du handler avec middlewares
export const handler = middy(baseHandler)
  .use(httpJsonBodyParser())
  .use(validator({
    inputSchema: {
      type: "object",
      required: ["body"],
      properties: {
        body: {
          type: "object",
          required: ["userId"],
          properties: {
            userId: { type: "string" }
          }
        }
      }
    }
  }))
  .use(errorHandler({
    logger: new Logger(),
    metrics: new Metrics(),
    errorTracker: new ErrorTracker()
  }));
```

Cette implémentation serverless montre :

**Points Clés :**
- 🎯 Gestion des erreurs synchrones et asynchrones
- 🔄 Support des Dead Letter Queues (DLQ)
- 🛡️ Validation des entrées
- 📝 Logging structuré
- 🔍 Traçabilité avec requestId
- 🚨 Monitoring et alerting

**Avantages :**
- ✨ Gestion robuste des erreurs
- 🎯 Réponses HTTP cohérentes
- 🔄 Retraitement des messages échoués
- 🛡️ Validation des entrées
- 📊 Observabilité complète

**Bonnes Pratiques :**
1. Utilisation de middlewares pour la gestion d'erreurs
2. Logging contextuel
3. Support des DLQ pour les messages asynchrones
4. Validation des entrées
5. Métriques et traçabilité

Cette architecture prend en compte les spécificités du serverless :
- Gestion des timeouts
- Contraintes de mémoire
- Invocations asynchrones
- Cold starts
- Retries automatiques

## 8. Domain-Driven Design (DDD)

Dans une approche DDD, la gestion d'erreurs doit refléter le langage ubiquitaire et respecter les limites des contextes délimités (Bounded Contexts).

### 📝 Exemple Simple

```typescript
// domain/errors/domain-error.ts
export abstract class DomainError extends Error {
  constructor(message: string) {
    super(message);
    this.name = this.constructor.name;
  }
}

// domain/errors/order-errors.ts
export namespace OrderErrors {
  export class InsufficientStockError extends DomainError {
    constructor(productId: string, requested: number, available: number) {
      super(`Stock insuffisant pour le produit ${productId}: demandé ${requested}, disponible ${available}`);
    }
  }

  export class InvalidOrderStateError extends DomainError {
    constructor(orderId: string, currentState: string, attemptedAction: string) {
      super(`Impossible d'effectuer l'action ${attemptedAction} sur la commande ${orderId} dans l'état ${currentState}`);
    }
  }
}

// domain/models/order.ts
export class Order extends AggregateRoot {
  private constructor(
    private readonly items: OrderItem[],
    private state: OrderState
  ) {
    super();
  }

  static create(items: OrderItem[]): Either<DomainError, Order> {
    if (items.length === 0) {
      return Left(new OrderErrors.InvalidOrderStateError(
        "N/A", 
        "CREATION", 
        "Création d'une commande vide"
      ));
    }

    return Right(new Order(items, OrderState.Draft));
  }

  submit(): Either<DomainError, void> {
    if (this.state !== OrderState.Draft) {
      return Left(new OrderErrors.InvalidOrderStateError(
        this.id,
        this.state,
        "SUBMIT"
      ));
    }

    this.state = OrderState.Submitted;
    this.addDomainEvent(new OrderSubmittedEvent(this));
    return Right(undefined);
  }
}
```

### 🔄 Exemple Avancé

```typescript
// domain/shared/result.ts
export class Result<T> {
  public isSuccess: boolean;
  public isFailure: boolean;
  public error: T | string | null;
  private _value: T;

  private constructor(isSuccess: boolean, error?: T | string | null, value?: T) {
    if (isSuccess && error) {
      throw new Error("InvalidOperation: A result cannot be successful and contain an error");
    }
    if (!isSuccess && !error) {
      throw new Error("InvalidOperation: A failing result needs to contain an error message");
    }

    this.isSuccess = isSuccess;
    this.isFailure = !isSuccess;
    this.error = error;
    this._value = value as T;
    
    Object.freeze(this);
  }

  public getValue(): T {
    if (!this.isSuccess) {
      throw new Error("Can't get the value of an error result. Use 'errorValue' instead.");
    }
    return this._value;
  }

  public errorValue(): T {
    return this.error as T;
  }

  public static ok<U>(value?: U): Result<U> {
    return new Result<U>(true, null, value);
  }

  public static fail<U>(error: string): Result<U> {
    return new Result<U>(false, error);
  }

  public static combine(results: Result<any>[]): Result<any> {
    for (const result of results) {
      if (result.isFailure) return result;
    }
    return Result.ok();
  }
}

// domain/value-objects/money.ts
export class Money extends ValueObject<{ amount: number; currency: string }> {
  public static create(amount: number, currency: string): Result<Money> {
    if (amount < 0) {
      return Result.fail<Money>("Le montant ne peut pas être négatif");
    }
    
    if (currency.length !== 3) {
      return Result.fail<Money>("Le code de devise doit contenir 3 caractères");
    }

    return Result.ok<Money>(new Money({ amount, currency }));
  }

  public add(money: Money): Result<Money> {
    if (this.props.currency !== money.props.currency) {
      return Result.fail<Money>("Impossible d'additionner des montants de devises différentes");
    }

    return Money.create(
      this.props.amount + money.props.amount,
      this.props.currency
    );
  }
}

// domain/aggregates/order.ts
export class Order extends AggregateRoot {
  private constructor(props: OrderProps) {
    super(props);
  }

  public static create(props: OrderProps): Result<Order> {
    const guardResult = Guard.againstNullOrUndefinedBulk([
      { argument: props.customerId, argumentName: "customerId" },
      { argument: props.items, argumentName: "items" }
    ]);

    if (!guardResult.succeeded) {
      return Result.fail<Order>(guardResult.message);
    }

    if (props.items.length === 0) {
      return Result.fail<Order>("Une commande doit contenir au moins un article");
    }

    const totalOrError = this.calculateTotal(props.items);
    if (totalOrError.isFailure) {
      return Result.fail<Order>(totalOrError.error!);
    }

    const order = new Order({
      ...props,
      status: OrderStatus.Created,
      total: totalOrError.getValue()
    });

    order.addDomainEvent(new OrderCreatedEvent(order));

    return Result.ok<Order>(order);
  }

  private static calculateTotal(items: OrderItem[]): Result<Money> {
    return items.reduce((totalResult, item) => {
      if (totalResult.isFailure) return totalResult;

      const itemTotalOrError = item.getTotal();
      if (itemTotalOrError.isFailure) {
        return Result.fail<Money>(itemTotalOrError.error!);
      }

      return totalResult.getValue().add(itemTotalOrError.getValue());
    }, Money.create(0, "EUR"));
  }

  public submit(): Result<void> {
    if (this.props.status !== OrderStatus.Created) {
      return Result.fail<void>(
        `Impossible de soumettre une commande dans l'état ${this.props.status}`
      );
    }

    const validationResult = this.validate();
    if (validationResult.isFailure) {
      return Result.fail<void>(validationResult.error!);
    }

    this.props.status = OrderStatus.Submitted;
    this.addDomainEvent(new OrderSubmittedEvent(this));

    return Result.ok<void>();
  }

  private validate(): Result<void> {
    // Règles métier complexes
    const rules = [
      this.validateCustomer(),
      this.validateItems(),
      this.validateShipping()
    ];

    return Result.combine(rules);
  }
}

// application/use-cases/submit-order.use-case.ts
export class SubmitOrderUseCase implements UseCase<string, void> {
  constructor(
    private orderRepo: IOrderRepository,
    private customerRepo: ICustomerRepository
  ) {}

  async execute(orderId: string): Promise<Either<ApplicationError, void>> {
    try {
      // Récupération de la commande
      const orderOrError = await this.orderRepo.findById(orderId);
      if (orderOrError.isLeft()) {
        return Left(new ApplicationError.OrderNotFoundError(orderId));
      }
      const order = orderOrError.getValue();

      // Vérification du client
      const customerOrError = await this.customerRepo.findById(order.customerId);
      if (customerOrError.isLeft()) {
        return Left(new ApplicationError.CustomerNotFoundError(order.customerId));
      }

      // Soumission de la commande
      const submitResult = order.submit();
      if (submitResult.isFailure) {
        return Left(new ApplicationError.OrderSubmissionError(
          orderId,
          submitResult.error!
        ));
      }

      // Sauvegarde
      const saveResult = await this.orderRepo.save(order);
      if (saveResult.isLeft()) {
        return Left(saveResult.value);
      }

      return Right(undefined);

    } catch (error) {
      return Left(new ApplicationError.UnexpectedError(error));
    }
  }
}

// infrastructure/persistence/repositories/order.repository.ts
export class OrderRepository implements IOrderRepository {
  constructor(private readonly prisma: PrismaClient) {}

  async findById(id: string): Promise<Either<RepositoryError, Order>> {
    try {
      const orderData = await this.prisma.order.findUnique({
        where: { id },
        include: { items: true }
      });

      if (!orderData) {
        return Left(new RepositoryError.NotFoundError("Order", id));
      }

      const orderOrError = Order.create({
        id: orderData.id,
        customerId: orderData.customerId,
        items: orderData.items.map(item => OrderItem.create({
          productId: item.productId,
          quantity: item.quantity,
          price: Money.create(item.price, "EUR").getValue()
        }).getValue())
      });

      if (orderOrError.isFailure) {
        return Left(new RepositoryError.DataIntegrityError(
          "Order",
          orderOrError.error!
        ));
      }

      return Right(orderOrError.getValue());

    } catch (error) {
      return Left(new RepositoryError.UnexpectedError(error));
    }
  }
}
```

Cette implémentation DDD montre :

**Points Clés :**
- 🎯 Erreurs exprimées dans le langage ubiquitaire
- 🔄 Validation au niveau du domaine
- 🛡️ Encapsulation des règles métier
- 📝 Traçabilité des erreurs
- 🔌 Séparation claire des couches

**Avantages :**
- ✨ Erreurs métier explicites
- 🎯 Validation riche
- 🔄 Invariants du domaine préservés
- 🛡️ Intégrité du domaine
- 📊 Facilité de débogage

**Bonnes Pratiques :**
1. Erreurs exprimées en termes métier
2. Validation au plus près du domaine
3. Utilisation de Result pour les opérations
4. Séparation des erreurs par contexte
5. Traçabilité des violations de règles

Cette approche DDD de la gestion d'erreurs :
- Respecte les limites contextuelles
- Préserve l'intégrité du domaine
- Facilite la maintenance
- Améliore la compréhension métier
- Renforce la cohérence du système

## 9. Reactive Architecture

Une architecture réactive nécessite une gestion d'erreurs adaptée aux flux de données et aux événements, avec une attention particulière à la propagation des erreurs et à la résilience du système.

### 📝 Exemple Simple

```typescript
// types/errors.ts
export class StreamError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly details?: unknown
  ) {
    super(message);
    this.name = "StreamError";
  }
}

// services/stream-handler.ts
import { Observable, catchError, retry, throwError } from "rxjs";

class StreamHandler {
  handleError<T>(source: Observable<T>, retryCount = 3): Observable<T> {
    return source.pipe(
      retry(retryCount),
      catchError(error => {
        if (error instanceof NetworkError) {
          console.error("Network error:", error);
          return throwError(() => new StreamError(
            "Connection lost",
            "NETWORK_ERROR",
            error
          ));
        }
        
        if (error instanceof ValidationError) {
          return throwError(() => new StreamError(
            "Validation failed",
            "VALIDATION_ERROR",
            error
          ));
        }
        
        return throwError(() => new StreamError(
          "Unknown error",
          "UNKNOWN_ERROR",
          error
        ));
      })
    );
  }
}
```

### 🔄 Exemple Avancé

```typescript
// types/reactive-error.ts
interface ErrorContext {
  timestamp: Date;
  correlationId?: string;
  retryCount?: number;
  source?: string;
}

class ReactiveError extends Error {
  constructor(
    message: string,
    public readonly code: string,
    public readonly context: ErrorContext,
    public readonly cause?: Error
  ) {
    super(message);
    this.name = "ReactiveError";
  }
}

// services/reactive-error-handler.ts
import { 
  Observable, 
  throwError, 
  timer, 
  RetryConfig,
  MonoTypeOperatorFunction,
  catchError,
  tap,
  finalize
} from "rxjs";
import { Logger } from "./logger";
import { Metrics } from "./metrics";

interface ErrorHandlerConfig {
  maxRetries?: number;
  retryDelay?: number;
  exponentialBackoff?: boolean;
  shouldRetry?: (error: Error) => boolean;
}

export class ReactiveErrorHandler {
  constructor(
    private readonly logger: Logger,
    private readonly metrics: Metrics
  ) {}

  handleStreamError<T>(
    source: Observable<T>,
    context: Omit<ErrorContext, "timestamp">,
    config: ErrorHandlerConfig = {}
  ): Observable<T> {
    const {
      maxRetries = 3,
      retryDelay = 1000,
      exponentialBackoff = true,
      shouldRetry = () => true
    } = config;

    return source.pipe(
      this.withRetry({
        count: maxRetries,
        delay: retryDelay,
        exponentialBackoff,
        shouldRetry
      }),
      this.withErrorLogging(context),
      this.withMetrics(context),
      this.withErrorTransformation(context)
    );
  }

  private withRetry(config: RetryConfig & { shouldRetry: (error: Error) => boolean }): MonoTypeOperatorFunction<any> {
    return (source: Observable<any>) =>
      source.pipe(
        retry({
          ...config,
          delay: (error, retryCount) => {
            if (!config.shouldRetry(error)) {
              return throwError(() => error);
            }

            const delay = config.exponentialBackoff
              ? config.delay * Math.pow(2, retryCount)
              : config.delay;

            return timer(delay);
          }
        })
      );
  }

  private withErrorLogging(context: Omit<ErrorContext, "timestamp">): MonoTypeOperatorFunction<any> {
    return (source: Observable<any>) =>
      source.pipe(
        tap({
          error: (error: Error) => {
            this.logger.error("Stream error", {
              error,
              context: {
                ...context,
                timestamp: new Date()
              }
            });
          }
        })
      );
  }

  private withMetrics(context: Omit<ErrorContext, "timestamp">): MonoTypeOperatorFunction<any> {
    return (source: Observable<any>) =>
      source.pipe(
        tap({
          next: () => this.metrics.increment("stream.success", context),
          error: () => this.metrics.increment("stream.error", context)
        })
      );
  }

  private withErrorTransformation(context: Omit<ErrorContext, "timestamp">): MonoTypeOperatorFunction<any> {
    return (source: Observable<any>) =>
      source.pipe(
        catchError(error => {
          const reactiveError = new ReactiveError(
            error.message,
            this.getErrorCode(error),
            {
              ...context,
              timestamp: new Date()
            },
            error
          );

          return throwError(() => reactiveError);
        })
      );
  }

  private getErrorCode(error: Error): string {
    if (error instanceof NetworkError) return "NETWORK_ERROR";
    if (error instanceof ValidationError) return "VALIDATION_ERROR";
    if (error instanceof TimeoutError) return "TIMEOUT_ERROR";
    return "UNKNOWN_ERROR";
  }
}

// services/user-stream.service.ts
import { Observable, Subject, shareReplay, map } from "rxjs";

export class UserStreamService {
  private readonly errorHandler: ReactiveErrorHandler;
  private readonly userUpdates = new Subject<User>();
  
  private readonly users$: Observable<User[]> = this.userUpdates.pipe(
    map(user => this.processUserUpdate(user)),
    this.errorHandler.handleStreamError(
      {
        source: "UserStream",
        correlationId: crypto.randomUUID()
      },
      {
        maxRetries: 3,
        exponentialBackoff: true,
        shouldRetry: error => !(error instanceof ValidationError)
      }
    ),
    shareReplay(1)
  );

  constructor(errorHandler: ReactiveErrorHandler) {
    this.errorHandler = errorHandler;
  }

  getUsers(): Observable<User[]> {
    return this.users$;
  }

  updateUser(user: User): void {
    this.userUpdates.next(user);
  }

  private processUserUpdate(user: User): User[] {
    // Logique de traitement
    if (!this.isValidUser(user)) {
      throw new ValidationError("Invalid user data");
    }
    return [/* updated users */];
  }
}

// components/user-list.component.ts
@Component({
  selector: "app-user-list",
  template: `
    <ng-container *ngIf="users$ | async as users; else error">
      <user-item 
        *ngFor="let user of users"
        [user]="user"
        (error)="handleError($event)"
      />
    </ng-container>
    
    <ng-template #error>
      <error-display 
        [error]="error$ | async"
        (retry)="retry()"
      />
    </ng-template>
  `
})
export class UserListComponent {
  private readonly errorSubject = new Subject<ReactiveError>();
  readonly error$ = this.errorSubject.asObservable();
  
  readonly users$ = this.userService.getUsers().pipe(
    catchError(error => {
      this.errorSubject.next(error);
      return EMPTY;
    })
  );

  constructor(private readonly userService: UserStreamService) {}

  handleError(error: Error): void {
    this.errorSubject.next(
      new ReactiveError(
        error.message,
        "USER_ERROR",
        {
          timestamp: new Date(),
          source: "UserList"
        },
        error
      )
    );
  }

  retry(): void {
    // Logique de retry
  }
}
```

Cette implémentation réactive montre :

**Points Clés :**
- 🎯 Gestion des erreurs dans les flux de données
- 🔄 Retry avec backoff exponentiel
- 🛡️ Transformation des erreurs
- 📝 Logging et métriques
- 🔍 Contexte d'erreur riche

**Avantages :**
- ✨ Gestion réactive des erreurs
- 🎯 Transformation cohérente des erreurs
- 🔄 Stratégies de retry configurables
- 🛡️ Isolation des erreurs
- 📊 Observabilité complète

**Bonnes Pratiques :**
1. Transformation cohérente des erreurs
2. Retry avec backoff
3. Logging structuré
4. Métriques détaillées
5. Contexte d'erreur riche

Cette architecture prend en compte les spécificités réactives :
- Propagation des erreurs
- Gestion des backpressure
- Retry patterns
- Error boundaries
- Métriques de flux


## 🎯 Conclusion
### 📝 Retour d'Expérience sur la Gestion d'Erreurs en TypeScript

Cette étude approfondie de la gestion d'erreurs en TypeScript nous a permis d'explorer différentes approches et patterns. Voici les principaux enseignements :

### 🔑 Points Clés

#### 🏗️ Architecture Robuste
- Les patterns modernes (Either, Result) offrent une base solide pour la gestion d'erreurs
- L'approche type-safe facilite la maintenance et le debugging
- L'architecture en couches permet une séparation claire des responsabilités

#### ⚖️ Compromis et Considérations
- La courbe d'apprentissage des patterns fonctionnels peut être abrupte
- La complexité accrue doit être justifiée par les besoins du projet
- L'overhead initial en termes de setup et formation

#### 🌟 Bonnes Pratiques Émergentes
- Utilisation systématique du type checking pour la sécurité
- Patterns de gestion d'erreurs adaptés au contexte
- Stratégies de test pour la gestion d'erreurs

### ⚠️ Disclaimers Potentiels

#### 🔄 Complexité
- Les patterns avancés peuvent être excessifs pour des projets simples
- Nécessite une équipe familière avec TypeScript et les concepts fonctionnels
- Peut impacter la lisibilité si mal implémentée

#### ⚡ Performance
- L'overhead des patterns fonctionnels doit être considéré
- Les optimisations nécessitent une bonne compréhension des types
- Le debugging peut devenir complexe avec les chaînes d'erreurs

#### 🔄 Alternatives
- Le try/catch traditionnel peut suffire pour des cas simples
- Considérer des approches plus légères pour des projets moins critiques
- Évaluer les besoins réels avant d'adopter des patterns complexes

### 📋 Recommandations Pratiques

#### 🎯 Avant d'Adopter des Patterns Avancés
✅ Évaluer si votre application nécessite une gestion d'erreurs sophistiquée
✅ S'assurer que l'équipe est prête à investir dans la formation
❌ Ne pas les utiliser uniquement parce que c'est "moderne"
❌ Éviter sur des projets avec une équipe junior ou des deadlines serrées

#### 🏗️ Architecture et Organisation
✅ Créer une couche d'abstraction pour la gestion d'erreurs
✅ Centraliser la logique dans des services dédiés
✅ Documenter exhaustivement les patterns utilisés
❌ Ne pas mélanger différentes approches sans stratégie claire
❌ Éviter les hiérarchies d'erreurs trop complexes

#### ⚡ Performance et Maintenance
✅ Mettre en place des outils de monitoring des erreurs
✅ Implémenter des tests pour chaque scénario d'erreur
✅ Utiliser les patterns appropriés selon le contexte
❌ Ne pas négliger la documentation des erreurs
❌ Éviter les chaînes de gestion d'erreurs trop longues

### 💭 Réflexion Personnelle sur cet Article

#### Contexte de Rédaction
Cette analyse est le fruit d'une expérience (douloureuse) sur plusieurs projets TypeScript.
La rédaction a nécessité :
- L'analyse de multiples implémentations (3 ans d'essais et d'erreurs)
- La synthèse des meilleures pratiques (collecte de bonnes pratiques dans Notion.so)
- La validation des patterns présentés (mais pas encore convaincu)
- La simplification des concepts complexes (beaucoup de schémas)

#### Base Expérimentale
Les recommandations présentées proviennent :
- De nombreuses itérations sur des projets réels (Merci la Clean Architecture)
- De sessions de debugging complexes (Merci les bugs)   
- De retours d'équipes expérimentées (Merci aux collègues)
- De situations de production variées (Merci aux testeurs)

#### 🔮 Limitations et Perspectives

##### 🤔 Une Approche Parmi d'Autres
- Ces patterns représentent des solutions possibles, non LA solution
- Ils résultent de contextes et contraintes spécifiques
- D'autres approches peuvent être plus adaptées selon les cas

##### 📈 Évolution Continue
- Les patterns de gestion d'erreurs continuent d'évoluer
- TypeScript apporte régulièrement de nouvelles fonctionnalités
- L'écosystème s'enrichit de nouvelles solutions

##### ⚠️ Précautions d'Usage
- Ces patterns sont issus d'expériences concrètes
- Leur application nécessite une adaptation à votre contexte
- La complexité doit être justifiée par vos besoins réels

### 💌 Message aux Lecteurs

Il est important de noter que cette analyse n'aurait pas été possible sans :
- Une expérience concrète sur des projets complexes
- Des situations de production exigeantes
- Des échecs dont nous avons appris
- Des équipes expérimentées pour valider les approches

Les solutions présentées ici ne sont pas théoriques - elles ont été forgées par la pratique, affinées par l'expérience, et validées en production. Cependant, elles ne constituent pas un modèle universel, mais plutôt une source d'inspiration pour vos propres implémentations. 
