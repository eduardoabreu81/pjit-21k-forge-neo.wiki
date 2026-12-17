# P-JiT 21K on reForge

The extension runs on [reForge](https://github.com/Panchovix/stable-diffusion-webui-reForge) (Panchovix, Gradio 6) with the same install as on Forge Neo. It adds P-JiT 21K and its schedule to reForge in memory, when the WebUI starts, and changes no reForge file. Removing the extension leaves reForge as it was.

## Setup

| Part | File | Folder |
| :--- | :--- | :--- |
| P-JiT checkpoint | `pjit_21k_int8_convrot` or `pjit_21k_bf16` | `models/Stable-diffusion` |
| Qwen3.5 **4B** text encoder | `qwen3.5_4b_int8_convrot` or `qwen3.5_4b_bf16` | `models/text_encoders` |

With **Text Encoder** on **Automatic**, reForge looks for `qwen3.5_4b_int8_convrot`. If yours is another one, choose it in that list. There is no VAE to choose. Both the INT8 and the BF16 files have been run on it.

| Sampler | Schedule type | Steps | CFG |
| :--- | :--- | :--- | :--- |
| Euler | P-JiT | 50 | 15 |

The sizes and the advice on captions in the [README](https://github.com/eduardoabreu81/pjit-21k-forge-neo#%EF%B8%8F-writing-captions) are the same for both. So is **[P-JiT] Draw the noise as Linum's GPU does**, under **Settings → Stable Diffusion**.

## Example

<a href="images/reforge-lisbon.jpg"><img src="images/reforge-lisbon.jpg" alt="A couple laughing in the rain on a street in Lisbon, with a yellow tram behind them" width="560"></a>

Made on reForge with the INT8 files, 1024x1024, 50 steps, CFG 15, seed 42.

```text
A couple in their twenties runs downhill laughing in the rain on a steep cobblestone street in Lisbon, shot on 35mm film. She wears a mustard yellow raincoat and holds his hand, he wears a soaked denim jacket and shields his head with a folded newspaper. Behind them a yellow tram climbs the hill with its headlight on. Tiled facades line the street, and the wet stones reflect the warm light of the shop windows.
```

## Compared with Forge Neo

- The same prompt, settings and seed give nearly the same picture, not the same pixels. Now and then a pose or an angle changes
- Times on an A40 at about 1 megapixel: 25 to 36 seconds on reForge, about the same as on Forge Neo
