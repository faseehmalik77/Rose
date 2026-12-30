# flowers made of "i love you"

Glowing flowers built only from letters. Every petal, leaf and cloud says "i love you" in up to 18 languages.
Written in Python, no 3D software. 

| file | film |
|---|---|
| `bouquet.py` | a bouquet of peonies |
| `field.py` | a field of 2,792 tulips |
| `orchid.py` | an orchid over water that writes back |
| `rose.py` | a rose with a letter hidden inside |
| `lily.py` | fireworks over a town that turn into a bouquet of lilies |
| `spider.py` | red spider lilies growing out of a puddle in the rain |
| `cherry.py` | a cherry tree that lives through a whole year |
| `wisteria.py` | a wisteria tree that blooms again after every storm, in an endless loop (also needs `cherry.py`) |

`bloom.py` is the engine they all share, so keep it in the same folder.

## Run it

You need Python 3.10 or newer.

1. Download this page: green **Code** button, then **Download ZIP**. Unzip it and open a terminal in the folder.
2. Install what it uses:

   ```
   pip install -r requirements.txt
   ```

3. Try a single second first:

   ```
   python rose.py test.mp4 300 330
   ```

4. Then make the whole 15 second film:

   ```
   python rose.py rose.mp4
   ```

The two numbers are the first and last frame. A film has 450 frames.

**It is slow without an NVIDIA graphics card.** With one, install the CUDA build of PyTorch from
[pytorch.org](https://pytorch.org/get-started/locally/) first. Without one it still runs, but expect a long wait.

## Make it yours

- **Your own words:** change the phrases in `LOVE`, near the top of `bloom.py`. The big heart letter in the rose has
  its own list, `PAGE`, in `rose.py`.
- **Your own colours:** they are at the top of each flower file.

## Fonts

The code looks for fonts your computer already has. It was made and tested on Windows. Mac and Linux font names are
included but not tested yet. If Chinese, Japanese, Korean or Thai letters show up as empty boxes, install the
[Noto fonts](https://fonts.google.com/noto) or remove those phrases from `LOVE`.
