# HZ Codex Skill

HZ is a Codex skill for fashion try-on image generation. It combines three image roles into a photorealistic dressed model cutout:

- clothing reference
- model pose / styling base
- face identity reference

The current workflow asks the image generation model to complete clothing replacement, face identity integration, and background cutout in one pass. Batch mode saves final outputs into a single `已换装抠图` folder.

## Folder Structure

```text
hz/
  SKILL.md
  agents/
    openai.yaml
```

## Install

Copy the `hz` folder into your Codex skills directory:

```powershell
Copy-Item -Recurse .\hz "$env:USERPROFILE\.codex\skills\hz"
```

Restart Codex after installing so the skill is discovered.

If you use Codex's skill installer from a GitHub repository, install the path `hz` from this repo.

## Usage

Single image set:

```text
Use hz with these three images: clothing reference, model pose, and face reference. Generate a dressed model cutout.
```

Batch folder:

```text
Use hz on this folder. It contains 衣服参考图1, 模特姿势1, 脸部参考图1 and more numbered sets.
```

Expected batch naming:

```text
衣服参考图1.png
模特姿势1.png
脸部参考图1.png
衣服参考图2.png
模特姿势2.png
脸部参考图2.png
```

Outputs are saved under a writable date folder:

```text
M月D日换装/
  已换装抠图/
    已换装抠图1.png
    已换装抠图2.png
```

## Notes

- The pose image is treated as the composition, body, styling, lower-body, and accessory base.
- The clothing reference controls the upper garment.
- The face reference controls facial identity and hair.
- The generated output should be a transparent-background dressed model cutout whenever the image model supports it.
