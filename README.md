# Fetch the Flock 🐕🐑

A small pixel-art browser game. You play a border collie, and a storm has scattered your five sheep.

**▶ Play it: https://justincarlpaul.github.io/fetch-the-flock/**

![Fetch the Flock: herding the flock into the pen](screenshot.png)

## How it plays

1. **Evening round-up:** herd the flock into the pen before dark. A storm hits, wrecks the pen and scatters all five sheep.
2. **Five platform levels** (North Meadow, Old Orchard, Wheat Field, Mill Stream and Storm Ridge), with one lost sheep at the end of each. You dodge brambles, crows, tractors, floating logs and windmill sails.
3. **Final round-up:** the farmer fixes the pen, and you herd all five home again for a race against your best time.

## Controls

| | Keyboard | Touch |
|---|---|---|
| Run | Arrows / WASD | ◀ ▶ |
| Jump (hold for height) | Space | JUMP |
| Crawl | Down | ▼ |
| Wall-jump | Jump into a wall, then jump again | |
| Bark (herding) | Space | BARK, or hold to run to a spot |
| Restart level / mute | R / M | |

## How it's built

- One HTML file with no dependencies, no build step and no image files.
- Every sprite is drawn in code, pixel by pixel, onto a 320×176 canvas that's scaled up crisply.
- The colours come from the 16-colour PICO-8 palette.
- Sound effects are made live with the Web Audio API.
- The sheep move as a flock (boids): they keep their distance from each other, follow the group, and run from the dog.
- The platforming has coyote time, jump buffering, variable jump height, wall-jumps and moving platforms.

I built it with Claude as my AI pair programmer. I designed the game; we wrote the code together.

## Run it locally

Open `index.html` in any modern browser.

## License

[MIT](LICENSE)
