🌐 [English](../../README.md) · [简体中文](../zh/README.md) · [Español](../es/README.md) · [हिन्दी](../hi/README.md) · **Français**

# awesome_ai_video_creation

**Collection open source de génération vidéo, montage, vidéos courtes de savoir, avatars numériques, Agent Skills, ComfyUI et médias CLI par IA.**

Sélection curated de projets open source de génération vidéo par IA, de montage, de production agentique, de code-vers-vidéo, de présentateurs numériques, de workflows ComfyUI, de CLIs médias et de benchmarks — avec des descriptions liées à des preuves et des classements de maintenance GitHub reproductibles.

Ce catalogue couvre toute la chaîne : obtention légale des médias, script et planification des plans, génération d'images et de vidéos, avatars numériques, montage en timeline, sous-titres et doublage, motion design, contrôle qualité et export. Modèles, ateliers, Skills, CLI et benchmarks sont classés séparément.

[Index par catégorie](#index-par-catégorie) · [Détail des projets](docs/projects.md) · [Comparatif CLI](docs/cli-comparison.md) · [Classements](docs/rankings.md) · [Journal de recherche](docs/research.md) · [Contribuer](CONTRIBUTING.md)

```mermaid
flowchart LR
    A[Sujet / script / médias] --> B[Planification des plans / storyboard]
    B --> C[Tournage / modèles génératifs / motion par code]
    C --> D[Timeline / sous-titres / doublage / musique]
    D --> E[Revue / contrôle qualité / réparation]
    E --> D
    E --> F[Export / pack de publication]
```

La première version offre une carte vérifiable de l'écosystème ; elle ne prétend pas recenser tous les modèles vidéo, les API commerciales ni les plugins de NLE traditionnels.

## Aller à une catégorie

[Éditeurs vidéo et ateliers de production](#éditeurs-vidéo-et-ateliers-de-production) · [Production vidéo agentique et automatisation](#production-vidéo-agentique-et-automatisation) · [Vidéos courtes de savoir, extraits et vulgarisation](#vidéos-courtes-de-savoir-extraits-et-vulgarisation) · [Agent Skills, MCP et outils de montage](#agent-skills-mcp-et-outils-de-montage) · [Code-to-video et motion design](#code-to-video-et-motion-design) · [Animation, 3D et briques de base du codage](#animation-3d-et-briques-de-base-du-codage) · [ComfyUI et génération vidéo open source](#comfyui-et-génération-vidéo-open-source) · [Avatars numériques, animation de portrait et synchronisation labiale](#avatars-numériques-animation-de-portrait-et-synchronisation-labiale) · [Téléchargement, capture, transcodage et médias CLI](#téléchargement-capture-transcodage-et-médias-cli) · [Benchmarks, recherche et index externes](#benchmarks-recherche-et-index-externes) · [Versions historiques et restreintes](#versions-historiques-et-restreintes)

## Sélection actuelle

**128 projets, dont 22 référencés par l'utilisateur et 106 ajoutés lors de cette passe.** Vérification fonctionnelle : 2026-12-21 ; instantané des métriques : `2026-12-21T06:09:49+00:00` (UTC).

Dans chaque catégorie, les projets sont d'abord stratifiés par état de maintenance, puis classés par une combinaison d'étoiles (40 %), de commits sur la branche par défaut à 90 jours (35 %) et de récence du dernier commit (25 %). Le score de maintenance ne représente ni la qualité des montages, ni la capacité des modèles, ni la sécurité des droits, ni la maturité de production.

## Aperçu des projets principaux actifs

N'affiche que les candidats principaux, à licence ouverte vérifiée, avec un commit sur les 90 derniers jours ; les licences restreintes, les modèles de base, les benchmarks de recherche et les outils adjacents n'entrent pas dans ce tableau.

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance |
| --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Écosystème de code-video HTML/CSS/JS et d'Agent Skills, avec migration possible depuis Remotion et validation image par image. | 111,182 | 4,862 | 2026-12-21 | 100.0 |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Système de production vidéo multi-pipelines pour coding agents : recherche, script, médias, doublage, sous-titres et rendu. | 90,073 | 274 | 2026-12-18 | 95.6 |
| [Concat](https://github.com/jub0t/Concat) | Éditeur multi-piste local multiplateforme avec sous-titres, TTS, détourage, images clés, effets et export 4K. | 28,789 | 1,322 | 2026-12-18 | 95.0 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | Atelier de duplication de vidéos de référence et de motion design de marque pour coding agents locaux, avec Motion.md, timeline visuelle et export MP4. | 20,491 | 948 | 2026-12-19 | 93.9 |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | CLI et MCP offrant aux coding agents montage FFmpeg local, sous-titres, export de formats et contrôle de sortie. | 18,193 | 887 | 2026-12-19 | 93.6 |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Téléchargeur audio-vidéo en ligne de commande riche en fonctions couvrant un grand nombre de sites. | 217,130 | 161 | 2026-12-18 | 93.0 |
| [EffectCraft](https://github.com/storytold/effectcraft) | Un studio de motion design et de compositing open source écrit entièrement en Rust, avec images clés, 308 effets, styles de calque, expressions, caméras et éclairages 3D, ainsi qu'une file de rendu ; il fonctionne en natif sur macOS, Windows et Linux, et dans le navigateur. | 10,017 | 7,551 | 2026-12-20 | 91.8 |
| [OpenFilm](https://github.com/openfilm/openfilm) | Permet aux coding agents de créer, inspecter, éditer et rendre des vidéos par le code, avec une interface éditable. | 11,007 | 397 | 2026-12-20 | 90.9 |
| [cinetic](https://github.com/Leonxlnx/cinetic) | Un skill qui fait du coding agent le réalisateur de courts métrages, avec un kit de composants Remotion, de la typographie cinétique, de vrais logos de marque et des effets sonores alignés sur les transitoires pour des vidéos de lancement, de mise à jour et des séquences de motion design. | 7,390 | 1,209 | 2026-12-19 | 90.6 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | Atelier de production de dramas courts IA couvrant découpage du script, plans, gestion des assets personnages et décors, génération de shots et export. | 7,736 | 2,362 | 2026-12-15 | 89.5 |
| [Clypra](https://github.com/AIEraDev/Clypra) | Éditeur vidéo multiplateforme accéléré par le matériel, construit en Rust/Tauri/React. | 3,419 | 1,024 | 2026-12-20 | 88.2 |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | Skills, templates, commandes et outils pour Claude Code : script, doublage, musique, génération d'images et de vidéos, contrôle qualité, rendu et publication, avec migration possible vers Codex et Kiro CLI. | 3,106 | 1,016 | 2026-12-20 | 87.8 |

## Index par catégorie

`★référence utilisateur` signale un projet fourni directement par l'utilisateur. Modèles, éditeurs, Skills, CLI et benchmarks sont classés séparément.

| Catégorie | Nombre | Projets les mieux classés en maintenance |
| --- | --- | --- |
| Éditeurs vidéo et ateliers de production | 22 | Concat, EffectCraft, Jellyfish |
| Production vidéo agentique et automatisation | 9 | OpenMontage, OpenMotion, Rea Video |
| Vidéos courtes de savoir, extraits et vulgarisation | 10 | NeonClipping, Clipmint, ChrisHKAI Video |
| Agent Skills, MCP et outils de montage | 22 | FFmpeg Skill, Agent Video Toolkit, Video Shotcraft |
| Code-to-video et motion design | 13 | HyperFrames, Remotion, cinetic |
| Animation, 3D et briques de base du codage | 20 | three.js, Godot, Blender |
| ComfyUI et génération vidéo open source | 9 | VRGameDevGirl AI Video Builder, LTX-Video, HunyuanVideo |
| Avatars numériques, animation de portrait et synchronisation labiale | 5 | LiveTalking, MuseTalk, LivePortrait |
| Téléchargement, capture, transcodage et médias CLI | 9 | FFmpeg, yt-dlp, Downvid |
| Benchmarks, recherche et index externes | 8 | Awesome AI Video for Creators, Aurora / AgentEdit-Bench, Awesome Video Editing |
| Versions historiques et restreintes | 1 | Palmier Pro |

### Éditeurs vidéo et ateliers de production

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [Concat](https://github.com/jub0t/Concat) · ★référence utilisateur | Éditeur multi-piste local multiplateforme avec sous-titres, TTS, détourage, images clés, effets et export 4K. | 28,789 | 1,322 | 2026-12-18 | 95.0 | AGPL-3.0 |
| [EffectCraft](https://github.com/storytold/effectcraft) | Un studio de motion design et de compositing open source écrit entièrement en Rust, avec images clés, 308 effets, styles de calque, expressions, caméras et éclairages 3D, ainsi qu'une file de rendu ; il fonctionne en natif sur macOS, Windows et Linux, et dans le navigateur. | 10,017 | 7,551 | 2026-12-20 | 91.8 | MIT OR Apache-2.0 |
| [Jellyfish](https://github.com/Forget-C/Jellyfish) | Atelier de production de dramas courts IA couvrant découpage du script, plans, gestion des assets personnages et décors, génération de shots et export. | 7,736 | 2,362 | 2026-12-15 | 89.5 | Apache-2.0 |
| [Clypra](https://github.com/AIEraDev/Clypra) · ★référence utilisateur | Éditeur vidéo multiplateforme accéléré par le matériel, construit en Rust/Tauri/React. | 3,419 | 1,024 | 2026-12-20 | 88.2 | MIT |
| [Editroom](https://github.com/robbietilton/Editroom) · Attention licence | Monteur vidéo natif en Swift pour macOS : 4K temps réel sans proxy, étalonnage, rampes de vitesse, transitions, mixage audio et exports avec cible de loudness intégrés, plus des coupes en langage naturel via Claude, ChatGPT ou un modèle local. | 3,198 | 656 | 2026-12-21 | 88.0 | MIT (application) + FFmpeg inclus LGPL-2.1+, Sparkle MIT |
| [OpenChatCut](https://github.com/0xsline/OpenChatCut) · ★référence utilisateur | Éditeur vidéo conversationnel IA local-first avec timeline multi-piste, Agent Skills, MCP et rendu Remotion. | 3,709 | 327 | 2026-12-21 | 86.1 | AGPL-3.0 |
| [CozyClay](https://github.com/HaD0Yun/CozyClay) · ★référence utilisateur | Outil navigateur de construction de décors, placement des personnages, découpage de plans et prévisualisation vidéo par IA. | 1,783 | 1,945 | 2026-12-18 | 85.4 | AGPL-3.0 |
| [OpenDirector](https://github.com/ThinkFlowLab/OpenDirector) | Workflow de création vidéo agentique, de la conversation et du canvas à l'organisation des médias jusqu'à l'export de la timeline. | 1,008 | 683 | 2026-12-21 | 84.0 | Apache-2.0 |
| [Huobao Drama](https://github.com/chatfire-AI/huobao-drama) · Attention licence | Plateforme web/desktop qui, d'une phrase ou d'un roman collé, réécrit le script, génère images, vidéos de plans, doublage et sous-titres, puis assemble un drame court complet ; l'arrière-plan est orchestré par des agents Mastra et les skills sont éditables dans l'interface. | 18,565 | 57 | 2026-12-17 | 81.0 | CC BY-NC-SA-4.0 (usage commercial interdit) |
| [OpenReel Video](https://github.com/Augani/openreel-video) · ★référence utilisateur | Éditeur timeline open source, navigateur et desktop, avec coupe, sous-titres, mixage audio et export sans filigrane. | 6,841 | 64 | 2026-12-18 | 78.4 | MIT |
| [ComfyReel](https://github.com/jtydhr88/ComfyReel) | Un atelier de film et vidéo en canvas infini, open source, qui tourne dans votre propre ComfyUI : scripts, personnages, plans, clips, musique et voix sont des nœuds, avec un 3D Director, une timeline Smart Edit multipiste et un Agent ou MCP capable de piloter toutes les fonctions. | 269 | 272 | 2026-12-21 | 76.0 | MIT |
| [MakeMyClip Editor](https://github.com/MakeMyClip/editor) | Encapsule les capacités de montage de FFmpeg via une timeline dans le navigateur local, un CLI, MCP et un Skill. | 127 | 463 | 2026-12-17 | 75.3 | MIT |
| [AID Studio](https://github.com/shijue-aid/aid-studio) | Atelier auto-hébergeable de création de BD animées, dramas courts et productions audiovisuelles IA : chaîne du script au montage, canvas infini, table de réalisation et scène de prévisualisation 3D, plus une console d'administration pour les modèles, la facturation, les Agents/Skills et les nœuds de calcul. | 2,106 | 81 | 2026-12-16 | 75.2 | MIT |
| [CutVoke](https://github.com/frankShan001/CutVoke) | Éditeur vidéo open source local-first multiplateforme avec serveur MCP intégré, permettant à des agents comme Claude Code, Codex ou Cursor de monter aux côtés des humains sur la même timeline multi-piste non destructive. | 77 | 644 | 2026-12-20 | 74.9 | MIT |
| [AI Video Production Editor](https://github.com/LudwigKienle/ai-video-production-editor) · ★référence utilisateur | Atelier local couvrant script, traitement de mise en scène, storyboard, génération des plans, puis montage, étalonnage et export. | 223 | 180 | 2026-12-14 | 71.3 | GPL-3.0 |
| [OpenKatana](https://github.com/rk0neki/OpenKatana) | Moteur de montage vidéo piloté par agent : Studio, CLI, MCP et ComfyUI. | 110 | 136 | 2026-12-17 | 68.0 | Apache-2.0 |
| [OpenScene](https://github.com/Theorvane/OpenScene) | Éditeur vidéo desktop local où des agents IA peuvent manipuler la timeline, générer des médias et exporter. | 11 | 112 | 2026-12-14 | 58.4 | MIT |
| [Moyin Creator](https://github.com/MemeCalculate/moyin-creator) · Attention licence | Outil desktop Electron de production audiovisuelle IA qui enchaîne automatiquement un pipeline en cinq étapes — script, personnages, scènes, mise en scène, Seedance 2.0 — pour produire en série des dramas courts et des séries d'animation. | 4,936 | 1 | 2026-11-30 | 53.3 | AGPL-3.0 + double licence commerciale |
| [SeeCut](https://github.com/YeJe-cpu/SeeCut) · ★référence utilisateur · Attention licence | Espace de skills faisant comprendre, monter, rendre et contrôler visuellement par un coding agent des vidéos courtes d'explication face caméra. | 615 | 11 | 2026-10-30 | 50.4 | PolyForm Noncommercial-1.0.0 |
| [ScriptCut](https://github.com/FernandoAbishai/ScriptCut) | Montage local, découpage en formats courts et export réseaux sociaux pilotés depuis l'édition du texte de transcription. | 23 | 20 | 2026-11-27 | 47.3 | AGPL-3.0 |
| [Cutline](https://github.com/Aepzie/cutline) | Éditeur timeline dans le navigateur offrant une interface MCP de premier plan pour une manipulation en direct par des agents. | 1 | 109 | 2026-10-16 | 40.9 | MIT |
| [Waoowaoo](https://github.com/waooAI/waoowaoo) · Attention licence | Atelier de création d'images et de vidéos IA gérant médias de référence et contenus générés via canvas et Assistant, avec assemblage de segments vidéo. | 15,120 | 0 | 2026-09-21 | 42.5 | Elastic License 2.0 |

### Production vidéo agentique et automatisation

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenMontage](https://github.com/OpenMontageInc/OpenMontage) | Système de production vidéo multi-pipelines pour coding agents : recherche, script, médias, doublage, sous-titres et rendu. | 90,073 | 274 | 2026-12-18 | 95.6 | AGPL-3.0 |
| [OpenMotion](https://github.com/nexu-io/openmotion) | Atelier de duplication de vidéos de référence et de motion design de marque pour coding agents locaux, avec Motion.md, timeline visuelle et export MP4. | 20,491 | 948 | 2026-12-19 | 93.9 | Apache-2.0 |
| [Rea Video](https://github.com/JuneYaooo/rea-video) · ★référence utilisateur | Déconstruit en retour les parts tournées, IA et code d'une vidéo et produit un plan de duplication au niveau du plan ainsi qu'un VIDEO.md. | 20,713 | 304 | 2026-12-19 | 91.1 | Apache-2.0 |
| [OpenFilm](https://github.com/openfilm/openfilm) | Permet aux coding agents de créer, inspecter, éditer et rendre des vidéos par le code, avec une interface éditable. | 11,007 | 397 | 2026-12-20 | 90.9 | MIT |
| [Hypit](https://github.com/hypit-ai/hypit) · Attention licence | Permet aux coding agents de dupliquer des vidéos de référence en workflows éditables et rejouables, puis de générer des variantes de contenu par lot. | 33,268 | 122 | 2026-12-09 | 85.2 | Hypit Open Source License (Apache-2.0 modifiée) |
| [Video Autopilot Kit](https://github.com/Hao0321/video-autopilot-kit) · ★référence utilisateur | Framework d'automatisation pour la planification vidéo, l'audit, la revue et l'apprentissage des effets. | 2,438 | 37 | 2026-12-02 | 67.8 | MIT |
| [Video Director](https://github.com/win4r/video-director) · ★référence utilisateur | Guide Claude Code pour planifier, rendre et contrôler des courts métrages via HTML/Canvas/SVG/Three.js/GSAP/Remotion. | 619 | 21 | 2026-12-01 | 59.8 | MIT |
| [Video Use](https://github.com/browser-use/video-use) | Montage, sous-titres, étalonnage, incrustation de motion design et contrôle de sortie sur des rushes bruts via coding agent et FFmpeg. | 32,599 | 2 | 2026-10-08 | 53.4 | MIT |
| [WeVisCut](https://github.com/Tencent/WeVisCut) | Transforme des articles de savoir ou des scripts d'explication en vidéos de plusieurs minutes via planification, recherche de médias, montage, contrôle et réparation. | 128 | 10 | 2026-10-30 | 44.4 | Apache-2.0 |

### Vidéos courtes de savoir, extraits et vulgarisation

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [NeonClipping](https://github.com/iamajmeena/neonclipping) | Collez un lien pour découper localement de longues vidéos YouTube/Twitch/Kick ou vos propres MP4 en segments 9:16 aux sous-titres incrustés, avec titres et accroches générés. | 3,722 | 91 | 2026-12-06 | 75.2 | MIT |
| [Clipmint](https://github.com/kleZ799/clipmint) | Convertit podcasts, interviews, tutoriels et VOD en Shorts/Reels/TikTok verticaux sous-titrés. | 90 | 448 | 2026-12-19 | 74.5 | MIT |
| [ChrisHKAI Video](https://github.com/ChrisHKAI/ChrisHKAI-Video) · ★référence utilisateur | Skill de coding agent organisant les ressources publiques d'un créateur en courts métrages 3D façon jouet. | 178 | 214 | 2026-12-02 | 68.5 | MIT |
| [Lanshu AI Presenter Video](https://github.com/cclank/lanshu-create-ai-presenter-video) · ★référence utilisateur | Agent Skill transformant un sujet ou un script en vidéo d'explication validée avec avatar numérique ou style. | 3,140 | 17 | 2026-11-26 | 63.3 | MIT |
| [Claude Animated Shorts](https://github.com/mromidev/claude-animated-shorts) · ★référence utilisateur | Skill de courts métrages verticaux d'histoires animées avec Three.js, Remotion, musique et effets sonores. | 7,391 | 2 | 2026-11-01 | 51.5 | MIT |
| [Vibe Knowledge](https://github.com/andyhuo520/vibe-knowledge) · ★référence utilisateur | Skill de capsules de savoir : vérification du point de savoir, rédaction, doublage, vidéo par code, contrôle qualité et pack de publication. | 1,235 | 3 | 2026-10-28 | 46.3 | MIT |
| [Vox Director](https://github.com/alisa0808/vox-director) | Agent Skill de bout en bout : du sujet à une vidéo d'explication/publicité en collage papier façon Vox. | 3,694 | 1 | 2026-10-05 | 43.1 | MIT |
| [Video to Shorts Skill](https://github.com/social-media-skills/video-to-shorts-skill) | Fait transformer par un agent de longues vidéos ou des podcasts en shorts verticaux sous-titrés mot à mot, avec publication optionnelle. | 7 | 3 | 2026-11-11 | 31.1 | MIT |
| [Pixelle-Video](https://github.com/ATH-MaaS/Pixelle-Video) | Génère texte, images ou vidéos, doublage et assemblage en vidéo courte à partir d'un sujet ; workflows ComfyUI et API médias pris en charge. | 31,020 | 0 | 2026-06-14 | 39.0 | Apache-2.0 |
| [Atlas Explainer](https://github.com/AtlasCloudAI/atlas-explainer) | Skill/CLI générant une vidéo d'explication papercraft doublée à partir d'un seul sujet. | 3 | 0 | 2026-07-10 | 8.9 | MIT |

### Agent Skills, MCP et outils de montage

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [FFmpeg Skill](https://github.com/kajisho5/ffmpeg-skill) | CLI et MCP offrant aux coding agents montage FFmpeg local, sous-titres, export de formats et contrôle de sortie. | 18,193 | 887 | 2026-12-19 | 93.6 | MIT |
| [Agent Video Toolkit](https://github.com/digitalsamba/agent-video-toolkit) | Skills, templates, commandes et outils pour Claude Code : script, doublage, musique, génération d'images et de vidéos, contrôle qualité, rendu et publication, avec migration possible vers Codex et Kiro CLI. | 3,106 | 1,016 | 2026-12-20 | 87.8 | MIT |
| [Video Shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · ★référence utilisateur | Fournit aux agents des recettes de plans, des storyboards, des animations Remotion, un montage rythmé et un contrôle image par image. | 28,142 | 86 | 2026-12-21 | 85.7 | Apache-2.0 |
| [Remocn](https://github.com/Remocn/remocn) | Plugin Claude Code, skill d'agent et serveur MCP pour produire des vidéos Remotion à partir de 935 composants sous licence MIT : l'agent établit d'abord le storyboard, puis écrit la vidéo. | 2,282 | 219 | 2026-12-14 | 80.4 | MIT |
| [Kinocut](https://github.com/KyaniteLabs/kinocut) | MCP/Python/CLI de montage vidéo local avec garde-fous, pré-vols, reçus et portes qualité. | 320 | 562 | 2026-12-12 | 77.8 | Apache-2.0 |
| [Blender Agent Skills](https://github.com/EL4CTEO/blender-skills) | 28 skills Blender testés permettent à un agent de code de gérer tout le workflow 3D, notamment modélisation, UV, textures, baking, rigging, animation, tissu, cheveux, environnements, style toon et optimisation. | 6,954 | 50 | 2026-12-16 | 76.6 | MIT |
| [Remotion Agent Skills](https://github.com/remotion-dev/skills) · Attention licence | Skills officiels permettant aux coding agents de créer, prévisualiser et rendre des vidéos Remotion. | 9,891 | 25 | 2026-12-14 | 73.5 | Licence à vérifier |
| [Manju Laoli Skill](https://github.com/lixiaoxiao9888-create/manju-laoli-skill) | Pack de skills OpenClaw pour BD animées et dramas courts IA : script, verrouillage des assets, storyboard, scènes de combat, prompts d'alimentation Seedance et contrôles automatiques. | 4,019 | 42 | 2026-12-14 | 73.2 | MIT |
| [Wallstreet Explainer](https://github.com/HeyChengC/wallstreet-explainer) · Attention licence | Skill de coding agent pour capsules financières/tech en style Wall Street : langage visuel de style, templates de composants graphiques, scripts de recherche d'extraits, de captures d'écran, de doublage, de détourage, de rendu et de mixage. | 1,591 | 21 | 2026-12-12 | 65.7 | MIT (code et documentation) + médias tiers des échantillons exclus |
| [Awesome Motion Design Agent Skills](https://github.com/frankxai/awesome-motion-design-agent-skills) | Cinq workflows de motion livrés en SKILL.md (dont remotion-video-agent et web-motion-auditor) et un index choisi d'outils GSAP, Motion, Remotion, Rive, Lottie et 3D. | 364 | 35 | 2026-12-21 | 65.6 | CC0-1.0 |
| [Video Agent Skills](https://github.com/Melvynx/video-agent-skills) | Organisation par skills Markdown du script, de la recherche, du montage, de la traduction et de la publication pour shorts/YouTube. | 334 | 39 | 2026-12-13 | 63.8 | MIT |
| [pixelfx](https://github.com/patch-gg/pixelfx) · Attention licence | Bibliothèque de 244 effets pixel et animations dessinés par code, avec un skill Claude Code de génération d'effets et des outils de spritesheet et d'export GIF/MP4. | 13,491 | 10 | 2026-11-12 | 62.8 | MIT (code et effets) + police Patch Pixel exclue |
| [AI Filmmaking Camera Control (Seedance 2.5)](https://github.com/sirioberati/ai-filmmaking-camera-control-seedance-2-5) · Attention licence | 137 modèles de mouvements de caméra cinématographiques avec leur pipeline de prévisualisation : three.js et Remotion rendent des clips de référence en capsules rayées, des prompts prêts à l'emploi les transmettent à Seedance 2.5, et la configuration MCP ou API de Tein plus un skill cinematic-previs pilotent le travail. | 811 | 5 | 2026-11-07 | 48.8 | MIT (code, prompts, notes, clips pill) + licence propre à Remotion, Quaternius CC0, médias tiers exclus |
| [ReelBench Skills](https://github.com/eternityspring/reelbench-skills) · ★référence utilisateur | Ensemble de skills d'analyse, de duplication et de production vidéo pour Claude Code/Codex. | 1,296 | 3 | 2026-11-09 | 48.5 | Apache-2.0 |
| [motionmaxxing](https://github.com/Tejashmakwana/motionmaxxing) | Un skill d'agent pour polir les animations 'AI slop' jusqu'à un niveau de motion designer, avec 12 courbes d'easing testées, des seuils G0–G5 et un script de lint qui évaluent numériquement la composition, le rythme et les transitions au lieu de les décrire subjectivement. | 2,338 | 2 | 2026-10-06 | 43.9 | Apache-2.0 |
| [Maestro MCP](https://github.com/AceDataCloud/MaestroMCP) | Outils MCP pour produire un brouillon vidéo narré et sous-titré à partir d’un cahier des charges et de médias de référence autorisés, puis consulter son état et son résultat par identifiant de tâche. | 1 | 21 | 2026-12-15 | 43.2 | MIT |
| [HyperFrames Motion Library](https://github.com/nutllwhy/hyperframes-motion-library) · ★référence utilisateur | Bibliothèque locale de templates de motion design et d'assets paramétriques reposant sur HyperFrames. | 371 | 2 | 2026-10-28 | 40.5 | MIT |
| [Video Editing Skill](https://github.com/social-media-skills/video-editing-skill) | Fait effectuer par l'agent la première passe de montage et le traitement des sous-titres sur des explications face caméra, des cours, des interviews et des vlogs. | 67 | 3 | 2026-11-11 | 38.6 | MIT |
| [GSAP Skills](https://github.com/greensock/gsap-skills) | Agent Skills officiels guidant les coding agents sur les timelines, l'animation et les plugins GSAP. | 20,230 | 0 | 2026-04-21 | 36.1 | MIT |
| [Narrator AI CLI Skill](https://github.com/NarratorAI-Studio/narrator-ai-cli-skill) · ★référence utilisateur | Guide l'agent pour piloter narrator-ai-cli et produire automatiquement des vidéos de commentaire de films et séries. | 3,522 | 0 | 2026-07-05 | 32.2 | MIT |
| [OpenClip Agent Skills](https://github.com/OpenClip-App/agent-skills) | Skills agent pour le découpage de longues vidéos, la transcription, la conversion, les miniatures, le détourage et les idées UGC. | 6 | 0 | 2026-08-07 | 12.3 | MIT |
| [MCP Video Editing](https://github.com/mfortne/mcp-video-editing) | Encapsulation MCP, bibliothèque Python et CLI de FFmpeg, HyperFrames et flux réutilisables en local. | 2 | 0 | 2026-06-04 | 6.5 | Apache-2.0 |

### Code-to-video et motion design

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [HyperFrames](https://github.com/heygen-com/hyperframes) | Écosystème de code-video HTML/CSS/JS et d'Agent Skills, avec migration possible depuis Remotion et validation image par image. | 111,182 | 4,862 | 2026-12-21 | 100.0 | Apache-2.0 |
| [Remotion](https://github.com/remotion-dev/remotion) · Attention licence | Framework de base pour créer et rendre des vidéos par code en React/TypeScript. | 80,610 | 7,802 | 2026-12-19 | 98.8 | Remotion License |
| [cinetic](https://github.com/Leonxlnx/cinetic) | Un skill qui fait du coding agent le réalisateur de courts métrages, avec un kit de composants Remotion, de la typographie cinétique, de vrais logos de marque et des effets sonores alignés sur les transitoires pour des vidéos de lancement, de mise à jour et des séquences de motion design. | 7,390 | 1,209 | 2026-12-19 | 90.6 | MIT |
| [raea](https://github.com/shinyobjectz/raea) · Attention licence | Moteur et atelier agent desktop pour écrire vidéos, animations, 3D et jeux en React/TypeScript, rendus sur un GPU local. | 6,473 | 2,245 | 2026-12-19 | 90.1 | FSL-1.1-ALv2 |
| [Manim Community](https://github.com/ManimCommunity/manim) | Moteur vidéo d'animation mathématique et de vulgarisation programmée en Python. | 44,603 | 68 | 2026-12-21 | 86.0 | MIT |
| [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar) · Attention licence | Fournit des styles cinéma, des exemples et des consignes STYLE.md pour que les coding agents fassent des vidéos par code. | 31,425 | 151 | 2026-11-26 | 83.2 | Code MIT + documentation CC BY-NC (licence additive) |
| [anidoodle](https://github.com/alexgreensh/anidoodle) | Dessine des illustrations et animations à la main avec du code dans 32 styles de pinceau, couvrant illustrations, accélérés de dessin, vidéos explicatives, art web interactif et réalisations avec musique ; le même code source redessine la même image sur toute machine et à toute taille. | 3,310 | 317 | 2026-12-07 | 82.1 | Apache-2.0 |
| [GiveMotion](https://github.com/givemotion/givemotion) | Moteur de code-video où l'agent écrit HTML/CSS, prévisualise, contrôle puis rend un MP4. | 590 | 276 | 2026-12-17 | 77.8 | MIT |
| [15 Motion Design Styles](https://github.com/Vincentwei1021/mg-styles-15) | Quinze styles de motion design, chacun présenté comme une réalisation finale de 10 secondes, tous codés par Claude Opus 5.5, avec pour chacun une présentation du style, le prompt complet et tout le code source publiés. | 5,002 | 49 | 2026-12-21 | 76.6 | MIT |
| [huashu-art-motion](https://github.com/alchaincyf/huashu-art-motion) | Un skill d'animation artistique comprenant 36 fiches de recettes de style, 9 grammaires de narration, 8 extraits paramétriques et le code de référence complet d'une vidéo narrée, pour aider un agent de code à concevoir une image avant de l'animer. | 8,947 | 35 | 2026-12-11 | 74.2 | MIT |
| [SenseNova Code2Video](https://github.com/OpenSenseNova/SenseNova-6.8-Code2Video) · ★référence utilisateur · Attention licence | Génère du code exécutable avec un petit modèle ouvert pour rendre de courtes vidéos. | 866 | 3 | 2026-11-26 | 50.3 | À vérifier |
| [Manim](https://github.com/3b1b/manim) | Moteur d'animation Python pour la vulgarisation mathématique. | 97,977 | 0 | 2026-09-09 | 47.9 | MIT |
| [Motion Canvas](https://github.com/motion-canvas/motion-canvas) | Crée des animations, des explications et du motion design en TypeScript via des fonctions génératrices. | 21,446 | 0 | 2026-07-02 | 38.4 | MIT |

### Animation, 3D et briques de base du codage

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [three.js](https://github.com/mrdoob/three.js) | Bibliothèque JavaScript de scènes et de rendu 3D, pour alimenter des animations par code en contenu 3D. | 121,848 | 979 | 2026-12-21 | 100.0 | MIT |
| [Godot](https://github.com/godotengine/godot) | Moteur de jeu open source pour construire des scènes 2D et 3D, des interactions et des animations. | 122,582 | 1,998 | 2026-12-18 | 99.4 | MIT |
| [Blender](https://github.com/blender/blender) | Suite de création 3D couvrant modélisation, rigging, animation, rendu, compositing et montage vidéo. | 24,064 | 3,588 | 2026-12-21 | 95.0 | GPL-2.0-or-later |
| [Motion](https://github.com/motiondivision/motion) | Bibliothèque d'animation d'interfaces et de mises en page pour JavaScript, React et Vue. | 37,061 | 1,487 | 2026-12-15 | 95.0 | MIT |
| [Babylon.js](https://github.com/BabylonJS/Babylon.js) | Moteur JavaScript de scènes 3D, de jeux et de rendu, base possible pour le motion design par code. | 26,733 | 457 | 2026-12-19 | 94.5 | Apache-2.0 |
| [Konva](https://github.com/konvajs/konva) | Bibliothèque de scène Canvas 2D avec interaction d'objets, transformations, animations et export. | 15,425 | 108 | 2026-12-20 | 84.7 | MIT |
| [librosa](https://github.com/librosa/librosa) | Une bibliothèque Python de traitement audio et de signaux musicaux proposant des algorithmes de base pour les temps, attaques et spectres, afin de transformer les repères temporels du son en cuts rythmiques et indications de montage. | 10,304 | 143 | 2026-12-14 | 83.3 | ISC |
| [Two.js](https://github.com/jonobr1/two.js) | Crée des figures 2D et des scènes animées via WebGL, Canvas ou SVG. | 9,113 | 54 | 2026-12-12 | 76.9 | MIT |
| [Anime.js](https://github.com/juliangarnier/anime) | Animations en timeline sur des propriétés CSS, SVG, DOM et JavaScript. | 76,230 | 7 | 2026-12-16 | 74.4 | MIT |
| [WhisperX](https://github.com/m-bain/whisperX) | Reconnaissance vocale automatique avec horodatage au niveau du mot et diarisation des locuteurs : l'inférence par lots de faster-whisper est annoncée à 70× le temps réel, tandis que l'alignement forcé wav2vec2 donne des horaires précis pour les sous-titres parlés, la mise en évidence de mots-clés et la synchronisation audio-vidéo. | 27,011 | 11 | 2026-11-21 | 67.4 | BSD-2-Clause |
| [Shifty](https://github.com/jeremyckahn/shifty) | Moteur d'animation de tweening en TypeScript avec easings et contrôles de lecture. | 1,907 | 13 | 2026-12-07 | 62.5 | MIT |
| [react-postprocessing](https://github.com/pmndrs/react-postprocessing) | Enveloppe postprocessing sous forme de composants react-three-fiber et permet d'enchaîner en peu de code des effets tels que profondeur de champ, bloom, bruit et vignettage. | 1,994 | 45 | 2026-10-21 | 60.7 | MIT |
| [three.quarks](https://github.com/Alchemist0823/three.quarks) | Une bibliothèque TypeScript de particules et d'effets visuels performante pour three.js, qui utilise des paramètres d'émetteur, de vitesse et de durée de vie pour le VFX temps réel et fournit un éditeur visuel. | 1,505 | 8 | 2026-11-17 | 54.9 | MIT |
| [Ola](https://github.com/franciscop/ola) | Bibliothèque légère d'interpolation temporelle en temps réel de valeurs numériques. | 2,223 | 3 | 2026-10-24 | 47.8 | MIT |
| [Tweakpane](https://github.com/cocopon/tweakpane) | Une bibliothèque compacte de panneaux de paramètres qui transforme les valeurs, couleurs et positions du code en contrôles interactifs et suit les changements en temps réel ; sans dépendances, extensible et inspirée de dat.GUI. | 4,885 | 0 | 2026-03-15 | 30.6 | MIT |
| [Proton](https://github.com/drawcall/Proton) | Bibliothèque JavaScript d'animation de particules pour des effets de flammes, feux d'artifice et explosions. | 2,607 | 0 | 2026-03-06 | 28.3 | MIT |
| [Lottie Web](https://github.com/airbnb/lottie-web) | Analyse et affiche dans le web des animations vectorielles Lottie exportées. | 33,241 | 0 | 2024-11-19 | 36.2 | MIT |
| [TweenJS](https://github.com/CreateJS/TweenJS) | Tweening et lecture en chaîne pour des valeurs JavaScript et des propriétés CSS. | 3,859 | 0 | 2021-03-27 | 28.7 | MIT |
| [LUME](https://github.com/lume/lume) | Construit des scènes graphiques interactives 2D et 3D avec des éléments HTML. | 1,898 | 0 | 2025-10-14 | 26.4 | MIT |
| [gifenc](https://github.com/mattdesl/gifenc) | Encode des GIFs animés avec transparence dans le navigateur ou sous Node.js. | 682 | 0 | 2024-09-19 | 22.7 | MIT |

### ComfyUI et génération vidéo open source

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [VRGameDevGirl AI Video Builder](https://github.com/vrgamegirl19/comfyui-vrgamedevgirl) · ★référence utilisateur · Attention licence | Gère dans ComfyUI, scène par scène, la planification, les prompts, la génération, le rythme, la revue et l'assemblage final. | 983 | 582 | 2026-12-20 | 83.9 | VRGameDevGirl Community and Commercial License |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | Modèles vidéo ouverts et outils d'inférence pour le texte et l'image vers la vidéo ainsi que la génération audio-visuelle. | 11,782 | 2 | 2026-11-02 | 53.4 | Apache-2.0 |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) · Attention licence | Modèle de base de génération vidéo à grande échelle open source de Tencent, avec cadre d'inférence. | 12,951 | 3 | 2026-10-08 | 51.7 | Tencent Hunyuan Community License |
| [Mochi](https://github.com/genmoai/mochi) | Modèle de génération vidéo open source de Genmo avec code d'inférence. | 3,774 | 2 | 2026-10-22 | 47.7 | Apache-2.0 |
| [Wan2.2](https://github.com/Wan-Video/Wan2.2) | Modèles ouverts de génération vidéo de la série Wan d'Alibaba, couvrant le texte et l'image vers la vidéo. | 20,421 | 0 | 2026-09-21 | 43.6 | Apache-2.0 |
| [Open-Sora](https://github.com/hpcaitech/Open-Sora) | Cadre open source efficace d'entraînement et d'inférence pour la génération vidéo. | 30,004 | 0 | 2026-04-09 | 37.3 | Apache-2.0 |
| [Bernini](https://github.com/bytedance/Bernini) | Cadre de recherche en génération et édition vidéo associant un planificateur sémantique et un rendu DiT. | 1,386 | 0 | 2026-08-13 | 31.1 | Apache-2.0 |
| [HunyuanVideo-I2V](https://github.com/Tencent-Hunyuan/HunyuanVideo-I2V) · Attention licence | Cadre image-vers-vidéo personnalisable bâti sur HunyuanVideo. | 1,863 | 0 | 2026-04-07 | 27.6 | Tencent Hunyuan Community License |
| [CogVideo / CogVideoX](https://github.com/zai-org/CogVideo) | Modèles open source texte/image-vers-vidéo et code d'inférence. | 13,413 | 0 | 2025-11-04 | 33.3 | Apache-2.0 |

### Avatars numériques, animation de portrait et synchronisation labiale

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [LiveTalking](https://github.com/lipku/LiveTalking) | Système de streaming interactif en temps réel combinant plusieurs backends d'avatars numériques. | 12,038 | 18 | 2026-12-17 | 73.2 | Apache-2.0 |
| [MuseTalk](https://github.com/TMElyralab/MuseTalk) | Modèle de présentateur virtuel piloté par l'audio pour une synchronisation labiale temps réel de haute qualité. | 7,284 | 4 | 2026-12-17 | 63.9 | MIT |
| [LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | Cadre efficace d'animation de portrait, d'assemblage et de contrôle par redirection. | 19,815 | 0 | 2026-06-01 | 37.0 | MIT |
| [SadTalker](https://github.com/OpenTalker/SadTalker) | Génère une vidéo de tête parlante à partir d'un seul portrait et d'un fichier audio. | 14,259 | 0 | 2023-10-10 | 33.2 | Apache-2.0 |
| [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) · Attention licence | Implémentation de recherche classique de la synchronisation labiale audio-vidéo. | 13,316 | 0 | 2025-06-22 | 33.0 | Licence personnelle/recherche/non commerciale |

### Téléchargement, capture, transcodage et médias CLI

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [FFmpeg](https://github.com/FFmpeg/FFmpeg) · Attention licence | Chaîne à outils bas niveau de transcodage vidéo, filtres, muxing, composition et traitement de flux. | 70,024 | 3,682 | 2026-12-21 | 98.8 | LGPL-2.1+ ; GPL-2.0+ une fois les composants GPL activés |
| [yt-dlp](https://github.com/yt-dlp/yt-dlp) | Téléchargeur audio-vidéo en ligne de commande riche en fonctions couvrant un grand nombre de sites. | 217,130 | 161 | 2026-12-18 | 93.0 | Unlicense |
| [Downvid](https://github.com/Downvid/downvid) · ★référence utilisateur | GUI/WebUI multiplateforme de téléchargement vidéo bâti sur yt-dlp et FFmpeg. | 2,092 | 415 | 2026-12-16 | 84.2 | MIT |
| [Streamlink](https://github.com/streamlink/streamlink) | CLI qui résout les flux en direct en ligne et les enchaîne vers un lecteur local. | 12,059 | 107 | 2026-12-19 | 83.4 | BSD-2-Clause |
| [Openverse](https://github.com/WordPress/openverse) | Un monorepo de moteur de recherche de médias sous licences ouvertes, avec collecte et catalogage pilotés par Airflow, API Django REST et interface pour trouver des images, de l'audio et d'autres médias compatibles GPL. | 1,315 | 261 | 2026-12-17 | 80.3 | MIT |
| [VidBee](https://github.com/nexmoe/VidBee) | Télécharge les médias puis exécute en local transcription, annotation des locuteurs, résumés, traduction et dialogue avec les médias. | 11,350 | 61 | 2026-12-14 | 78.8 | MIT |
| [cobalt](https://github.com/imputnet/cobalt) · Attention licence | Application web de téléchargement de médias sans publicité ni pistage, avec API auto-hébergeable, couvrant YouTube, TikTok, Instagram et d'autres sites. | 48,087 | 0 | 2026-04-06 | 38.9 | AGPL-3.0 (api et reste) + CC-BY-NC-SA-4.0 (web) |
| [Lux](https://github.com/iawia002/lux) | CLI écrit en Go pour le téléchargement vidéo multi-sites. | 31,879 | 0 | 2025-12-29 | 36.5 | MIT |
| [you-get](https://github.com/soimort/you-get) | Utilitaire Python en ligne de commande pour télécharger des médias depuis des pages web. | 56,835 | 0 | 2025-04-27 | 38.1 | MIT |

### Benchmarks, recherche et index externes

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [Awesome AI Video for Creators](https://github.com/sasateguh/awesome-ai-video-for-creators) | Classe les outils open source par workflow de créateur : montage, sous-titres, clipping, doublage et vidéo par code. | 29 | 20 | 2026-12-14 | 52.2 | CC0-1.0 |
| [Aurora / AgentEdit-Bench](https://github.com/yeates/Aurora) | Unifie le montage vidéo par un agent à usage d'outils et fournit AgentEdit-Bench. | 473 | 4 | 2026-11-13 | 47.0 | MIT |
| [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing) | Recense les outils open source de montage vidéo, les Agent Skills et les médias disponibles. | 7 | 2 | 2026-10-17 | 25.6 | CC0-1.0 |
| [Awesome AI Video](https://github.com/thoxakihiko/awesome-ai-video) | Recense les modèles, outils et ressources texte/image-vers-vidéo. | 3 | 3 | 2026-09-27 | 22.4 | CC0-1.0 |
| [CutCraft Bench](https://github.com/AlibabaResearch/cut-craft-bench) · Attention licence | Évalue l'exécution de techniques de montage professionnelles dans la génération audio-vidéo multi-plans, avec une baseline agent. | 45 | 0 | 2026-09-14 | 21.7 | À vérifier |
| [VEFX-Bench](https://github.com/Visko-Platform/VEFX-Bench) | Évalue le respect des instructions et la qualité en montage vidéo généraliste et effets visuels. | 170 | 0 | 2026-05-16 | 20.1 | Apache-2.0 |
| [EditVerse](https://github.com/adobe-research/EditVerse) · Attention licence | Code de recherche en génération et édition d'images et de vidéos, avec EditVerseBench. | 141 | 0 | 2025-10-09 | 17.4 | Adobe Research License (fichiers partiels) |
| [Video-Bench](https://github.com/Video-Bench/Video-Bench) | Organise et exécute des évaluations multidimensionnelles des modèles de génération vidéo. | 82 | 0 | 2025-06-09 | 15.4 | Apache-2.0 |

### Versions historiques et restreintes

| Projet | Positionnement | Étoiles | Commits 90 j | Dernier commit UTC | Score de maintenance | Licence |
| --- | --- | --- | --- | --- | --- | --- |
| [Palmier Pro](https://github.com/palmier-io/palmier-pro) · ★référence utilisateur · Archivé/historique · Attention licence | Éditeur vidéo pensé pour l'IA dont les anciennes versions du code source sont sorties sous GPLv3. | 14,874 | 21 | 2026-12-17 | 74.7 | GPL-3.0 (sources jusqu'à v0.7.6) / binaires propriétaires ensuite |

## Comment choisir

- Vous avez des rushes à monter : voir les éditeurs/ateliers ou les Skills/MCP.
- Du sujet et du script jusqu'au montage final : voir la production agentique et les vidéos courtes de savoir.
- Motion design, démos produit et data storytelling : voir Code-to-video.
- Génération par diffusion en local : voir ComfyUI et les modèles open source.
- Avatars et présentateurs parlants : voir l'animation de portrait et la synchronisation labiale, en vérifiant d'abord les droits des personnes.
- Obtenir des médias correctement autorisés : voir [Comparatif CLI](docs/cli-comparison.md).

Limites complètes dans [le détail des projets](docs/projects.md) ; périmètre et catégories dans [Périmètre et taxonomie](docs/taxonomy.md).

## Données et maintenance

- [Classements composite, étoiles, activité, récence](docs/rankings.md)
- [Comparatif Downvid et CLI de téléchargement/médias](docs/cli-comparison.md)
- [Méthode de classement et limites](docs/methodology.md)
- [Mots-clés de recherche, sources et couverture](docs/research.md)
- [Guide de contribution](CONTRIBUTING.md)

```sh
python scripts/refresh_metrics.py
python scripts/build.py
python -m unittest discover -s tests -v
python scripts/build.py --check
```

## Licences et remerciements

Le travail éditorial original et les scripts de ce catalogue sont sous [licence MIT](../../LICENSE) ; les projets liés, les modèles, les poids, les médias et les polices suivent leurs propres licences. Le code source visible, l'usage non commercial, les modèles communautaires et les licences conditionnelles conservent leurs limites d'origine.

La découverte des projets s'est appuyée sur des index externes comme [Awesome Video Editing](https://github.com/devanasolver/awesome-video-editing) ; chaque entrée finale est revérifiée sur le dépôt officiel.

[Le journal des modifications](../../record/) conserve le texte d'origine (en chinois) tel qu'il était au moment de la vérification, afin d'auditer la source et la formulation de chaque décision.
