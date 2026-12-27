# Windweaver: Roofs of Amaravati

A browser-based 2D kite-dueling game built for **Round 2 – Festival-Based Game Development Challenge** (Unstop Igniters Club, SRM University-AP), celebrating **Makar Sankranti** in Andhra Pradesh.

## Live Demo
- **Deployed Game Link:** `https://YOUR_USERNAME.github.io/windweaver-amaravati/` *(replace with your live URL after enabling GitHub Pages or Vercel)*

## Project Overview & Objectives
**Windweaver: Roofs of Amaravati** captures the energy, warmth, and skill of Makar Sankranti rooftop kite flying. Instead of a standard endless runner, players manage **shifting wind gusts**, **live string tension**, and a **Manja Dash** mechanic to cleanly slice rival *patangs* across transitioning skies.

## Festival Theme & Concept
- **Festival:** Makar Sankranti (Andhra Pradesh, India)
- **Setting:** Silhouetted Amaravati rooftops lined with festive lights and distant temple domes.
- **Visual Progression:** As your score rises, the sky transitions seamlessly through four phases: **Morning Mist → Golden Hour → Sunset Amber → Twilight Indigo**.

## Game Features & Gameplay Mechanics
- **Responsive Kite Physics:** Smooth velocity interpolation, curved taut *manja* string anchored to the rooftop, and an animated flowing tail ribbon.
- **Manja Dash (Cut Mechanic):** Press **Space** or **Click/Tap** to surge forward with a glowing string and slice rival kites for combo multipliers.
- **Dynamic Wind Gusts:** Periodic directional wind shifts visibly represented by drifting wind streaks.
- **Risk-Reward Tension Meter:** Close passes near rival kites build string tension and boost combo potential.
- **Collectibles & Hazards:** Gather golden Sankranti tokens to recharge dash energy and avoid swooping crows.
- **Procedural Audio:** Built-in Web Audio API sound effects (dash whoosh, kite-cut chime, token pickup, hit alert, phase transition) with a mute toggle.
- **Persistence:** High scores are automatically saved locally using `localStorage`.

## Controls
| Action | Keyboard | Mouse / Touch |
| --- | --- | --- |
| Move Kite | `WASD` or `Arrow Keys` | Move / Drag Pointer |
| Wind Dash (Cut) | `Space` | Left Click / Tap |
| Pause / Resume | `P` | Pause Button (HUD) |

## Technology Stack & Tools
- **Core:** HTML5 `<canvas>`, Vanilla JavaScript (ES6+), CSS3
- **Audio:** Web Audio API (zero external audio dependencies)
- **Hosting:** Compatible with GitHub Pages, Vercel, and Netlify with zero build step

## System Architecture & Project Structure
```text
windweaver-amaravati/
├── assets/             # Gameplay screenshots & promotional banner
├── index.html          # Complete single-file game (UI, styles, canvas engine, audio)
├── LICENSE             # MIT License
└── README.md           # Project documentation
```

## Installation, Setup & Execution
No bundler or `npm install` is required.

1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR_USERNAME/windweaver-amaravati.git
   cd windweaver-amaravati
   ```
2. Run locally:
   - **VS Code:** Right-click `index.html` and select **Open with Live Server**.
   - **PowerShell:** Run `start index.html`.
   - **Python:** Run `python -m http.server 8000` and open `http://localhost:8000`.

## Credits & References
- Designed and developed for the **Unstop Igniters Club Round 2 Festival-Based Game Development Challenge** at **SRM University-AP**.
- All visuals, particles, sky gradients, and sound effects are procedurally generated at runtime—no third-party copyrighted assets are used.

## License
This project is licensed under the [MIT License](LICENSE).
