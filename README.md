# Luxury Chairs Studio (Blender 3D)

![Luxury Chairs Studio](preview.png)

A high-end 3D architectural staging and studio lighting scene created in Blender. Featuring precision-crafted modern luxury furniture models—including a designer curved loveseat and contemporary accent armchair—paired with photorealistic procedural bouclé fabric and ash wood textures, neutral limestone staging, and calibrated studio lighting.

---

## Direct Download

If you only need the `.blend` file without cloning the repository, use either direct download link below:

* **[Download Raw .blend File (Direct from Repository)](https://github.com/freedoom122/luxury-chairs-studio/raw/main/luxury_chairs_studio.blend)**
* **[Download Release Asset (v1.0.0 Release)](https://github.com/freedoom122/luxury-chairs-studio/releases/download/v1.0.0/luxury_chairs_studio.blend)**

---

## File Details

| Property | Details |
| :--- | :--- |
| **Filename** | `luxury_chairs_studio.blend` |
| **File Size** | `~23.96 MB` (23,962,249 bytes) |
| **Format** | Blender 3D Scene (`.blend`) |
| **Compatibility** | Blender 3.6 LTS, 4.0, 4.x+ |
| **Render Engine** | Cycles (recommended for optimal photorealism) / EEVEE compatible |
| **SHA-256 Checksum** | `ed0c2e0eceb29cad2bf3c7f366b66dfcbea7853214c814d70f12af651895fab7` |

To verify the integrity of your downloaded file locally:

```bash
# Windows PowerShell
Get-FileHash luxury_chairs_studio.blend -Algorithm SHA256

# Linux / macOS
sha256sum luxury_chairs_studio.blend
```

---

## Scene Overview & Features

### 1. 3D Furniture Models
* **Curved Loveseat (`Loveseat_Cream`)**: Organic curvilinear backrest, ergonomic seat cushion, and solid turned ash wood tapered legs.
* **Accent Armchair (`Armchair_Olive`)**: Contemporary angled silhouette, tailored cushions, and matching natural ash wood frame.

### 2. Materials & Shader Graphs
* **Bouclé Fabric (`Boucle_Cream` & `Boucle_Olive`)**: Procedural micro-surface displacement and velvet sheen nodes capturing the tactile, looped yarn texture of architectural bouclé.
* **Ash Wood (`Ash_Wood`)**: Natural wood grain, subtle satin roughness variation, and organic wood tones.
* **Architectural Stage (`Limestone_Floor` & `Studio_Wall`)**: Matte limestone floor with realistic specularity and seamless minimalist studio cyclorama wall.

### 3. Studio Lighting Rig
* **HDRI Environment**: Soft, balanced 360-degree ambient studio illumination.
* **Three-Point Key & Fill Lighting**: Custom studio area lights positioned for soft shadow roll-off, crisp rim highlights, and high-contrast editorial form definition.

---

## Usage Instructions

### Opening the Scene
1. Download `luxury_chairs_studio.blend` or clone this repository.
2. Launch **Blender** (version 3.6 or newer recommended).
3. Open `luxury_chairs_studio.blend` via `File > Open` or double-click the file.

### Navigating Studio Lighting
* The scene lighting is organized inside dedicated Collections in the Outliner:
  * **Studio_Lights**: Contains Key Light, Fill Light, and Accent Rim lights. Adjust power/energy in the **Object Data Properties** tab (`Light` icon).
  * **World Environment**: Adjust background strength and HDRI rotation in the **World Properties** tab or Shader Editor (`World` mode).

### Customizing Materials & Colorways
1. Select either furniture piece in the 3D Viewport.
2. Open the **Material Properties** panel on the right sidebar.
3. Switch fabric materials between `Boucle_Cream` and `Boucle_Olive`, or duplicate the material to adjust base color tints and scale.
4. For procedural bouclé adjustments, switch to the **Shading Workspace** to tune fiber density, roughness, and bump intensity.

### Camera Angles & Rendering
* The master camera (`Hero_Camera`) is calibrated at **70mm focal length** with minimal perspective distortion for architectural catalog presentation.
* To look through the active camera, press `Numpad 0` (or `View > Viewpoint > Camera`).
* To render a high-resolution still image:
  * Check the **Render Properties** tab (Cycles engine recommended, with GPU Compute enabled if supported).
  * Press `F12` to render the active shot.
  * Save the output image with `Image > Save As...` (`Alt + S`).

---

## License

This project and associated 3D scene assets are provided for visualization, rendering, and design purposes.
