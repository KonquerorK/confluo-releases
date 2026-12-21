# Téléchargements des contenus générés

Les téléchargements concernent les réponses du chat (icône télécharger sous un message), les blocs de code des réponses et du mode Code (bouton « Télécharger » du bloc) et les exports d'historique (Markdown/JSON via le menu d'une conversation).

## Comportement dans l'application Windows

1. Clic sur l'action de téléchargement.
2. La **boîte de dialogue native « Enregistrer sous »** s'ouvre, avec le nom de fichier proposé et un filtre sur l'extension. Si vous annulez, aucun fichier n'est créé et aucune erreur n'est affichée.
3. Après validation de l'emplacement, l'écriture se fait par blocs de 64 Kio. Un toast en bas à droite affiche une animation, une barre de progression et le pourcentage ; le bouton concerné montre aussi sa progression (spinner + %).
4. À la fin, le toast confirme **« Fichier enregistré »** avec le chemin complet ; en cas d'échec (disque plein, dossier introuvable, droits), il affiche l'erreur exacte.

Détails techniques : commande Tauri `save_download(jobId, path, content)` (écriture incrémentale, événements `download:progress`), dialogue natif via `@tauri-apps/plugin-dialog` (permission `dialog:default`), état global Zustand `useDownloads` (`app/src/lib/downloads.ts`).

## Dans un navigateur (développement sans Tauri)

Le téléchargement passe par un lien Blob avec une progression simulée ; aucun dialogue natif n'est disponible.

## Noms de fichiers et sécurité

- Les noms proposés sont assainis (caractères spéciaux retirés, longueur bornée).
- Le chemin est choisi par l'utilisateur via le dialogue natif ; le backend vérifie qu'il est absolu, sans octet nul, et que le dossier parent existe.
- Le contenu est écrit dans le fichier choisi (remplacement après confirmation du dialogue système).
