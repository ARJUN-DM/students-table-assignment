# HALCON LabelBarcode — Program Flow & Region Access Guide

> **Scope:** `LabelBarcode.hdev`, `LabelBarcode.hdpl`, and the `Halcon_Recipe_Files/Sutter/` recipe folder.  
> **Train OCR part is intentionally left out.**  
> HALCON version used: 26.05.0.0 (hdev), 22.11.4.0 (TrainOCR).

---

## 1. Project Structure

```
D:\APD_Practice\
├── LabelBarcode.hdev          # Main HDevelop program (entry point = "main")
├── LabelBarcode.hdpl          # Helper procedure library (all "_*" / utility procs)
├── LabelBarcode_TrainOCR.hdev # OCR training program — kept aside per request
├── README.md                  # This file
└── Halcon_Recipe_Files\
    └── Suture\
        ├── Teach\
        │   ├── TeachImage.bmp                 # Teach (master) image
        │   ├── TeachCoordinates.tup           # Saved taught symbol rectangles (row1,col1,row2,col2 × N)
        │   ├── TeachCharCoordinates.tup       # Saved taught character rectangles (REF_Number, Number …)
        │   ├── DataCodeCoordinates.tup        # Saved DataCode rectangle (not used for Suture)
        │   ├── REF.shm                        # Saved REF shape model
        │   ├── MFG.shm                        # Saved MFG shape model
        │   └── Backup\                        # Timestamped backups of the above
        └── Suture.txt                         # Recipe parameters (thresholds, offsets, indices, enable flags)
```

---

## 2. High-Level Program Flow (`main` in `LabelBarcode.hdev`)

```
START
│
├─ 1. Close windows, disable live display updates
│
├─ 2. Pick the RECIPE
│     RecipeName := 'Suture'          # (other options: CILong, CIShort, Hydrodissection, SoftTip)
│     RecipeDir  := ConfigDir + '/' + RecipeName
│
├─ 3. Set user inputs for this recipe
│     For Suture:
│       Ref_No := '8065192001'
│       Num    := 'CU-510-06"(0.2METRIC,15CM)'
│
├─ 4. Define which labels / symbols / characters to inspect
│     ModelNames        := ['REF', 'MFG']
│     LabelInfo         := [Ref_No, Num]                 # expected text values
│     Teach_Symbol_Names:= ['REF_Symbol','MFG_Symbol']   # UI prompt names when teaching
│     Teach_Char_Names  := ['REF_Number','Number']       # UI prompt names when teaching chars
│
├─ 5. Load the teach image
│     read_image (TeachImage, RecipeDir + '/Teach/TeachImage.bmp')
│     rgb1_to_gray (TeachImage, TeachImage)
│     Image_Angle_Correction (TeachImage, ImageRotation, IsPass, HomMat2DInvert)
│
├─ 6. Load / create recipe parameter dictionary
│     create_dict (RecipeDict)
│     if Suture.txt exists → Load_Parameters (…)
│     else                  → create new Suture.txt with RecipeName=
│
├─ 7. TEACH BLOCK  (runs when Auto_Teach = 1)
│     ├─ _LoadTeachInfo (…)
│     │     Reads TeachCoordinates.tup, TeachCharCoordinates.tup, DataCodeCoordinates.tup
│     │     Rebuilds Taught_Rectangles, Taught_Char_Rectangles, DataCode_Rectangle
│     │     Loads saved .shm shape models → ModelIDs tuple
│     │
│     ├─ FindDeviceLocation (…)
│     │     Locates the blister/device in the teach image → TeachDeviceLocation
│     │
│     ├─ _Teach_Inspection_Location (…)   ← interactive: user draws rectangles
│     │     Prompts: "Draw Rectangle for REF_Symbol", "Draw Rectangle for MFG_Symbol",
│     │              "Draw Rectangle for REF_Number", "Draw Rectangle for Number"
│     │     Saves: Taught_Rectangles, Taught_Char_Rectangles, DataCode_Rectangle
│     │     Saves coordinate tuples: TeachCoordinates, TeachCharCoordinates
│     │
│     ├─ _Create_Shape_Model (…)
│     │     For each ModelName (REF, MFG): create_shape_model from its taught rectangle
│     │     Stores handles in ModelIDs (index 0 = REF, index 1 = MFG)
│     │
│     └─ _SaveTeachInfo (…)
│           Writes TeachCoordinates.tup, TeachCharCoordinates.tup,
│           DataCodeCoordinates.tup, and REF.shm / MFG.shm
│
├─ 8. Load OCR classifier (RegionTrainObjects, OCRHandle, …)  ← train OCR aside
│
├─ 9. Load production images (_LoadImages) — user picks a folder of .bmp files
│
└─ 10. INSPECTION LOOP  (for each image pair: TopMono + SideLR)
         ├─ Inspection (…)
         │     ├─ Image_Angle_Correction on both images
         │     ├─ FindDeviceLocation on both images
         │     ├─ Calculate_Mono_LR_Shift
         │     ├─ Check_DoubleBlister
         │     ├─ _GetRelativeTeachRectangles → shift taught rects to current device location
         │     ├─ Symbol presence checks (REF, GTIN, LOT, EXP, MFG, DataCode)
         │     │     For REF: CheckSymbolPresence_REF (uses ModelIDs[REF_Index=0])
         │     │     For MFG: CheckSymbolPresence_MFG (uses ModelIDs[MFG_Index=1])
         │     │     Found symbol rectangles go into SymbolLocations
         │     │     Failures go into FailSymbolLocations
         │     ├─ If TeachShift_EnableShiftWrtRefLocation →
         │     │     _GetRefTeachRectangles → shift all teach rects relative to the REF symbol
         │     ├─ Build OCRCharacterLines (from Taught_CharRectangles or GetOCRCharacterLines)
         │     ├─ For each character line:
         │     │     ├─ CheckCharacterOrientation
         │     │     ├─ _DynThresLocation_Insp → RegionDynThresh
         │     │     ├─ _FindCharacterLocationOCR_Insp → FoundCharRegions
         │     │     ├─ _CheckSymbolToChar_Spacing (gap between symbol and characters)
         │     │     ├─ Classification (…)
         │     │     │     Compares found chars against LabelInfo[Index]
         │     │     │     Produces MatchedCharacters / MisMatchedCharacters
         │     │     ├─ Build Result string ('PASS' / 'Classification Fail' / …)
         │     │     └─ Rotate regions back to original image coordinates
         │     └─ Return Result, IsPass, SymbolLocations, FailSymbolLocations,
         │          AllFoundCharacterRegions, MatchedCharacters, MisMatchedCharacters
         ├─ Display results on window (pass/fail counts, matched/mismatched chars)
         └─ Stop on first non-PASS result (unless Result == 'Classification Fail' etc.)
```

---

## 3. How to Access the Taught Regions

The program uses **position-based indexing** inside object tuples, combined with name tuples that tell you what each position means.

### 3.1 The Name-to-Index Mapping (Suture recipe)

In `main`, these tuples are defined once and drive everything:

| Tuple | Contents (Suture) | Meaning |
|-------|-------------------|---------|
| `ModelNames` | `['REF', 'MFG']` | Label / symbol names |
| `LabelInfo` | `[Ref_No, Num]` | Expected text for each label |
| `Teach_Symbol_Names` | `['REF_Symbol','MFG_Symbol']` | Prompt names when teaching symbol rectangles |
| `Teach_Char_Names` | `['REF_Number','Number']` | Prompt names when teaching character rectangles |

Because HALCON object tuples are **1-based**, the index mapping is:

| Position (1-based) | 0-based tuple index | Name | What it is |
|--------------------|---------------------|------|------------|
| 1 | 0 | `REF` / `REF_Symbol` | REF symbol rectangle + REF shape model |
| 2 | 1 | `MFG` / `MFG_Symbol` | MFG symbol rectangle + MFG shape model |
| 1 (char) | 0 | `REF_Number` | REF number / text character rectangle |
| 2 (char) | 1 | `Number` | MFG number / text character rectangle |

### 3.2 Accessing `Taught_Rectangles` (symbol rectangles)

`Taught_Rectangles` is an iconic object tuple holding rectangles in `Teach_Symbol_Names` order.

```halcon
* Get the REF_Symbol taught rectangle (position 1)
select_obj (Taught_Rectangles, REF_Symbol_Region, 1)

* Get the MFG_Symbol taught rectangle (position 2)
select_obj (Taught_Rectangles, MFG_Symbol_Region, 2)

* Get bounding box of the REF rectangle
smallest_rectangle1 (REF_Symbol_Region, Row1, Column1, Row2, Column2)
```

### 3.3 Accessing `Taught_Char_Rectangles` (character / number rectangles)

`Taught_Char_Rectangles` holds rectangles in `Teach_Char_Names` order. For Suture this is used only when `Auto_Teach = 0` (fresh teach) or when re-teaching characters.

```halcon
* Get the REF_Number taught character rectangle (position 1)
select_obj (Taught_Char_Rectangles, REF_Number_Region, 1)

* Get the Number (MFG) taught character rectangle (position 2)
select_obj (Taught_Char_Rectangles, Number_Region, 2)
```

### 3.4 Accessing the REF symbol / REF number specifically

**REF Symbol:**
```halcon
* 1-based position 1 inside Taught_Rectangles
select_obj (Taught_Rectangles, REF_SymbolRectangle, 1)
smallest_rectangle1 (REF_SymbolRectangle, REF_Row1, REF_Col1, REF_Row2, REF_Col2)
```

**REF Number:**
```halcon
* 1-based position 1 inside Taught_Char_Rectangles
select_obj (Taught_Char_Rectangles, REF_NumberRegion, 1)
smallest_rectangle1 (REF_NumberRegion, REFNum_Row1, REFNum_Col1, REFNum_Row2, REFNum_Col2)
```

During inspection, the found (translated) symbol regions live in `SymbolLocations`, and the found character regions live in `AllFoundCharacterRegions`. The `ClassNames` tuple holds the recognized text per character line, matched against `LabelInfo`.

### 3.5 Accessing Shape Models (`ModelIDs` / `.shm` files)

`ModelIDs` is a control tuple parallel to `ModelNames`:

```halcon
* REF model ID  = ModelIDs[0]
* MFG model ID  = ModelIDs[1]

* Helper procedure Get_Shape_ModelIDs (in .hdpl) unpacks them:
*   REF_ModelID  := ModelIDs[0]
*   MFG_ModelID  := ModelIDs[1]
```

The corresponding files on disk (in `…/Suture/Teach/`):

| Model | Variable | File |
|-------|----------|------|
| REF | `ModelIDs[0]` / `REF_ModelID` | `REF.shm` |
| MFG | `ModelIDs[1]` / `MFG_ModelID` | `MFG.shm` |

They are loaded in `_LoadTeachInfo`:
```halcon
read_shape_model (TrainingFilePath + '/' + ModelNames[Index] + '.shm', ModelID)
ModelIDs[Index] := ModelID
```
and saved in `_SaveTeachInfo`:
```halcon
write_shape_model (ModelIDs[Index], TrainingFilePath + '/' + ModelNames[Index] + '.shm')
```

### 3.6 Accessing Taught Coordinates (`.tup` files)

Taught coordinates are persisted as flat tuples of `[row1, col1, row2, col2, row1, col1, row2, col2, …]` (groups of 4).

| File | Holds | Loaded by |
|------|-------|-----------|
| `TeachCoordinates.tup` | Symbol rectangles (REF_Symbol, MFG_Symbol, …) | `_LoadTeachInfo` → `TeachCoordinates` |
| `TeachCharCoordinates.tup` | Character rectangles (REF_Number, Number, …) | `_LoadTeachInfo` → `TeachCharCoordinates` |
| `DataCodeCoordinates.tup` | DataCode rectangle (skipped for Suture) | `_LoadTeachInfo` → `DataCodeCoordinates` |

To convert a flat tuple back to rectangles, the code uses `convert_tuple_to_vector_1d (TeachCoordinates, 4, ResultVector)` and then `ResultVector.at(Index1)` gives `[row1, col1, row2, col2]`.

### 3.7 Recipe Parameter Access (`Suture.txt`)

`Suture.txt` holds `Key=Value` pairs loaded into `RecipeDict` via `Load_Parameters`. Relevant keys for the REF symbol:

```
REF_Enable=1
REF_Index=0          ← index into ModelIDs / ModelNames (0 = REF)
REF_Contrast=20
REF_SearchOffset=200
REF_HeightOffset=40
REF_WidthOffset=40
REF_MinScore=80
REF_EnableRecheck=1
```

During inspection these are read with `GetOrSet_Parameter ('REF_Enable', 1, 1, REF_Enable)` etc., then passed to `CheckSymbolPresence_REF (…, ModelIDs, REF_Index, …)`.

---

## 4. Quick Reference: "Where do I find the REF symbol and REF number?"

| What you want | Variable | How to get it | 1-based index | Disk file |
|---------------|----------|---------------|---------------|-----------|
| REF symbol region (taught) | `Taught_Rectangles` | `select_obj (Taught_Rectangles, REF_SymbolRegion, 1)` | `1` | inside `TeachCoordinates.tup` |
| REF symbol region (found in production image) | `SymbolLocations` | output of `Inspection`, position matches symbol order | `1` | — |
| REF number / text region (taught) | `Taught_Char_Rectangles` | `select_obj (Taught_Char_Rectangles, REF_NumberRegion, 1)` | `1` | inside `TeachCharCoordinates.tup` |
| REF number text (expected value) | `LabelInfo[0]` | `LabelInfo[0]` → `'8065192001'` | `0` | — |
| REF shape model handle | `ModelIDs[0]` | `REF_ModelID := ModelIDs[0]` (via `Get_Shape_ModelIDs`) | `0` | `REF.shm` |
| REF enable flag | `REF_Enable` | from `Suture.txt` via `GetOrSet_Parameter` | — | `Suture.txt` |

---

## 5. Key Procedures and What They Do

| Procedure | File | Role |
|-----------|------|------|
| `main` | `LabelBarcode.hdev` | Entry point. Recipe select, inputs, teach block, image load, inspection loop. |
| `Inspection` | `LabelBarcode.hdev` | Per-image inspection: device location, symbol presence, OCR classification, result. |
| `CheckSymbolPresence_REF` (and GTIN/LOT/EXP/MFG) | `LabelBarcode.hdev` | Finds a taught symbol in the current image via shape matching. |
| `_LoadTeachInfo` | `LabelBarcode.hdpl` | Reads `.tup` coordinate files and `.shm` shape models; rebuilds `Taught_Rectangles` / `ModelIDs`. |
| `_Teach_Inspection_Location` | `LabelBarcode.hdpl` | Interactive teach: user draws rectangles for each `Teach_Symbol_Names` / `Teach_Char_Names`. |
| `_Create_Shape_Model` | `LabelBarcode.hdpl` | Builds one `create_shape_model` per `ModelName`; stores handles in `ModelIDs`. |
| `_SaveTeachInfo` | `LabelBarcode.hdpl` | Persists coordinates (`.tup`) and shape models (`.shm`). |
| `Get_Shape_ModelIDs` | `LabelBarcode.hdpl` | Unpacks `ModelIDs` into named `REF_ModelID`, `MFG_ModelID`, … |
| `Pack_Teach` | `LabelBarcode.hdev` | Computes pack/inspection region parameters from the first two taught rectangles. |
| `Load_Inspection_Region` | `LabelBarcode.hdev` | Builds per-symbol inspection rectangles from teach parameters (mostly commented out for Suture). |
| `Label_Symbols` / `GTIN_Symbol` / `LOT_Symbol` / `EXP_Symbol` / `MFG_Symbol` | `LabelBarcode.hdev` | Symbol-specific detection procedures using shape models. |

---

## 6. Notes

- **Object tuples are 1-based** in `select_obj` / `concat_obj`; **control tuples are 0-based** in `ModelIDs[Index]`, `LabelInfo[Index]`, `Teach_Symbol_Names[Index]`.
- For **Suture**, `GTIN`, `LOT`, `EXP` are disabled in `Suture.txt` (`*_Enable=0`) and `DataCode_Enable=0`, so only **REF** and **MFG** symbols plus **REF_Number** / **Number** characters are active.
- When `Auto_Teach = 1`, the program expects the teach files to already exist; when `Auto_Teach = 0`, it enters the interactive draw-rectangles teach flow and then saves everything.
- The OCR/classification path (`RegionTrainObjects`, `OCRHandle`, `Classification`, `apply_deep_ocr`, `Label_Inspection`) is intentionally excluded from this guide per your request.
