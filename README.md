<p align="center">
  <img src="assets/cover.png" alt="Cover: a grid of coloured tiles with one tile flipping" width="100%" />
</p>

# PyWordle

A small desktop version of the [NYT Wordle](https://www.nytimes.com/games/wordle/index.html), written in Python with tkinter. You can play in English, Italian or Turkish.

<p align="center">
  <img src="interface.png" alt="The PyWordle window during a game" width="270" />
</p>

## Play

You need Python 3 with tkinter and NumPy.

```bash
git clone https://github.com/nicolezattarin/PyWordle.git
cd PyWordle
pip install numpy
python play.py --lang english
```

| Language | Option |
| --- | --- |
| English (default) | `--lang english` |
| Italian | `--lang italian` |
| Turkish | `--lang turkish` |

The word lists are plain text files in [`vocabulary/`](vocabulary).

## License

Released under the [MIT License](LICENSE).
