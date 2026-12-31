<p align="center"><a href="https://discord.gg/EPzZdRGkK4"><img src="https://img.shields.io/badge/Rejoindre_notre_Discord-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Rejoindre notre Discord"></a></p>

<h1 align="center">The Agent</h1>

<p align="center">Écris une lettre qui décrit ton pouvoir. Puis bats-toi avec.</p>

<p align="center"><a href="README.md">English</a> | <b>Français</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-64--bit-0078D4" alt="Windows 64 bits">
  <img src="https://img.shields.io/badge/Godot-4.5.1-478CBF?logo=godotengine&amp;logoColor=white" alt="Godot 4.5.1">
  <img src="https://img.shields.io/badge/English%20%7C%20Fran%C3%A7ais-555555" alt="Anglais et français">
  <img src="https://img.shields.io/badge/version_de_test-D97706" alt="Version de test">
</p>

<p align="center"><img src="images/hero.jpg" width="100%" alt="Un personnage aux longues tresses avance sur un ponton en bois vers un homme face à une mer turquoise"></p>

<p align="center">
  <a href="https://github.com/sashabraus74/999_Game/raw/main/TheAgent-Demo.zip"><b>Télécharger la démo (78 Mo)</b></a><br>
  <a href="#installer-à-la-main">Installer à la main</a> ·
  <a href="#installer-avec-un-agent-ia">Installer avec un agent IA</a> ·
  <a href="#dépendances">Dépendances</a> ·
  <a href="#jouer">Jouer</a> ·
  <a href="#envoyer-tes-retours">Envoyer tes retours</a> ·
  <a href="#limites-connues">Limites connues</a>
</p>

## Ce que tu fais dans la démo

1. Tu rencontres maître Naruse, qui t'apprend ce qu'est l'aura et comment se passe le rituel de la lettre. Tu passes ses répliques à ton rythme.
2. Tu écris une lettre qui décrit le pouvoir que tu veux, en français ou en anglais, avec tes mots.
3. Tu te bats avec le pouvoir obtenu.
4. Tu modifies ta lettre, ou tu en écris une autre, et tu te bats à nouveau autant que tu veux.
5. Tu réponds à un court questionnaire.

Compte une quarantaine de minutes. Joue avec le son. Tu peux arrêter quand tu veux : tes lettres sont gardées dès la première.

Tu es parmi les toutes premières personnes à y jouer. Quand le jeu bloque, c'est lui qui a un problème, pas toi.

## Captures

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/1.jpg" width="100%" alt="Écran de choix du personnage, avec un personnage en veste rouge"><br>
      <sub>Choisis ton personnage</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/2.jpg" width="100%" alt="Le personnage de dos sur un chemin en forêt"><br>
      <sub>Suis le chemin</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/3.jpg" width="100%" alt="Le personnage suit un homme en tenue sombre sur un toit"><br>
      <sub>Traverse le toit</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/4.jpg" width="100%" alt="Le personnage dans une arène, une feuille blanche lumineuse entre les mains"><br>
      <sub>Rassemble ton aura</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/5.jpg" width="100%" alt="Une feuille de parchemin vierge et une plume, prêtes pour la lettre"><br>
      <sub>Écris ta lettre</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/6.jpg" width="100%" alt="Un combat dans l'arène, avec un schéma du corps et les touches pour esquiver, bloquer ou contrer"><br>
      <sub>Bats-toi</sub>
    </td>
  </tr>
</table>

## Installer à la main

Ce dépôt est privé. Connecte-toi à GitHub avec le compte invité, sinon GitHub affiche une page 404.

1. Télécharge [TheAgent-Demo.zip](https://github.com/sashabraus74/999_Game/raw/main/TheAgent-Demo.zip) (78 Mo). Tu peux aussi ouvrir [le fichier sur la branche `main`](https://github.com/sashabraus74/999_Game/blob/main/TheAgent-Demo.zip) et cliquer sur **Download raw file**.
2. Décompresse toute l'archive dans un dossier (165 Mo une fois décompressée). Lancé depuis l'archive, le jeu ne démarre pas.
3. Double-clique sur `TheAgent-Demo\TheAgent-Demo.exe`.

Garde `TheAgent-Demo.exe` et `TheAgent-Demo.pck` côte à côte dans le même dossier.

Si Windows affiche un avertissement, arrête-toi et dis-le à la personne qui t'a donné le lien avant de continuer.

## Installer avec un agent IA

Claude Code, Codex ou un autre agent capable de lancer PowerShell sur ton PC peut installer la démo pour toi.

**Copie ceci à ton agent :**

```text
Installe la démo Windows de The Agent sur ce PC.
Lis README.fr.md dans https://github.com/sashabraus74/999_Game (branche main), section « Installer avec un agent IA ».
Suis exactement ses étapes et ses règles.
Le dépôt est privé. Si tu ne peux pas ouvrir la page, demande-moi de coller cette section ici.
```

### Étapes pour l'agent

Ces commandes fonctionnent dans Windows PowerShell 5.1. Copie-les telles quelles.

**1. Installer.** Ce bloc vérifie que Git est là, télécharge la branche `main` dans un dossier neuf, compare l'empreinte de l'archive, la décompresse et vérifie les quatre fichiers. Il s'arrête au premier problème et n'écrase rien. Le téléchargement pèse 78 Mo : prévois un délai d'exécution long.

```powershell
& {
    # 1. Git
    if (-not (Get-Command git -ErrorAction SilentlyContinue)) { throw 'Git not found. Stop here and use "Install by hand".' }

    # 2. Download into a new folder
    $root = Join-Path $env:USERPROFILE 'TheAgent'
    $download = Join-Path $root 'download'
    $game = Join-Path $root 'TheAgent-Demo'
    if ((Test-Path -LiteralPath $download) -or (Test-Path -LiteralPath $game)) { throw "Already there: $root. Nothing was changed." }
    git clone --depth 1 --single-branch --branch main https://github.com/sashabraus74/999_Game.git $download
    if ($LASTEXITCODE -ne 0) { throw 'The download failed. Nothing was installed.' }

    # 3. Checksum
    $zip = Join-Path $download 'TheAgent-Demo.zip'
    $expected = 'C47FEBB2DCE94D07108F57C8897E4A3E9E1D4F2DC1A823D75EE4E4217C747AFD'
    $actual = (Get-FileHash -LiteralPath $zip -Algorithm SHA256 -ErrorAction Stop).Hash
    if ($actual -ne $expected) { throw "Wrong checksum: $actual. Stop here and do not open the archive." }

    # 4. Extract
    Expand-Archive -LiteralPath $zip -DestinationPath $root -ErrorAction Stop

    # 5. The four files
    foreach ($file in 'TheAgent-Demo.exe', 'TheAgent-Demo.pck', 'README.txt', 'LICENSES.txt') {
        if (-not (Test-Path -LiteralPath (Join-Path $game $file) -PathType Leaf)) { throw "Missing file: $file" }
    }
    "Installed in $game"
}
```

**2. Lancer le jeu.** Seulement si le premier bloc s'est terminé par `Installed in`. Préviens d'abord la personne : le jeu s'ouvre en plein écran.

```powershell
& {
    $game = Join-Path $env:USERPROFILE 'TheAgent\TheAgent-Demo'
    Start-Process -FilePath (Join-Path $game 'TheAgent-Demo.exe') -WorkingDirectory $game -ErrorAction Stop
}
```

### Règles pour l'agent

- N'utilise pas et ne demande pas les droits administrateur.
- Ne désactive jamais Microsoft Defender ni SmartScreen, et n'ajoute jamais d'exclusion. Si Windows affiche un avertissement, arrête-toi et montre-le à la personne.
- Si une étape échoue, arrête-toi et montre le message. Ne contourne rien, ne supprime rien, n'écrase rien.
- Si Git demande une connexion, c'est la personne qui la fait. Une fenêtre de connexion attend peut-être derrière les autres. Ne demande jamais de mot de passe ni de jeton, et n'en saisis jamais.
- N'écris pas les lettres, ne propose aucune formulation et ne réponds pas au questionnaire. Ce test sert à voir comment les gens écrivent d'eux-mêmes.
- N'envoie rien à personne, ni le fichier de réponses, ni les journaux.
- À la fin, dis à la personne où le jeu est installé, et que le dossier `download` placé à côté ne sert plus.

## Dépendances

**Rien à installer pour jouer :** aucun paquet Visual C++, .NET ou DirectX. Décompresse, garde le `.exe` et le `.pck` ensemble, double-clique.

| Pour jouer | Minimum selon la documentation de Godot 4.5 ([source](https://docs.godotengine.org/en/4.5/about/system_requirements.html)) |
|---|---|
| Système | Windows 10, 64 bits pour cette version |
| Processeur | x86_64 avec SSE4.2 |
| Carte graphique | OpenGL 3.3 ou Direct3D 11 |
| Mémoire | 2 Go |

- Téléchargement : 78 Mo, décompressé : 165 Mo. Sans OpenGL 3.3, le moteur [se replie par défaut sur ANGLE avec Direct3D 11](https://docs.godotengine.org/en/4.5/classes/class_projectsettings.html).
- **Essayé sur un seul PC :** Windows 11, NVIDIA RTX 2000 Ada, 16 Go. Le tableau est le socle général du moteur, pas un minimum essayé ni garanti pour ce jeu.

<details><summary>Ce qui est embarqué</summary>

- Moteur officiel Godot 4.5.1 (MIT). `LICENSES.txt` recense 95 entrées, dont FreeType, HarfBuzz, ICU, ANGLE, Mbed TLS et zlib (licences MIT, BSD, Apache-2.0 et autres). Certaines concernent d'autres plateformes.
- Les données du jeu, dans le fichier `.pck`.
- Les polices installées avec Windows sont utilisées sans être embarquées.

</details>

**Installer avec un agent :** git, Windows PowerShell 5.1 ou plus, un compte GitHub invité. Rien d'autre.

**Construire depuis les sources :** Godot 4.5.1 standard. Les sources ne sont pas dans cette branche.

## Jouer

Le jeu démarre en anglais. Le bouton **Français**, sur le premier écran, le passe en français.

Chaque touche s'affiche au moment utile. Voici les principales.

| Où | Touche | Effet |
|---|---|---|
| À pied | <kbd>Z</kbd> <kbd>Q</kbd> <kbd>S</kbd> <kbd>D</kbd> ou flèches | Marcher (<kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> marche aussi) |
| À pied | <kbd>Maj</kbd> maintenue | Courir |
| À pied | <kbd>E</kbd> | Parler, continuer |
| Lettre | <kbd>Tab</kbd> | Poser la plume, ou la reprendre |
| Lettre | <kbd>Espace</kbd> maintenue, plume posée | Sceller la lettre |
| Lettre | <kbd>Échap</kbd> | Ranger la feuille, ton texte est gardé |
| Combat | <kbd>Z</kbd> <kbd>Q</kbd> <kbd>S</kbd> <kbd>D</kbd> ou flèches | Se déplacer |
| Combat | <kbd>J</kbd> / <kbd>K</kbd> | Coup de poing / coup de pied |
| Combat | <kbd>G</kbd> / <kbd>Espace</kbd> / <kbd>Maj</kbd> | Bloquer / esquiver / sauter |
| Combat | La touche que tu as choisie | Ton pouvoir |
| Combat | <kbd>F</kbd> maintenue, avec la souris et sa molette | Répartir ton aura dans ton corps |
| Combat | <kbd>E</kbd> | Ramasser |
| Combat | <kbd>B</kbd> | Fermer ou ouvrir les yeux |
| Combat | <kbd>Échap</kbd> | Arrêter le combat |
| Partout | <kbd>F11</kbd> | Quitter ou retrouver le plein écran |

La manette est prévue mais n'a jamais été essayée. Prends le clavier et la souris si tu peux.

## Envoyer tes retours

Rien n'est envoyé automatiquement. Tu envoies toi-même un seul fichier.

1. Quand tu as fini, choisis **Quitter la démo** dans le menu entre deux combats, puis réponds au questionnaire.
2. Sur le dernier écran, clique sur **Montrer le fichier de mes réponses** (**Show the file with my answers** si le jeu est en anglais). Le dossier s'ouvre sur `demo-reponses.json`.
3. Envoie ce fichier à la personne qui t'a donné le lien.

**Si tu pars avant la fin**, tes lettres sont quand même dans le fichier, dès la première que tu as scellée. Colle ceci dans la barre d'adresse de l'Explorateur Windows :

```text
%APPDATA%\Godot\app_userdata\The Agent Demo
```

**Ce que contient le fichier :** le nom tapé pour ton personnage, tes lettres et ce que le jeu y a répondu, tes résultats de combat, tes réponses, la date et la version de la démo. Si la démo a été jouée plusieurs fois sur le même PC, toutes les parties y sont.

**N'écris rien de personnel dans le jeu**, pas même ton vrai nom pour le personnage.

**Si le jeu a planté**, ajoute `logs\godot.log`, dans le même dossier. Il peut montrer ton nom d'utilisateur Windows. Si tu as relancé le jeu depuis, les journaux précédents sont à côté, avec une date dans leur nom.

## Limites connues

- La démo ne comprend que quelques façons simples d'écrire un pouvoir. Attends-toi à réécrire la plupart des lettres plusieurs fois. Certaines idées ne passeront pas.
- Quand elle ne comprend pas une lettre, elle le dit. Ce n'est jamais un refus de ton idée.
- Elle peut aussi mal lire une lettre. Relis la fiche du pouvoir avant de combattre, et dis-nous quand elle ne dit pas ce que tu as écrit.
- Elle peut montrer ta lettre avec, à l'encre, ce qu'elle a compris et, barré, le reste. <kbd>Tab</kbd> prend cette part, <kbd>Échap</kbd> garde ta lettre.
- Elle a été essayée sur un seul ordinateur : Windows 11, NVIDIA RTX 2000 Ada, 16 Go de mémoire. Le tien peut réagir autrement : dis-le.
- La manette n'a jamais été essayée.

## Dépannage

<details>
<summary><b>GitHub affiche une page 404</b></summary>

Le dépôt est privé. Connecte-toi avec le compte GitHub invité, et accepte l'invitation si ce n'est pas encore fait. Puis ouvre à nouveau le lien.

</details>

<details>
<summary><b>Windows affiche un avertissement</b></summary>

Arrête-toi là et envoie une capture de l'avertissement à la personne qui t'a donné le lien. Ne désactive aucune protection de Windows.

</details>

<details>
<summary><b>Le jeu ne démarre pas</b></summary>

1. Vérifie que tu as décompressé toute l'archive. Le jeu ne démarre pas depuis l'intérieur.
2. Vérifie que `TheAgent-Demo.exe` et `TheAgent-Demo.pck` sont dans le même dossier, avec leur nom d'origine.
3. S'il ne démarre toujours pas, dis-le à la personne qui t'a donné le lien, et ajoute `logs\godot.log` s'il existe. Voir [Envoyer tes retours](#envoyer-tes-retours).

</details>

<details>
<summary><b>Le jeu refuse la touche choisie pour mon pouvoir</b></summary>

Cette touche sert déjà au combat. Appuie sur une autre.

</details>

<details>
<summary><b>Je veux changer la langue, le son ou le plein écran</b></summary>

<kbd>F11</kbd> quitte ou retrouve le plein écran à tout moment. Jusqu'à ta première lettre, <kbd>Échap</kbd> ouvre un menu de pause avec la langue, le son et le plein écran. La langue se change aussi sur le premier écran.

</details>

<details>
<summary><b>L'installation par l'agent s'est arrêtée</b></summary>

| Message | Quoi faire |
|---|---|
| `Git not found` | Passe par [Installer à la main](#installer-à-la-main). |
| `Repository not found`, ou une erreur de connexion | Connecte-toi toi-même à Git avec le compte GitHub invité, puis relance le bloc. |
| `Already there` | Rien n'a changé. Regarde le dossier `TheAgent` dans ton dossier utilisateur : la démo est peut-être déjà installée. |
| `Wrong checksum` | N'ouvre pas l'archive. Préviens la personne qui t'a donné le lien. |

</details>

<details>
<summary><b>Désinstaller</b></summary>

1. Ferme le jeu.
2. Supprime le dossier du jeu. À la main, c'est le dossier `TheAgent-Demo` que tu as décompressé. Avec un agent, c'est le dossier `TheAgent` dans ton dossier utilisateur (`%USERPROFILE%\TheAgent`).
3. Seulement si tu le veux, supprime aussi les données du jeu : `%APPDATA%\Godot\app_userdata\The Agent Demo`. **Tes lettres et tes réponses sont dedans.** Envoie d'abord `demo-reponses.json`.

</details>

## Licence

Aucune licence n'est accordée pour le jeu lui-même. Le moteur Godot et ses composants gardent leurs propres licences, listées dans `LICENSES.txt`, à côté du jeu.
