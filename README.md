# Snake DIY
![alt text](image.png)

🎮 **Play in your browser (phone / tablet / desktop): https://labujuice.github.io/snake-natural-birth/**

A classic Snake game developed in Python 3 using Pygame, plus a single-file web version in `web/` served by GitHub Pages, which redeploys automatically on every push to `main`.

## Installation

1.  **Prerequisites**: Ensure you have Python 3 installed.
2.  **Install Pygame**:
    ```bash
    pip install pygame
    ```

## Running the Game

Run the game using the following command:

```bash
python3 main.py
```

## Configuration

You can customize the game settings in `config.json`.
- **window**: Set window size and title.
- **colors**: Set RGB colors for snake, food, background, and text.
- **game**:
    - `speed`: Base speed of the snake.
    - `block_size`: Size of each grid block.
    - `solid_walls`: `true` for game over on wall hit, `false` for wrap-around.
    - `score_per_move`: Points earned per move.
    - `score_per_food`: Points earned per food eaten.
    - `pixel_movement`: `true` for smooth movement, `false` for grid-based.
    - `pixel_speed`: Speed in pixels per frame (for smooth movement).
- **audio**: Enable/disable sound and set volume.

## Multiplayer

Enjoy Snake with friends over a local network!

1.  **Host Game**: Select "Host Game" from the menu. Enter a port number (default 5555) to start the server.
2.  **Join Game**: Select "Join Game". Enter the Host's `IP:Port` (e.g., `192.168.1.5:5555`) to connect.
3.  **Lobby**: Wait for all players to join. The Host presses **ENTER** to start the match.
4.  **Gameplay**:
    - Avoid walls (if enabled), your own body, and other snakes.
    - Last snake standing wins!
    - **Spectator Mode**: If you die, you stay in the game to watch the remaining players.
    - **Restart**: When the game ends (all players dead), the Host can press **R** to return everyone to the Lobby.

## Controls

- **Arrow Keys**: Move the snake.
- **Same Direction**: Hold the key for the current direction to accelerate (Server/Client supported).
- **P**: Pause/Resume game (Single Player).
- **L**: Toggle Leaderboard.
- **R**: Restart game (when Game Over). In Multiplayer, only Host controls this.
- **ESC**: Quit game / Disconnect from server.

## Features

- **Multiplayer (New)**: TCP/IP based networking with Authoritative Server architecture.
- **Dead Reckoning**: Client-side prediction for smooth, lag-free movement.
- **Lobby System**: Dedicated waiting room for players to gather before starting.
- **Spectator Mode**: Continue watching the action after elimination.
- **Smooth Movement**: Pixel-based movement for a fluid experience.
- **Leaderboard**: Top 10 scores saved locally.
- **Distinct Colors**: Each player gets a unique color (Green, Magenta, Blue, Yellow).
- **Configurable**: Customize settings in `config.json`.

## Web Version （網頁版：手機 / 平板 / 電腦）

**Play online: https://labujuice.github.io/snake-natural-birth/** — GitHub Pages redeploys automatically on every push to `main` (the root `index.html` redirects to `web/`). One-time setup: in the repo's **Settings → Pages**, set **Source** to **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**.

`web/index.html` is a single-file web port of the single-player game — no build step, no dependencies, responsive layout for phone, tablet, and desktop (including landscape). To run it locally, serve the repo root with any static server and open `web/`:

```bash
python3 -m http.server 8000
# then open http://<your-ip>:8000/web/
```

*   Same rules as `config.json`: 40×30 grid (800×600, block 20), green snake / red food / black background, wrap-around walls (`solid_walls: false`), 10 points per food, 9 cells/sec (pixel_speed 3 @60fps) with smooth interpolated movement, hold the current direction to accelerate ×1.5, +1 length per food, top-10 leaderboard with name entry (`localStorage` instead of `leaderboard.json`).
*   Food count grows with score (1 → up to 5), per `requirement.md`.
*   Touch: swipe on the board to turn, or use the on-screen D-pad (hold to accelerate).
*   Keyboard: arrows / WASD to turn (hold same direction to accelerate), `P`/`Esc` pause, `L` leaderboard, `R` restart after game over, `Enter` start.
*   Gamepad / joystick (Gamepad API, standard mapping): D-pad or left stick to turn (hold same direction to accelerate), `Start` start/pause, `A` restart after game over, `Select` leaderboard. Connection status shows in the page footer.
*   Eat sound is a WebAudio beep (the original `assets/eat.wav` is not in the repo); toggle in the header.
*   Note: the TCP multiplayer mode is **not** ported to the web version — browsers cannot open raw TCP sockets, so that would need a WebSocket server. The web version is single-player.
