<table>
<tr>
<td width="68%" valign="top">

# hello ;)

CS student who likes trying things out, building random projects and figuring out how stuff works.

Usually coding something, debugging something, or starting another project before finishing the last one.

**Things I've used:**

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript) [![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/) [![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML) [![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)](https://www.mysql.com/) [![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)](https://git-scm.com/)

**A few things I've made:**

<table>
<tr>
<td width="50%"><a href="https://github.com/Flatron07/Tomato-Offline-delivery-system"><strong>🍅 Tomato</strong></a><br><sub>Food ordering desktop app</sub></td>
<td width="50%"><a href="https://github.com/Flatron07/CBSE-Result-Mass-Extractor"><strong>📄 CBSE Result Extractor</strong></a><br><sub>Browser automation</sub></td>
</tr>
<tr>
<td><a href="https://github.com/Flatron07/Local-YT-clipper"><strong>🎬 Local YT Clipper</strong></a><br><sub>Local video clipping tool</sub></td>
<td><a href="https://github.com/Flatron07/ethical-supply-chain-tycoon"><strong>🎮 Ethical Supply Chain Tycoon</strong></a><br><sub>Business simulation game</sub></td>
</tr>
<tr>
<td><a href="https://github.com/Flatron07/cs-learning-roadmap"><strong>🗺️ CS Learning Roadmap</strong></a><br><sub>Organising my CS learning</sub></td>
<td><a href="https://github.com/Flatron07/Zolo-runner"><strong>🏃 Zolo Runner</strong></a><br><sub>A small web experiment</sub></td>
</tr>
</table>

[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/bha5kar_negi/) [![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=flat-square&logo=reddit&logoColor=white)](https://www.reddit.com/user/flatron2161/) [![Replit](https://img.shields.io/badge/Replit-F26207?style=flat-square&logo=replit&logoColor=white)](https://replit.com/@negibhaskar609)

</td>
<td width="32%" align="center" valign="middle">

## pixel ART
<pre>
# 16x16 pixel art - one hex color (or None) per pixel
PIXELS = [
    [None, None, None, None, None, None, None, None, None, None, None, None, None, None, None, None],
    [None, None, None, None, None, None, None, None, None, None, None, None, None, None, None, None],
    [None, None, None, "#e43b44", "#e43b44", "#e43b44", None, None, None, None, "#e43b44", "#e43b44", "#e43b44", None, None, None],
    [None, None, "#e43b44", "#ffffff", "#ffffff", "#e43b44", "#e43b44", None, None, "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", None, None],
    [None, "#e43b44", "#e43b44", "#ffffff", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", None],
    [None, "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", None],
    [None, "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", None],
    [None, None, "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", None, None],
    [None, None, None, "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", "#e43b44", None, None, None],
    [None, None, None, None, "#a22633", "#a22633", "#a22633", "#a22633", "#a22633", "#a22633", "#a22633", "#a22633", None, None, None, None],
    [None, None, None, None, None, "#a22633", "#a22633", "#a22633", "#a22633", "#a22633", "#a22633", None, None, None, None, None],
    [None, None, None, None, None, None, "#a22633", "#a22633", "#a22633", "#a22633", None, None, None, None, None, None],
    [None, None, None, None, None, None, None, "#a22633", "#a22633", None, None, None, None, None, None, None],
    [None, None, None, None, None, None, None, None, None, None, None, None, None, None, None, None],
    [None, None, None, None, None, None, None, None, None, None, None, None, None, None, None, None],
    [None, None, None, None, None, None, None, None, None, None, None, None, None, None, None, None],
]

# Render to a PNG with Pillow:  pip install pillow
from PIL import Image

SCALE = 16
img = Image.new("RGBA", (16, 16))
for y, row in enumerate(PIXELS):
    for x, color in enumerate(row):
        if color:
            r, g, b = (int(color[i : i + 2], 16) for i in (1, 3, 5))
            img.putpixel((x, y), (r, g, b, 255))
img = img.resize((16 * SCALE, 16 * SCALE), Image.NEAREST)
img.save("pixel_art.png")
print("saved pixel_art.png")
</pre>

<sub>built from bytes · powered by curiosity</sub>

</td>
</tr>
</table>
