# Portrait processing

For a transparent source large enough to contain-fit into 2000x3000 without enlargement, use the ordinary environment with strict direct fit:

```powershell
Tools/venv/Scripts/python.exe Tools/image/process_character_portrait.py `
  --input ai/Character/.../Character_alpha.png `
  --portrait-out ai/Character/Processed/Character/Portrait.png `
  --skip-upscale
```

For a smaller source, use the configured GPU environment. The same tool automatically invokes the existing Real-ESRGAN path only when enlargement is required; do not install dependencies or switch environments implicitly:

```powershell
Tools/venv_gpu/Scripts/python.exe Tools/image/process_character_portrait.py `
  --input ai/Character/.../Character_alpha.png `
  --portrait-out ai/Character/Processed/Character/Portrait.png
```

Add `--avatar-out ai/Character/Processed/Character/Avatar.png` and the documented avatar crop arguments only when an avatar is requested.

The project tool owns contain-fit behavior, the transparent 2000x3000 canvas, conditional upscaling, and optional avatar generation. `--skip-upscale` rejects undersized sources; even a super-resolved result may not be enlarged with ordinary resize. Fully opaque or empty-alpha PNGs are rejected. Never switch to `ratio=max(...)`, crop the full-body silhouette to fill the canvas, or save over the source file.
