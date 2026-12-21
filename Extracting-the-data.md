```sh
tools/extract/extract.sh ../ROGUE/ROGUE ../export          # the folder with BUNDLE.000 and DATA/, then the output folder
tools/extract/extract.sh ../ROGUE/ROGUE ../export --fbx    # the models as .fbx too (needs Blender)
```

Needs CMake, a C++20 compiler, `python3` with `numpy` and `Pillow`, `libgsm` and an `ffmpeg` that decodes `sanm`.

| Output | Content | Made by |
|---|---|---|
| `archives/` | the files of every `BUNDLE.00x` and of `DATA.DAT`, with a manifest each | `rsarc/` |
| `models_glb/`, `textures/`, `texture_animations/` | models with rig and walking clips, textures, animated textures | `models.py` |
| `sounds/`, `speech/` | samples; voice lines named after their subtitles | `sounds.py` |
| `sounds/launcher/`, `videos/` | the menus' sounds and animated backgrounds (`.snm` original, `.mkv` lossless, `.mp4`) | `menu.py` |
| `models_fbx/` | with `--fbx` | `to_fbx.py` |

`build-rsarc/rsarc pack <dir> <file>` makes an archive again from an extracted folder; unchanged, it is identical to the original.
The output is copyrighted game data: never publish it.
