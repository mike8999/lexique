# Lexique collaboratif STI2D

**Appli (dernière version) :** https://mike8999.github.io/lexique/ · espace professeur : https://mike8999.github.io/lexique/?prof

- ancienne version 1 conservée (menu en bas) : https://mike8999.github.io/lexique/v1/
- ancienne version 2 conservée (sans versions concurrentes) : https://mike8999.github.io/lexique/v2/
- Interface façon Apple : barre de navigation en haut toujours visible (segments), adaptée téléphone, tablette et PC (grille 2 colonnes sur grand écran), mode sombre automatique

- Accès : code de classe (ou lien/QR qui l'inclut) ; espace professeur avec PIN
- Fiche : terme, catégorie (SIN, EE, ITEC, AC…), définition, image ou schéma (réduite à 1280 px, stockée sur Drive)
- Vote anonyme, une voix par appareil (jeton aléatoire, empreinte SHA-256 salée côté serveur), pas de vote pour sa propre fiche ; publiée dès 4 « pour » sur 5, rejetée dès 2 « contre »
- Version concurrente : « Proposer une meilleure version » d'une proposition encore au vote ; les versions sont votées côte à côte, la première à 4 « pour » est publiée, les autres sont écartées (4 versions max)
- Vote « contre » avec raisons à cocher (fausse, pas claire, fautes, incomplète, doublon, image inadaptée), affichées à tous sous la proposition
- Proposer une modification d'une fiche publiée (avant/après, même vote) ; recherche, filtres par catégorie, index A–Z, export PDF (A4, 2 colonnes)
- Anti-abus : code de classe, filtre de mots interdits, 5 propositions en attente max par appareil, limite d'envois par minute
- Professeur : publier, masquer, remettre au vote, corriger, supprimer ; code de classe, PIN, catégories et mots interdits modifiables ; QR code + projection
- Serveur : `serveur-apps-script.gs` (Google Apps Script) → classeur Google Sheets « Lexique collaboratif » + dossier Drive « Lexique - images », créés par la fonction `installer` ; boîte à idées vers la base Notion (Jeu = Lexique collaboratif)
