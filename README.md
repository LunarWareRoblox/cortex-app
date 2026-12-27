# Cortex

Vous décrivez un projet. Un agent principal le découpe, confie les tâches à des sous-agents, fait vérifier leur travail et vous rend compte. Tout se passe sur votre PC, Windows 10 ou 11, 64 bits.

**[Télécharger Cortex pour Windows](https://github.com/LunarWareRoblox/cortex-app/raw/main/Cortex-Installer.exe)** (44 Mo)

**[Télécharger Cortex avec l'extension Roblox](https://github.com/LunarWareRoblox/cortex-app/raw/main/Cortex-Installer-roblox.exe)** (94 Mo), pour créer aussi des jeux.

Prenez l'un ou l'autre : ils s'installent au même endroit.

![Une discussion avec l'agent principal, et le suivi des sous-agents](images/discussions.webp)

L'agent principal ne travaille pas lui-même : il reste disponible et vous répond pendant que l'équipe avance. Pour une simple recherche, il envoie un sous-agent invisible et vous donne la réponse.

Vous pouvez aussi écrire à un sous-agent qui travaille : le message attend qu'il ait fini, ou part tout de suite avec « Envoyer maintenant ».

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

- **Enregistrez le lieu vous-même**, avec Ctrl S dans Studio.
- Les modèles et les images se publient sous votre compte Roblox. Ne publiez que ce qui est à vous.
- Un lieu créé hors de Cortex se reprend seulement avec l'accord du propriétaire de Cortex : « Reprendre un lieu existant… » donne le code à lui envoyer.

## Vos données

Projets, discussions, réglages et clés restent sur votre PC ; Windows chiffre les clés. Vos messages et les fichiers que lisent les agents partent chez le fournisseur d'IA que vous avez choisi.

Par défaut, les agents modifient librement les fichiers du projet, et demandent votre accord pour lancer une commande ou toucher au reste du PC. Relisez ce qu'ils font quand cela compte.

---

Cortex n'est pas un produit d'Anthropic, de Google, de Mistral, d'OpenAI ou de Roblox Corporation. Les licences des composants sont dans Paramètres, À propos.
