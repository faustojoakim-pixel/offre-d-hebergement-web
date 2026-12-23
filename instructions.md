Consignes - TP de synthèse : Comparateur d’offres d’hébergement web (HTML5, CSS3 & GEO)
Concevez une page web unique (index.html et style.css) qui compare des offres d’hébergement web (ex. : mutualisé, VPS, managé, éco-responsable) tout en réunissant les fondamentaux HTML5 / CSS3 et les bonnes pratiques GEO (Generative Engine Optimization).

Veille rapide (avant de coder)
Faites une recherche ciblée sur le GEO et retenez 3 à 5 critères qui facilitent l’extraction et la citation d’un passage par un agent IA.
Notez-les en commentaire en haut de votre index.html ou de votre style.css (avec vos propres mots).
Yann Sam — 09:56
Ce qu’on attend côté contenu & GEO
Réponses directes : formulez au moins deux titres sous forme de questions concrètes (h2 ou h3) et répondez-y de façon factuelle dans le <p> qui suit immédiatement, avant de détailler.
Phrases autonomes : limitez les formulations purement marketing ou les pronoms ambigus afin qu’un extrait reste compréhensible hors contexte.
Formats extractibles : intégrez au moins un tableau comparatif (critères, prix indicatifs, limites, public cible) et une liste (ordonnée ou non) pour structurer les choix.
Preuves et nuances : mentionnez des ordres de grandeur, des limites techniques et, si possible, la date ou l’origine de vos repères (même si ce sont des données fictives/pédagogiques, signalez-le clairement).

Ce qu’on attend côté HTML5 & CSS3
Sémantique HTML5 : un seul <h1>, une hiérarchie de titres cohérente, des balises structurelles pertinentes (header, main, section, article, footer) et des tableaux accessibles (thead, tbody, scope).
Architecture CSS3 : utilisez des variables CSS (:root), une mise en page responsive (Grid / Flexbox + media queries en approche mobile-first) et des unités adaptées.
Lisibilité et anti-friction : soignez le contraste, l’interlignage, la largeur de lecture des textes et assurez-vous que le tableau ne casse pas la mise en page sur petit écran.

Contraintes & libertés
Vous choisissez les offres comparées, la palette et vos breakpoints, tant que l’ensemble reste cohérent et lisible.
Évitez de masquer les informations clés derrière des effets ou des conteneurs trop étroits.
Gardez le code propre et lisible, sans dépendance externe obligatoire.
Yann Sam — 10:03
Livrables attendus
index.html et style.css fonctionnels, testés sur au moins trois largeurs d’écran dans l’inspecteur.
Auto-audit (5–8 lignes, en commentaire ou dans un court fichier audit-geo.md) :
Quel bloc de votre page serait le plus facile à citer par une IA, et pourquoi ?
Quel passage reste encore trop vague ou promotionnel ?
Quelle contrainte CSS/HTML vous a demandé le plus d’arbitrage 