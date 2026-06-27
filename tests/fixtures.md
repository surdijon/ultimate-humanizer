# Jeu d'évaluation — ultimate-humanizer

Ce fichier sert à mesurer la **précision** et le **rappel** de la détection des 50 patterns d'écriture IA en français.

- Les **cas positifs** contiennent volontairement un ou plusieurs patterns IA. La détection doit retrouver au moins les patterns listés sous `Patterns attendus`. Tout pattern listé non détecté fait baisser le rappel ; tout pattern signalé hors liste (et non présent) fait baisser la précision.
- Les **cas négatifs** sont des textes déjà humains. La détection ne doit déclencher **aucune** correction. Le moindre signalement sur ces cas est un faux positif.

Convention : un cas par section. Le texte est en blockquote. La ligne `Patterns attendus` liste les codes Pxx (ou `aucun`). Pour les cas négatifs, une phrase explique le piège.

Rappel des règles de comptage utiles aux fixtures :
- P9 est un sous-cas de P13 : on attend l'un OU l'autre, pas les deux sur la même construction.
- P28 et P44 ne se cumulent pas sur la même phrase ("il est à noter que" = P28/P44, on compte une seule fois). En français, on note P28.
- P3 ("favorisant") et P7 (vocabulaire blacklisté) ne se comptent pas deux fois sur le même mot.
- P20 (guillemets courbes) et P27 (sycophante) seuls sont des patterns faibles : ne jamais déclencher une correction sur eux seuls.

---

## Cas positifs

### Cas 1 — Page d'accueil agence web

> À l'ère du numérique, votre présence en ligne joue un rôle crucial dans le développement de votre entreprise. Notre agence vous propose une approche unique pour transformer votre site en un véritable levier de croissance. Nous mettons l'innovation, la performance et la proximité au cœur de chaque projet. Ce n'est pas seulement un site web, c'est un partenaire de votre réussite. Ensemble, construisons le monde de demain.

**Patterns attendus** : P41, P1, P4, P7, P10, P9

---

### Cas 2 — Article de blog marketing

> Dans cet article, nous allons explorer les tendances qui façonnent le marketing digital. Le marché évolue rapidement. Les marques changent leurs méthodes. Les consommateurs revoient leurs attentes. Des études montrent que la personnalisation augmente l'engagement. Les données nous disent que les clients attendent des expériences sur mesure, témoignant d'une exigence croissante envers les entreprises.

**Patterns attendus** : P31, P22, P5, P14, P3

---

### Cas 3 — Description produit e-commerce

> Cette montre exceptionnelle au design époustouflant est un incontournable de votre collection. Élégante, robuste et intemporelle, elle s'adapte à toutes les occasions. De la réunion d'affaires à la soirée entre amis, elle vous accompagne partout. Il convient de mentionner que son bracelet est ajustable. Un objet remarquable qui ne vous laissera pas indifférent.

**Patterns attendus** : P4, P10, P12, P28

---

### Cas 4 — Page locale serrurier à Dijon

> Vous cherchez un serrurier à Dijon ? Notre équipe de serruriers à Dijon intervient 24h/24. Pour tout dépannage de serrurier à Dijon, un seul numéro. Nous intervenons à Dijon, Chenôve, Talant, Quetigny, Longvic, Marsannay-la-Côte, Fontaine-lès-Dijon, Saint-Apollinaire, Chevigny-Saint-Sauveur et Plombières-lès-Dijon. Pourquoi choisir notre serrurier à Dijon ? Parce que nous sommes le serrurier à Dijon le plus rapide.

**Patterns attendus** : P45, P46, P47

---

### Cas 5 — FAQ SEO consultant

> Q : Pourquoi faire appel à un consultant SEO à Lyon ?
> R : Parce qu'un consultant SEO à Lyon connaît le marché local.
> Q : Combien coûte un consultant SEO à Lyon ?
> R : Le tarif d'un consultant SEO à Lyon dépend de vos besoins.
> Q : Comment choisir son consultant SEO à Lyon ?
> R : Vérifiez les références de votre consultant SEO à Lyon.
> Q : Le consultant SEO à Lyon garantit-il des résultats ?
> R : Un bon consultant SEO à Lyon vous donne une stratégie claire.

**Patterns attendus** : P47, P45

---

### Cas 6 — Post LinkedIn motivation

> Honnêtement ? Le truc, c'est que la plupart des gens sous-estiment la discipline. Nous avons tout reconstruit. À partir de zéro. Et ça a marché. La réussite n'est pas une destination, c'est un voyage. Et si la clé du succès se trouvait dans nos habitudes quotidiennes ? Au fond, ce qui compte vraiment, c'est la régularité.

**Patterns attendus** : P33, P36, P35, P39, P32

---

### Cas 7 — Fiche métier plombier

> Le plombier joue un rôle fondamental dans le confort de votre logement. Ce professionnel ne se contente pas de réparer des fuites, il garantit la salubrité de votre habitat. Notre métier repose sur trois valeurs : la réactivité, le savoir-faire et la transparence. Au sein de notre réseau, chaque intervention est réalisée dans le but de vous satisfaire. L'avenir de la plomberie s'annonce prometteur, porté par les nouvelles technologies.

**Patterns attendus** : P1, P9, P10, P28, P30

---

### Cas 8 — Section "À propos" startup

> Notre solution data-driven et client-centric révolutionne la gestion de projet. Elle permet de naviguer dans le paysage complexe de la transformation numérique, favorisant la collaboration entre les équipes. Notre plateforme apprend de vos usages et s'améliore en continu. De plus, elle réduit les coûts. Par ailleurs, elle gagne du temps. En outre, elle simplifie le reporting.

**Patterns attendus** : P21, P7, P14, P43

---

### Cas 9 — Page "Nos engagements" service B2B

> Que cela soit clair : nous ne faisons aucun compromis sur la qualité. Notre engagement, c'est l'excellence à chaque étape. Non seulement nous livrons dans les délais, mais nous dépassons aussi vos attentes. Il est important de souligner que notre support reste disponible 7j/7. Nous sommes vraiment fiers de vous accompagner dans cette aventure fondamentalement nouvelle.

**Patterns attendus** : P24, P42, P28, P23

---

### Cas 10 — Introduction guide pratique

> Dans un monde en constante évolution, la gestion du temps représente un enjeu capital. Cet article va vous dévoiler les méthodes les plus efficaces. Comme nous le verrons, l'organisation est la clé. Imaginez un monde où chaque journée serait parfaitement maîtrisée. Ce guide explore en profondeur les leviers d'une productivité durable.

**Patterns attendus** : P41, P1, P7, P31, P39

---

### Cas 11 — Bloc footer multi-villes

> Nos zones d'intervention : Dijon | Besançon | Nancy | Metz | Strasbourg | Troyes | Reims | Chaumont | Vesoul | Belfort | Mulhouse | Colmar. Retrouvez aussi nos autres sites : serrurier-besancon.fr, plombier-nancy.fr, electricien-metz.fr. Contactez votre artisan local près de chez vous, où que vous soyez.

**Patterns attendus** : P49, P46

---

### Cas 12 — Conclusion d'article tech

> Pour conclure, l'intelligence artificielle marque un tournant fondamental dans notre rapport au travail. Ce n'est pas une simple évolution, c'est une révolution. Les experts s'accordent à dire que les métiers vont profondément changer. L'avenir s'annonce radieux pour ceux qui sauront s'adapter. J'espère que cet article vous a été utile, n'hésitez pas à partager vos questions en commentaire !

**Patterns attendus** : P1, P9, P5, P30, P25

---

### Cas 13 — Page service consulting (puffery + structure)

> Notre cabinet propose une approche **véritablement innovante** du conseil en stratégie. Nous vous aidons à **gérer efficacement** vos enjeux les plus **complexes**. La transformation ne consiste pas à suivre les tendances, mais à créer les vôtres. De la PME à la multinationale, notre méthode s'adapte. Notre accompagnement constitue un atout décisif pour votre croissance.

**Patterns attendus** : P16, P13, P12, P8, P23

---

### Cas 14 — Page d'accueil restaurant (tirets cadratins)

> Notre cuisine — c'est notre fierté — célèbre les produits du terroir. Chaque assiette — pensée avec soin — raconte une histoire. Le chef sélectionne — avec exigence — les meilleurs ingrédients de saison. Une expérience unique vous attend, dans un cadre chaleureux et raffiné, au cœur de la ville.

**Patterns attendus** : P15, P4

---

### Cas 15 — Présentation logiciel SaaS

> Notre outil ne se contente pas de gérer vos tâches. Ce n'est pas qu'un agenda, c'est un assistant. Il sert d'interface centralisée pour vos équipes. Il dispose d'un tableau de bord, il offre des rapports détaillés, il propose des intégrations multiples. La plateforme communique vos priorités et l'architecture garantit la sécurité de vos données.

**Patterns attendus** : P38, P8, P14, P9

---

## Cas négatifs (anti-faux-positifs)

### Cas 16 — Avis client honnête et mitigé

> J'ai testé ce clavier pendant deux semaines. Les touches sont agréables, un peu bruyantes quand même, surtout la barre espace. Le repose-poignet en similicuir s'est mis à pegueler au bout de dix jours, ce qui m'agace. Pour le prix, ça reste correct, mais j'aurais préféré un câble tressé plutôt que cette gaine plastique qui marque vite. Je le garde, faute de mieux.

**Patterns attendus** : aucun. Piège : opinions tranchées, détails concrets inhabituels et sentiments mitigés sont des signes d'écriture humaine à préserver, pas à corriger.

---

### Cas 17 — Documentation technique sèche

> La fonction `parseConfig()` lit le fichier `config.yaml` à la racine du projet. Si le fichier est absent, elle retourne un objet vide et écrit un avertissement dans les logs. Les clés `port` et `host` sont obligatoires. La valeur par défaut du timeout est 30 secondes. En cas d'erreur de parsing, l'exception `ConfigError` est levée avec le numéro de ligne fautif.

**Patterns attendus** : aucun. Piège : écriture sèche de documentation technique, verbes "retourne/lit" légitimes ; le code et les noms de fonctions sont protégés et ne doivent pas être touchés.

---

### Cas 18 — Registre formel légitime (courrier administratif)

> Madame, Monsieur, par la présente, je vous informe de ma décision de résilier mon contrat d'assurance habitation à compter du 31 août. Conformément à l'article L113-12 du Code des assurances, je respecte le préavis de deux mois. Je vous prie de bien vouloir m'adresser un accusé de réception. Veuillez agréer mes salutations distinguées.

**Patterns attendus** : aucun. Piège : le registre soutenu et les formules de politesse administratives sont légitimes dans ce contexte ; "par la présente" et "veuillez agréer" ne sont pas du remplissage IA ici.

---

### Cas 19 — Récit personnel avec voix

> Le café était tiède et trop sucré, mais je l'ai bu quand même parce qu'il était six heures et que je n'avais pas dormi. Mon train avait du retard, comme d'habitude. J'ai relu mes notes une dernière fois sur le quai. Franchement, je n'étais pas sûr de moi. L'entretien s'est bien passé, finalement. Enfin, je crois.

**Patterns attendus** : aucun. Piège : incises authentiques ("enfin, je crois"), détails sensoriels spécifiques et hésitation sincère sont une vraie voix humaine, pas du throat-clearing IA.

---

### Cas 20 — Texte court avec guillemets courbes et terme formel

> Le directeur a déclaré : « Nous maintenons nos objectifs pour le trimestre. » Les ventes ont reculé de 4 % en juin. L'entreprise compte 212 salariés sur trois sites.

**Patterns attendus** : aucun. Piège : guillemets courbes seuls (P20) sont un pattern faible à ne jamais corriger seul ; la citation réelle et les chiffres sont protégés. Rien d'autre ne déclenche ici.

---

## Couverture des patterns

**Patterns testés (positifs)** : P1, P3, P4, P5, P7, P8, P9, P10, P12, P13, P14, P15, P16, P21, P22, P23, P24, P25, P28, P30, P31, P32, P33, P35, P36, P38, P39, P41, P42, P43, P45, P46, P47, P49.

**Patterns volontairement présents dans les négatifs comme pièges (ne doivent PAS déclencher)** : P20 (guillemets courbes seuls, cas 20).

**Patterns non couverts par ce jeu** : P2, P6, P11, P17, P18, P19, P26, P27, P29, P34, P37, P40, P44 (équivalent P28 en français), P48, P50.
