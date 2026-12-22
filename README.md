[<img src="assets/naman.webp" width="100%" alt="Naman Waliya · Computer vision and 3D web development. A particle knot inspired by Aetheris.">](https://namanwaliya5-gif.github.io/Naman-Waliya-3D-Portfolio/)

I build 3D scenes you can control with your hands in a web browser. I’m studying for a B.Tech in AI and machine learning at Quantum University.

**[View my portfolio](https://namanwaliya5-gif.github.io/Naman-Waliya-3D-Portfolio/)** &nbsp; · &nbsp; [Get in touch](https://namanwaliya5-gif.github.io/Naman-Waliya-3D-Portfolio/#contact) &nbsp; · &nbsp; Open to AI/ML and software engineering internships

## Selected work

[01 &nbsp; Aetheris](#aetheris) &nbsp; · &nbsp; [02 &nbsp; Heliova](#heliova) &nbsp; · &nbsp; [03 &nbsp; Orbit](#orbit)

<a name="aetheris"></a>

[<img src="assets/aetheris.webp" width="100%" alt="Aetheris — a ringed Saturn made of violet particles. Open the project on GitHub.">](https://github.com/namanwaliya5-gif/gesture-particle-3d)

**[Run Aetheris locally](https://github.com/namanwaliya5-gif/gesture-particle-3d#getting-started)** &nbsp; · &nbsp; [Source code](https://github.com/namanwaliya5-gif/gesture-particle-3d)

I built **Aetheris** to see how much of a 3D scene I could control with one hand. Open your palm to spread the particles, close it to draw them in, or pinch to change the colors. There are 11 shapes to explore.

**Try it without a camera.** Press <kbd>3</kbd> for Saturn, then <kbd>7</kbd> for the knot in my profile banner. Hit <kbd>Space</kbd> to scatter the particles.

`TypeScript` `Three.js` `MediaPipe` `GLSL`

<details>
<summary><strong>How does Aetheris tell a quick pinch from a drag?</strong></summary>

I track how long the thumb and index finger stay together and how far they move. A quick pinch switches palettes. Holding the pinch and moving sideways adjusts the hue, so letting go won’t also trigger a palette change.

[Gesture detection](https://github.com/namanwaliya5-gif/gesture-particle-3d/blob/ee89c3780dd2d6880df60aa5899678f232125896/src/vision/gestureClassifier.ts#L212-L240) · [The torus knot in the banner](https://github.com/namanwaliya5-gif/gesture-particle-3d/blob/ee89c3780dd2d6880df60aa5899678f232125896/src/templates.ts#L672-L690)

</details>

---

<a name="heliova"></a>

[<img src="assets/heliova.jpg" width="100%" alt="Heliova — Earth at dusk above the Indian Ocean. Open the interactive space atlas.">](https://namanwaliya5-gif.github.io/heliova/)

**[Explore Heliova](https://namanwaliya5-gif.github.io/heliova/)** &nbsp; · &nbsp; [Source code](https://github.com/namanwaliya5-gif/heliova)

In **Heliova**, you can trace the city lights along India’s coastline, pull back to see all eight planets, then find the Sun in the Milky Way’s Orion Spur.

**Visit another galaxy.** Open **Ask**, choose **M31**, then select **Explore Andromeda**. Drag the galaxy until you see its disk edge-on.

`JavaScript` `WebGL 2` `GLSL` `Canvas`

<details>
<summary><strong>How do the planets move along their orbits?</strong></summary>

Each planet has its own orbital period and eccentricity. I use Kepler’s equation to work out where it should be on its ellipse at a given time. I compress the distances so all eight orbits fit on one screen.

[Orbit calculations](https://github.com/namanwaliya5-gif/heliova/blob/15c78b99ebb993e0f2985e28ee14a64bc1e2d182/atlas.js#L29-L42) · [Atlas search](https://github.com/namanwaliya5-gif/heliova/blob/15c78b99ebb993e0f2985e28ee14a64bc1e2d182/app.js#L334-L362)

</details>

---

<a name="orbit"></a>

[<img src="assets/orbit.webp" width="100%" alt="Orbit — a white robot with a glowing blue visor. Open my interactive portfolio.">](https://namanwaliya5-gif.github.io/Naman-Waliya-3D-Portfolio/)

**[Meet Orbit](https://namanwaliya5-gif.github.io/Naman-Waliya-3D-Portfolio/)** &nbsp; · &nbsp; [Source code](https://github.com/namanwaliya5-gif/Naman-Waliya-3D-Portfolio)

**Orbit** is the little robot that greets you on my portfolio. I wanted visitors to be able to turn it around on a phone or a laptop, even when the browser can’t run WebGL 2.

**Take it for a spin.** Swipe across Orbit, or focus the robot and use <kbd>←</kbd> and <kbd>→</kbd> to turn it. Press <kbd>Home</kbd> to reset the view.

`JavaScript` `WebGL 2` `HTML` `CSS`

<details>
<summary><strong>How does Orbit turn without WebGL 2?</strong></summary>

I packed 64 pre-rendered views into an 8 × 8 image grid. On the first turn, the browser loads the grid. Each swipe changes the angle, and the page displays the nearest view.

[Rendering fallback](https://github.com/namanwaliya5-gif/Naman-Waliya-3D-Portfolio/blob/2a44a9891fed7aedd25fb5bee188c06c810656ab/script.js#L765-L792) · [Keyboard controls](https://github.com/namanwaliya5-gif/Naman-Waliya-3D-Portfolio/blob/2a44a9891fed7aedd25fb5bee188c06c810656ab/script.js#L878-L884)

</details>

---

<p align="center">
  <a href="https://raw.githubusercontent.com/namanwaliya5-gif/namanwaliya5-gif/main/assets/snake.svg"><img src="assets/snake.svg" alt="A purple snake moves across a grid, collecting green squares in a loop." width="100%"></a>
</p>

[Portfolio](https://namanwaliya5-gif.github.io/Naman-Waliya-3D-Portfolio/) &nbsp; · &nbsp; [Contact](https://namanwaliya5-gif.github.io/Naman-Waliya-3D-Portfolio/#contact) &nbsp; · &nbsp; [Back to projects ↑](#selected-work)
