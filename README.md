# AutoSizeAdapter

AutoSizeAdapter is a Photoshop ExtendScript (`.jsx`) tool for adapting layered PSD designs into multiple target sizes. It is designed for creative production workflows where one source PSD needs to be converted into several common advertising or social media ratios.

> 中文说明：这是一个 Photoshop JSX 自动尺寸适配脚本。它通过手动分配图层角色，把一个 PSD 自动生成多个目标尺寸的 PSD，并可导出 PNG / JPG 预览。

## Features

- Chinese Photoshop ScriptUI panel for layer role assignment.
- Supports manual role mapping instead of relying only on layer names.
- Ignores unassigned or obsolete layers during export.
- Saves role assignments next to the PSD as `.autosize-map.txt` for reuse.
- Batch-generates multiple target sizes, such as `1080x1920`, `1080x1080`, and `1200x628`.
- Exports layered PSD files and optional PNG / JPG previews.
- Includes layout rules for backgrounds, subjects, titles, subtitles, buttons, logos, frames, and bottom banners.
- Writes an export log for checking generated results.

## Supported Roles

| Role | Description |
| --- | --- |
| 背景主图 | Main background image, usually scaled to cover the canvas. |
| 背景填充 | Background fill layer that can stretch to fill the target canvas. |
| 背景物体 | Decorative background object. |
| 副主体 | Secondary subject, corner character, or small supporting object. |
| 主体 | Main character, product, or visual subject. |
| 主标题 | Main headline or key title group. |
| 副标题 | Subtitle, label, or secondary copy. |
| 其他文字 | Other text blocks. |
| 行动按钮 | CTA button, download button, or action element. |
| 底部横幅 | Bottom banner or bottom slogan strip. |
| Logo | Brand logo or mark. |
| 框/容器 | Frame, content card, or container group. |

## Requirements

- Adobe Photoshop with ExtendScript / JSX support.
- A layered PSD file.
- No external JavaScript dependencies.
- This is not a UXP plugin.

## Usage

1. Open a PSD in Photoshop.
2. Go to **File > Scripts > Browse...**.
3. Select the AutoSizeAdapter `.jsx` file.
4. In the panel, assign roles to the layers or layer groups that should participate in export.
5. Optionally choose an attachment target so one module can follow another module.
6. Enter target sizes, one per line, for example:

   ```txt
   1080x1920
   1080x1080
   1200x628
   ```

7. Choose the export format:
   - `PSD`
   - `PSD + PNG preview`
   - `PSD + JPG preview`
8. Choose an output folder.
9. Click **保存并开始**.

## Role Map Persistence

The script saves layer-role assignments as a text file next to the PSD:

```txt
<PSD_NAME>.autosize-map.txt
```

This makes it possible to reuse the same assignments the next time the PSD is opened.

## Output

For each target size, the script creates a new Photoshop document and exports it to the selected output folder. The output file name includes the target size.

Example:

```txt
source_1080x1920.psd
source_1080x1080.psd
source_1200x628.psd
```

If preview export is enabled, PNG or JPG previews will also be generated.

## Notes

- Unassigned layers are ignored and will not be copied into generated documents.
- Generated layouts are intended as production-ready drafts or starting points; manual visual checking is still recommended.
- The script is especially useful for repetitive multi-ratio creative production.
- This repository does not include company assets, proprietary PSD files, fonts, brand materials, or confidential project information.

## Roadmap

Possible future improvements:

- Better relationship-based layout matching.
- More robust collision detection between text, subject, frame, and bottom banner.
- Preset management for common ad platforms.
- Export configuration profiles.
- English UI option.
- More detailed preview comparison tools.

## License

This project is licensed under the MIT License. See [LICENSE](./LICENSE) for details.

## Author

Created by zhang chengren.

GitHub handle: `@chengrenzhang3`
