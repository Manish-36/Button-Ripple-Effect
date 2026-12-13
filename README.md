# Button Ripple Effect

A clean, interactive button hover animation built with vanilla HTML, CSS, and JavaScript that expands a circular ripple from the cursor's position inside the button.

## Preview

<img width="1917" height="857" alt="Screenshot 2026-12-13 122836" src="https://github.com/user-attachments/assets/a6b68ec0-1ee3-46b8-a002-3e83bdd3b8ca" />

## Features

* **Cursor-Tracked Ripple Origin:** Captures mouse coordinates relative to the button (`pageX - offsetLeft` and `pageY - offsetTop`) and passes them into CSS custom properties (`--xPos` and `--yPos`).
* **Expanding Pseudo-Element Animation:** Uses a `::before` pseudo-element styled as a circle (`border-radius: 50%`) that smoothly expands from `0` to `300px x 300px` (`transition: width 0.5s, height 0.5s`) on hover.
* **Clipped & Layered Button UI:** Combines `overflow: hidden` on the button with `position: relative` and `z-index: 1` on the label `<span>` so the `orangered` ripple stays cleanly inside the pink button and behind the text.
* **Centered Full-Viewport Layout:** Styled with Flexbox centering over an `aliceblue` background with `sans-serif` typography and a subtle box shadow.

---

## Project Structure

```text
├── index.html      # Anchor button markup with inner span for text layering
├── style.css       # Button styling, ::before ripple circle, hover expansion, and Flexbox layout
├── index.js        # Mouseover coordinate calculation and CSS custom property updates
└── preview.png     # Application screenshot for the README
