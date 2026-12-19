# PoE2 AI Exporter

**Transformez votre personnage et votre réserve Path of Exile 2 en un texte clair, à donner à l'IA de votre choix.**

Logiciel gratuit et indépendant pour Windows, en français. Bêta de test.

> **Aucune version n'est encore publiée.** La première bêta apparaîtra dans la section [Releases](../../releases).

## Ce qu'il fait

- Importe votre personnage depuis un code poe.ninja ou Path of Building.
- Relève votre réserve, votre inventaire, votre équipement et vos aptitudes, à partir des objets que **vous** copiez dans le jeu.
- Prépare un rapport que vous relisez, puis copiez vous-même dans la conversation avec votre IA.
- Gère plusieurs personnages et garde des sauvegardes sur votre PC.

## Ce qu'il ne fait pas

- Il ne joue pas à votre place et n'envoie aucune touche ni aucun clic au jeu.
- Il ne lit ni la mémoire, ni les fichiers du jeu, et ne demande jamais vos identifiants.
- Il n'envoie rien automatiquement : ni compte, ni publicité, ni télémétrie.

Il lit l'écran ou le presse-papiers uniquement quand vous appuyez sur une touche prévue, une seule fois par pression.

## Installer

Windows 10 ou 11, avec .NET Framework 4.8 (inclus dans Windows). Aucun droit administrateur.

1. Dans [Releases](../../releases), téléchargez le fichier `POE2_AI_Exporter_<version>.zip`. Pas le fichier `_maj.zip`, réservé aux mises à
   jour, ni « Source code », qui ne contient que cette page.
2. Extrayez tout le ZIP dans un dossier à vous, par exemple Documents.
3. Ouvrez `POE2_AI_Exporter.exe`.

Téléchargez-le **uniquement ici**.

**Avertissement de Windows.** Le programme n'est pas signé auprès de Microsoft : Windows peut afficher « Windows a protégé votre
ordinateur ». C'est à vous de décider. Ne désactivez ni votre antivirus, ni aucune protection. Si l'une d'elles bloque le logiciel, ne
l'utilisez pas sur ce PC.

**Vérifier le fichier.** Chaque version sera accompagnée de son empreinte SHA-256. Dans PowerShell :
`Get-FileHash .\nom_du_fichier.zip`. Si quelqu'un vous a donné l'empreinte par un autre moyen, comparez aussi avec celle-là.

## Mises à jour

Elles sont facultatives. Sans votre accord, le logiciel ne se connecte jamais à Internet. Quand vous lancez une recherche, il consulte
cette page GitHub, qui voit alors votre adresse IP, comme tout site visité. L'origine de chaque mise à jour est vérifiée avant son
installation, et vous pouvez revenir à la version précédente.

## Vos données

Elles restent sur votre PC. Relisez un rapport avant de l'envoyer à une IA : il contient le nom de votre personnage et vos objets.

## Signaler un problème

Dans le logiciel : « À propos », puis « Signaler un problème ». Il prépare un texte à envoyer vous-même par mail (voir le mail sur le site https://labs.togu3n.workers.dev/). Ne publiez jamais de données personnelles.

## Conditions d'utilisation

1. Le logiciel est gratuit. Vous pouvez l'utiliser et le donner tel quel, gratuitement, de préférence en envoyant le lien de cette page.
2. Vous ne pouvez ni le vendre, ni le louer, ni le publier modifié sous le même nom.
3. C'est une bêta de test, fournie en l'état et sans garantie. Dans les limites permises par la loi, son auteur n'est pas responsable
   d'une perte de données, d'un mauvais conseil donné par une IA, ni d'une sanction sur un compte de jeu.
4. Il est indépendant : ni affilié à Grinding Gear Games, ni approuvé par eux. Path of Exile et ses données leur appartiennent. Vous restez
   tenu de respecter les conditions d'utilisation du jeu.
5. Un soutien financier est un don volontaire à l'auteur. Il ne donne accès à aucune fonction supplémentaire.
6. Les éléments de tiers gardent leur propre licence (dossier `LICENCES` du logiciel).

Le code source n'est pas publié. Ce dépôt sert uniquement à distribuer le logiciel.

---

*Free, independent Windows tool (French interface) that turns your manually copied Path of Exile 2 items into a text report for the AI of
your choice. This product isn't affiliated with or endorsed by Grinding Gear Games in any way.*
