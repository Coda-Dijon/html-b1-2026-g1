# 🦆 The Worst Review

**The Worst Review** est une plateforme web de critiques culturelles (Jeux vidéo, Musique, Cinéma) au ton volontairement satirique, conçue et développée **100 % en HTML5 et CSS3 (sans JavaScript)** par une équipe de 4 étudiants en Bachelor 1 à **Coda Dijon**.

🔗 **Voir le site en direct :** [https://coda-dijon.github.io/html-b1-2026-g1/](https://coda-dijon.github.io/html-b1-2026-g1/)

---

## 👥 L'Équipe (Groupe 1 — Les Canetons)

| Développeur | GitHub | LinkedIn |
| :--- | :--- | :--- |
| **Nathan Lion** | [@nkiwi71](https://github.com/nkiwi71) | [LinkedIn](https://www.linkedin.com/in/nathanlion/) |
| **Lilou Walkowiak** | [@lilouwalkowiak](https://github.com/lilouwalkowiak) | [LinkedIn](https://www.linkedin.com/in/lilou-walkowiak/) |
| **Esteban Georget** | [@HPOULETO](https://github.com/HPOULETO) | [LinkedIn](https://www.linkedin.com/in/esteban-georget/) |
| **Nolhan Robelin** | [@Nolhan-robelin](https://github.com/Nolhan-robelin) | [LinkedIn](https://www.linkedin.com/in/nolhan-robelin-82432a44a/) |

---

## 🎭 Le Concept

Le site prend le contre-pied des plateformes de notation classiques en confrontant deux visions sur des œuvres majeures :
1. **La critique officielle** : les scores *Metacritic*, *IMDb* ou *Letterboxd* et l'avis général du public (souvent dithyrambiques).
2. **"Notre avis" (La Pire Critique)** : une note volontairement catastrophique accompagnée d'une critique satirique et pleine de second degré.

---

## 🧭 Fonctionnement & Navigation

* **Accueil (`index.html`)** : Met en avant les dernières tendances via un **carrousel d'actualités** interactif et redirige vers les différentes sections du site.
* **3 Univers thématiques** :
  * 🎮 **Jeux (`jeux.html`)** : *Top PC*, *Top PlayStation*, *Top Xbox*.
  * 🎵 **Musiques (`musique.html`)** : *Top Auteurs*, *Top Albums*, *Top Musiques*.
  * 🎬 **Cinéma (`cinema.html`)** : *Top Films*, *Top Séries*, *Top Animés*.
* **Fiches détaillées en fenêtre modale** : Au clic sur une œuvre, une fiche complète s'ouvre en surimpression avec son résumé, les statistiques *Metacritic / IMDb*, le duel entre l'avis du public et notre critique satirique, ainsi que des liens directs vers les plateformes d'achat, d'écoute ou de streaming.

---

## ⚙️ Points forts techniques (100 % HTML / CSS)

Ce projet a été conçu sous une contrainte forte d'éco-conception et de maîtrise des standards web : **aucune ligne de JavaScript n'a été utilisée**.

* **Interactions 100 % CSS** :
  * **Fenêtres modales** et **menu mobile (burger)** gérés via l'état `:checked` d'inputs invisibles associés à des `<label>` et des `<iframe>`.
  * **Carrousel fluide** reposant sur `scroll-snap-type` et la navigation par ancres HTML.
* **Performance & Éco-conception** :
  * Images optimisées au format `.webp`, adaptatives selon l'écran (`<picture>`) et chargées à la demande (`loading="lazy"`, `fetchpriority="high"`).
  * Chargement asynchrone non-bloquant des polices d'écriture.
* **Accessibilité & Qualité** :
  * HTML sémantique validé **W3C** et performances auditées via **Speedlify** (liens d'audit accessibles directement dans le footer de chaque page).
  * Navigation accessible (`aria-label`) et respect des préférences système (`prefers-reduced-motion`).

---

## 🚀 Déploiement & Documentation

Le site est déployé automatiquement en intégration continue via **GitHub Pages** à chaque mise à jour sur la branche principale.  
*(Astuce : en cas de mise à jour récente, un rafraîchissement forcé `Ctrl + F5` permet de vider le cache du navigateur).*

* 📄 [Cahier des charges du projet](https://github.com/Coda-Dijon/html-b1-2026-g1/blob/main/CONSIGNES.md)
* 🌐 [Documentation : Déploiement GitHub Pages](https://github.com/Coda-Dijon/html-b1-2026-g1/blob/main/docs/Github-Pages.md)
* 💻 [Documentation : Lancer le site en local (Serveur HTTP)](https://github.com/Coda-Dijon/html-b1-2026-g1/blob/main/docs/Serveur-http.md)
