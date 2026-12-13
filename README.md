# Pinball for the ABC80

A pinball game written in BASIC for the Luxor **ABC80**, a Swedish Z80-based home computer from the early 1980s. The playfield is drawn with block graphics (`SETDOT`). The game works in both 40- and 80-column mode and checks the width at startup.

![Pinball running on the ABC80](screenshot.png)

## In action

![Pinball being played on the ABC80](pinball.gif)

## Scoring

| Target        | Points        |
|---------------|---------------|
| Bumpers       | 100           |
| Slingshots    | 10            |
| Targets       | 500           |
| Bank of 3     | 2500 bonus    |

## Controls

| Key       | Action                                   |
|-----------|------------------------------------------|
| `Z`       | Left flipper                             |
| `M` or `-`| Right flipper                            |
| `SPACE`   | Both flippers                            |
| `SPACE`   | Hold and release to launch the ball      |

## Running it

On a real ABC80, load it from cassette. In the abc80sim emulator, put `pinball.bas` in the emulator's `abcdir/` directory and type:

```
LOAD CAS:PINBALL
RUN
```

The flippers read the keyboard with `INP(56%)`, which needs real key-up/key-down events. Run the emulator at normal speed (below 12.5 MHz) so that `--faketype` is not turned on.

## Credits

Kjell Post, Arosteknisterna Zimmermanska Datasektionen
