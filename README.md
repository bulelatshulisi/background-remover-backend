# Background Remover API

Upload a photo to get a transparent PNG, or upload several photos and download the results together as a ZIP. This FastAPI service reuses a pretrained `rembg` model session across requests. The [React client](https://github.com/bulelatshulisi/background-remover-frontend) provides drag-and-drop selection and previews.

## Run locally

From the repository root, start the service with Docker Compose.

```sh
docker compose up --build
```

The first startup requires internet access to download the model. Compose keeps the model in a named volume so it can be reused after a restart. Once the API is ready, open the [interactive documentation](http://localhost:8000/docs), or check it from another terminal.

```sh
curl --fail http://localhost:8000/
```

## Try one image

This example uses the [Hopper test photograph from Pillow](https://github.com/python-pillow/Pillow/blob/main/Tests/images/hopper.jpg). You can also substitute your own JPEG.

```sh
curl --fail --location https://raw.githubusercontent.com/python-pillow/Pillow/main/Tests/images/hopper.jpg --output hopper.jpg
curl --fail --form 'file=@hopper.jpg;type=image/jpeg' \
  http://localhost:8000/remove-background --output hopper-cutout.png
```

Open `hopper-cutout.png` in an image viewer that shows transparency to inspect the result.

## Download a batch

The batch endpoint takes one `files` form field per image and returns a ZIP. Using the sample photo twice under different names lets you inspect the archive with a single input file.

```sh
curl --fail \
  --form 'files=@hopper.jpg;filename=first.jpg;type=image/jpeg' \
  --form 'files=@hopper.jpg;filename=second.jpg;type=image/jpeg' \
  http://localhost:8000/remove-background/multiple --output cutouts.zip
unzip -Z1 cutouts.zip
```

Expected archive entries:

```text
first_background_removed.png
second_background_removed.png
```

The implementation, including PNG encoding, archive naming and request timing, is in [main.py](main.py).
