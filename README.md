# ACE Music Flash → YuE2 on an 8 GB GPU (ComfyUI, INT8)

Run the native **ACE Music Flash → YuE2** workflow in ComfyUI on an **8 GB NVIDIA GPU**. ACE Music Flash writes the song (score, plan and audio codes); YuE2 re-renders it from those same codes. This Gist holds the drag-and-drop workflow (`audio_ACE_Flash_to_YuE2_manual_int8.json`) and this setup guide.

Tested on an **RTX 4060 8 GB** (Ubuntu, NVIDIA driver 580) with the INT8 checkpoints.

## Requirements

- **ComfyUI v0.50.0 or newer.** This release includes PR #18535 (`YuE2EncodeAceMusicFlashAudioCodes`) and the native `AceMusicFlash*` nodes, so no custom nodes are needed. Every node in this workflow is ComfyUI core.
- **8 GB NVIDIA GPU** (tested on RTX 4060 8 GB).
- About **11 GB of free disk** for the two INT8 checkpoints.
- Close other GPU-heavy apps or model servers before you queue a run. The test peaked at about 7.5 GB of 8 GB.

## Models

Download both files into `ComfyUI/models/checkpoints/`:

| File | Size | Download |
|---|---|---|
| `ace_music_v1_flash_int8_convrot.safetensors` | ~6.44 GiB / 6.92 GB | [Comfy-Org/ACE-Music-V1-Flash](https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors) |
| `yue2_3b_int8_convrot.safetensors` | ~3.69 GiB / 3.96 GB | [Comfy-Org/YuE2](https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors) |

```bash
cd ComfyUI/models/checkpoints
wget https://huggingface.co/Comfy-Org/ACE-Music-V1-Flash/resolve/main/checkpoints/ace_music_v1_flash_int8_convrot.safetensors
wget https://huggingface.co/Comfy-Org/YuE2/resolve/main/checkpoints/yue2_3b_int8_convrot.safetensors
```

The optional **Gemma4 text encoder (8.09 GB)** is **not required**. It is only used by the AI-assisted prompting mode of the larger web workflow. This manual workflow takes your own caption and lyrics, so you can skip Gemma4 entirely.

## Run it

1. Update ComfyUI to v0.50.0 or newer and restart it.
2. Drag `audio_ACE_Flash_to_YuE2_manual_int8.json` onto the ComfyUI canvas.
3. Check the two **Load Checkpoint** nodes: ACE Music Flash INT8 on the left, YuE2 INT8 on the right.
4. Fill in **Caption** (style, tempo, key, instruments, vocal) and **Lyrics** (with `[verse]` / `[chorus]` tags on their own lines).
5. Set the **Seed** and **Max. song duration (sec.)**.
6. Queue the prompt. Output is saved as MP3 under `ComfyUI/output/audio/` (change the format in **Save Audio (Advanced)** if you want FLAC).

### What ships in the JSON, and what the 8 GB test used

The JSON is pre-loaded with the exact **"Salt on the Wind"** test track from the 8 GB run below (120 BPM, G major, 4/4, seed `1226`, plan duration `50 s`, **Max. song duration** `55 s`), so you can drag it into ComfyUI and hit Queue right away.

The 8 GB test song, "Salt on the Wind", used:

| Setting | Value |
|---|---|
| Seed (Seed node, feeds ACE and the YuE2 KSampler) | `1226`, fixed |
| Max. song duration | `55` s |
| PLAN | `bpm: 120`, `keyscale: G major`, `timesignature: 4`, `duration: 50` |
| TextEncodeAceMusicFlash | plan mode `use supplied plan`, ABC supplied from the ABC node |
| YuE2 KSampler | 32 steps, cfg 1, `dpm_2`, `sgm_uniform`, denoise 1 |
| Checkpoints | both INT8 convrot |

Keep `plan_mode` on `use supplied plan` while the PLAN node is wired in, otherwise the encoder writes its own plan and ignores the pinned BPM and key.

Caption:

```text
Upbeat coastal road-trip folk-rock pub anthem, 120 BPM, 4/4 time, G major, English. Warm, slightly gritty male lead vocal, joined by a hearty group of friends singing along on the chorus. Instrumentation: crisp strummed acoustic guitar, bright fiddle and mandolin accents, warm upright bass, driving stomp-and-clap drums, light tambourine. Intro: two bars of strummed acoustic guitar with a fiddle pickup. Verse: steady acoustic strum, walking upright bass and hand-clap groove. Chorus: full band lifts with stomps, claps, a catchy fiddle hook and gang vocals singing the hook together. Ends on a quick shouted tag and one final big strum. Live pub-room sound, natural, warm and punchy.
```

Lyrics:

```text
[intro]

[verse]
Windows down and the salt wind blowing
Radio loud and the coast road glowing
Coffee in a paper cup, the tide rolls in
Shake the dust off, let the weekend begin

[chorus]
Sing it loud, sing it down the shoreline
Every mile belongs to us tonight
Hands on the wheel and the chorus rising
Salt on the wind and the headlights bright

[outro]
Hey! Salt on the wind!
One more mile, sing it again!
```

## Measured on an RTX 4060 8 GB

Both renders produced **54.24 s of 48 kHz stereo audio**.

| Run | Time | Peak VRAM |
|---|---|---|
| ACE → YuE2, cold (includes ACE score + audio codes) | **67.0 s** | **7,543 / 8,188 MiB** |
| ACE Flash only, cached ACE score + codes | **24.9 s** | **4,253 MiB** |

Both runs finished on the first try with no out-of-memory errors.

## A/B testing on 8 GB: reuse the cached ACE nodes

To compare the ACE Flash decode with the YuE2 decode of the same song:

1. **Run the ACE → YuE2 workflow first.** This computes and caches the ACE score and audio codes.
2. **Then run an ACE-only graph** (ACE checkpoint → `TextEncodeAceMusicFlash` → ACE KSampler → `VAEDecodeAudio` → save) with the **same seed, caption, lyrics, plan and ABC**. The ACE KSampler settings for the comparison were 15 steps, cfg 1, `ab3`, `simple`.
3. ComfyUI reuses the cached ACE score and audio codes, so the second pass skips that work. In the test it finished in 24.9 s and peaked at 4,253 MiB.

Because both outputs come from the same seed and the same ACE audio codes, the only difference you hear is the decoder.

## Credits

- [Comfy-Org](https://huggingface.co/Comfy-Org) for the native ComfyUI ACE Music Flash and YuE2 nodes and the INT8 checkpoints.
- [@mapte_fireball](https://x.com/mapte_fireball/status/2136671621536698689) for the post that inspired this test.
- [VRAM-Hoarder/ComfyUI_Music_Style_Selector](https://github.com/VRAM-Hoarder/ComfyUI_Music_Style_Selector) for the music style selector used in the assisted-prompting version of the workflow.
