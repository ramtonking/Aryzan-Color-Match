
# Aryzan Color Match

**The First Free Iranian Plugin for Adobe After Effects**

Aryzan Color Match v1.0.0 is the first Iranian plugin developed for Adobe After Effects, released completely free of charge. It is designed to simplify compositing and matte painting workflows by bringing together a collection of tools for color matching, storing and transferring color matching data (Hold Local Match), blending light along subject edges (Light Warp), color analysis, Color Wheel visualization, and LUT export in a unified workspace.

The plugin works with both still images and moving footage, helping you match the color and lighting of a subject with its background to achieve more natural and consistent results.

## Features

### Color Match

The main section of Aryzan Color Match is dedicated to matching the color of a foreground layer with its background. It provides two different matching methods, each designed to analyze the image under different conditions.

**Global Match** adjusts the overall color and lighting of the foreground layer to match the background. This method is useful when you want to bring the overall appearance of a subject closer to the color palette of the scene.

**Local Area Match** analyzes the areas where the foreground layer's alpha channel overlaps with the background. In this method, the selected regions contribute to the color analysis, and the matching result is determined based on the information within those areas.

To control how colors are distributed and matched, three different algorithms are available.

**Palette Distribution** analyzes and matches image colors based on the color palette of the background.

**Channel Distribution** uses RGB channel information to determine color adjustments.

**Luminance Match** focuses on matching image brightness by bringing the luminance of the subject closer to the background.

After selecting a matching method, you can further refine the result using dedicated controls for different tonal ranges. Shadows, Midtones, and Highlights allow you to independently adjust the effect on shadows, midtones, and highlights. You can also exclude specific tonal ranges from the matching process, giving you greater control over where the adjustments are applied.

### Hold Local Match

One of the key features of Aryzan Color Match is the ability to store, preserve, and reuse color matching data. This allows you to maintain matching results across different frames, making it easier to keep color consistency throughout your project.

In both Global Match and Local Area Match modes, you can store the layer's color information as a Keyframe, even without selecting a background layer. You can then copy and paste that Keyframe onto another layer to transfer the matching data without having to repeat the entire adjustment process.

If you have selected a background during color matching, you can also store the matching information generated in relation to that specific background. This allows the saved matching data to remain consistent across selected frames, even when the foreground or background footage is moved or replaced.

In addition to storing information through Keyframes, you can save color matching data to your system, export it, or import previously saved data into another instance of the plugin. Direct data transfer through Copy and Paste is also supported. Saved files use the dedicated `.aryzancolordata` format.

### Export LUT

Aryzan Color Match allows you to export your color matching results as a 3D LUT file, making it possible to use your color adjustments outside the plugin.

The exported file uses the standard `.cube` format and preserves the active Color Match settings. Parameters such as the matching mode, color distribution method, blending amount, and Shadows, Midtones, and Highlights adjustments are included in the exported result.

You can use the generated LUT in compatible applications such as DaVinci Resolve, Adobe Premiere Pro, and Adobe Photoshop. This means you do not need Aryzan Color Match installed in the destination software to use your exported color adjustments.

**Note 1:** The LUT is generated based on the current Color Match settings. All adjustments made to Shadows, Midtones, and Highlights are included in the exported file. For example, if you set the matching influence on Shadows to zero, this setting is preserved in the LUT, and no color matching adjustment will be applied to the shadows when the LUT is used.

**Note 2:** The exported LUT only contains the Color Match result and its related adjustments. Light Warp and Color Wheel visualization (Show Wheel) are not included in the exported file.

### Light Warp

In compositing, matching the subject's colors with the background is not always enough to achieve a natural result. Sometimes the subject's edges still appear disconnected from the environment because the surrounding light and color are not properly integrated.

Light Warp is designed to blend background light and color along the edges of a subject. This effect helps the environmental lighting interact more naturally with the subject's edges, making the connection between the subject and the scene look more realistic.

Different options are available in the Blend Mode and View sections to control how the light is blended and displayed.

For more precise adjustments, Light Warp provides several dedicated controls. **Luma** determines which background luminance ranges contribute to the effect, **Exposure** controls the intensity of the light, and **Saturation** adjusts the color intensity.

Combining these controls gives you greater flexibility over the appearance of light around the subject. You can keep the effect subtle or increase its intensity depending on the requirements of your scene.

### Color Analysis / Color Wheel

Aryzan Color Match includes a built-in color analysis section and Color Wheel visualization for examining the color distribution of an image. This section displays the selected layer's color information as a circular chart and updates as Color Match settings are adjusted.

The Color Wheel can be viewed directly inside the plugin interface. Additionally, the **Show Wheel** option allows you to display the same chart over the original image, making it easier to examine color information alongside your footage while adjusting colors.

## Comparison with Similar Plugins

Several plugins are available for Adobe After Effects to help match colors and integrate subjects naturally into backgrounds. Some well-known examples include Easy Comp, AI Color Match, and Crate's Light Wrap. Each of these tools focuses on a particular part of the compositing workflow.

Easy Comp uses artificial intelligence to match the overall colors of different clips. AI Color Match also uses AI to match the colors of two videos, while Crate's Light Wrap focuses primarily on creating and blending light around the edges of a subject.

The main difference with Aryzan Color Match is that it brings several essential compositing tools together in a single plugin. Global and Local Area Color Matching, edge light blending, color analysis, and LUT export can all be managed within one workspace.

Another important aspect is that Aryzan Color Match does not use artificial intelligence. All processing is performed using the CPU, and the plugin does not depend on online services or an internet connection for color matching.

The plugin is also designed as a compact package that combines multiple features. Instead of installing and managing several separate plugins for different parts of your workflow, you can access these essential tools in one place.

## System Requirements

- **Operating System:** Windows 11 (64-bit / x64)
- **Software:** Adobe After Effects 2026 or newer
- **Processing:** CPU-based

## Installation Guide

To learn how to install Aryzan Color Match and other After Effects extensions, you can refer to our installation guide covering plugins, extensions, scripts, and presets.

This guide explains different installation methods and the appropriate directories for placing each type of After Effects add-on.

## Download

**Aryzan Color Match v1.0.0**

[Download Aryzan Color Match v1.0.0 (.aex)](https://drive.google.com/file/d/1WY_-NfaVYK68Itse44KIUg7P7Q2cZ8_L/view?usp=drive_link)

## Screenshots

### Doctor Doom

![Aryzan Color Match - Doctor Doom](https://github.com/user-attachments/assets/99cd8f23-3da7-4061-adf2-ded0ed62c974)

### Dune

![Aryzan Color Match - Dune](https://github.com/user-attachments/assets/4a07daec-e51e-4aab-87c9-54d890d203b3)

### Simurgh

![Aryzan Color Match - Simurgh](https://github.com/user-attachments/assets/11003b62-f04a-4c4a-a43d-07e991443caf)

### Loki TVA

![Aryzan Color Match - Loki TVA](https://github.com/user-attachments/assets/b7f39e77-60e8-4406-beec-f60dceb912cd)

## Developer

Aryzan Color Match was developed by **Ramtin Sadeghi (Ramtonking)**. The goal behind creating this plugin was to make the color matching process simpler and faster for After Effects users. This project is not just about creating a software tool for us. As an Iranian-developed plugin, we hope this journey will contribute to the development of more specialized tools within Iran, so that in the future we are not only consumers of ready-made products but can also create tools tailored to our own needs. There is great potential for progress in fields such as cinema, filmmaking, visual effects, and digital art.

**Dedicated to everyone who stands beside us, as well as those who are no longer with us.**
