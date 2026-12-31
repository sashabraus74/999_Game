<p align="center"><a href="https://discord.gg/EPzZdRGkK4"><img src="https://img.shields.io/badge/Join_our_Discord-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="Join our Discord"></a></p>

<h1 align="center">The Agent</h1>

<p align="center">Write a letter that describes your power. Then fight with it.</p>

<p align="center"><b>English</b> | <a href="README.fr.md">Français</a></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows-64--bit-0078D4" alt="Windows 64-bit">
  <img src="https://img.shields.io/badge/Godot-4.5.1-478CBF?logo=godotengine&amp;logoColor=white" alt="Godot 4.5.1">
  <img src="https://img.shields.io/badge/English%20%7C%20Fran%C3%A7ais-555555" alt="English and French">
  <img src="https://img.shields.io/badge/test_build-D97706" alt="Test build">
</p>

<p align="center"><img src="images/hero.jpg" width="100%" alt="A character with long braids walks along a wooden pier towards a man facing a turquoise sea"></p>

<p align="center">
  <a href="https://github.com/sashabraus74/999_Game/raw/main/TheAgent-Demo.zip"><b>Download the demo (78 MB)</b></a><br>
  <a href="#install-by-hand">Install by hand</a> ·
  <a href="#install-with-an-ai-agent">Install with an AI agent</a> ·
  <a href="#dependencies">Dependencies</a> ·
  <a href="#play">Play</a> ·
  <a href="#send-your-feedback">Send your feedback</a> ·
  <a href="#known-limits">Known limits</a>
</p>

## What you do in the demo

1. You meet Master Naruse, who teaches you what aura is and how the letter ritual works. Skip his lines at your own pace.
2. You write a letter that describes the power you want, in English or in French, in your own words.
3. You fight with the power you get.
4. You change your letter, or write a new one, and fight again as often as you like.
5. You answer a short questionnaire.

Allow about 40 minutes. Play with the sound on. You can stop whenever you like: your letters are kept from the first one.

You are among the very first people to play it. When the game gets stuck, the problem is the game, not you.

## Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <img src="images/1.jpg" width="100%" alt="Character selection screen, with a character in a red jacket"><br>
      <sub>Choose your character</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/2.jpg" width="100%" alt="The character on a forest path, seen from behind"><br>
      <sub>Follow the path</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/3.jpg" width="100%" alt="The character follows a man in dark clothes across a rooftop"><br>
      <sub>Cross the rooftop</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/4.jpg" width="100%" alt="The character in an arena, with a blank glowing sheet between their hands"><br>
      <sub>Gather your aura</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="images/5.jpg" width="100%" alt="A blank parchment sheet and a quill, ready for the letter"><br>
      <sub>Write your letter</sub>
    </td>
    <td width="50%" align="center">
      <img src="images/6.jpg" width="100%" alt="A fight in the arena, with a diagram of the body and the keys to dodge, block or counter"><br>
      <sub>Fight</sub>
    </td>
  </tr>
</table>

## Install by hand

This repository is private. Sign in to GitHub with the account that was invited, otherwise GitHub shows a 404 page.

1. Download [TheAgent-Demo.zip](https://github.com/sashabraus74/999_Game/raw/main/TheAgent-Demo.zip) (78 MB). You can also open [the file on the `main` branch](https://github.com/sashabraus74/999_Game/blob/main/TheAgent-Demo.zip) and click **Download raw file**.
2. Extract the whole archive into a folder (165 MB once extracted). The game does not start from inside the archive.
3. Double-click `TheAgent-Demo\TheAgent-Demo.exe`.

Keep `TheAgent-Demo.exe` and `TheAgent-Demo.pck` side by side in the same folder.

If Windows shows a warning, stop and tell the person who invited you before going further.

## Install with an AI agent

Claude Code, Codex or another agent that can run PowerShell on your PC can install the demo for you.

**Copy this to your agent:**

```text
Install the Windows demo of The Agent on this PC.
Read README.md in https://github.com/sashabraus74/999_Game (branch main), section "Install with an AI agent".
Follow its steps and its rules exactly.
The repository is private. If you cannot open the page, ask me to paste that section here.
```

### Steps for the agent

These commands work in Windows PowerShell 5.1. Copy them as they are.

**1. Install.** This block checks that Git is there, downloads the `main` branch into a new folder, compares the checksum of the archive, extracts it and checks the four files. It stops at the first problem and overwrites nothing. The download is 78 MB, so allow a long timeout.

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

**2. Start the game.** Run this only if the first block ended with `Installed in`. Tell the person first: the game opens in full screen.

```powershell
& {
    $game = Join-Path $env:USERPROFILE 'TheAgent\TheAgent-Demo'
    Start-Process -FilePath (Join-Path $game 'TheAgent-Demo.exe') -WorkingDirectory $game -ErrorAction Stop
}
```

### Rules for the agent

- Do not use or ask for administrator rights.
- Never turn off Microsoft Defender or SmartScreen, and never add an exclusion. If Windows shows a warning, stop and show it to the person.
- If a step fails, stop and show the message. Do not work around it, and do not delete or overwrite anything.
- If Git asks for a sign-in, the person does it. A sign-in window may be waiting behind the others. Never ask for a password or a token, and never type one.
- Do not write the letters, do not suggest any wording, and do not answer the questionnaire. This test is about how people write on their own.
- Send nothing to anyone, including the answers file and the logs.
- At the end, tell the person where the game is installed, and that the `download` folder next to it is no longer needed.

## Dependencies

**Nothing to install to play:** no Visual C++, .NET or DirectX package. Unzip, keep the `.exe` and `.pck` together, double-click.

| To play | Godot 4.5 documentation, minimum ([source](https://docs.godotengine.org/en/4.5/about/system_requirements.html)) |
|---|---|
| System | Windows 10, 64-bit for this build |
| Processor | x86_64 with SSE4.2 |
| Graphics | OpenGL 3.3 or Direct3D 11 |
| Memory | 2 GB |

- Download: 78 MB, unzipped: 165 MB. If OpenGL 3.3 is missing, the engine [falls back to ANGLE on Direct3D 11](https://docs.godotengine.org/en/4.5/classes/class_projectsettings.html) by default.
- **Tried on one PC only:** Windows 11, NVIDIA RTX 2000 Ada, 16 GB. The table is the engine's general baseline, not a tested or guaranteed minimum for this game.

<details><summary>What is inside</summary>

- Official Godot 4.5.1 engine (MIT). `LICENSES.txt` lists 95 entries, including FreeType, HarfBuzz, ICU, ANGLE, Mbed TLS and zlib (MIT, BSD, Apache-2.0 and other licences). Some apply to other platforms.
- Game data in the `.pck` file.
- Uses fonts installed with Windows; they are not bundled.

</details>

**Install with an agent:** git, Windows PowerShell 5.1 or later, an invited GitHub account. Nothing else.

**Build from source:** Godot 4.5.1 standard. The sources are not in this branch.

## Play

The game starts in English. The **Français** button on the first screen switches it to French.

Every key is shown on screen when you need it. These are the main ones.

| Where | Key | What it does |
|---|---|---|
| On foot | <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> or arrow keys | Walk (<kbd>Z</kbd> <kbd>Q</kbd> <kbd>S</kbd> <kbd>D</kbd> works too) |
| On foot | <kbd>Shift</kbd>, held | Run |
| On foot | <kbd>E</kbd> | Talk, continue |
| Letter | <kbd>Tab</kbd> | Put the quill down, or pick it up again |
| Letter | <kbd>Space</kbd>, held, quill down | Seal the letter |
| Letter | <kbd>Esc</kbd> | Put the sheet away, your text is kept |
| Fight | <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd> or arrow keys | Move |
| Fight | <kbd>J</kbd> / <kbd>K</kbd> | Punch / kick |
| Fight | <kbd>G</kbd> / <kbd>Space</kbd> / <kbd>Shift</kbd> | Block / dodge / jump |
| Fight | The key you chose | Your power |
| Fight | <kbd>F</kbd>, held, with the mouse and its wheel | Spread your aura over your body |
| Fight | <kbd>E</kbd> | Pick up |
| Fight | <kbd>B</kbd> | Close or open your eyes |
| Fight | <kbd>Esc</kbd> | Stop the fight |
| Anywhere | <kbd>F11</kbd> | Leave or return to full screen |

A gamepad is supported but has never been tried. Use the keyboard and mouse if you can.

## Send your feedback

Nothing is sent automatically. You send one file yourself.

1. When you are done, choose **Quit the demo** in the menu between fights, then answer the questionnaire.
2. On the last screen, click **Show the file with my answers**. The folder opens on `demo-reponses.json`.
3. Send that file to the person who invited you.

**If you left before the end**, your letters are still in the file, from the first one you sealed. Paste this into the Windows Explorer address bar:

```text
%APPDATA%\Godot\app_userdata\The Agent Demo
```

**What the file holds:** the name you typed for your character, your letters and what the game replied to them, your fight results, your answers, the date and the version of the demo. If the demo was played several times on the same PC, every playthrough is in it.

**Please do not write anything personal in the game**, not even your real name for the character.

**If the game crashed**, add `logs\godot.log`, from the same folder. It can show your Windows user name. If you have started the game again since, the older logs are next to it, with a date in their name.

## Known limits

- The demo understands only a few simple ways of writing a power. Expect to rewrite most letters several times. Some ideas will not get through.
- When it does not understand a letter, it says so. That is never a refusal of your idea.
- It can also read a letter wrongly. Read the power sheet before you fight, and tell us when it does not say what you wrote.
- It may show your letter with what it understood in ink and the rest struck out. <kbd>Tab</kbd> takes that part, <kbd>Esc</kbd> keeps your letter.
- It has been tested on one computer only: Windows 11, NVIDIA RTX 2000 Ada, 16 GB of memory. Yours may behave differently: please say so.
- The gamepad has never been tried.

## Troubleshooting

<details>
<summary><b>GitHub shows a 404 page</b></summary>

The repository is private. Sign in with the GitHub account that was invited, and accept the invitation if you have not done it yet. Then open the link again.

</details>

<details>
<summary><b>Windows shows a warning</b></summary>

Stop there and send a screenshot of the warning to the person who invited you. Do not turn off any Windows protection.

</details>

<details>
<summary><b>The game does not start</b></summary>

1. Check that you extracted the whole archive. The game does not start from inside it.
2. Check that `TheAgent-Demo.exe` and `TheAgent-Demo.pck` are in the same folder, with their original names.
3. If it still does not start, tell the person who invited you, and add `logs\godot.log` if it exists. See [Send your feedback](#send-your-feedback).

</details>

<details>
<summary><b>The game refuses the key I chose for my power</b></summary>

That key is already used in combat. Press another one.

</details>

<details>
<summary><b>I want to change the language, the sound or full screen</b></summary>

<kbd>F11</kbd> leaves or returns to full screen at any time. Until your first letter, <kbd>Esc</kbd> opens a pause menu with the language, the sound and full screen. The language can also be changed on the first screen.

</details>

<details>
<summary><b>The agent's installation stopped</b></summary>

| Message | What to do |
|---|---|
| `Git not found` | Use [Install by hand](#install-by-hand). |
| `Repository not found`, or a sign-in error | Sign in to Git yourself with the GitHub account that was invited, then run the block again. |
| `Already there` | Nothing was changed. Look at the `TheAgent` folder in your user folder: the demo may already be installed. |
| `Wrong checksum` | Do not open the archive. Tell the person who invited you. |

</details>

<details>
<summary><b>Uninstall</b></summary>

1. Close the game.
2. Delete the game folder. By hand, it is the `TheAgent-Demo` folder you extracted. With an agent, it is the `TheAgent` folder in your user folder (`%USERPROFILE%\TheAgent`).
3. Only if you want to, delete the game data too: `%APPDATA%\Godot\app_userdata\The Agent Demo`. **Your letters and your answers are in there.** Send `demo-reponses.json` first.

</details>

## Licence

No licence is granted for the game itself. The Godot engine and its components keep their own licences, listed in `LICENSES.txt`, next to the game.
