# Animation direction for technical explainers

Use this brief when adapting an existing video generator. Keep its scene format, timeline, and export pipeline. The change is in how the diagrams behave. The viewer should be able to follow a particular request, object, or value through the system and see precisely when its state changes. The example at the end can be built from this file alone.

## What to put on screen

- **Follow one concrete example.** For a payment retry, keep the same phone, $24 amount, and receipt ID visible across scenes. Animate the request reaching the service, the charge posting, and the reply failing on its way back. When you introduce a fix, replay the same layout so the changed route is easy to spot.
- **Give each action a visible consequence.** A moving dot arriving at a service triggers a ledger entry. A second receipt changes $24 to $48 and tips a balance. On a safe retry, the dot travels directly to the saved receipt and the total holds at $24. Only highlight the element doing work at that moment.
- **Keep the diagram legible as it grows.** Leave earlier steps in place, dim completed branches, and reveal the next node when it becomes relevant. Use full width for loops, comparisons, and charts. When the input already includes a presenter, leave roughly the right third for the presenter and lay the diagram out in the remaining space.
- **Use a short headline and labels that name real things.** Prefer “Receipt lost”, “Check result”, or “$24 charged” over step numbers. Use the same icon, label, and color for the same object throughout the film.

Three public reference moments show the intended movement. The judge branches into two outcomes, lights travel around a feedback loop, and a balance reacts to a fine. [Branch at 4:56](https://www.youtube.com/watch?v=k3KoG8rgshE&t=296s) · [Loop at 5:44](https://www.youtube.com/watch?v=k3KoG8rgshE&t=344s) · [Balance at 15:57](https://www.youtube.com/watch?v=k3KoG8rgshE&t=957s)

## Visual and motion settings

These are working values for reproducing the look. Sizes below use a **1280 × 720 design grid** scaled uniformly to **1920 × 1080 at 30 fps**.

| Element | Direction |
|---|---|
| Background | Deep navy `#0A121E` at the edges, lifting to `#1B2C44` near the diagram. A faint dot grid or perspective floor adds depth. Keep it behind the labels. |
| Type | Barlow Semibold or Bold, 48–64 units for the headline and 24–32 for main labels. Use IBM Plex Mono Medium at 18–23 for code, IDs, amounts, or field names. Keep about 72 units of outer margin. |
| Cards | Dark fill `#142032`, fine outline `#3A4B64`, corner radius 14–18. Put the icon and the short label inside. Keep the strongest glow on the active signal. |
| Color | Use off-white `#EFF4FF` for text, blue `#8EB8FF` for the normal route, mint `#75E8BC` for success, coral `#FF8D8A` for failure, and gold `#FFD383` for a key or value being tracked. Pair status colors with a label or symbol. |
| Card or label entrance | Fade from 0 to 1 while rising 8–12 units over 0.25–0.45 seconds. Stagger items that explain sequential events. Let items that are being compared appear together. |
| Connection or feedback loop | Draw a 2–3 unit SVG stroke by animating its dash offset. Move a white-core dot with a wider colored halo along that same path over 0.7–1.5 seconds. Trigger the destination state when the dot arrives. For a loop, activate each node as the dot reaches it. |
| Failure or comparison | End the failed path at the break, fade its pulse, and place a coral × there. For a balance, rotate the beam about its pivot, move the pans in opposite directions, and let it overshoot once before settling. Keep the before/after numbers readable. |

Set timing from scene cues in the existing generator. Make every visual a function of the timeline so scrubbing to a given frame always reproduces it. A useful review is to scrub to just before a request arrives, just after it arrives, and after the return path breaks. The three frames should communicate three distinct states.

## Pull the resources

The diagrams, connectors, lighting, and balance can all be drawn with SVG. The reusable external assets are the fonts and line icons. The following Node script fetches them from pinned public commits and keeps their license notices. Save it as `pull-assets.mjs` in the working folder and run `node pull-assets.mjs`. It creates `assets/` next to the files you are building. [Google Fonts](https://github.com/google/fonts) · [Lucide](https://github.com/lucide-icons/lucide)

```javascript
import { mkdir, writeFile } from "node:fs/promises";

const fonts = "https://raw.githubusercontent.com/google/fonts/ea38d571f5afd617cab890d5e86377c75ced3e99/ofl";
const icons = "https://raw.githubusercontent.com/lucide-icons/lucide/8e3f283942b76e31d97515695d2cc250db1f2fa4";
const files = [
  ["Barlow-SemiBold.ttf", fonts + "/barlow/Barlow-SemiBold.ttf"],
  ["Barlow-Bold.ttf", fonts + "/barlow/Barlow-Bold.ttf"],
  ["IBMPlexMono-Medium.ttf", fonts + "/ibmplexmono/IBMPlexMono-Medium.ttf"],
  ["Barlow-OFL.txt", fonts + "/barlow/OFL.txt"],
  ["IBMPlexMono-OFL.txt", fonts + "/ibmplexmono/OFL.txt"],
  ["smartphone.svg", icons + "/icons/smartphone.svg"],
  ["server.svg", icons + "/icons/server.svg"],
  ["Lucide-LICENSE.txt", icons + "/LICENSE"]
];

await mkdir("assets", { recursive: true });
for (const [name, url] of files) {
  const response = await fetch(url);
  if (!response.ok) throw new Error(response.status + " fetching " + url);
  await writeFile("assets/" + name, new Uint8Array(await response.arrayBuffer()));
}
```

For other icons, use the same pinned Lucide base and change the filename under `/icons/`. Keep assets local during rendering. For existing presenter footage, HyperFrames also documents how to produce a transparent foreground that can be layered over the diagram. [Icon directory](https://github.com/lucide-icons/lucide/tree/8e3f283942b76e31d97515695d2cc250db1f2fa4/icons) · [Presenter cutout guide](https://github.com/heygen-com/hyperframes/blob/v0.10.10/docs/guides/remove-background.mdx)

## Renderable reference scene

This seven-second scene shows how to draw a route, move a signal, and change a state on arrival. Port those operations into your renderer or run the example with the Apache-2.0-licensed HyperFrames 0.10.10 CLI and native browser animations. Save the block as `index.html` in the same folder as `pull-assets.mjs`. [Renderer source and license](https://github.com/heygen-com/hyperframes/tree/v0.10.10) · [Animation runtime reference](https://github.com/heygen-com/hyperframes/blob/v0.10.10/skills/hyperframes/references/runtimes.md)

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<title>Where did the receipt go?</title>
<style>
@font-face { font-family: Barlow; src: url("assets/Barlow-SemiBold.ttf"); font-weight: 600; }
@font-face { font-family: Barlow; src: url("assets/Barlow-Bold.ttf"); font-weight: 700; }
@font-face { font-family: Plex; src: url("assets/IBMPlexMono-Medium.ttf"); }
* { box-sizing: border-box; }
body { margin: 0; color: #eff4ff; font: 600 26px Barlow, sans-serif; }
main { width: 1920px; height: 1080px; overflow: hidden; }
#stage { width: 1280px; height: 720px; position: relative; transform: scale(1.5);
  transform-origin: top left; background: radial-gradient(ellipse at 60% 48%, #1b2c44, #0a121e 90%); }
#stage::before { content: ""; position: absolute; inset: 0; opacity: .14;
  background: radial-gradient(#8eb8ff 1px, transparent 1px) 0 0 / 28px 28px; }
h1 { position: absolute; top: 76px; left: 76px; margin: 0; font-size: 64px; letter-spacing: -1.5px; }
h1 span { color: #8eb8ff; }
.card { position: absolute; top: 263px; width: 284px; height: 222px; padding: 27px;
  background: linear-gradient(125deg,#203149,#142032); border: 1.5px solid #455b79; border-radius: 17px; }
#client { left: 76px; } #service { right: 76px; }
.icon { display: block; width: 34px; height: 34px; background: #8eb8ff; mask: var(--icon) center / contain no-repeat; }
h2 { margin: 18px 0 0; font-size: 29px; letter-spacing: -.4px; white-space: nowrap; }
.status { position: absolute; left: 27px; top: 150px; font: 19px Plex, monospace; color: #adbad0; }
#posted { color: #75e8bc; } #timeout { color: #ff8d8a; }
svg { position: absolute; inset: 0; width: 1280px; height: 720px; pointer-events: none; }
svg text { font: 19px Plex, monospace; text-anchor: middle; }
</style>
</head>
<body>
<main data-composition-id="receipt" data-start="0" data-duration="7"
      data-width="1920" data-height="1080" data-fps="30" data-no-timeline>
  <section id="stage" class="clip" data-start="0" data-duration="7" data-track-index="1">
    <h1>Where did the <span>receipt</span> go?</h1>
    <div class="card" id="client">
      <i class="icon" style="--icon:url('assets/smartphone.svg')"></i><h2>Phone</h2>
      <span class="status" id="waiting">Waiting for reply</span><span class="status" id="timeout">Timed out</span>
    </div>
    <div class="card" id="service">
      <i class="icon" style="--icon:url('assets/server.svg')"></i><h2>Payment service</h2>
      <span class="status" id="ready">Ready</span><span class="status" id="posted">$24 charged</span>
    </div>
    <svg viewBox="0 0 1280 720" aria-hidden="true">
      <defs><filter id="halo" x="-150%" y="-150%" width="400%" height="400%"><feGaussianBlur stdDeviation="3"/></filter></defs>
      <text id="requestLabel" x="640" y="316" fill="#8eb8ff">Payment request</text>
      <text id="replyLabel" x="790" y="403" fill="#75e8bc">Receipt</text>
      <g fill="none" stroke-width="3" stroke-linecap="round">
        <path id="out" d="M360 342 H920" stroke="#8eb8ff"/>
        <path id="back" d="M920 428 H640" stroke="#75e8bc"/>
      </g>
      <g id="sent"><circle r="10" fill="#8eb8ff" filter="url(#halo)"/><circle r="4" fill="white"/></g>
      <g id="returned"><circle r="10" fill="#75e8bc" filter="url(#halo)"/><circle r="4" fill="white"/></g>
      <g id="lost">
        <circle cx="640" cy="428" r="18" fill="#30212a" stroke="#ff8d8a"/>
        <path d="M634 422l12 12m0-12l-12 12" fill="none" stroke="#ff8d8a" stroke-width="2.5"/>
        <text x="640" y="492" fill="#ff8d8a">Connection lost</text>
      </g>
    </svg>
  </section>
</main>
<script>
const byId = id => document.getElementById(id);
function animate(id, frames, start, duration) {
  const animation = byId(id).animate(frames, {
    delay: start * 1000, duration: duration * 1000, fill: "both", easing: "ease-in-out"
  });
  animation.pause(); // HyperFrames supplies the current frame time.
}
function fade(id, from, to, start) {
  animate(id, [{ opacity: from }, { opacity: to }], start, 0.22);
}
function send(pathId, signalId, start, duration) {
  const path = byId(pathId);
  const length = path.getTotalLength();
  path.style.strokeDasharray = length + " " + (length + 2);
  animate(pathId, [{ strokeDashoffset: length + 1 }, { strokeDashoffset: 0 }], start, duration);
  const positions = Array.from({ length: 81 }, (_, index) => {
    const fraction = index / 80;
    const point = path.getPointAtLength(fraction * length);
    return {
      transform: "translate(" + point.x + "px," + point.y + "px)",
      opacity: Math.min(1, fraction * 16, (1 - fraction) * 16)
    };
  });
  animate(signalId, positions, start, duration);
}
fade("requestLabel", 0, 1, 0.5);
send("out", "sent", 0.8, 1.4);
fade("ready", 1, 0, 2.2);
fade("posted", 0, 1, 2.2);
fade("replyLabel", 0, 1, 2.8);
send("back", "returned", 3.0, 1.3);
fade("lost", 0, 1, 4.3);
fade("waiting", 1, 0, 4.9);
fade("timeout", 0, 1, 4.9);
</script>
</body>
</html>
```

From that folder, use Node.js 22.19 or newer, npm, and FFmpeg on the command path. The browser command locates or downloads Chrome. In Windows PowerShell, `npx.cmd` also works. [Node.js downloads](https://nodejs.org/en/download) · [FFmpeg downloads](https://ffmpeg.org/download.html) · [HyperFrames render options](https://github.com/heygen-com/hyperframes/blob/v0.10.10/docs/guides/rendering.mdx)

```sh
node pull-assets.mjs
npx --yes hyperframes@0.10.10 browser ensure
npx --yes hyperframes@0.10.10 render . --fps 30 --quality high -o receipt-demo.mp4
```

**Check the rendered MP4.** At 1.5 seconds the blue request is in flight. At 2.6 seconds the service shows “$24 charged” while the phone still waits. At 3.6 seconds the mint receipt is moving back. At 6 seconds its path ends at the red break, the phone shows “Timed out”, and the service still shows the charge. Those simultaneous states explain the failure in a single frame.
