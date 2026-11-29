# Plugin ATLAS File Studio

**Langues :** [Deutsch](README.de.md) · [English](README.md) · [Français](README.fr.md)

ATLAS File Studio est un plugin indépendant d'ATLAS pour gérer les fichiers dans les chemins Home Assistant autorisés.

La barre d’outils utilise des icônes SVG locales. Les fichiers binaires du paquet d’installation sont encodés en Base64 afin de rester intacts lors de l’installation.

Le sélecteur propose l’allemand, l’anglais et le français. La traduction française couvre actuellement l’en-tête, les principaux contrôles de la barre d’outils et les avis d’envoi ; les dialogues et messages des opérations sur les fichiers ne sont pas encore tous traduits.

Dans l’aperçu d’image, les fichiers SVG, PNG, JPG/JPEG et WebP peuvent être transmis à ATLAS Icon Studio, installé séparément. Le fichier s’ouvre dans un nouvel onglet. Le transfert utilise une clé temporaire dans le navigateur et l’accès aux fichiers déjà autorisé de File Studio ; le fichier n’est ni envoyé ni dupliqué.

## Version et contrôles de publication

**0.1.52** corrige l’écart entre catalogue, manifeste et paquet sans modifier
l’interface ni les formats de données. Le manifeste fournit les métadonnées ;
la génération synchronise aussi le catalogue. Sa révision augmente uniquement
si les métadonnées du plugin changent.

```sh
node scripts/build-plugin-package.mjs
node scripts/build-plugin-package.mjs --check
node --test scripts/build-plugin-package.test.mjs
```

Le contrôle en lecture seule détecte les fichiers périmés ; CI vérifie avant
la génération. Sauvegarder paramètres, fichiers, projets et plugins avant mise à jour.

## Indicateur d'accès

File Studio affiche les autorisations de fichiers actives dans un encadré compact, avec une typographie normale et légèrement plus petite. Chaque chemin autorisé possède une couleur distincte. Les chemins tels que `/config/www`, `/addons` et `/parent-of-config` sont ainsi plus faciles à distinguer.

Pour plus d'informations et l'installation : [README en anglais](README.md).

## Interface commune des plugins

Terminal 0.1.11, File Studio 0.1.53, Bibliothèque d’icônes 0.1.10 et Icon Studio 0.1.18 partagent une interface compacte en pleine largeur : choix Auto/Clair/Sombre, Plugin Hub et DE/EN/FR à droite. Les réglages existants sont conservés. File Studio permet de masquer séparément l’arborescence et la liste des fichiers ; une limite de largeur explicitement enregistrée reste respectée.

La bibliothèque recherche par défaut dans tous les jeux HA disponibles : MDI, collections enregistrées, fichiers statiques compatibles dans les chemins `/config/www/` autorisés et adaptateurs HA accessibles fournissant une liste de noms. Jeu, recherche et source sont côte à côte sur grand écran. Les jeux sans liste ou inaccessibles depuis cette fenêtre ne peuvent pas être découverts automatiquement. Un clic copie le code complet. Une méthode de secours est prévue en HTTP local ; si le navigateur bloque les deux méthodes, le code sélectionné peut être copié manuellement.

## Pied de l’arborescence à partir de 0.1.54

L’indication des chemins autorisés reste en bas, à l’intérieur de la colonne d’arborescence. En-tête, favoris et état conservent leur place ; seul l’arbre défile dans l’espace restant. Les longs chemins passent à la ligne. Réglages, état de l’arbre et fichiers restent inchangés. Le maintien du message dans son cadre a été vérifié sur `.193`.

## Retour utilisateur en production du 29 novembre 2026

Après installation de la mise à jour, l’utilisateur signale un essai pratique jusqu’ici réussi sur son système de production : tout semble fonctionner correctement. Ce retour complète les vérifications fonctionnelles documentées sur `.193`.
