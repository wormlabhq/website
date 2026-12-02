# WORMHEAD website

The homepage of [WORMHEAD](https://github.com/wormlabhq/wormhead), served by
GitHub Pages from the root of `main`. It is one static page: plain HTML and
CSS with a few lines of JavaScript, no build step and no dependencies.

## Previewing

```sh
python3 -m http.server 8000
```

and open http://localhost:8000.

## Screenshots

The tour's pictures are in `assets/shots/`, each as WebP at 960 and 1920
pixels wide. A new one is made from a 1920x1080 PNG with Pillow:

```sh
python3 -c "from PIL import Image; im = Image.open('in.png').convert('RGB'); im.save('assets/shots/NAME-1920.webp', quality=88, method=6); im.resize((960, 540), Image.LANCZOS).save('assets/shots/NAME-960.webp', quality=85, method=6)"
```
