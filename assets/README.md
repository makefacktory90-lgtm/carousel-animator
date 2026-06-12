# assets/

Drop a transparent **portrait PNG** here as `face.png` if you want the face "mole" reveal or
the sunglasses gag. (Not included in this repo — bring your own.)

Make one from any photo:

```bash
# 1) crop a square around the head (tune SQUARE / X / Y to your photo)
ffmpeg -y -i PHOTO.jpg -vf "crop=1800:1800:1500:850,scale=1000:1000" /tmp/head.png

# 2) cut out the background (downloads a ~168 MB model the first time)
npx --yes hyperframes@latest remove-background /tmp/head.png -o assets/face.png
```

Then reference it in a slide: `<img class="facepic" src="assets/face.png">` on a colored
circle. See `reference/effects.md` → "flip" / "glasses".
