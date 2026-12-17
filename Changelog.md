# Changelog

See also the [releases](https://github.com/eduardoabreu81/pjit-21k-forge-neo/releases).

## v0.3.0 - Runs On reForge

- **Runs on reForge** - the same install now also works on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6): text to image, img2img, Hires. fix, batches and the Linum noise setting. No reForge file is changed
- **The P-JiT schedule on reForge** - the extension adds **P-JiT** to its **Schedule type** list
- **Forge Neo unchanged** - the same pictures as v0.2.0, pixel for pixel

## v0.2.0 - Forge Neo's New Presets

- **Works with Forge Neo's new UI presets** - after Forge Neo's [presets update](https://github.com/Haoming02/sd-webui-forge-classic/pull/1680) the extension stayed disabled; it now loads on the new Forge Neo and on older ones. The preset is now called **P-JiT 21K** and shows in Forge's **Preset Editor**, where you can change it or save your own variants

## v0.1.0 - First Release

- **P-JiT 21K in Forge Neo** - text-to-image and image-to-image, with the BF16 and INT8 files.
- **No VAE to pick** - the model works in pixels, so only the text encoder goes under **VAE / Text Encoder**.
- **Linum's sampling** - adaptive projected guidance on the CFG Scale slider, and a **P-JiT** schedule.
- **P-JiT 21K UI preset** - ready to generate.
- **Linum's samples, seed for seed** - an optional setting draws the noise as Linum's GPU does, for the same pictures it published.
