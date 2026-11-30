# comfy-gallery

A phone-first gallery for ComfyUI renders. It reads the generation graph ComfyUI embeds in each PNG and shows what made the image: model, LoRAs with strengths, prompt and negative, seed, steps, CFG, sampler, size and date.

It exists because general image browsers miss LoRAs and show no model for graphs that load it with `UNETLoader`, and are cramped on phones.

## Features

- Grid of every image under your ComfyUI output folder, newest first, with folder, model, LoRA and text filters.
- Swipe carousel with a resizable details sheet (arrows, ←/→ keys, tap or drag on touch). On wide screens the details panel sits at the side; drag its left edge to change its width (remembered, double-click resets). With a mouse or trackpad the settings show one per row under Parameters.
- Input images under the prompt: "image 1", "image 2" … for every image the render was made from (ComfyUI `LoadImage`-style nodes that feed the saved image, ordered by the input they plug into, e.g. `image1`/`images.image_2`; or `Reference:` in an A1111-style `parameters` chunk, as H3 MLX renders write it). Tap one for full size (over the whole ComfyUI page in the sidebar tab). Mentions in the prompt ("image 1", "<Picture 2>", "image_1") are links to the same comparison. Its Compare link opens the overlay page with the render over that input in split view, the divider following the mouse (layer `add=input:<n>`). A1111-style blocks are split into prompt, negative and the settings line.
- Render time per image, taken from ComfyUI's job history and kept across ComfyUI restarts.
- Move an image to the system Trash from the viewer.
- Mark-up page (pen button): circles, lines (tapped or freehand) and polygons in ten colours, each with a name, plus a note. Saved as `<image stem>.marks.json` next to the image, in image pixels, so scripts and agents can read them. Images with marks get a pen badge.
- Overlay: pick two or more images (layers button) and open them stacked, each layer with an opacity slider, blend mode (Difference shows changes), show/hide and order; A/B key flips the top layers.
- Optional ComfyUI sidebar tab ("Renders") that embeds the gallery and opens an image's workflow in a new workflow tab.
- Thumbnails cached on disk (480 px).

## Install

Needs Python 3.11+ and a ComfyUI install.

```bash
git clone https://github.com/darkwebdev/comfy-gallery.git
cd comfy-gallery
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
cp .env.example .env   # set GALLERY_ROOT to your ComfyUI output folder
./run.sh
```

Open http://127.0.0.1:8189, or `http://<your-computer>.local:8189` from a phone on the same network.

### Settings

Set these in `.env` or the environment.

| Variable | Default | What it does |
| --- | --- | --- |
| `GALLERY_ROOT` | `~/ComfyUI/output` | Folder of images to show (searched recursively) |
| `COMFY_URL` | `http://127.0.0.1:8188` | ComfyUI server, used for render times and workflow lookups |
| `GALLERY_INPUT` | `input` next to `GALLERY_ROOT` | ComfyUI input folder, where relative `LoadImage` names are looked up |
| `GALLERY_CACHE` | `./cache` | Thumbnails and saved render times |
| `GALLERY_HOST` | `0.0.0.0` | Address to listen on; use `127.0.0.1` to keep it local |
| `GALLERY_PORT` | `8189` | Port |

## ComfyUI sidebar tab

Copy or symlink `comfyui-extension/comfy-gallery-tab` into `ComfyUI/custom_nodes/` and restart ComfyUI. A "Renders" tab appears in the left sidebar. On phones it covers the whole screen. It expects the gallery on port 8189 of the same host.

## Start at login (macOS)

Edit the paths in `launchd/local.comfy-gallery.plist`, then:

```bash
cp launchd/local.comfy-gallery.plist ~/Library/LaunchAgents/
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/local.comfy-gallery.plist
```

launchd starts it at login and restarts it within 30 seconds if it stops. Useful commands:

```bash
launchctl kickstart -k gui/$(id -u)/local.comfy-gallery   # restart
launchctl bootout gui/$(id -u)/local.comfy-gallery        # stop and disable
```

The log goes to `launchd.log` in the project folder.

## Security

There is no login. Anyone who can reach the port can view your images and move them to the Trash. By default it listens on all interfaces, which is meant for a trusted home network only. Set `GALLERY_HOST=127.0.0.1` if you don't need phone access, and never expose the port to the internet.

## API

| Route | Purpose |
| --- | --- |
| `GET /api/images` | Paged, filtered image list (`folder`, `q`, `model`, `lora`, `offset`, `limit`) |
| `GET /api/meta` | Parsed generation details for one image |
| `GET /api/siblings` | Images written by the same run, per Save Image node |
| `POST /api/delete` | Move an image to the Trash |
| `GET /api/marks`, `POST /api/marks` | Marks of one image (`path`); POST needs the `X-Gallery: 1` header |
| `GET /api/marked` | Every image with marks, newest first |
| `GET /markup` | Mark-up and overlay page (`path`, repeated `add`) |
| `GET /thumb`, `GET /full` | Thumbnail and full image |
| `GET /input` | Input image `i` of render `src` (`size=thumb` for a thumbnail). Only files named in that render's own metadata are served |

## Marks file

```json
{"image": "dress/x.png", "image_path": "/abs/output/dress/x.png", "width": 5248, "height": 4416, "at": "2026-11-19T10:03:32+0100", "note": "",
 "overlays": [{"image": "dress/y.png", "image_path": "/abs/output/dress/y.png"}],
 "marks": [{"id": 1, "type": "circle", "label": "halo gap", "color": "red", "hex": "#ff3b30", "x": 1894, "y": 1425, "r": 388},
           {"id": 2, "type": "polygon", "label": "cello hole", "color": "cyan", "hex": "#32d6ff", "points": [[920, 2886], [1696, 2688], [1605, 3570]]}]}
```

`type` is `circle`, `line` (open polyline) or `polygon` (closed). Coordinates are full-image pixels.
