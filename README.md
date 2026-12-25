<div align="center">

<img src="assets/images/multi_game.png" alt="Multi Game logo" width="333">

# Multi Games

**Six classic games in one Flutter app.**

![Framework](https://img.shields.io/badge/Framework-Flutter-02569B?logo=flutter&logoColor=white)
![Language](https://img.shields.io/badge/Language-Dart-0175C2?logo=dart&logoColor=white)
![Games](https://img.shields.io/badge/Games-6-orange)

</div>

## Games

| Game | What it offers |
|---|---|
| **2048** | Choice of grid size, sound effects and a saved high score for each size |
| **Tic Tac Toe** | Two players, or one player against the computer on easy, medium or hard |
| **Piano Tiles** | Tap the falling tiles to play notes and build your score |
| **Pac-Man style maze** | Collect points while avoiding three ghosts |
| **Dinosaur runner** | Jump over obstacles, with adjustable gravity, speed and jump settings |
| **Minesweeper** | An 18 × 10 board with randomly placed bombs |

The computer player in Tic Tac Toe uses the **minimax algorithm**.

## Tech stack

| Area | Used |
|---|---|
| App | Flutter, Dart |
| Navigation | GetX |
| Sound | audioplayers |
| Saved scores | SharedPreferences |
| Animation | Lottie, animated_splash_screen |

## Getting started

**You need:** a Flutter SDK that matches the version range in `pubspec.yaml`, and a device, emulator or browser to run on.

```bash
git clone https://github.com/jaypadmani/Multi_games.git
cd Multi_games
flutter pub get
flutter run
```

## Project structure

```text
lib/
├── 2048_game/
├── ai_tic_tac_toe/
├── dianosaur_game/
├── mini_sweeper/
├── pacman_game/
├── piano_tile_game/
├── main_home_page.dart    Game menu
└── main.dart
```

## Contributing

Ideas, bug reports and pull requests are welcome.

## Author

**Jay Padmani** · [GitHub](https://github.com/jaypadmani)
