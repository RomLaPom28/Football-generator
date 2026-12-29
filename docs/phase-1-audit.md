# Phase 1 : audit, choix techniques et plan

Date : 29 décembre 2026. Statut : **en attente de validation**. Aucun code moteur n'est écrit.

Niveaux de preuve : **[testé]** exécuté pendant l'audit, **[lu]** code source ou documentation officielle, **[web]** résultat de recherche à reconfirmer, **[estimé]** déduction.

## 1. Audit de l'environnement

| Élément | Conteneur cloud (audité) | Machine cible (non auditée) |
|---|---|---|
| CPU / RAM | 4 vCPU, 15 Go | inconnu / 32 Go annoncés |
| GPU | aucun | RTX 4060 Ti 8 Go annoncée |
| Node / Python / FFmpeg | 22.24 / 3.13 / 6.1.1 | à relever |
| Dépôt | vide, **public** | |

La machine cible n'est pas connectée à la session : le GPU, NVENC, CUDA et Voice Studio n'ont **pas** été vérifiés.

### Tests Remotion réalisés (4.0.552, React 19.3, 1080x1920, 30 i/s)

Projet jetable, hors dépôt, visuels synthétiques.

| Test | Résultat |
|---|---|
| Installation, TypeScript strict, bundle | OK, 246 paquets, 295 Mo |
| Vidéo floutée + sujet + compteur + secousse, 60 images | OK, 16,6 s |
| Même scène + contour et aberration chromatique WebGL | OK, 19,4 s |
| Scène complète + transition `push-cut` + GSAP + audio, 150 images | OK, 26 s, H.264 + AAC |
| Overlay WebM VP9 avec alpha | OK, 130 Ko |
| Overlay ProRes 4444 `.mov` sans décodeur dédié | **Échec** : `ProResDecoderNotEnabledError` |
| Même `.mov` converti en VP9 alpha par FFmpeg | OK, 3,9 Mo réduits à 179 Ko |
| Installation de la Skill officielle pour Claude Code | OK, dans `.claude/skills/` |

Extrapolation **[estimé]** : 8 à 15 min pour 90 s de vidéo sur ce conteneur sans GPU. Le temps sur la machine cible reste à mesurer.

## 2. Vidéos de référence

Mesures automatiques. Les plans sont détectés par changement d'image, donc approximatifs. Le son a été mesuré, pas écouté.

| | Réf. 1 (74 s) | Réf. 2 (64 s) | Réf. 3 (67 s) |
|---|---|---|---|
| Durée médiane d'un plan | 1,7 s | 1,5 s | 2,3 s |
| Volume intégré | -14,0 LUFS | -15,9 LUFS | -17,2 LUFS |
| Style | décors illustrés, couleurs saturées | vidéo assombrie, cartes, mascotte | vidéo, sous-titres, mascotte |

### Codes observés et traduction technique

| Code | Réalisation dans Remotion |
|---|---|
| Accroche : détouré géant + chiffre ou titre, explosion vers 1 à 3 s | `HookScene` + overlay alpha |
| Portrait détouré à contour clair | PNG + `outline`, montée `spring`, zoom lent |
| Profondeur | 4 à 5 plans : fond flouté, texte arrière, sujet, texte avant, particules |
| Titre brutal | échelle 2,6 vers 1 en 4 à 6 images, secousse amortie, son à l'impact |
| Compteurs, tableau de buts | `interpolate` + chiffres à largeur fixe |
| Cartes score, transfert, classement | composants alimentés par données, légère inclinaison 3D CSS |
| Logos | apparition avec dépassement, reflet passant |
| Transitions feu, fumée | vos overlays alpha, coupe cachée à l'image la plus couvrante |
| Caméra 2D | conteneur unique : zoom, translation, secousse déterministe |
| Vidéo 16:9 dans du 9:16 | vidéo nette centrée sur sa copie floutée |
| Mascotte | pose fixe, entrée par le bas, respiration, changement de pose par coupe sèche |

Les références 2 et 3 associent logo permanent en haut à gauche et vieux savant à casquette. Votre mascotte et la place de votre logo doivent s'en écarter nettement.

## 3. Comparaison des outils

| Outil | Licence | Maintenance | Verdict |
|---|---|---|---|
| **Remotion 4.0.552** | Gratuit pour un individu ou une organisation de 3 personnes maximum, usage commercial et automatisation inclus **[lu]** | commit du jour | **Retenu** |
| **HyperFrames 0.10.81** (HeyGen) | Apache 2.0 | commit du jour | Écarté : second moteur, sans React |
| **GSAP 3.15.1** | Gratuit, commercial inclus. Interdit dans un outil d'animation visuelle sans code concurrent de Webflow **[web]** | nov. 2026 | Optionnel. Pont `@remotion/gsap` fonctionnel **[testé]** |
| **rembg + BiRefNet** | MIT tous les deux | déc. 2026 | **Retenu**, à tester sur votre GPU |
| **BRIA RMBG 2.0** | Accord payant pour usage commercial **[lu]** | | **Interdit ici.** C'est le modèle par défaut de rembg |
| **@remotion/sfx** | Mixte : `whoosh` et `whip` sont CC0, beaucoup de sons « mèmes » n'ont pas de licence claire **[lu]** | | CC0 uniquement, fichiers copiés en local |

**Remotion ou HyperFrames.** HyperFrames a une licence plus libre et reste une solution de repli crédible. Remotion l'emporte ici : React typé, composants testables, studio, effets, transitions et sous-titres déjà fournis. Ce choix changerait si l'équipe dépassait 3 personnes : la formule automatisation coûte alors 100 $/mois minimum.

**Remotion 5.0** n'est pas sorti selon sa page de migration. Il compte fondateurs et indépendants dans l'effectif. Versions figées en 4.0.x.

**GSAP.** `spring` et `interpolate` couvrent les besoins listés. À ajouter seulement si un effet précis le demande.

## 4. Skills retenues

| Skill | Décision | Raison |
|---|---|---|
| `remotion-best-practices` (officielle) | **Installer** | Contient toutes les sous-Skills : rendu, audio, transitions, sous-titres, effets |
| `animation-principles` (iart-ai, MIT) | **Installer** | Courbes, durées, décalages, indépendante de l'outil |
| `motion-art-direction` (iart-ai, MIT) | **Installer** | Impose un langage d'animation unique |
| `football-motion` (à écrire) | **Créer** | Votre charte, vos composants, vos interdits |
| `remotion-motion-graphics` (haidrrrry, MIT) | Lire, ne pas installer | Bonnes règles sonores, mais fait doublon et impose `OffthreadVideo` |
| `remotion-video` (iart-ai) | Écarter | Doublon, et déconseille les fonds noirs à accent vif |
| `gsap-skills` (officielles, MIT) | Écarter | Orientées Web (ScrollTrigger, frameworks) |
| Skills HyperFrames | Écarter | Liées à leur moteur, envoient une note d'usage sauf refus |

Aucune Skill dédiée uniquement au sound design ou à l'animation de mascotte à poses fixes n'a été trouvée : ces règles iront dans `football-motion`. `lottiefiles/motion-design-skills` n'a pas pu être récupérée.

```bash
npx skills add remotion-dev/skills --skill remotion-best-practices --agent claude-code --copy
npx skills add iart-ai/motion-skills --skill animation-principles --skill motion-art-direction --agent claude-code --copy
```

Claude Code charge ensuite ces Skills depuis `.claude/skills/` selon la tâche. Elles s'exécutent avec les droits de l'agent : les versionner et relire chaque mise à jour.

## 5. Architecture proposée

Principe : chaque module lit et écrit des **fichiers**. Il se lance seul, se teste seul et se remplace sans toucher aux autres.

```
script.md
  -> [8] découpage      -> scenes.json (texte, intention, ressources demandées)
  -> [7] Voice Studio   -> voice.wav + words.json (temps par mot)
  -> [1] recherche      -> candidates.json
  -> [2] téléchargement -> assets/ + manifest.json (source, auteur, licence, empreinte)
  -> [3] détourage      -> cutouts/*.png
  -> [4] génération IA  -> seulement si une ressource reste manquante
  -> [5] mascotte + [6] bibliothèque motion + [10] sons
  -> [9] composition    -> timeline.json (validé par schéma)
  -> [11] rendu         -> video.mp4
  -> [12] contrôle      -> qa.json + planche d'images
```

Règles :

1. **La voix fixe le temps.** Aucune durée de scène avant `words.json`.
2. **Claude écrit des données, pas du React, pour chaque vidéo.** Il remplit `timeline.json` avec des composants existants. Un composant n'est codé que s'il manque.
3. **Un seul travail GPU à la fois** : voix, puis détourage, puis rendu. BiRefNet demande 4,8 Go en FP32 et 3,5 Go en FP16 selon ses auteurs.
4. **Cache par empreinte** du contenu et des paramètres.
5. **Priorité des ressources** : locale, puis libre, puis Web, puis IA.
6. **Aucune image sans licence renseignée** ne passe le contrôle sans accord manuel.

### Bibliothèque de composants

- **Base** : `Stage` (caméra, secousse), `DepthStack`, `BlurredFootage`, `Grade` (vignette, grain), `OverlayFx`.
- **Sujets** : `CutoutPortrait`, `PlayerDuo`, `ClubLogo`, `Mascot`.
- **Texte** : `SlamTitle`, `NameStrap`, `QuoteReveal`, `Captions`.
- **Données** : `Counter`, `ScoreCard`, `StatTable`, `TransferCard`, `RankingCard`.
- **Transitions** : `OverlayCut`, `PushCut`, `WhipPan`, `FlashCut`.
- **Son** : `Sfx` (déclenché par l'image d'impact), `MusicBed` (baisse sous la voix).

Chaque composant visuel expose son **image d'impact**. Le son s'y cale automatiquement.

### Contrôle qualité automatique

Résolution, durée 60 à 90 s, volume -14 LUFS (+/- 1) et crête sous -1 dBTP, images noires ou figées, texte hors zone sûre, licences manquantes, planche d'images pour relecture.

## 6. Structure de dossiers

```
Football-generator/
  .claude/skills/            Skills versionnées
  config/                    marque, budgets API, chemins locaux (exemple)
  schemas/                   contrats JSON partagés TypeScript / Python
  motion/                    projet Remotion
    src/{components,scenes,compositions,theme}/
  pipeline/                  Python
    {sources,download,cutout,imagegen,voice,script,sound,qa}/
  tests/{fixtures,motion,pipeline}/
  docs/
  library/     (hors Git)    effets, vidéos, mascotte, sons, polices
  cache/       (hors Git)
  projects/<slug>/ (hors Git) script, timeline, voix, rendu
```

Le dépôt est public : `library/`, `cache/`, `projects/` et `.env` doivent être ignorés par Git dès le premier commit de code.

## 7. Dépendances

**Node, prototype** : `remotion`, `@remotion/cli`, `@remotion/media`, `@remotion/transitions`, `@remotion/effects`, `@remotion/captions`, `react`, `react-dom`, `zod`, `typescript`. Même version exacte pour tous les paquets Remotion.

**Python, prototype** : `rembg` avec `onnxruntime-gpu` (Python 3.12 à 3.14), `pillow`, `pydantic`, `httpx`, `pytest`. Modèle explicite : `birefnet-portrait` ou `birefnet-general`.

**Système** : FFmpeg avec `h264_nvenc` et `libvpx-vp9`, pilote NVIDIA, CUDA.

**Sous condition** : `@mediabunny/prores` si la conversion VP9 dégrade un effet ; `faster-whisper` si Voice Studio ne fournit pas les temps par mot ; `gsap` si un effet l'exige.

**Exclus** : Three.js, Lottie, Rive, Tailwind, base de données, file de tâches, interface Web.

NVENC est géré par Remotion sous Windows et Linux depuis 4.0.484 **[lu]**. Il accélère l'encodage seul, pas le dessin des images. Aperçus en NVENC, export final à comparer avec x264.

## 8. Coûts récurrents

Hypothèse : 30 vidéos par mois, 25 recherches et 0 à 3 images générées par vidéo. Prix **[web]** à reconfirmer.

| Poste | Prix unitaire | Par mois |
|---|---|---|
| Remotion | 0 $ jusqu'à 3 personnes | 0 $ |
| Détourage, rendu, cache | local | 0 $ hors électricité |
| Recherche d'images (Brave) | 5 $ / 1 000 requêtes, 5 $ de crédit mensuel | 0 $ (750 requêtes, soit 3,75 $) |
| Génération d'images | 0,014 à 0,067 $ par image | 0 à 6 $ |
| Voice Studio | inconnu | à préciser |
| Claude Code | votre abonnement | inchangé |
| **Total variable** | | **0 à 6 $** |

- L'API Google Custom Search ferme le 1er janvier 2027 : ne pas l'utiliser.
- Brave exige une formule à part pour **stocker ses résultats** : à vérifier avant de mettre les réponses en cache.
- Plafond proposé : 0,25 $ par vidéo, arrêt automatique au-delà.

## 9. Droits : contradiction à trancher

« Chercher automatiquement sur le Web » et « respecter les droits » s'opposent. La plupart des photos récentes de joueurs appartiennent à des agences, et les images de match aux ligues et diffuseurs. Détourer une photo ne supprime pas ces droits. Les logos sont des marques.

| Option | Risque | Contrainte |
|---|---|---|
| A. Sources libres (Wikimedia Commons, Openverse) + bibliothèque locale | faible | photos parfois anciennes, attribution souvent requise |
| B. A + banque sous licence | faible | abonnement |
| C. Web ouvert | réel : retrait, sanction du compte, réclamation | aucune |

**Recommandation : A par défaut, C seulement par validation manuelle, image par image.** TikTok exclut aussi de la page Pour toi les contenus repris sans apport créatif **[web]**. Ceci n'est pas un avis juridique.

## 10. Plan de développement

| Étape | Contenu | Critère de réussite |
|---|---|---|
| 0. Machine cible | relevé matériel, test Remotion, NVENC, BiRefNet, Voice Studio | 90 s rendues, temps et mémoire notés |
| 1. Prototype | 6 à 8 composants, `timeline.json` écrit à la main | vidéo de 18 s validée par vous |
| 2. Ressources | import et conversion des effets, manifeste, détourage, cache | 20 photos : au moins 17 utilisables sans retouche |
| 3. Voix et découpage | adaptateur Voice Studio, temps par mot, script vers scènes | écart mot / image de 2 images maximum |
| 4. Bibliothèque | composants restants, sons, contrôle qualité | vidéo de 60 s sans nouveau code React |
| 5. Recherche et IA | sources Web, génération, plafonds | coût par vidéo sous le plafond |
| 6. Automatisation | une commande, du script au MP4 | 5 vidéos sur 5 sans intervention technique |

La recherche Web arrive tard volontairement : elle n'a de valeur que si le rendu convainc.

## 11. Prototype proposé : 18 secondes

1080x1920, 30 i/s, 540 images. Sujet et chiffres fournis par vous.

| Temps | Scène | Ce que le test prouve |
|---|---|---|
| 0,0 à 2,0 s | Portrait détouré, chiffre géant derrière, titre percutant | profondeur, accroche |
| 2,0 à 2,5 s | Explosion plein écran | vos overlays alpha, coupe cachée |
| 2,5 à 6,0 s | Vidéo assombrie, nom du joueur, logo du club | incrustation vidéo |
| 6,0 à 9,5 s | Compteur puis carte de statistiques | données animées |
| 9,5 à 12,5 s | Mascotte, deux poses, réaction | personnage à poses fixes |
| 12,5 à 16,0 s | Duel de deux joueurs, caméra et secousse | caméra 2D |
| 16,0 à 18,0 s | Phrase finale et logo du média | signature |

Voix, sous-titres par mot, musique et 8 à 10 sons sur toute la durée.

**Réussi si** : rendu sans erreur, son d'impact à 1 image près, -14 LUFS (+/- 1), détourage propre à taille réelle, deuxième version obtenue en changeant seulement le JSON, et votre accord visuel.

## Sources

- Code et docs lus : [Remotion](https://github.com/remotion-dev/remotion), [Remotion Skills](https://github.com/remotion-dev/skills), [HyperFrames](https://github.com/heygen-com/hyperframes), [GSAP](https://github.com/greensock/GSAP), [gsap-skills](https://github.com/greensock/gsap-skills), [rembg](https://github.com/danielgatis/rembg), [BiRefNet](https://github.com/ZhengPeng7/BiRefNet), [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills), [claude-remotion-skill](https://github.com/haidrrrry/claude-remotion-skill)
- Licences : [FAQ Remotion](https://www.remotion.dev/docs/license/faq), [changements 5.0](https://www.remotion.dev/docs/license/5-0-changes), [licence GSAP](https://gsap.com/community/standard-license/)
- Prix : [Brave](https://api-dashboard.search.brave.com/documentation/pricing), [fermeture Google](https://developers.google.com/custom-search/v1/overview), [images IA](https://invideo.io/blog/ai-image-model-pricing/)
- TikTok : [intégrité et authenticité](https://www.tiktok.com/community-guidelines/en/integrity-authenticity/)
