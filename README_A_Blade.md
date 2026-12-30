# Blade Depth-Mark Detection — HALCON / HDevelop

![HALCON](https://img.shields.io/badge/HALCON-26.05%20Progress-1f6feb)
![Language](https://img.shields.io/badge/HDevelop-.hdev-0a7d3b)
![Platform](https://img.shields.io/badge/platform-Windows-555555)
![Status](https://img.shields.io/badge/status-active-brightgreen)

Automatic inspection of **blades**: locate the blade in the image, find its
centerline, and extract the **depth mark** (a short bar across the blade near
the tip) with its outline, position, size, and angle.

The detector works on bright, dark, and faint marks. It uses a matched filter
on the blade profile and a local 2D check, so it does not depend on one fixed
gray value.

---

## Table of contents

- [Features](#features)
- [Requirements](#requirements)
- [Repository contents](#repository-contents)
- [How it works](#how-it-works)
- [ExtractDepthMark interface](#extractdepthmark-interface)
- [Tunable parameters](#tunable-parameters)
- [How to run](#how-to-run)
- [Performance notes](#performance-notes)
- [Notes and limitations](#notes-and-limitations)

---

## Features

- Full pipeline in one HDevelop program: image loading, blade segmentation,
  centerline estimation, depth-mark detection, and on-image display.
- Works for tilted blades. The image is rotated so the blade axis is
  horizontal before analysis.
- Handles bright, dark, and weak marks, plus blades that are cut off at the
  right image border.
- Returns the mark as a region and a smoothed contour in **original image
  coordinates**.
- Scale-independent tuning: all lengths are fractions of the blade length
  `L` or local blade width `W`.
- Vectorized tuple operations for fast runs (small images: a few hundredths
  of a second per mark extraction; about 0.1–0.3 s per full blade on larger
  images).

## Requirements

| Item | Value |
|---|---|
| Software | MVTec HALCON 26.05 Progress (HDevelop 26.05) |
| OS tested | Windows 10/11 (x64) |
| Input images | 8-bit grayscale `.bmp` |
| Tested with | `hrun` (headless batch) and HDevelop GUI |

## Repository contents

| File | Description |
|---|---|
| `A_Blade_Revision_Contour_Approach.hdev` | Main HDevelop program with procedures `main`, `LoadImages`, and `ExtractDepthMark` |

## How it works

### 1. `main` — blade and centerline

1. `LoadImages` opens a file dialog. Select one image; the program reads all
   `.bmp` files in that folder and processes them in pairs (BBF / FBF).
2. `var_threshold` + `closing_circle` + `select_shape` + `opening_rectangle1`
   + `fill_up` segment the blade into `RegionFillUp`.
3. The left and right blade ends are cut from `RegionFillUp`. Subpixel edges
   (`edges_sub_pix`, Canny) refine the extreme edge midpoints:
   `LeftMidRow/Col` and `RightMidRow/Col`.
4. The centerline runs from the left midpoint (tip) to the right midpoint
   (end). It is the input axis for the depth-mark search.
5. The program displays the blade, both extreme edge point sets (yellow), the
   centerline (red), and both end midpoints (green).

### 2. `ExtractDepthMark` — depth mark near the tip

1. Rotate image and blade region so the tip-to-end axis is +column.
2. Scan a window near the tip (`SearchStartFrac` … `SearchEndFrac` of the
   centerline length `L`). If the blade is cut at the right border, scan the
   whole visible blade.
3. Build a column profile of mean gray values inside the blade band. Apply a
   matched filter for a narrow bar with several widths
   (`BarFilterScales`). Merge nearby peaks and keep the nearest valid bar to
   the tip first.
4. For each candidate, do a 2D check in a local box:
   - Fit a linear background from two outer blocks.
   - Threshold the absolute residual.
   - Grow the mark column range and row range from the profile peaks.
   - Extract the mark region, close and fill it, and keep the largest
     component near the axis.
5. Measure the mark: width, height, distance from the tip, and angle.
6. Smooth the outline and transform the region and contour back to the
   original image.

## ExtractDepthMark interface

```hdev
ExtractDepthMark (ImageBBF, RegionFillUp, MarkRegion, MarkContour, \
                  LeftMidRow, LeftMidCol, RightMidRow, RightMidCol, \
                  MarkPresent, MarkScore, MarkDistPx, MarkHeight, \
                  MarkWidth, MarkAngle)
```

### Inputs

| Parameter | Type | Description |
|---|---|---|
| `ImageBBF` | image | Input grayscale image |
| `RegionFillUp` | region | Filled region of the whole blade |
| `LeftMidRow`, `LeftMidCol` | real | Row / column of the blade tip (centerline start) |
| `RightMidRow`, `RightMidCol` | real | Row / column of the other centerline end |

### Outputs

| Parameter | Type | Description |
|---|---|---|
| `MarkRegion` | region | Detected mark region in original image coordinates (empty if no mark) |
| `MarkContour` | xld contour | Smoothed outline of the mark in original image coordinates (empty if no mark) |
| `MarkPresent` | integer | `1` if a mark was found, else `0` |
| `MarkScore` | real | Quality score: peak height divided by profile noise |
| `MarkDistPx` | real | Distance from the tip to the mark center along the blade axis, in pixels |
| `MarkHeight` | real | Mark height across the blade, in pixels |
| `MarkWidth` | real | Mark width along the blade, in pixels |
| `MarkAngle` | real | Tilt against the blade cross direction, in degrees (0 = perpendicular) |

If no mark is found, `MarkPresent = 0`, `MarkScore = 0.0`, and the region and
contour are empty.

## Tunable parameters

All parameters are at the top of `ExtractDepthMark`, each with a `*` comment.
Lengths are fractions of the blade length `L` or the local blade width `W`.

| Parameter | Default | Purpose |
|---|---|---|
| `SearchStartFrac` | `0.03` | Start of the search window from the tip, fraction of `L` |
| `SearchEndFrac` | `0.35` | End of the search window from the tip, fraction of `L` |
| `BandHalfFrac` | `0.30` | Half height of the profile band around the axis, fraction of `W` |
| `EdgeMarginFrac` | `0.18` | Distance kept from the blade border, fraction of `W` |
| `BarWidthFrac` | `0.09` | Base expected mark width, fraction of `W` |
| `BarFilterScales` | `[0.35, 0.55, 0.85, 1.3]` | Bar widths tried by the 1D filter, factors of `BarWidthFrac * W` |
| `BarClusterFactor` | `0.5` | Merge distance between candidate bars, fraction of base bar width |
| `FlankGapFrac` | `0.75` | Gap between mark and each flank, fraction of mark width |
| `MinSNR` | `5.0` | Minimum peak / noise in the 1D profile |
| `MinPeakGray` | `4.0` | Minimum peak height in gray levels |
| `MinFWHMFactor`, `MaxFWHMFactor` | `0.45`, `1.35` | Allowed peak width / mark width |
| `MaxFlankDiffFactor` | `1.5` | Max flank level difference / peak height |
| `RelativePeakFactor` | `0.25` | Minimum fraction of the strongest peak to try in 2D |
| `NormalPeakFactor` | `0.45` | Fraction of strongest peak that counts as a normal bar |
| `MaxBarsToTry` | `6` | Max candidate bars tried in 2D, nearest to tip first |
| `BoxHalfFactor` | `2.2` | Half box width, in mark widths |
| `InnerHalfFactor` | `1.0` | Half inner width around the bar, in mark widths |
| `MarkHalfHeightFrac` | `0.36` | Half box height, fraction of `W` |
| `AxisHalfFrac` | `0.15` | Half height around the axis for the column profile, fraction of `W` |
| `ColBridgeFactor` | `0.2` | Max gap bridged inside the column profile, in mark widths |
| `ResidK`, `ColK`, `RowK` | `2.5`, `1.5`, `1.4` | Thresholds in noise sigma |
| `MinScoreGray`, `MinResidGray` | `2.0`, `2.0` | Minimum thresholds in gray levels |
| `CloseRadiusFactor` | `0.25` | Closing radius, fraction of mark width |
| `MinAreaFactor` | `0.20` | Minimum area, fraction of mark box |
| `MinHeightFrac` | `0.37` | Minimum mark height, fraction of `W` |
| `MinSmallHeightFrac` | `0.15` | Minimum height for a small weak mark, fraction of `W` |
| `BodyWidthFrac` | `0.6` | Minimum local blade width for a small weak mark |
| `MaxHeightFrac` | `0.85` | Maximum mark height, fraction of `W` |
| `MaxWidthFactor` | `2.5` | Maximum mark width, in mark widths |
| `MaxCenterDistFactor` | `1.5` | Max centroid offset from axis / peak, in mark widths |
| `SmoothFactor` | `0.6` | Contour smoothing length, fraction of mark width |

## How to run

1. Open `A_Blade_Revision_Contour_Approach.hdev` in HDevelop 26.05.
2. Run `main` (`F5`).
3. Pick any `.bmp` image in the file dialog. All `.bmp` files in that folder
   are loaded.
4. The window shows the blade, centerline, end points, detected mark contour
   (red), and a text line with score, distance, height, and width.

Headless run with HALCON's `hrun`:

```bat
"C:\Program Files\MVTec\HALCON-26.05-Progress\bin\x64-win64\hrun.exe" -b A_Blade_Revision_Contour_Approach.hdev
```

> `main` uses a file dialog to select images. For batch runs, call
> `ExtractDepthMark` directly with your own image and region.

## Performance notes

- Box indexing, residual arithmetic, mark pixel selection, contour point
  filtering, and subpixel point selection use HALCON tuple operations instead
  of per-pixel or per-point loops.
- Row means and row scores keep exact tuple arithmetic, so results match the
  original reference procedure on all tested images.
- Measured on the test set: `ExtractDepthMark` takes about 0.03–0.06 s on
  small images and 0.08–0.23 s on 2x upscaled images.

## Notes and limitations

- The blade region must come from the segmentation step in `main` (or an
  equivalent filled blade region).
- `main` expects pairs of images in the folder (BBF and FBF); the depth-mark
  step uses the BBF image.
- Tested with HALCON 26.05 Progress on Windows. Older HALCON versions may
  not support every operator used here.
- The procedure returns an empty mark when the blade end is hidden and no bar
  passes the profile and 2D checks. Check `MarkPresent` first.

---

*Developed for automated blade inspection with MVTec HALCON.*
