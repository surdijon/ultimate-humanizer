# Patterns détaillés - Avant / Après

Chaque pattern est présenté avec :
- **Marqueurs** - ce qui déclenche la détection
- **Pourquoi c'est IA** - l'explication
- **Avant** - texte original
- **Après** - texte corrigé

---

## P1 - Gonflement d'importance

**Marqueurs** : "joue un rôle crucial", "moment charnière", "représente", "marque un tournant", "fondamental"

**Pourquoi c'est IA** : Les LLM sont entraînés à tout présenter comme important. Aucun sujet n'est "banal" pour une IA.

**Avant** : *"Cette décision marque un tournant fondamental dans l'histoire de l'entreprise et représente une étape cruciale dans notre développement."*

**Après** : *"Cette décision augmente notre chiffre d'affaires de 15%. Nous embauchons 3 personnes."*

---

## P2 - Name-dropping vague

**Marqueurs** : "cité dans le NYT, BBC, Forbes", "largement reconnu", "acclamé par la critique", "suivi par des milliers"

**Pourquoi c'est IA** : Les LLM mémorisent que X est connu mais pas les détails. Donc ils généralisent.

**Avant** : *"Cette startup primée a été présentée dans Forbes et TechCrunch."*

**Après** : *"Forbes a classé l'entreprise n°3 des startups French Tech en 2024."* (ou suppression si rien de spécifique)

---

## P3 - Analyse superficielle en -ing

**Marqueurs** : Phrases qui finissent par "symbolisant...", "reflétant...", "incarnant...", "illustrant...", "témoignant de..."

**Pourquoi c'est IA** : Les LLM ajoutent automatiquement une "profondeur" artificielle en fin de phrase.

**Avant** : *"Le nouveau musée a attiré 50 000 visiteurs, témoignant de l'intérêt croissant pour l'art contemporain."*

**Après** : *"Le nouveau musée a attiré 50 000 visiteurs."* (ou sourcer : "selon la directrice, cela dépasse les prévisions de 20%")

**NOTE : 'favorisant' peut aussi être détecté par P7 (vocabulaire blacklisté). Si déjà corrigé par P7, ne pas compter deux fois.**

---

## P4 - Langage promotionnel

**Marqueurs** : "époustouflant", "magnifique", "exceptionnel", "unique", "incroyable", "extraordinaire", "incontournable", "remarquable"

**Pourquoi c'est IA** : Les LLM suroptimisent pour un ton positif. Le résultat est un puffery constant.

**Avant** : *"Cette magnifique villa offre une vue époustouflante sur la mer Méditerranée."*

**Après** : *"Cette villa de 120m² donne sur la mer."* (concret)

---

## P5 - Attribution vague

**Marqueurs** : "Les experts pensent que", "beaucoup s'accordent à dire", "certains analystes estiment", "selon les recherches", "des études montrent"

**Pourquoi c'est IA** : Les LLM citent des généralités quand ils n'ont pas de source spécifique.

**Avant** : *"Des études montrent que le télétravail augmente la productivité."*

**Après** : *"L'étude de Stanford (2023) sur 1000 employés montre une hausse de productivité de 13%."* ou suppression si non sourçable.

---

## P6 - Structure formatée

**Marqueurs** : Sections "Défis", "Perspectives", "Solutions", "Recommandations" - formatées comme un plan produit

**Pourquoi c'est IA** : Les LLM par défaut structurent tout en sections équilibrées.

**Avant** : *"Défis & Perspectives - Le secteur fait face à trois défis majeurs : 1) la réglementation, 2) la concurrence, 3) l'innovation."*

**Après** : *"Le secteur subit une nouvelle réglementation européenne depuis mars. Deux concurrents ont levé des fonds."*

---

## P7 - Vocabulaire IA blacklisté

Voir références/phrases.md pour la liste complète.

**Avant** : *"Cet outil permet de naviguer dans le paysage complexe de la transformation numérique, favorisant la collaboration entre les équipes."*

**Après** : *"Cet outil aide les équipes à collaborer sur des projets de transformation numérique."*

---

## P8 - Évitement du verbe être

**Marqueurs** : "sert de", "dispose de", "constitue", "représente", "offre", "propose" - au lieu de "est" / "a"

**Avant** : *"Le module sert d'interface centralisée pour la gestion des projets."*

**Après** : *"Le module est l'interface centrale de gestion des projets."*

**ATTENTION : 'offre', 'propose', 'dispose de' sont des verbes français normaux. Ne signaler que si 3+ occurrences dans le même paragraphe.**

---

## P9 - Parallélisme négatif

**Marqueurs** : "Ce n'est pas seulement X, c'est Y", "Non pas X mais Y"

**Avant** : *"Ce n'est pas seulement une fonctionnalité, c'est un changement de paradigme."*

**Après** : *"C'est un changement de paradigme."*

**NOTE : P9 est un sous-cas de P13. Si P9 est détecté, NE compte PAS P13 en plus (et vice-versa). L'un ou l'autre, pas les deux.**

---

## P10 - Règle de trois

**Marqueurs** : Listes de 3 éléments rhétoriques (innovation, inspiration, impact / rapidité, fiabilité, sécurité)

**Avant** : *"Notre plateforme repose sur trois piliers : la rapidité, la fiabilité et la sécurité."*

**Après** : *"Notre plateforme va vite, ne plante pas, et protège vos données."* (ou 2, ou 4 - pas 3)

---

## P11 - Synonym cycling

**Marqueurs** : Utiliser un mot différent pour le même concept à chaque phrase

**Avant** : *"Le designer crée l'interface. Le graphiste conçoit les visuels. L'UI designer élabore la charte."* (même rôle, 3 mots différents)

**Après** : *"Le designer crée l'interface, conçoit les visuels et élabore la charte."* (répétition assumée)

---

## P12 - Fausse gamme

**Marqueurs** : "De X à Y" où X et Y ne sont pas sur une échelle pertinente

**Avant** : *"De la startup à la multinationale, notre solution s'adapte à toutes les tailles d'entreprise."*

**Après** : *"Notre solution convient aux entreprises de 10 à 10 000 employés."*

---

## P13 - Binary contrastes

Voir références/phrases.md pour les 18 variantes.

**Avant** : *"La question n'est pas de savoir si nous devons adopter l'IA, mais comment l'intégrer intelligemment."*

**Après** : *"Nous devons intégrer l'IA intelligemment."*

---

## P14 - Fausse agency

Voir références/phrases.md.

**Avant** : *"Les données nous disent que les utilisateurs préfèrent une navigation simplifiée."*

**Après** : *"Les utilisateurs préfèrent une navigation simplifiée."* (ou : "Notre analyse des logs montre que 80% des utilisateurs..." - sourcé)

---

## P15 - Tiret cadratin

**Détection** : plus d'1 tiret cadratin dans le texte, ou 1 si utilisé de manière artificielle (incise non justifiée).

**Règle : Maximum 1 par texte si inévitable. Zéro est l'idéal.**

**Avant** : *"Le design - c'est ce qui fait la différence - doit être pensé dès le départ."* (2 tirets)

**Après** : *"Le design doit être pensé dès le départ. C'est ce qui fait la différence."* (zéro tiret)

---

## P16 - Gras excessif

**Marqueurs** : Mise en gras de 3+ termes par page, surtout en milieu de phrase

**Avant** : *"Notre **solution innovante** vous permet de **gérer efficacement** vos **projets complexes**."*

**Après** : *"Notre solution vous permet de gérer vos projets."*

---

## P17 - Listes à puces avec titre inline

**Marqueurs** : "- **Titre :** Description" utilisé comme format par défaut

**Avant** : *"- **Rapidité :** Notre outil est 2x plus rapide. - **Fiabilité :** 99.9% uptime garanti."*

**Après** : *"Notre outil est 2x plus rapide avec 99.9% d'uptime."*

---

## P18 - Casse titre dans les headings

**Avant** : *"## How To Use This Tool For Maximum Results"* → *"## How to use this tool for maximum results"*

**Après** : *"## Comment utiliser cet outil pour maximiser vos résultats"*

**NOTE : Ce pattern cible l'anglais. En français, appliquer uniquement si le titre utilise la casse anglaise par erreur.**

---

## P19 - Émojis

**Avant** : *"🚀 Découvrez notre nouvelle fonctionnalité !"*

**Après** : *"Découvrez notre nouvelle fonctionnalité."*

---

## P20 - Guillemets courbes

**Avant** : *"Il a dit : « C'est magnifique »."* → *"Il a dit: \"C'est magnifique\"."*

**NOTE : Pattern FAIBLE. Ne JAMAIS corriger seul. Combiner avec d'autres patterns.**

---

## P21 - Paires soudées par trait d'union

**Avant** : *"Notre approche data-driven et client-centric garantit des résultats cross-functional."*

**Après** : *"Notre approche, guidée par les données et centrée sur le client, garantit des résultats dans toute l'entreprise."*

---

## P22 - 3 phrases consécutives de même longueur

**Détection** : Compter les mots par phrase. Si 3 phrases consécutives ont ≈ même longueur (±3 mots), casser ou fusionner.

**Alternative** : compter les caractères (plus fiable en français).

**Avant** : *"Le marché évolue rapidement. Les clients changent leurs habitudes. Les entreprises doivent s'adapter."* (6-6-6 mots)

**Après** : *"Le marché évolue rapidement, les clients changent leurs habitudes, et les entreprises doivent s'adapter pour survivre."* (5-7-10 mots)

---

## P23 - Abus d'adverbes

Voir références/phrases.md pour la liste.

**Avant** : *"Nous sommes vraiment ravis de vous présenter cette solution fondamentalement innovante."*

**Après** : *"Nous sommes ravis de vous présenter cette solution."*

---

## P24 - Emphase performative

**Marqueurs** : "Full stop.", "Que cela soit clair.", "Make no mistake."

**Avant** : *"Que cela soit clair : nous ne ferons pas de compromis sur la qualité."*

**Après** : *"Nous ne ferons pas de compromis sur la qualité."*

---

## P25 - Artefacts chatbot

**Avant** : *"J'espère que ces informations vous ont été utiles ! N'hésitez pas si vous avez d'autres questions."*

**Après** : *(supprimé - l'information se suffit à elle-même)*

---

## P26 - Avertissements de date-limite

**Marqueurs** : "Selon les informations disponibles en...", "As of my last update", "Based on my training data", "D'après ma base de connaissances"

**Avant** : *"Selon les informations disponibles jusqu'en mai 2025, le marché de l'IA était en pleine expansion."*

**Après** : *"En mai 2025..."* (ou supprimer)

---

## P27 - Ton sycophante

**Avant** : *"Excellente question ! Vous avez tout à fait raison de souligner ce point crucial."*

**Après** : *"Bonne question."* ou répondre directement.

**ATTENTION : 'Excellente question' ou 'Bonne question' peuvent être authentiques dans une conversation réelle. Ne corriger que si la flatterie est excessive ou non méritée.**

---

## P28 - Phrases de remplissage

Voir références/phrases.md.

**Avant** : *"Afin de maximiser vos résultats, il convient de noter que la configuration initiale est importante."*

**Après** : *"Pour maximiser vos résultats, configurez correctement l'outil dès le départ."*

---

## P29 - Surenchère d'hésitation

**Avant** : *"Il pourrait potentiellement être possible que la politique ait peut-être un impact sur..."*

**Après** : *"La politique pourrait avoir un impact sur..."*

---

## P30 - Conclusion positive générique

**Avant** : *"L'avenir de l'éducation s'annonce radieux, porté par l'innovation technologique."*

**Après** : *"L'éducation en ligne a augmenté de 40% en France en 2024."* (concret) ou supprimer.

---

## P31 - Méta-commentaire

**Avant** : *"Dans cet article, nous allons explorer les tendances du marketing digital et découvrir comment les marques peuvent tirer parti des nouvelles technologies."*

**Après** : *"Les marques utilisent les nouvelles technologies marketing pour..."* (commencer directement)

---

## P32 - Figure d'autorité persuasive

**Avant** : *"Au fond, ce qui compte vraiment dans un framework, c'est sa capacité à s'adapter."*

**Après** : *"Un bon framework s'adapte."*

---

## P33 - Ouverture rhétorique

**Avant** : *"Honnêtement ? Le truc, c'est que la plupart des gens sous-estiment l'importance du design."*

**Après** : *"La plupart des gens sous-estiment l'importance du design."*

---

## P34 - Fragmentation dramatique

**Avant** : *"Le silence. C'est tout. C'est ce qui reste après un bug en production."*

**Après** : *"Après un bug en production, il ne reste que le silence."*

---

## P35 - Formule aphoristique

**Avant** : *"Le design n'est pas une destination, c'est un voyage."*

**Après** : *"Le design s'améliore en continu."*

---

## P36 - Punchline artificielle

**Avant** : *"Nous avons tout reconstruit. À partir de zéro. Et ça a marché."* (3 phrases courtes dramatiques)

**Après** : *"Nous avons tout reconstruit à partir de zéro, et ça a marché."*

---

## P37 - Narrateur distant

**Avant** : *"Personne n'a conçu le système pour échouer. Il a simplement grandi de manière organique."*

**Après** : *"L'équipe n'a pas conçu le système pour échouer. Il a grandi sans architecture claire."*

---

## P38 - Négation en striptease

**Avant** : *"Ce projet n'est pas un simple redesign. Ce n'est pas non plus une refonte technique. C'est une réinvention complète."*

**Après** : *"Ce projet est une réinvention complète."*

---

## P39 - Setup rhétorique

**Avant** : *"Et si la solution à nos problèmes se trouvait là, sous nos yeux ? Et si nous regardions au mauvais endroit depuis le début ?"*

**Après** : *"La solution se trouve peut-être là, sous nos yeux."*

---

## P40 - Écriture ancrée dans le diff

**Avant** : *"La version 2.1 n'utilise plus jQuery, ce qui réduit le temps de chargement. Elle supprime également les appels API redondants."* (raconte ce qui a changé)

**Après** : *"La version 2.1 utilise du JavaScript natif. Elle charge les pages en 1.2s au lieu de 2.8s."* (décrit l'état actuel)

---

## P41 - Generic opener (universal)

**Marqueurs** : "In today's rapidly evolving landscape", "In today's digital age", "In this modern era" / "A l'ere du numerique", "Dans un monde en constante evolution"

**Pourquoi c'est IA** : LLMs default to time-wasting openers instead of starting with the subject. Same in any language.

**Avant (EN)** : *"In today's rapidly evolving landscape, businesses must adapt to stay competitive."*

**Apres (EN)** : *"Businesses must adapt to stay competitive."*

**Avant (FR)** : *"A l'ere du numerique, les entreprises doivent s'adapter pour rester competitives."*

**Apres (FR)** : *"Les entreprises doivent s'adapter pour rester competitives."*

**NOTE : Pattern universel. Les marqueurs exacts dependent de la langue (cf. P7 pour les equivalents francais).**

---

## P42 - Not-only-but-also (universal)

**Marqueurs** : "Not only X, but also Y" / "Non seulement X, mais aussi Y", "Non seulement X mais egalement Y"

**Pourquoi c'est IA** : LLMs use this construction to create fake emphasis. Humans use "and" instead.

**Avant (EN)** : *"Not only does the tool save time, but it also reduces errors."*

**Apres (EN)** : *"The tool saves time and reduces errors."*

**Avant (FR)** : *"Non seulement cet outil fait gagner du temps, mais il reduit aussi les erreurs."*

**Apres (FR)** : *"Cet outil fait gagner du temps et reduit les erreurs."*

**NOTE : Pattern universel. En francais, "non seulement... mais aussi" sans la negatif — detecter des les premieres occurrences. Overlap avec P13 (binary contrastes).**

---

## P43 - Sequence adverb string (universal)

**Marqueurs** : EN: "Moreover,", "Furthermore,", "Additionally," in consecutive sentences. FR: "De plus,", "En outre,", "Par ailleurs,", "Qui plus est," en debut de phrases consecutives.

**Pourquoi c'est IA** : LLMs structure arguments linearly with explicit connectors. Humans vary sentence starts or use implicit connection.

**Avant (EN)** : *"The platform is fast. Moreover, it is reliable. Additionally, it scales easily."*

**Apres (EN)** : *"The platform is fast, reliable, and scales easily."*

**Avant (FR)** : *"La plateforme est rapide. De plus, elle est fiable. Par ailleurs, elle passe a l'echelle facilement."*

**Apres (FR)** : *"La plateforme est rapide, fiable, et passe facilement a l'echelle."*

**NOTE : Pattern universel. Ne pas corriger si les adverbes sont separes par des paragraphes (structure legitime).**

---

## P44 - Filler announcement (universal)

**Marqueurs** : EN: "It is important to note that", "It is worth noting that". FR: "Il est a noter que", "Il convient de mentionner que", "Il est important de souligner que"

**Pourquoi c'est IA** : These delay the actual statement. Humans state the fact directly.

**Avant (EN)** : *"It is important to note that the system requires regular maintenance."*

**Apres (EN)** : *"The system requires regular maintenance."*

**Avant (FR)** : *"Il est important de noter que le systeme necessite une maintenance reguliere."*

**Apres (FR)** : *"Le systeme necessite une maintenance reguliere."*

**NOTE : Pattern universel. En francais, overlap avec P28 (phrases de remplissage). Ne pas compter P28 + P44 sur la meme phrase. P28 est plus large (inclut "afin de", "au niveau de"...). P44 ne couvre que les annonces de type "il est a noter".**

---

## P45 - Keyword stuffing (Google Spam)

**Marqueurs** : Meme mot clef 3x+ par paragraphe, variantes forcees du mot clef dans chaque Hn, accumulation de villes/chiffres

**Pourquoi c'est spam** : Google SpamBrain detecte le keyword stuffing comme tentative de manipulation du classement. Juin 2026 Spam Update le cible directement.

**Avant (FR)** : *"Nous sommes experts en SEO a Dijon. Le SEO a Dijon passe par une strategie locale. Pour un SEO efficace a Dijon, contactez-nous."* (3x "SEO a Dijon" dans 3 phrases)

**Apres (FR)** : *"Nous sommes experts en referencement local a Dijon. Notre strategie combine contenu, Google Business et liens locaux."*

**Avant (EN)** : *"We provide SEO services in London. London SEO requires local expertise. For the best London SEO, contact us."*

**Apres (EN)** : *"We provide local search optimization in London. Our strategy combines content, Google Business, and local links."*

**NOTE : Pattern lie a Google Spam Update. Ne pas confondre avec P1 (gonflement). P45 cible la REPETITION keyword, pas l'importance gonflee.**

---

## P46 - City / Geo stuffing (Google Spam)

**Marqueurs** : Liste de 5+ villes dans une section, phrase identique avec seule la ville qui change, template local clone

**Pourquoi c'est spam** : Les pages "service + ville" quasi identiques sont assimilees a des doorway pages par Google.

**Avant (FR)** : *"Nous intervenons a Dijon, Besancon, Nancy, Metz, Strasbourg, Troyes, Reims, Chaumont, Vesoul, Belfort."* (10 villes)

**Apres (FR)** : *"Nous intervenons a Dijon et dans un rayon de 50km."* (honnete, non manipulatorie)

**NOTE : Pattern critique pour les sites locaux et Rank & Rent. Si 5+ pages locales ont exactement le meme contenu seule la ville changee, c'est P46 + P48 combines.**

---

## P47 - Artificial FAQ (Google Spam)

**Marqueurs** : Questions formulees avec le mot clef exact, 8+ questions sur la meme page, FAQ duplicate sur 5+ pages

**Pourquoi c'est spam** : Les FAQ creees uniquement pour ranker sont un signal de faible qualite. Google les ignore ou les penalise.

**Avant (FR)** : *"Q: Pourquoi choisir notre agence SEO a Dijon ? R: Parce que nous sommes specialises en SEO a Dijon depuis 10 ans."* (question = keyword exact)

**Apres (FR)** : *"Nous accompagnons les entreprises dijonaises depuis 2015."* (info directement, sans fausse question)

**NOTE : Ne pas supprimer les FAQ authentiques (questions vraiment posees par les clients). Ne cibler que les FAQ artificielles.**

---

## P48 - Interchangeable content (Google Spam)

**Marqueurs** : Pages ou seule la localite differe, structure Hn identique, intro identique mot pour mot

**Pourquoi c'est spam** : Le contenu echangeable est le signal principal du "scaled content abuse". Google le detecte et declasse le cluster entier.

**Avant (FR)** : *"Bienvenue chez [Agence] a [Ville]. Nous proposons du [service] de qualite a [Ville] et ses environs."* (template = permutation de ville)

**Apres (FR)** : *"Notre agence couvre la Bourgogne-Franche-Comte avec des interventions specifiques adaptees a chaque territoire."* (hub unique)

**NOTE : Si 3+ pages correspondent a ce pattern, recommander la fusion en une page hub + pages locale vraiment differentiees, pas juste une reecriture template.**

---

## P49 - Footer / block SEO dump (Google Spam)

**Marqueurs** : Liste de 10+ villes en footer, liens exact match vers toutes les pages, bloc "Nos autres sites" avec ancres optimisees

**Pourquoi c'est spam** : Google ignore les footers bourres de liens. Les blocs de villes en footer sont un signal de site usine.

**Avant (FR)** : *"Nos villes : Dijon | Besancon | Nancy | Metz | Strasbourg | Troyes | Reims | Chaumont | Vesoul | Belfort"* (footer avec 10 villes en lien)

**Apres (FR)** : *Footer reduit a : "Contact | Mentions legales"* (footer minimum, pas de ville)

**NOTE : Verifier aussi les sidebars, les blocs "Nos sites", et les injections en bas de page.**

---

## P50 - Thin affiliate (Google Spam)

**Marqueurs** : Description copiee du marchand, pas de test reel, pas de rel=sponsored, comparateur de prix sans analyse

**Pourquoi c'est spam** : Google penalise les pages affiliees sans valeur ajoutee depuis l'update de 2024. Le spam update 2026 renforce cette detection.

**Avant (FR)** : *"Le [produit] est un excellent choix pour vos besoins. Commandez-le des maintenant sur [lien partenaire]."* (description generique, pas de test)

**Apres (FR)** : *"Nous avons teste le [produit] pendant 3 semaines. Voici ce que nous en pensons..."* (ou suppression de la page)

**NOTE : Si aucun test reel n'est disponible, recommander noindex ou suppression. Ne jamais inventer de test.**

---
