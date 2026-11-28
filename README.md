# 🦆 The Worst Review — Projet HTML/CSS B1 (Groupe 1 : Les Canetons)

Bienvenue sur le dépôt de **The Worst Review**, le seul site de critiques culturelles qui ose dire tout haut ce que personne ne pense tout bas ! 

🔗 **Accéder au site en ligne :** [https://coda-dijon.github.io/html-b1-2026-g1/](https://coda-dijon.github.io/html-b1-2026-g1/)  
📋 **Énoncé du projet :** [Consignes](https://github.com/Coda-Dijon/html-b1-2026-g1/blob/main/CONSIGNES.md)

---

## 👥 Membres du groupe (Les Canetons)

| Membre | GitHub | LinkedIn |
| :--- | :--- | :--- |
| **Esteban Georget** | [@HPOULETO](https://github.com/HPOULETO) | [Esteban Georget](https://www.linkedin.com/in/esteban-georget/) |
| **Nathan Lion** | [@nkiwi71](https://github.com/nkiwi71) | [Nathan Lion](https://www.linkedin.com/in/nathanlion/) |
| **Nolhan Robelin** | [@Nolhan-robelin](https://github.com/Nolhan-robelin) | [Nolhan Robelin](https://www.linkedin.com/in/nolhan-robelin-82432a44a/) |
| **Lilou Walkowiak** | [@lilouwalkowiak](https://github.com/lilouwalkowiak) | [Lilou Walkowiak](https://www.linkedin.com/in/lilou-walkowiak/) |

---

## 🎭 Le Concept : Pourquoi "The Worst Review" ?

**The Worst Review** est un site de critiques culturelles au **ton volontairement satirique et décalé**.  
Le principe est simple : nous sélectionnons des œuvres cultes ou très attendues, souvent acclamées par la presse et le public, pour confronter :
1. **La critique officielle et l'avis général** (scores *Metacritic*, *IMDb* ou *Letterboxd* frôlant l'excellence, encadrés en vert).
2. **"Notre avis" (La Pire Critique)** : une note catastrophique (encadrée en rouge) accompagnée d'un commentaire de mauvaise foi assumée, bourré de second degré (par exemple : reprocher à *Dune* d'être un *"Star Wars du pauvre sans sabre laser"*, trouver *Elden Ring* *"beaucoup trop dur sans mode facile"*, ou descendre *GTA VI* avec un `2/100` face à un Metascore de `99/100`).

---

## 🧭 Comment fonctionne notre site ?

### 1. Parcours et navigation
* **Page d'accueil (`index.html`)** :
  * Présente un **carrousel d'actualités** mettant à l'honneur une œuvre phare de chaque catégorie (*GTA VI*, *Alpha Wann*, *The Social Network*) avec un bouton **"Voir plus"** qui redirige directement vers l'œuvre concernée grâce à une ancre HTML (`#gta-redirection`, `#alpha-wann-redirection`, etc.).
  * Propose une **galerie des catégories** pour naviguer vers les 3 grands univers du site.
* **Les 3 sections thématiques** :
  * 🎮 **Jeux (`jeux.html`)** : classés par plateformes (*Top PC*, *Top PlayStation*, *Top Xbox*).
  * 🎵 **Musiques (`musique.html`)** : classées par *Top Auteurs* (incluant une page mystère *"Surprise"*), *Top Albums* et *Top Musiques*.
  * 🎬 **Cinéma (`cinema.html`)** : classé par *Top Films*, *Top Séries* et *Top Animés*.
* **Les fiches détaillées des œuvres (Aperçu en fenêtre modale)** :
  * En cliquant sur l'affiche ou la pochette d'une œuvre, une **fenêtre modale (pop-up)** s'ouvre par-dessus la page sans la quitter.
  * Chaque fiche contient :
    * Un **résumé** de l'œuvre avec son visuel.
    * Le **tableau récapitulatif** du score officiel (*Metacritic* ou *IMDb*) et la répartition des avis (*Positive*, *Mixed*, *Negative*).
    * La confrontation entre **l'avis général** (badge vert) et **notre avis satirique** (badge rouge).
    * Des **liens directs** pour acheter, écouter ou regarder l'œuvre sur les plateformes dédiées (*Steam, PlayStation/Xbox Store, Spotify, Apple Music, Deezer, Prime Video...*).

---

## ⚙️ Fonctionnement technique (100% HTML & CSS, zéro JavaScript !)

Conformément aux objectifs pédagogiques, toutes les interactions dynamiques du site ont été réalisées **exclusivement en HTML5 et CSS3**, sans aucune ligne de JavaScript :

* **Fenêtres modales de critiques (`checkbox` + `<iframe>`)** : Chaque carte d'œuvre associe une `<input type="checkbox" class="toggle">` cachée à un `<label>` entourant l'image. Au clic, le sélecteur CSS `:checked` affiche en plein écran une `<iframe>` chargeant la fiche de l'œuvre ainsi qu'un bouton **"Fermer"** (un second `<label>` lié à la même case qui la décoche).
* **Menu burger responsive** : Sur mobile, un clic sur le logo animé du site coche une case cachée (`#menu-toggle`), ce qui déploie ou replie la barre de navigation via le sélecteur `#menu-toggle:checked ~ nav`.
* **Carrousel d'actualités en pur CSS** : Utilise `scroll-snap-type: x mandatory` et `scroll-behavior: smooth`. Les flèches gauche/droite sont de simples liens d'ancrage (`#actu-1`, `#actu-2`, `#actu-3`) qui font défiler le carrousel de manière fluide, avec un arrière-plan flouté dynamique géré via une variable CSS (`--bg-img`).
* **Performance, Éco-conception & Accessibilité** :
  * **Optimisation des médias** : Images converties au format léger `.webp`, chargement différé (`loading="lazy"`) sur les images secondaires et les iframes, priorisation (`fetchpriority="high"`) sur les éléments au-dessus de la ligne de flottaison, et images adaptatives via la balise `<picture>` (versions mobile et desktop à partir de `48rem`).
  * **Chargement non-bloquant des polices** : La feuille de style `font.css` (*Space Grotesk*) est chargée en `media="print"` puis basculée sur `all` une fois prête.
  * **Accessibilité** : Utilisation d'attributs `aria-label` explicites, structure sémantique (`header`, `nav`, `main`, `section`, `article`, `footer`), contraste soigné et prise en charge de `@media (prefers-reduced-motion: reduce)` pour désactiver les animations chez les utilisateurs sensibles.
  * **Contrôle qualité intégré** : Le pied de page de chaque page intègre des liens directs vers le **validateur W3C** et **Speedlify** pour vérifier en un clic la validité du code et les performances de la page active.

---

## 🚀 Déploiement

Le site est déployé automatiquement sur **GitHub Pages**. Le code est légèrement modifié lors du déploiement (notamment les noms de certains fichiers).

* Si après avoir déployé, le site ne change pas, **forcez le rafraîchissement** (`Ctrl + F5` / `Cmd + Shift + R`) ou désactivez le cache dans les DevTools du navigateur.
* Si cela persiste, **contactez immédiatement le prof**. Ne restez pas bloqués !

---

## 📚 Documentation

* [Activation du site via Github Pages](https://github.com/Coda-Dijon/html-b1-2026-g1/blob/main/docs/Github-Pages.md)
* [Lancer le site localement à l'aide d'un serveur HTTP](https://github.com/Coda-Dijon/html-b1-2026-g1/blob/main/docs/Serveur-http.md)
