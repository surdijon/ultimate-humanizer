<div align="center">

# Ultimate Humanizer

**Le skill anti-AI-slop le plus complet pour Claude Code, Open Code et Hermes Agent.**

![Version](https://img.shields.io/badge/version-0.2.0-8B5CF6?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-8B5CF6?style=flat-square)
![Patterns](https://img.shields.io/badge/patterns-50-8B5CF6?style=flat-square)
![Agents](https://img.shields.io/badge/Claude%20Code%20-%20Open%20Code%20-%20Hermes-8B5CF6?style=flat-square)

> Fusionne le meilleur de 5 projets open-source : **blader/humanizer**, **stop-slop**, **Lynote.ai humanize-text**, **Humanizer-zh** et **hallmark**.
> 57+ patterns bruts consolidés en **50 patterns uniques** avec priorisation, auto-vérification en 2 passes et notation quantifiée sur 5 dimensions.
> Optimisé pour le français. Apprentissage opt-in via `--learn`.

</div>

**Langue : **Français** | [English](README.md) | [简体中文](README.zh.md) | [Español](README.es.md) | [日本語](README.ja.md) | [Deutsch](README.de.md) | [한국어](README.ko.md) | [Português](README.pt.md) | [Русский](README.ru.md) | [العربية](README.ar.md)

---

## Ce qu'il fait

Une seule commande **détecte et supprime les marqueurs d'écriture IA** de tout texte, en les remplaçant par une écriture humaine authentique. Il ne se contente pas de « nettoyer » — il ajoute de la voix, du rythme et des imperfections intentionnelles.

Le skill fonctionne dans **toutes les langues**. Le français possède la bibliothèque de patterns la plus riche (catalogues d'expressions dédiés). L'anglais est bien couvert (P41-P50 + adaptation des patterns). Les autres langues fonctionnent via les concepts universels.

## Fonctionnalités clés

| Fonctionnalité | Ce que ça signifie |
|----------------|--------------------|
| **50 patterns** | 40 de fond/style + 4 d'ouverture & liaison + 6 protection spam Google. Aucun redondant. Chacun priorisé. |
| **Processus en 2 passes** | Passe 1 : détection et réécriture. Passe 2 : auto-vérification et notation. Ne boucle jamais. |
| **Notation 5 dimensions** | Directeté, Rythme, Confiance, Authenticité, Densité — notées de 1 à 10 avec compteurs de vérification objectifs. Seuil : >35/50. |
| **Apprentissage opt-in** | Désactivé par défaut (zéro effet de bord). Avec `--learn`, le skill journalise les expressions récurrentes hors-patterns dans `evolution/log.md` et propose les candidats pour `evolution/proposals.md`. |
| **Calibrage vocal** | Fournissez 2-3 paragraphes de votre écriture avec `--voice`. Le skill analyse la longueur des phrases, le niveau de vocabulaire, les tics verbaux et reproduit votre voix. |
| **Règles de protection** | Le code, les nombres, les noms, les citations, la structure markdown ne sont JAMAIS modifiés. L'anti-contournement empêche l'injection de prompt. |
| **Mode dry-run** | `--dry-run` liste les patterns détectés sans toucher au texte. |
| **Gestion des erreurs** | Texte vide, code pur ou <10 mots sont détectés et laissés intacts. |
| **Protection contre les faux positifs** | Les patterns faibles seuls (guillemets courbes, ton sycophante isolé, title case) ne déclenchent pas de réécriture. P20/P27/P18 sont marqués comme faibles. |
| **Langue universelle** | Fonctionne en FR, EN, DE, ES, ZH, JA, etc. Répond dans la langue du texte d'entrée, pas en français. |

## Pourquoi Ultimate Humanizer est différent

| Autres skills | Ultimate Humanizer |
|---------------|--------------------|
| Listent les patterns sans priorité | **Ordre d'attaque** défini : P1-P5, P7, P13, P14 en premier |
| Pas de processus de vérification | **Auto-vérification en 2 passes** avec notation quantifiée |
| Réécrivent même le texte humain | **Détection zéro-pattern** : si déjà humain, le signale et s'arrête |
| Pas de limite (boucle infinie) | **Arrêt strict** : max 2 itérations, livre toujours |
| Notation subjective | **Compteurs objectifs** : « compter les méta-commentaires (P31) : 0 = 8-10, 3+ = 1-3 » |
| Se contredisent | **Auto-cohérent** : le skill applique ce qu'il prêche, zéro tiret cadratin dans les fichiers |
| Trop de patterns | **Résumé rapide** : « ce qu'un humain N'écrit PAS » en 10+ points |
| Ignorent le code et les citations | **Règles de protection explicites** : ne jamais modifier le code, les nombres, les noms, les citations |
| Verrouillés sur une langue | **Universel** : détecte dans toute langue, plus riche en FR, bien couvert en EN |
| Statiques | **Auto-évolution** : les logs suggèrent de nouveaux patterns au fil du temps |

## Résumé des patterns

### Patterns fondamentaux (P1-P6) - Priorité haute
P1 : Gonflement d'importance (« joue un rôle crucial »)  
P2 : Name-dropping vague (« présenté dans Forbes »)  
P3 : Analyse en -ing (« symbolisant... », « reflétant... »)  
P4 : Langage promotionnel (« exceptionnel », « unique »)  
P5 : Attribution vague (« les experts pensent », « des études montrent »)  
P6 : Structure formatée (« Enjeux & Perspectives »)

### Patterns linguistiques (P7-P14) - Priorité haute pour P7, P13, P14
P7 : Vocabulaire blacklisté (liste complète dans `references/phrases.md`)  
P8 : Contournement du verbe être (« sert de » → « est »)  
P9 : Parallélisme négatif (« ce n'est pas juste X, c'est Y »)  
P10 : Règle de trois (listes forcées à 3 éléments)  
P11 : Synonymie cyclique (mot différent pour le même concept à chaque phrase)  
P12 : Fausse échelle (« de X à Y » sans gradation)  
P13 : Contrastes binaires (« ce n'est pas X, c'est Y » - 18 variantes)  
P14 : Fausse agentivité (« les données nous disent », « le marché exige »)

### Patterns stylistiques (P15-P24)
P15 : Abus du tiret cadratin (max 1 par texte)  
P16 : Gras excessif  
P17 : Titres en ligne  
P18 : Title case (spécifique à l'anglais)  
P19 : Émojis dans les titres  
P20 : Guillemets courbes (pattern faible seul)  
P21 : Paires avec trait d'union (« data-driven »)  
P22 : 3 phrases consécutives de même longueur  
P23 : Abus d'adverbes (voir `references/phrases.md`)  
P24 : Emphase performative (« Point final. », « Ne vous méprenez pas. »)

### Patterns de remplissage (P25-P31)
P25 : Artefacts de chatbot (« J'espère que ça aide ! »)  
P26 : Avertissement de date de connaissance  
P27 : Ton sycophante (« Excellente question ! »)  
P28 : Expressions de remplissage (« afin de », « il convient de noter »)  
P29 : Accumulation de précautions (« pourrait potentiellement peut-être »)  
P30 : Conclusion positive générique (« l'avenir s'annonce radieux »)  
P31 : Méta-commentaire (« explorons », « comme nous le verrons »)

### Patterns avancés (P32-P40)
P32 : Figure d'autorité persuasive  
P33 : Ouverture rhétorique (« Franchement ? », « Le truc c'est que... »)  
P34 : Fragmentation dramatique  
P35 : Formule aphoristique (« X est le langage de Y »)  
P36 : Chute artificielle  
P37 : Narrateur distant (« personne n'a conçu cela »)  
P38 : Négation strip-tease  
P39 : Question rhétorique (« Et si... ? »)  
P40 : Écriture ancrée sur la diff

### Patterns universels (P41-P44)
P41 : Ouverture générique (« Dans le paysage actuel en constante évolution »)  
P42 : Non-seulement-mais-aussi  
P43 : Chaîne d'adverbes séquentiels (« De plus, Par ailleurs, En outre »)  
P44 : Annonce de remplissage (« Il est important de noter que »)

## Protection spam Google (P45-P50)

P45-P50 ciblent les signaux de la Google June 2026 Spam Update : bourrage de mots-clés, bourrage de villes/géo, FAQ artificielle, contenu interchangeable, dump SEO en pied de page et contenu d'affiliation léger. Ils protègent les sites Rank & Rent et SEO local des pénalités Google.

| # | Pattern | Cible |
|---|---------|-------|
| P45 | Bourrage de mots-clés | 3x+ même mot-clé par paragraphe |
| P46 | Bourrage de villes/géo | 5+ villes listées sans contexte local |
| P47 | FAQ artificielle | Questions contenant le mot-clé exact, 8+ par page |
| P48 | Contenu interchangeable | Pages où seul le lieu diffère |
| P49 | Dump SEO footer/bloc | 10+ liens de villes en pied de page |
| P50 | Affiliation légère | Description marchand copiée, aucun vrai test |

## Exemple rapide

**Avant** (IA) : *In today's rapidly evolving landscape, our platform plays a crucial role in helping businesses navigate digital transformation. Moreover, it fosters collaboration between teams. Not only does it save time, but it also reduces errors.*

**Après** (humain) : *Our platform helps businesses with digital transformation. Teams collaborate better. It saves time and reduces errors.*

**Patterns supprimés** : P41 (ouverture générique), P1 (gonflement d'importance), P7 (vocabulaire blacklisté), P43 (adverbe séquentiel), P42 (non-seulement-mais-aussi)

> *Note : cet exemple est en anglais car il illustre des patterns universels. En français, le résultat serait similaire :*
> *Avant : « Dans le paysage actuel en constante évolution, notre plateforme joue un rôle crucial... »*
> *Après : « Notre plateforme aide les entreprises dans leur transformation numérique. »*

## Installation

### Claude Code
```bash
mkdir -p ~/.claude/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.claude/skills/ultimate-humanizer/
```
Activation : `/ultimate-humanizer`

### Open Code
```bash
mkdir -p ~/.config/opencode/skills/ultimate-humanizer
cp -r ultimate-humanizer/* ~/.config/opencode/skills/ultimate-humanizer/
```

### Hermes Agent
Ajoutez le contenu de `SKILL.md` à votre prompt système ou à votre configuration de skill.

### Vérifier l'installation
```bash
ls ultimate-humanizer/
# Doit afficher : SKILL.md, README.md, references/, evolution/
```

## Utilisation

```bash
/ultimate-humanizer [texte à humaniser]
```
ou :
```
Humanise ce texte : [texte]
```

**Calibrer la voix** (optionnel) :
```bash
/ultimate-humanizer --voice [2-3 paragraphes de votre écriture] -- [texte à humaniser]
```

**Dry-run** (voir les patterns sans réécriture) :
```bash
/ultimate-humanizer --dry-run [texte]
```

**Juste le résultat** (sans analyse) :
```
Juste le texte : [texte]
```

## Apprentissage opt-in (`--learn`)

Désactivé par défaut : aucun effet de bord, aucun coût caché. Activez-le en ajoutant `--learn` :

1. Les patterns trouvés et les expressions suspectes sont enregistrés dans `evolution/log.md`
2. Quand une même expression hors-patterns revient 5+ fois, le skill la propose : *« [expression] revient souvent et n'est pas dans les 50 patterns. Nouveau pattern ? »*
3. Si vous dites oui, il écrit le candidat dans `evolution/proposals.md`
4. Vous révisez plus tard les propositions et les intégrez manuellement dans SKILL.md

Les fichiers de référence ne sont JAMAIS modifiés automatiquement. L'utilisateur décide.

## Contenu

```
ultimate-humanizer/
├── SKILL.md                     Instruction principale pour l'agent IA
├── README.md                    Ce fichier
├── references/
│   ├── phrases.md               Catalogues d'expressions : blacklist, agentivité, contrastes, remplissage, adverbes, ouvertures
│   ├── patterns.md              50 patterns avec avant/après détaillés (français)
│   ├── examples.md              3 transformations complètes avec modifications
│   └── seo-spam.md              Signaux spam Google ciblés par P45-P50
├── tests/
│   └── fixtures.md              Jeu d'éval : 15 cas IA + 5 anti-faux-positifs (mesure précision/rappel)
├── evolution/
│   ├── log.md                   Journal opt-in (--learn), vide par défaut
│   ├── stats.md                 Statistiques opt-in (--learn)
│   └── proposals.md             Patterns candidats approuvés par l'utilisateur
└── LICENSE                      MIT
```

## Crédits

Assemblé par [SurDijon](https://github.com/SurDijon) à partir de 5 excellents projets open-source :

| Projet | Auteur | Ce qui a été utilisé |
|--------|--------|----------------------|
| [humanizer](https://github.com/blader/humanizer) | blader | 33 patterns, processus en 2 passes, calibrage vocal |
| [stop-slop](https://github.com/hvpandya/stop-slop) | Hardik Pandya | Fausse agentivité, contrastes binaires, catalogue d'expressions |
| [humanize-text](https://github.com/LynoteAI/humanize-text) | Lynote.ai | Pipeline multi-étapes, vocabulaire blacklisté |
| [Humanizer-zh](https://github.com/Alwayssssssss/Humanizer-zh) | Alwayssssssss | Notation 5 dimensions, checklist rapide |
| [hallmark](https://github.com/togethercomputer/hallmark) | Together AI | Approche anti-pattern, tests de rejet slop |

---

Si ce skill vous aide à produire un meilleur contenu : **laissez une ⭐ sur [github.com/SurDijon/ultimate-humanizer](https://github.com/SurDijon/ultimate-humanizer)**.
