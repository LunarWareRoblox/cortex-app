# Cortex

Vous décrivez un projet. Un agent principal le découpe, confie les tâches à des sous-agents, fait vérifier leur travail et vous rend compte. Tout se passe sur votre PC, Windows 10 ou 11, 64 bits.

**[Télécharger Cortex pour Windows](https://github.com/LunarWareRoblox/cortex-app/raw/main/Cortex-Installer.exe)** (53 Mo)

**[Télécharger Cortex avec l'extension Roblox](https://github.com/LunarWareRoblox/cortex-app/raw/main/Cortex-Installer-roblox.exe)** (104 Mo), pour créer aussi des jeux.

Prenez l'un ou l'autre : ils s'installent au même endroit.

![Une discussion avec l'agent principal, et le suivi des sous-agents](images/discussions.webp)

L'agent principal ne travaille pas lui-même : il reste disponible et vous répond pendant que l'équipe avance. Pour une simple recherche, il envoie un sous-agent invisible et vous donne la réponse. Les agents de l'équipe peuvent en envoyer aussi, pour chercher dans le projet ou faire relire leur travail.

Vous pouvez aussi écrire à un sous-agent qui travaille : le message attend qu'il ait fini, ou part tout de suite avec « Envoyer maintenant ».

Chaque chose que vous demandez devient une **tâche**, avec son pourcentage puis « Fini ». Ouvrez-la pour voir ses étapes et qui y travaille.

## Montrer ce qui ne va pas

Cliquez sur un résultat, prenez **Zone** et tracez un rectangle, comme sur le bureau. Une petite note s'ouvre au-dessus : écrivez ce qu'il faut changer, puis Entrée. L'agent reçoit l'image marquée et la place exacte, corrige, et le nouveau résultat se recharge tout seul. **Avant** montre le précédent.

![Un rectangle tracé sur un modèle 3D, et la note au-dessus](images/zone.webp)

Cela marche sur les images et les vidéos. Avec l'extension Roblox, aussi sur les modèles 3D, les animations et les interfaces de jeu : Cortex dit à l'agent quelles pièces ou quels éléments sont à cet endroit.

## Les erreurs, tout de suite

Dès qu'un agent change du code, Cortex le compile à sa place. Si quelque chose casse, l'agent reçoit le fichier, la ligne et le message, et corrige avant de rendre son travail. Rien à installer pour les pages web et les jeux Roblox ; pour Python, C#, Rust, Go, PHP et Ruby, Cortex se sert des outils de votre PC.

## Voir et analyser

**Aperçu** : votre site s'affiche dans Cortex, en taille ordinateur, tablette ou téléphone. Les agents regardent aussi la page, la prennent en photo et corrigent ce qui ne va pas avant de dire que c'est fini.

![L'aperçu d'un site dans Cortex](images/apercu.webp)

Quatre demandes toutes prêtes, avec le bouton **+** :

- **Analyser ce projet** : comment il est fait, ce qui dépend de quoi, ce qu'il faut améliorer en premier.
- **Chercher les failles** : clés oubliées, code dangereux, bibliothèques aux failles connues, avec la correction.
- **Analyser un programme** : un `.exe`, un installateur ou une archive, lu sans jamais être lancé. Une analyse trouve des signes, pas des preuves : gardez votre antivirus.
- **Enlever le style IA** : ce qui a l'air fait par une IA dans vos pages, vos textes et votre code, corrigé à partir de ce que votre projet a de particulier.

Les agents lisent aussi vos PDF, vos documents Word, Excel et PowerPoint, vos archives, et cherchent sur Internet en citant leurs sources.

## Style IA

Dégradé violet, trois cartes pareilles, « dans un monde en constante évolution » : laissée à elle-même, une IA donne toujours la même réponse. Cortex montre à ses agents ce que tout le monde remarque sauf eux, avec une bibliothèque de 892 fiches et des photos, et quoi faire à la place. Avant de rendre son travail, un agent le relit avec elle. Cela se coupe dans Paramètres, Agents.

![Des pages « style IA » de la bibliothèque, chacune avec son nom](images/style.webp)

## Bloc-notes

Ctrl M ouvre vos pages à vous, avec un titre et du Markdown, les mêmes dans tous vos projets : prompts à garder, idées, listes. Elles s'enregistrent toutes seules. Les agents peuvent les lire quand vous leur en parlez, jamais les modifier. Une page supprimée ne revient pas.

![Le bloc-notes, avec ses pages](images/bloc-notes.webp)

## Installer

1. Ouvrez l'installateur.
2. Si Windows affiche « Windows a protégé votre ordinateur », choisissez « Informations complémentaires », puis « Exécuter quand même ». L'application n'est pas signée.

Cortex s'installe sans droits d'administrateur, puis s'ouvre. Il se met ensuite à jour tout seul : la nouvelle version se télécharge et s'installe quand vous le fermez. Vous pouvez couper cela dans Paramètres, Mises à jour.

Pour le désinstaller : Paramètres de Windows, Applications, Cortex.

## Connecter une IA

- **Votre abonnement ChatGPT**, Plus ou Pro : « Continuer avec ChatGPT ».
- **Une clé API** Claude, ChatGPT, Gemini ou Mistral. Elle se paie à l'usage, chez le fournisseur.
- **Ollama** sur votre PC, ou un serveur compatible avec l'API d'OpenAI.

Un abonnement Claude s'utilise dans Claude Code, que Cortex ouvre pour vous. Les agents de Cortex ne s'en servent pas.

**Beaucoup d'agents consomment beaucoup de jetons.** La page Consommation, Ctrl U, montre les jetons et le prix, et permet de fixer une limite par mois.

![Jetons et prix par jour, par projet, par modèle et par agent](images/consommation.webp)

## Revenir en arrière

Cortex garde une version du projet avant chacun de vos messages. Ctrl H, choisissez un moment, puis « Revenir ici ». Cela marche pour tout le projet ou pour un seul fichier, et s'annule.

![La liste des versions et les fichiers qui vont changer](images/versions.webp)

## Suivre les agents

La carte montre qui travaille sur quoi, avec les notes et les fichiers du projet.

![La carte des agents, des notes et des fichiers](images/cerveau.webp)

## Créer un jeu Roblox

Avec l'extension, les agents écrivent les scripts et fabriquent modèles 3D, animations, effets et interfaces, puis les posent dans Roblox Studio.

1. Installez [Roblox Studio](https://create.roblox.com/docs/studio/setup), ouvrez-le une fois et connectez-vous.
2. Dans Cortex : Paramètres, Extensions, Roblox, « Activer ». Le plugin de Studio s'installe avec.
3. Faites une fois l'« Essai dans Studio », au même endroit. L'extension est récente : signalez ce qui ne marche pas dans [Issues](https://github.com/LunarWareRoblox/cortex-app/issues).
4. « Nouveau projet », type « Jeu Roblox ».

**L'IA joue à votre jeu.** Demandez « teste la boutique » : l'agent lance la partie dans Studio, voit l'écran, marche, saute, clique avec sa propre souris, appelle les fonctions du jeu et vérifie le résultat. Laissez la fenêtre de Studio devant pendant ce temps.

**Chaque jeu a sa console**, que vous seul voyez, dans Studio et dans le jeu publié. Elle s'ouvre avec le rond au logo de Cortex ou F4. `/statut` et `/reconnect` y sont déjà ; demandez les autres commandes à Cortex, par exemple « ajoute /event qui lance une tempête ».

![La console d'un jeu, ouverte](images/console.webp)

- **Après une mise à jour de Cortex, fermez Studio puis rouvrez-le** : un Studio déjà ouvert garde l'ancien plugin.
- **Cortex enregistre le lieu tout seul**, quand les agents ont fini. Studio passe devant une seconde ou deux, jamais pendant que vous y travaillez, et l'ancienne version est gardée. Cela se coupe dans Paramètres, Extensions.
- Les modèles et les images se publient sous votre compte Roblox. Ne publiez que ce qui est à vous.
- Un lieu créé hors de Cortex se reprend seulement avec l'accord du propriétaire de Cortex : « Reprendre un lieu existant… » donne le code à lui envoyer.

## Vos données

Projets, discussions, réglages et clés restent sur votre PC ; Windows chiffre les clés. Vos messages et les fichiers que lisent les agents partent chez le fournisseur d'IA que vous avez choisi. La recherche de failles envoie seulement les noms et les versions de vos bibliothèques à [osv.dev](https://osv.dev).

Par défaut, les agents modifient librement les fichiers du projet, et demandent votre accord pour lancer une commande, toucher au reste du PC ou ouvrir une page web que ni vous ni une recherche n'avez donnée. Relisez ce qu'ils font quand cela compte.

---

Cortex n'est pas un produit d'Anthropic, de Google, de Mistral, d'OpenAI ou de Roblox Corporation. Les licences des composants sont dans Paramètres, À propos.
