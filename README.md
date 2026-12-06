<p align="center">
  <img src="docs/img/reveal.jpg" alt="Tora Tora: on the deck over the river at sunset, your warrior steps out and wins over her tiger" width="100%">
</p>

<h1 align="center">Tora Tora · 虎拳</h1>

<p align="center">
  <b>The geisha party game behind the golden screen</b> · a 3D game in your browser<br>
  Dance behind the byōbu. On the last beat, step out as the warrior, the tiger or the grandmother.
</p>

<p align="center">
  <a href="https://tora.4xs.dev"><img src="https://img.shields.io/badge/遊_Play_now-tora.4xs.dev-a8781a?style=for-the-badge&labelColor=2a1d17" alt="Play now"></a>
  <a href="https://kotyzap.github.io/GAME-Tora-Tora/"><img src="https://img.shields.io/badge/Website-GitHub_Pages-2a1d17?style=for-the-badge" alt="Website"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/price-free-2ea44f" alt="Free">
  <img src="https://img.shields.io/badge/install-none-2ea44f" alt="No install">
  <img src="https://img.shields.io/badge/platform-phone_·_tablet_·_desktop-blue" alt="Phone, tablet, desktop">
  <img src="https://img.shields.io/badge/three.js-3D-000000?logo=threedotjs&logoColor=white" alt="three.js">
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers">
</p>

---

## The party game

In the tea houses of Kyoto, geiko and maiko play **tora tora** with their guests: rock, paper, scissors, danced.
Each player hides behind a gold folding screen while the shamisen plays, and on the last beat both step out as one of
three figures. The warrior is Watōnai, hero of the kabuki play *Kokusen'ya Kassen*, who hunts a tiger with his spear.
The grandmother is his mother.

| | beats | | her tell behind the screen |
|---|---|---|---|
| **武 Warrior** | → | 虎 Tiger | a spear tip over the top |
| **虎 Tiger** | → | 婆 Grandma | a tail at the edge |
| **婆 Grandma** | → | 武 Warrior (he is her son) | the tap of a cane |

<table>
  <tr>
    <td width="33%"><img src="docs/img/play.jpg" alt="A tiger tail peeks out at the edge of the screen"><br><b>The tell</b><br>a tiger tail at the edge of the screen</td>
    <td width="33%"><img src="docs/img/win-grandma.jpg" alt="Your grandmother wins over her warrior"><br><b>Win</b><br>your grandma beats her warrior · +3</td>
    <td width="33%"><img src="docs/img/lose-grandma.jpg" alt="Her tiger wins over your grandmother"><br><b>Lose</b><br>her tiger beats your grandma · −1</td>
  </tr>
</table>

## Skill, not luck

The song is eight beats. Watch her side of the screen and pick the figure that beats her tell.
Pick too early and she may read you and switch. Pick after the eighth beat and you are too late.
Pick on the last, **gold** beat for a bonus point. The same figure on both sides means the round is played again.

| | Phone & tablet | Keyboard |
|---|---|---|
| 虎 Tiger | tap, or swipe down | `1` or `↓` |
| 武 Warrior | tap, or swipe up | `2` or `↑` |
| 婆 Grandma | tap, or hold | `3` or `→` |

## Four geisha

Best of five against each. Lose a match and the run is over.

| | | Tempo | |
|---|---|---|---|
| **壱** | Kikuha, the maiko | 92 bpm | a long, early tell |
| **弐** | Mameyū, the geiko | 108 bpm | a short, late tell |
| **参** | the okāsan | 124 bpm | bluffs with a fake tell |
| **肆** | Kotoha, the fastest in Gion | 140 bpm | bluffs twice, reads early picks |

Play in a **tea house**, on a **kawayuka** deck over the Kamo river, or on a **kabuki** stage, morning, day, sunset or night.

## Scoring

| | |
|---|---|
| Round won | **+3** |
| Picked on the gold beat | **+1** |
| Round lost, or too late | **−1** |
| Geisha beaten | **+10** |

Maximum 88. When the run ends, sign it with **three letters** for the world top 10. No account, no e-mail.

## How it's made

- One plain `index.html` with **three.js**. No 3D models: every figure is a paper cut-out drawn in canvas, with a
  white scissors margin and washi fibres, on a slightly curled sheet that casts a shadow. The spear, tail and cane
  swing on their own hinge.
- The song is synthesized so it stays exactly on the beat: shamisen in the miyako-bushi scale and a tsuzumi drum.
  Japanese lines with English subtitles.
- Light theme by default, with a Day / Night switch.
- Hosted on **Cloudflare**: static assets, a small **Worker** and a **D1** database for the world score.

## About this repository

This repo holds the public website for Tora Tora (the `docs/` folder, served on
[GitHub Pages](https://kotyzap.github.io/GAME-Tora-Tora/)). The game's source code is not published here.
Found a bug or have an idea? [Open an issue](../../issues).

More from the same tea house: [Konpira Fune Fune](https://github.com/kotyzap/GAME-Konpira) ·
[Tōsenkyō](https://github.com/kotyzap/GAME-Tosenkyo) · [Daruma Otoshi](https://github.com/kotyzap/GAME-Daruma-Otoshi)

## Support

If she made you smile (or swear), you can buy her a cup of tea:

<a href="https://ko-fi.com/pavelk"><img src="https://img.shields.io/badge/Ko--fi-Buy_her_a_tea-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white" alt="Support on Ko-fi"></a>

---

<p align="center">
  © 2026 Pavel Kotyza &lt;kotyza@gmail.com&gt; · <a href="https://4xs.dev">4xs.dev</a> · All rights reserved
</p>
