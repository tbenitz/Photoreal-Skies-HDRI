# Field Atlas · 360° panoramas

783 equirectangular 1024 × 512 Radiance HDR panoramas for 360° views, environment lighting and reflections.

[Viewer file](docs/index.html) · [GitHub Pages viewer](https://tbenitz.github.io/Photoreal-Skies-HDRI/) · [Asset catalog](catalog/) · [Credits](credits/)

![360° panoramas viewer with optional 4K enabled](preview.jpg)

## Open the viewer

On GitHub, open [docs/index.html](docs/index.html), select **Download raw file** and open the saved HTML in Chrome. The viewer bundles its thumbnails and libraries. It needs an internet connection to fetch the selected asset from this public repository.

To publish the viewer, go to [Settings → Pages](https://github.com/tbenitz/Photoreal-Skies-HDRI/settings/pages), choose **Deploy from a branch**, select **main** and **/docs**, then save. The Pages link and the tabs for the other collections work once their sites are published. Only the small viewer belongs in the published folder.

## Explore

Search by name, creator or tag, filter by pack, or select a thumbnail. Use the left and right arrow keys to step through results. Press **R** to reset or **F** for full screen. The address ends in the selected asset ID so you can bookmark it.

Drag in any direction to look around. Use the wheel, pinch or the field of view slider to zoom. Auto pan slowly turns the camera. The viewer starts with automatic exposure and permits a ±3 stop adjustment. Save HDR downloads the original file without the preview tone mapping.

**Load 4K** optionally fetches a larger version directly from Poly Haven when available. This can use 20–35 MB or more per panorama. The Save button then downloads that 4K file. Select a new panorama to return to 1K. Only the 1K files live in this repository.

## Packs

| Collection | Assets | Files and provenance |
| --- | ---: | --- |
| 06 Open Skies and Daylight | 170 | [JSON](catalog/06-Open-Skies-and-Daylight.json) · [Sources](credits/06-Open-Skies-and-Daylight.md) · [SHA-256](checksums/06-Open-Skies-and-Daylight.sha256) |
| 07 Clouds and Overcast | 217 | [JSON](catalog/07-Clouds-and-Overcast.json) · [Sources](credits/07-Clouds-and-Overcast.md) · [SHA-256](checksums/07-Clouds-and-Overcast.sha256) |
| 08 Twilight and Night | 210 | [JSON](catalog/08-Twilight-and-Night.json) · [Sources](credits/08-Twilight-and-Night.md) · [SHA-256](checksums/08-Twilight-and-Night.sha256) |
| 09 Towns and Landmarks | 186 | [JSON](catalog/09-Towns-and-Landmarks.json) · [Sources](credits/09-Towns-and-Landmarks.md) · [SHA-256](checksums/09-Towns-and-Landmarks.sha256) |

## Use the assets

The file paths in each catalog are relative to the repository root. An example is [skies/alps_field.hdr](skies/alps_field.hdr). To use it from a browser, prepend `https://raw.githubusercontent.com/tbenitz/Photoreal-Skies-HDRI/main/` to the path. For production, copy the assets you need into your project or pin the URL to a commit.

Each asset is [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). The credits include the original authors, source URLs and preparation notes. The embedded Three.js library retain their MIT notices in the HTML. The collection is independently compiled.

To verify a local checkout, run `cat checksums/*.sha256 | sha256sum -c -` from the repository root.

## Related collections

- [Photoreal-Nature-3D](https://github.com/tbenitz/Photoreal-Nature-3D)
- [Photoreal-Terrain-PBR](https://github.com/tbenitz/Photoreal-Terrain-PBR)
