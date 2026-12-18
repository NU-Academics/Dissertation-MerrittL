## Data generation notes

This section documents how the manipulated images in this dataset were generated. Values below were taken from the Program 2 notebook (untiling, deepfake generation, and sampling). Items marked [verify] should be checked against the code before publishing.

### Common settings
- Source images: AFHQ (cat, dog, wild). No images of people are used.
- All images (real and fake) are standardized to 256x256 pixels, JPEG quality 95.
- Real and fake classes are balanced 1:1 within each split.
- Fake counts per technique: 1,881 per technique in train (11,286 total); 806 per technique in test (4,836 total). Six techniques.
- Duplicates were removed with SHA-1 hashing and perceptual-hash screening before the train/test split.

### Techniques and how size and location vary
Each manipulated image is labeled by technique. Per-image size and location values were not saved to the released files, but the generation code randomizes them as follows.

| Technique | What it does | Size | Location |
|---|---|---|---|
| copy_move | Copies a random elliptical patch and pastes it elsewhere in the same image (Poisson blending) | Ellipse radii 10-45% of image dimensions; patch rotated -35 to +35 degrees and scaled 0.7-1.3 | Source center 30-70% of the image; paste position random anywhere the patch fits |
| splicing | Blends an elliptical region from a donor image into a target image (Poisson, mixed clone) | Ellipse radii 10-45% of image dimensions | [verify] Pasted at the image center by default (center not randomized) |
| inpaint | Removes random elliptical regions and fills them (OpenCV Telea inpainting) | Total masked area 0.5-5% of pixels; 5-23 ellipses; each ellipse semi-axis 1-10% of the shorter image side; 11 px feathering | Random, with ellipse centers kept 6% away from the borders |
| swap_like | Blends an elliptical or irregular head/face region from another image of the same species | Ellipse radii 10-45%; irregular masks use 5-12 strokes (about 35% of images) | Blended at the mask centroid |
| postproc | Global processing, no local edit: resample at 0.75x or 1.25x, then either Gaussian blur (kernel 3 or 5, sigma 0.5-1.5) or noise (std 2-8), then one JPEG pass at Q=95 plus the final write | Whole image | Whole image |
| stargan_tiles | StarGAN-v2 domain translation (cat/dog/wild), sliced from 256x256 output grid cells | Whole image | Whole image |

### Labels in the released files
- Real/fake, technique (subfolder), and species.
- Not recorded per image: mask, bounding box, area, or position of the edit.

### Known limits
- Diffusion-based edits and video/audio forgeries are not included.
- Results on this data apply to animal faces at 256x256 with JPEG Q=95 and these six generators.
- Per-image masks could be added in a future release.

### Licenses
- AFHQ and StarGAN-v2 are used under their own terms (AFHQ is noncommercial, CC BY-NC 4.0) [verify against the LICENSE and NOTICE files in the StarGAN-v2 repository]. Check these terms before reusing the data.
