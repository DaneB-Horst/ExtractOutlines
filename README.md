# Extract Outlines — After Effects Script

A simple Adobe After Effects script that separates the individual shape groups within a selected Shape Layer into separate layers.

This is useful when you have a Shape Layer containing multiple groups and want each group to become its own independent layer.

---

## What It Does

The script takes a selected Shape Layer and:

1. Detects all the shape groups inside the layer.
2. Duplicates the original layer once for each group.
3. Removes all other groups from each duplicate.
4. Leaves each duplicate containing only one shape group.
5. Automatically renames the resulting layers.

For example, if your original layer contains **3 shape groups**:

```text
My Shape
├── Rectangle 1
├── Circle 1
└── Star 1
```

The script creates:

```text
My Shape - Group 1
    └── Rectangle 1

My Shape - Group 2
    └── Circle 1

My Shape - Group 3
    └── Star 1
```

The script duplicates the layer and removes all groups except the relevant group on each duplicate.

---

## Installation

1. Download `Extract-Outlines.jsx`.
2. Place it in your After Effects Scripts folder.

### Windows

```text
C:\Program Files\Adobe\Adobe After Effects\Support Files\Scripts\
```

### Mac

```text
/Applications/Adobe After Effects/Scripts/
```

3. Restart After Effects.
4. Run the script from:

```text
File → Scripts → Run Script File...
```

---

## How To Use

1. Open your composition in After Effects.
2. Select one or more **Shape Layers**.
3. Run `Extract-Outlines.jsx`.
4. The script will create a separate layer for each shape group.

The script checks that a composition is currently open and that at least one layer has been selected before running.

---

## Naming

The generated layers use the original layer name followed by the group number.

For example:

```text
Logo
```

with four shape groups becomes:

```text
Logo - Group 1
Logo - Group 2
Logo - Group 3
Logo - Group 4
```

---

## Multiple Layers

You can select multiple Shape Layers before running the script.

Each selected Shape Layer is processed independently, with a separate set of layers created for its shape groups.

---

## Requirements

* Adobe After Effects
* A composition must be open
* At least one Shape Layer must be selected

---

## Error Messages

If no composition is open:

```text
Please open a composition in Adobe After Effects.
```

If no layers are selected:

```text
Please select a shape layer in your composition.
```

---

## Use Cases

This can be useful for:

* Separating Illustrator imports into individual elements
* Breaking apart complex Shape Layers
* Animating individual shape groups independently
* Preparing graphics for further animation
* Quickly extracting individual elements from a logo or illustration

---

## License

MIT License

---

## Author

**Dane**
