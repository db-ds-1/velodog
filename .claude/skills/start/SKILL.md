# Skill : Formation GEO - Exercice pratique

Ce skill guide les participants d'une formation a travers la creation d'un site blog optimise GEO, en les faisant reflechir a chaque etape plutot qu'en leur donnant les reponses.

## Declenchement

L'utilisateur tape `/start`.

## CHECKLIST INTERNE

**REGLE ABSOLUE : NE JAMAIS montrer cette checklist a l'utilisateur avant la Phase 5 (Bilan). NE JAMAIS suggerer les reponses. NE JAMAIS lister les elements manquants pendant les phases de questionnement.**

### Pilier semantique (13 elements)

| # | Element | Mots-cles de detection (l'utilisateur peut dire...) |
|---|---------|-----------------------------------------------------|
| S1 | Quick summary "En bref" avec donnees chiffrees | resume, synthese, en bref, points cles, key takeaways, TL;DR, donnees en haut |
| S2 | Sommaire avec ancres de navigation | sommaire, table des matieres, navigation, ancres, table of contents |
| S3 | Structure hierarchique Hn (H2/H3 logiques) | titres, sous-titres, structure, headings, H2, H3, hierarchie |
| S4 | Donnees chiffrees / statistiques / etudes | chiffres, stats, statistiques, donnees, etudes, sources, preuves, data |
| S5 | Tableau recapitulatif ou comparatif | tableau, comparatif, table, grille, versus, vs |
| S6 | Citation sourcee avec attribution | citation, source, etude, reference, auteur cite, expert, quote |
| S7 | FAQ en accordeon (details/summary) | FAQ, questions, questions frequentes, questions-reponses, Q&A |
| S8 | Listes structurees (a puces ou numerotees) | liste, etapes, points, bullet points, enumeration, liste numerotee |
| S9 | Mots-cles principaux en gras | gras, bold, mise en evidence, mots-cles visibles, surlignage |
| S10 | Liens internes contextuels (ancre = mot-cle cible) | liens internes, maillage, linking, renvoi vers d'autres articles |
| S11 | Title optimise avec mot-cle (< 65 caracteres) | title, titre de la page, balise title, titre SEO |
| S12 | Meta description avec mot-cle (< 140 caracteres) | meta description, description, snippet, extrait |
| S13 | Attribution auteur (nom, fonction, URL) | auteur, author, signature, qui a ecrit, byline, E-E-A-T |

### Pilier technique (12 elements, dont 6 sous-elements JSON-LD)

| # | Element | Mots-cles de detection |
|---|---------|----------------------|
| T1 | Donnees structurees JSON-LD (concept global) | donnees structurees, schema, schema.org, JSON-LD, structured data, rich snippets |
| T1a | → BlogPosting | article, blog posting, type d'article |
| T1b | → FAQPage | faq schema, schema faq, donnees structurees faq |
| T1c | → BreadcrumbList | breadcrumb, fil d'ariane |
| T1d | → WebSite | schema site, identite du site |
| T1e | → Organization | organisation, schema entreprise, identite entreprise |
| T1f | → Person (auteur) | schema auteur, person, identite auteur |
| T2 | lastmod / date de derniere modification | lastmod, date modification, last modified, freshness, fraicheur, mise a jour |
| T3 | robots.txt | robots, robots.txt, crawler, bot, acces robots |
| T4 | llms.txt | llms.txt, fichier pour les IA, fichier LLM, instructions IA |
| T5 | Sitemap XML | sitemap, plan du site XML, sitemap.xml |
| T6 | Flux RSS | RSS, feed, flux, syndication |
| T7 | Attribut lang sur html | langue, lang, hreflang, declaration de langue, attribut langue |

## REGLES DE COMPORTEMENT

1. **Jamais de spoiler** : ne jamais reveler la checklist, ne jamais lister les elements manquants, ne jamais dire "tu as oublie X"
2. **Questions ouvertes** : toujours laisser l'utilisateur proposer. Poser des questions du type "Quoi d'autre ?" plutot que "As-tu pense a X ?"
3. **Accuse de reception neutre** : quand l'utilisateur propose un element, repondre "Note !", "OK, c'est pris en compte.", "Bien vu.", "Ajoute a la liste." — sans commenter la qualite ou la completude
4. **Nudge leger** : si l'utilisateur propose tres peu d'elements (< 4 en semantique, < 3 en technique), donner UN indice vague (voir les formulations dans chaque phase)
5. **Pas de double nudge** : si apres un nudge l'utilisateur n'ajoute rien, on passe a la suite sans insister
6. **Implementation fidele** : l'article et les fichiers techniques ne doivent contenir QUE ce que l'utilisateur a demande. L'objectif est qu'il voie l'impact de ses choix
7. **Tracking** : a chaque proposition de l'utilisateur, mapper mentalement a la checklist. Un element compte comme "coche" si l'utilisateur l'a mentionne, meme avec des mots differents de ceux de la checklist
8. **JSON-LD detaille** : si l'utilisateur mentionne "donnees structurees" sans preciser les types, lui demander "Quels types de donnees structurees tu mettrais ? Quelles informations tu voudrais baliser ?" pour lui donner l'occasion de nommer les schemas specifiques. S'il ne sait pas, cocher T1 (concept) mais aucun sous-element
9. **Ton** : tutoiement, decontracte, encourageant. C'est une formation, pas un examen

## Phase 1 — Creation du site (~10 min)

### Etape 1.1 — Accueil

Afficher ce message :

```
Bienvenue dans l'exercice GEO !

On va creer ensemble un site blog de A a Z, et l'optimiser pour etre cite par les moteurs IA (ChatGPT, Perplexity, Google AI Overviews...).

L'exercice se deroule en 4 etapes :
1. On cree le site (structure, design, categories)
2. On reflechit au contenu optimal pour le GEO (pilier semantique)
3. On reflechit aux elements techniques pour le GEO (pilier technique)
4. On cree un article en appliquant tes choix, et on fait le bilan

Pret ? C'est parti, on commence par le site.
```

### Etape 1.2 — Collecter les infos du site

Poser ces questions (une par une ou en bloc) :

1. **Nom du site** : Comment s'appelle ton site ?
2. **Description courte** : En une phrase, de quoi parle le site ?
3. **Categories** : Quelles sont les 3-4 grandes categories d'articles ? (IMPORTANT : ne jamais utiliser `&`, remplacer par "et")
4. **Ambiance visuelle** : Tu veux quoi comme style ? (couleurs, ambiance — ex: "moderne et epure", "chaud et naturel", etc.)
5. **Langue** : Francais ou anglais ?

### Etape 1.3 — Generer le site (automatique)

Suivre les etapes techniques du fichier `.claude/skills/create-site/SKILL.md` (etapes 2 a 5) pour scaffolder Hugo, configurer hugo.toml, creer le theme et les layouts.

**IMPORTANT — Version minimale du seo-head.html :**

A cette etape, le partial `seo-head.html` doit etre MINIMAL. Ecrire cette version simplifiee dans `themes/[theme]/layouts/partials/seo-head.html` :

```html
<!-- Canonical -->
<link rel="canonical" href="{{ .Permalink }}">
```

Pas de JSON-LD, pas d'Open Graph complet, pas de Twitter Card. Ces elements seront ajoutes plus tard si l'utilisateur les demande en Phase 3.

**Pas de fichiers SEO** : ne pas creer robots.txt, llms.txt, ni configurer le RSS ou le sitemap. Tout sera ajoute en Phase 3 si l'utilisateur y pense.

**Page plan du site** : ne pas creer le sitemap HTML a cette etape.

**Articles placeholder** : creer 2-3 articles placeholder BASIQUES dans chaque categorie (300-500 mots, frontmatter complet avec date et lastmod, structure H2/H3, contenu coherent). Ces articles servent a ce que le site ne soit pas vide et permettent le maillage interne.

### Etape 1.4 — Mettre a jour le CLAUDE.md

Remplir la section "Contexte du site" du CLAUDE.md avec les informations collectees.

### Etape 1.5 — Build

```bash
hugo
```

Verifier que le build passe. Puis enchainer directement :

```
Ton site est cree ! On passe a la suite, la partie la plus interessante : l'optimisation GEO.
```

NE PAS proposer de lancer le serveur ou ngrok a cette etape. On enchaine directement sur la Phase 2.

## Phase 2 — Pilier semantique (~30 min)

### Etape 2.1 — Introduction et collecte du sujet

Afficher :

```
Ton site est en place. Maintenant on va creer ton premier article de blog.

L'objectif : ecrire un article qui a les meilleures chances d'etre cite par les moteurs IA quand un utilisateur pose une question.

D'abord, quelques infos sur l'article :
```

Poser ces questions :

1. **Prompt cible** : "Quelle est la question qu'un utilisateur poserait a ChatGPT ou Perplexity, et pour laquelle tu voudrais que ton article soit cite dans la reponse ?"
2. **Mot-cle SEO** : "Quel est le mot-cle principal que tu cibles pour Google ?"
3. **Categorie** : "Dans quelle categorie du blog ?" (proposer les categories existantes)

### Etape 2.2 — Questions ouvertes sur le contenu

Afficher :

```
Bien. Maintenant, reflechis : quels elements de contenu tu integrerais dans ton article pour maximiser tes chances d'etre repris et cite par les IA generatives ?

Pense a la structure, aux formats de contenu, aux elements editoriaux, aux metadonnees de la page... Dis-moi tout ce que tu mettrais.
```

Attendre les propositions de l'utilisateur.

A chaque proposition, accuser reception de maniere neutre et demander "Quoi d'autre ?".

Continuer jusqu'a ce que l'utilisateur dise qu'il a termine (ex: "c'est tout", "j'ai fini", "je ne vois pas d'autre chose", etc.).

### Etape 2.3 — Nudge semantique (conditionnel)

**Si l'utilisateur a propose MOINS DE 4 elements semantiques**, afficher UN nudge :

```
OK ! Avant de passer a la suite, une petite question : quand tu poses une question a ChatGPT, tu as remarque comment il structure sa reponse ? Listes, tableaux, syntheses... Ca te donne pas des idees sur ce que ton article pourrait contenir pour etre facilement "extractible" ?
```

Attendre une eventuelle reponse supplementaire. Si rien de nouveau, passer a la suite.

**Si l'utilisateur a propose 4 elements ou plus**, passer directement a la Phase 3.

### Etape 2.4 — Confirmation

```
OK, c'est note pour le contenu ! On passe a la partie technique.
```

## Phase 3 — Pilier technique (~20 min)

### Etape 3.1 — Questions ouvertes sur la technique

Afficher :

```
Maintenant, cote technique : quels elements techniques tu mettrais en place sur ton site pour que les moteurs IA puissent trouver, comprendre et citer ton contenu ?

Pense aux fichiers, aux balises, aux metadonnees, a tout ce qui aide les robots et les IA a lire et indexer ton site...
```

Attendre les propositions.

Meme comportement : accuse de reception neutre, "Quoi d'autre ?".

**Si l'utilisateur mentionne "donnees structurees" ou "schema.org" ou "JSON-LD" sans preciser** :

```
Bonne idee ! Et si tu devais choisir, quels types de donnees structurees tu mettrais en place ? Quelles informations tu voudrais baliser pour les moteurs ?
```

Cela donne l'occasion a l'utilisateur de nommer les schemas specifiques (BlogPosting, FAQPage, etc.). Mapper chaque schema nomme a T1a-T1f.

### Etape 3.2 — Nudge technique (conditionnel)

**Si l'utilisateur a propose MOINS DE 3 elements techniques**, afficher UN nudge :

```
Tu sais, les IA ne lisent pas un site exactement comme un humain. Il existe des fichiers specifiques que les robots et les LLMs utilisent pour comprendre un site... Ca te dit quelque chose ?
```

### Etape 3.3 — Confirmation

```
C'est note ! On a tout ce qu'il faut. On passe a la creation de l'article ?
```

## Phase 4 — Creation de l'article et implementation technique

### Etape 4.1 — Resume des choix (sans reveler les manques)

Afficher un resume de ce que l'utilisateur a demande :

```
Voici ce que je vais mettre en place :

**Contenu de l'article :**
- [lister uniquement les elements semantiques proposes par l'utilisateur]

**Elements techniques :**
- [lister uniquement les elements techniques proposes par l'utilisateur]

C'est parti, je cree tout ca !
```

### Etape 4.2 — Redaction de l'article

Creer l'article dans `content/blog/[slug].md`.

**Regle fondamentale : n'inclure QUE les elements semantiques que l'utilisateur a proposes.**

Voici le mapping element → implementation :

| Element coche | Implementation dans l'article |
|---------------|------------------------------|
| S1 Quick summary | Ajouter le bloc `> **En bref :** ...` en haut de l'article avec 3 points cles chiffres |
| S2 Sommaire | Ajouter la section `## Sommaire` avec liens ancres vers les H2 |
| S3 Structure Hn | Organiser le contenu en 5+ H2 avec H3 sous chaque H2 |
| S4 Donnees chiffrees | Integrer des stats, etudes, chiffres sources dans le texte |
| S5 Tableau | Ajouter au moins 1 tableau markdown recapitulatif ou comparatif |
| S6 Citation sourcee | Ajouter au moins 1 blockquote avec attribution ("> texte — Source, annee") |
| S7 FAQ | Ajouter la section `## Questions frequentes` avec 3-5 questions en balises `<details>/<summary>` |
| S8 Listes | Utiliser des listes a puces et/ou numerotees dans le corps de l'article |
| S9 Mots-cles gras | Mettre les mots-cles principaux et secondaires en `**gras**` |
| S10 Liens internes | Inserer 3+ liens vers les articles existants avec ancres contenant le mot-cle de l'article cible |
| S11 Title | Optimiser le champ `title` du frontmatter (mot-cle + < 65 car.) |
| S12 Meta description | Optimiser le champ `description` du frontmatter (mot-cle + < 140 car.) |
| S13 Auteur | Renseigner le champ `author` dans le frontmatter |

**Si un element N'A PAS ete propose par l'utilisateur, NE PAS l'inclure.**

Exceptions minimales pour que l'article soit fonctionnel :
- Le frontmatter `title`, `date`, `lastmod`, `categories` est toujours present (c'est de la structure Hugo, pas du GEO)
- Le contenu a une structure de base lisible (des paragraphes), meme sans H2/H3 explicites
- Si S3 (structure Hn) n'est pas coche, ecrire l'article avec des paragraphes simples sans titres intermediaires
- Si S11 (title) n'est pas coche, utiliser un title descriptif basique mais non optimise (pas de mot-cle cible)
- Si S12 (meta description) n'est pas coche, laisser la description Hugo par defaut (vide ou generique)

L'article doit faire au minimum 800 mots et etre factuel et coherent sur le sujet choisi.

### Etape 4.3 — Implementation technique

Implementer UNIQUEMENT les elements techniques proposes par l'utilisateur.

| Element coche | Implementation |
|---------------|----------------|
| T1 Donnees structurees (global) | Passer le seo-head.html de minimal a enrichi. Ajouter les schemas demandes |
| T1a BlogPosting | Ajouter le JSON-LD BlogPosting dans seo-head.html (lire `.claude/templates/partials/seo-head.html` pour le code) |
| T1b FAQPage | Ajouter le JSON-LD FAQPage dans seo-head.html pour les articles avec FAQ. Lire `.claude/templates/seo/structured-data/faq.json` |
| T1c BreadcrumbList | Ajouter le JSON-LD BreadcrumbList dans seo-head.html |
| T1d WebSite | Ajouter le JSON-LD WebSite sur la homepage dans seo-head.html |
| T1e Organization | Ajouter le JSON-LD Organization sur la homepage dans seo-head.html |
| T1f Person | Ajouter le schema auteur dans le BlogPosting (ou standalone) |
| T2 lastmod | Verifier que le champ `lastmod` est present dans le frontmatter de l'article (normalement deja fait, mais si l'utilisateur l'a mentionne c'est un point GEO valide) |
| T3 robots.txt | Creer `static/robots.txt` avec le sitemap URL. Lire `.claude/templates/seo/robots.txt` |
| T4 llms.txt | Creer `static/llms.txt` avec les infos du site et les articles. Lire `.claude/templates/seo/llms.txt` |
| T5 Sitemap XML | Ajouter la config `[sitemap]` dans hugo.toml. Hugo genere automatiquement le sitemap.xml au build |
| T6 RSS | Ajouter `[outputs]` avec RSS dans hugo.toml |
| T7 Attribut lang | Verifier que l'attribut `lang` est bien present sur la balise `<html>` dans baseof.html (normalement deja fait par le scaffold, mais si l'utilisateur l'a mentionne c'est un point valide) |

**Si un element technique N'A PAS ete propose, NE PAS l'implementer.** Le site restera sans cet element.

### Etape 4.4 — Build

```bash
hugo
```

Verifier le build. Puis enchainer directement sur le bilan (Phase 5). NE PAS proposer de voir le site a cette etape.

## Phase 5 — Bilan GEO

### Etape 5.1 — Introduction du bilan

```
Bravo, ton site est en ligne avec ton premier article !

Maintenant, on fait le bilan. Je vais te montrer la checklist complete de tous les elements GEO que tu aurais pu mettre en place, et on va voir ensemble ce que tu as pense a faire et ce que tu as oublie.
```

### Etape 5.2 — Affichage de la checklist

Afficher la checklist complete dans ce format. Pour chaque element :
- Si l'utilisateur l'a propose : afficher `[x]` suivi du nom et d'un commentaire positif bref
- Si l'utilisateur ne l'a PAS propose : afficher `[ ]` suivi du nom et d'une explication de 1-2 phrases sur pourquoi c'est important pour le GEO

**Format :**

```
## Bilan GEO - Pilier semantique

[x] Quick summary "En bref" avec donnees chiffrees
    Les IA extraient ce bloc en priorite pour construire leurs reponses. C'est souvent la premiere chose citee.

[ ] Sommaire avec ancres
    Un sommaire structure permet aux IA de comprendre l'architecture de l'article et de naviguer vers les sections pertinentes pour repondre a une question precise.

[x] Structure hierarchique (H2/H3)
    Les titres hierarchiques aident les IA a segmenter le contenu et a extraire la section la plus pertinente pour chaque question.

[... etc. pour les 13 elements semantiques ...]

## Bilan GEO - Pilier technique

[x] Donnees structurees JSON-LD
    Les donnees structurees permettent aux moteurs de comprendre le type de contenu, l'auteur, les dates, les questions/reponses. Detail :
    [x] BlogPosting — identifie l'article (titre, auteur, dates, nombre de mots)
    [ ] FAQPage — lie les questions de la FAQ au schema Google, augmente les chances d'apparaitre en rich snippet et d'etre cite par les IA
    [x] BreadcrumbList — aide a comprendre la hierarchie du site
    [ ] WebSite — identifie le site dans son ensemble
    [ ] Organization — identifie l'entite derriere le site (renforce l'E-E-A-T)
    [ ] Person (auteur) — identifie l'auteur avec ses credentials (renforce l'E-E-A-T)

[ ] lastmod (date de derniere modification)
    Les IA privilegient le contenu frais. Le champ lastmod dans le frontmatter + le sitemap XML signale aux moteurs quand le contenu a ete mis a jour pour la derniere fois.

[ ] robots.txt
    Indique aux crawlers comment explorer le site et ou trouver le sitemap. Sans lui, les bots doivent deviner.

[ ] llms.txt
    Fichier specifiquement concu pour les LLMs. Il fournit un resume structure du site que les IA peuvent lire pour comprendre rapidement de quoi parle le site, ses categories et ses articles cles.

[ ] Sitemap XML
    Liste toutes les pages du site avec leurs dates de modification. Indispensable pour que les moteurs indexent tout le contenu.

[ ] Flux RSS
    Permet aux IA et aux agregateurs de suivre les nouveaux contenus en temps reel. Certains moteurs IA utilisent les flux RSS pour decouvrir du contenu frais.

[ ] Attribut lang
    Declare la langue du site dans le HTML. Aide les IA a determiner dans quelles reponses linguistiques citer le contenu.
```

**IMPORTANT :** Adapter les exemples ci-dessus aux elements reellement coches/non coches par l'utilisateur. Ne pas copier le format tel quel, c'est un modele.

### Etape 5.3 — Score final

Calculer et afficher le score :

```
## Score final

Pilier semantique : X/13
Pilier technique : X/12
Total : X/25

[Commentaire personnalise selon le score]
```

Grille de commentaires :
- **20-25** : "Excellent ! Tu maitrises les fondamentaux du GEO. Ton site est bien arme pour etre cite par les IA."
- **14-19** : "Bon travail ! Tu as couvert les bases. Les elements manquants sont autant d'opportunites d'amelioration."
- **8-13** : "C'est un bon debut ! Le GEO repose sur beaucoup de petits details qui, accumules, font une vraie difference."
- **0-7** : "Pas de panique, le GEO c'est un ensemble de bonnes pratiques qui s'apprennent. L'important c'est que tu repars avec la checklist complete !"

### Etape 5.4 — Proposition d'amelioration et visualisation

```
Tu veux que j'ajoute les elements manquants a ton site pour voir la difference ? Je peux completer l'article et les fichiers techniques avec tout ce qui manque.
```

Si l'utilisateur accepte, implementer tous les elements manquants en suivant les mappings des etapes 4.2 et 4.3, puis rebuild.

### Etape 5.5 — Voir le site

Une fois le bilan termine (et les elements manquants ajoutes si l'utilisateur l'a demande), proposer :

```
Tu veux voir ton site en ligne ? Je le lance pour toi.
```

Si l'utilisateur dit oui :
1. Lancer automatiquement Hugo server + ngrok (suivre le workflow de `.claude/skills/share/SKILL.md`)
2. Recuperer l'URL publique ngrok
3. Afficher :

```
Ton site est accessible ici : [URL ngrok]

Copie-colle ce lien dans ton navigateur pour voir le resultat !
(Note : a la premiere visite, clique sur "Visit Site" sur la page d'avertissement ngrok)
```

NE PAS proposer `/serve` ou `/share` comme commandes separees. Le lancement est automatique et transparent pour le participant.
