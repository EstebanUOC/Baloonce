# Baloonce 🎈

**Winner of the Best AI Video Game Award – Game Jam of the 7th International Summer School on Artificial Intelligence and Games (Malmö University, Sweden, June 2025).**

Baloonce is a physical, camera-based party game built in two days around the jam theme ***lagom***, the Swedish idea of *"not too little, not too much, just the right amount"*. Two players play with real balloons in front of a webcam. The game shows a target arrangement of coloured balloons, the players memorise it, and then they race against the clock to hold their balloons in exactly the right colours and positions. A real-time computer vision pipeline checks the arrangement and moves them to the next level.

<p align="center">
  <img src="docs/title_screen.jpg" width="48%" alt="Baloonce title screen at the Summer School"/>
  <img src="docs/award_first_place.jpg" width="48%" alt="Baloonce announced as the winner at the award ceremony"/>
</p>

| Memorise the arrangement | The balloons |
|---|---|
| ![Level 3 target](assets/GUI/Order/2.jpg) | ![Balloons ready to play](docs/balloons.jpg) |

## How it works

1. **Order scene** – the game shows the target colours and positions (2, 3 and then 4 balloons).
2. **Play scene** – the webcam feed is shown with outline boxes where the balloons must go, and a timer runs.
3. **Real-time vision** – each frame is converted to HSV, segmented per colour (red, yellow, green, blue), and cleaned with contour detection and area thresholds. The largest blob of each colour gives its centre, which is compared with the target position within a pixel tolerance.
4. **Feedback** – when every balloon is in place, the game confirms the level and moves on. After the last level, the total time is saved to a leaderboard.

Key files:

| File | What it does |
|---|---|
| `system/camera_scanner.py` | Webcam capture, HSV colour segmentation and live overlay |
| `utils/color_sequence_checker.py` | Checks that each colour is detected near its target position |
| `scenes/Order.py`, `scenes/GameMechanics/GM1.py` | Level flow: memorise, then reproduce under time pressure |
| `scenes/leaderboard.py`, `leaderboard.csv` | Timed leaderboard |
| `core/` | Small entity–component–system game engine, reused from my PICOFON serious-game engine |

## Run it

Requires Python 3.10+ and a webcam.

```bash
pip install pygame opencv-python numpy pandas
python Baloonce.py
```

Tips: play in a well-lit room against a plain background, and keep the balloons about 1–2 m from the camera. HSV colour ranges can be adjusted in `system/camera_scanner.py`.

## At the Summer School

<p align="center">
  <img src="docs/demo_summer_school.jpg" width="40%" alt="Demo session at Malmö University"/>
  <img src="docs/award_trophy.jpg" width="40%" alt="Award trophy and the Artificial Intelligence and Games book"/>
</p>

## Team

Built at the 7th International Summer School on AI and Games, Malmö, 23–27 June 2025.

- **Esteban Peñaherrera** – programming and computer vision
- *(add teammates and roles here)*

## Author

Esteban Peñaherrera, PhD – [GitHub](https://github.com/EstebanUOC) · [Google Scholar](https://scholar.google.com/citations?hl=en&user=2Q8_kA4AAAAJ)
