# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

A collection of standalone sample projects for presentations and blog posts. Each subdirectory is a self-contained sample with no shared dependencies or build system across projects.

## Projects

### `categorical_dnn/` — Python 2 TensorFlow DNN classifier

Demonstrates training a deep neural network on categorical CSV data using the old `tensorflow.contrib.learn` (TFLearn) API.

**Important caveats:**
- Written for **Python 2** (bare `print` statements, integer division)
- Uses **TensorFlow 0.9** via a direct wheel URL in `requirements.txt` — this predates TF 1.x and 2.x APIs entirely
- Uses deprecated sklearn APIs: `sklearn.cross_validation` (removed in sklearn 0.20+) and `pd.Categorical.from_array` (removed in pandas 0.21+)
- The hidden layer sizing formula uses Python 2 integer division intentionally

**Run:**
```bash
cd categorical_dnn
pip install -r requirements.txt   # installs TF 0.9 Mac wheel + legacy deps
python main.py
```

**Architecture:** `CategoricalDNN` class in `categorical_dnn.py` handles the full pipeline: CSV loading → categorical-to-integer encoding of all columns → train/test split → DNN training → accuracy reporting. The last CSV column is always treated as the label. `main.py` is a thin entry point configuring hyperparameters (learning rate `0.1`, `1800` iterations, `75%` train split).

---

### `backgroundExtensionDemo/` — Swift 2 iOS blur effect demo

An Xcode project showing how to apply `UIBlurEffect` to a `UIImageView` via a `UIViewController` extension.

**Important caveats:**
- Written for **Swift 2** / Xcode 7 era — uses pre-Swift 3 syntax (`UIColor.blackColor()`, non-labeled first parameters, `UIAccessibilityIsReduceTransparencyEnabled()`)
- Build requires **Xcode** on macOS; open `backgroundExtensionDemo.xcodeproj` and build/run on a simulator or device

**Architecture:** All blur logic lives in the `UIViewController` extension in `BackgroundExtension.swift`. Blur views are tagged with `blurViewEnum.ID` (`-999`) so `BlurReset()` can find and remove them by tag. `ViewController.swift` wires a `UISegmentedControl` to the four blur actions (ExtraLight, Light, Dark, Reset).
