# DSP Workshop

English | [简体中文](./README.zh-CN.md)

**DSP Workshop** is a browser-based 3D factory and blueprint designer for *Dyson Sphere Program* (aligned with game version **`0.10.35.29659`**), live at **[https://dspws.net](https://dspws.net)**.

Design factories on a 3D spherical planetary grid from equator to poles, import and export native single-area or cross-tropic blueprints without leaving the browser, fine-tune placement down to `0.0001`-cell precision, and check native collision, spacing, power, and sorter-link rules live.

This repository hosts the public user guides and community issue tracker for the web designer.

## Live App & Open-Source Packages

- Launch designer: [https://dspws.net](https://dspws.net)
- MIT-licensed open-source packages powering the designer:
  - [`@dspws/blueprint`](https://github.com/dsp-workshop/blueprint) — zero-dependency native DSP blueprint text/binary codec, GZip, `MD5F`, and zero-decompression header rewriter.
  - [`@dspws/catalog`](https://github.com/dsp-workshop/catalog) — frozen static game catalog (items, prefabs, recipes, signal icons, tones, palettes, and build menu).
  - [`@dspws/core`](https://github.com/dsp-workshop/core) — dense SoA factory topology engine, native DSP placement/collision diagnostics, binary snapshots, and lossless blueprint projection.

## Documentation

- Features & Controls: [English](./docs/features.md) · [简体中文](./docs/features.zh-CN.md)

## Feedback & Bug Reports

- [Report a Bug](https://github.com/dsp-workshop/website/issues/new?template=bug_report.yml) — include your browser version, screenshots, and a `BLUEPRINT:` string when possible.
- [Request a Feature](https://github.com/dsp-workshop/website/issues/new?template=feature_request.yml) — describe your design scenario and expected workflow.
- Direct email: [contact@dspws.net](mailto:contact@dspws.net)

## Disclaimer

*DSP Workshop* is an independent third-party tool. *Dyson Sphere Program* and related game data and icon assets are the property of Youthcat Studio.
