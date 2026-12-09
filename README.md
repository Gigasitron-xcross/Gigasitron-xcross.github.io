# XC_GUI MakeCode for BBC micro:bit V2

**A customized Microsoft MakeCode editor for programming XC_GUI LCD graphics on the BBC micro:bit V2.**

[**Launch the XC_GUI MakeCode Editor**](https://gigasitron-xcross.github.io/xcgui-makecode-web/)

XC_GUI MakeCode brings the **XC_GUI graphics library** into a familiar visual, block-based programming environment. Create LCD graphics programs, explore tutorials and examples, and download a firmware HEX file to run on a **BBC micro:bit V2** connected to compatible XC_GUI LCD hardware.

Developed by **GIGASITRON X-Cross**.

## Highlights

- **XC_GUI blocks:** Program compatible LCD hardware with custom graphics blocks in the MakeCode toolbox.
- **Blocks and JavaScript:** Work in the familiar MakeCode editing environment.
- **Native graphics library:** XC_GUI is integrated through a customized PXT target and micro:bit V2 CODAL firmware with a precompiled native C++ library.
- **Tutorials and examples:** Explore guided projects and sample programs within the editor.
- **HEX download:** Generate a firmware file and transfer it to a physical micro:bit V2.
- **Browser-based access:** No desktop IDE installation is required to open the editor.

> **Board compatibility:** This customized editor targets **BBC micro:bit V2 only**. It is not intended for the original micro:bit V1.

> **Important — External extensions are not supported:** This customized XC_GUI MakeCode editor is intended for its bundled XC_GUI functionality. **Do not add third-party MakeCode extensions** (for example, Cutebot) expecting them to compile or download successfully. See the limitation below.

## External MakeCode extensions — not supported

**External/third-party MakeCode extensions are currently not supported in the XC_GUI hosted editor.** An external extension may be found, downloaded, or added to the Blocks toolbox, but **this does not mean the resulting project can generate a working `.hex` file**.

The XC_GUI website is statically hosted on GitHub Pages and relies on **precompiled native HEX firmware images**. When an external extension introduces native C++ code or changes native dependencies, its combination with XC_GUI may require a different HEX image that is not available in the site's `hexcache/` directory. The hosted editor does not provide an on-demand native compilation service to generate missing images.

- **Supported usage:** Use the built-in XC_GUI blocks, features, tutorials, and example projects provided with this editor.
- **Unsupported usage:** Adding external MakeCode extensions or importing projects that depend on them. Such projects may display blocks but fail at firmware compilation or HEX download.
- **Alternative:** For projects requiring third-party extensions, use the [official MakeCode micro:bit editor](https://makecode.microbit.org/) separately; XC_GUI's proprietary native functionality is not necessarily available there.

This is a **current limitation**, not a restriction of the BBC micro:bit V2 hardware itself. Support may be revisited if compatible native build and firmware-cache infrastructure becomes available.

## Get started

### What you need

- A **BBC micro:bit V2** board.
- Compatible **XC_GUI LCD hardware**, correctly wired and powered for the example or project you are using.
- A USB data cable for connecting the micro:bit to your computer.
- A modern web browser.

### Create and run a project

1. Open the [XC_GUI MakeCode online editor](https://gigasitron-xcross.github.io/xcgui-makecode-web/).
2. Select **New Project** or open a tutorial or example.
3. Find the **XC_GUI** category in the Blocks toolbox.
4. Add the LCD initialization and drawing blocks required by your hardware and project.
5. Click **Download** to generate a `.hex` firmware file.
6. Connect the micro:bit V2 via USB and transfer the HEX file to the **MICROBIT** drive using the supported transfer method on your computer.
7. Check the output on your connected LCD.

**Important:** The micro:bit's built-in LED matrix is not the same as an external XC_GUI LCD. Follow the wiring and power requirements for your specific LCD module.

**Extension limitation:** Do not add external MakeCode extensions to projects in this hosted editor. They are not supported and may prevent HEX download.

## Tutorials and examples

Tutorials and example projects are accessible from the editor's home screen. They are intended to help users get started with MakeCode and develop more advanced XC_GUI graphics projects.

You can also open a standard introductory MakeCode tutorial in the XC_GUI editor:

[**Flashing Heart tutorial**](https://gigasitron-xcross.github.io/xcgui-makecode-web/#tutorial:/projects/flashing-heart)

XC_GUI-specific tutorials can be added to the site's tutorial gallery as they are published.

## Android and tablet use

The online editor can be opened in a mobile browser and may offer an **Install app** or **Add to Home screen** option on supported Android devices. This installs a web-app experience, **not a separately distributed native Android APK**.

A larger touchscreen tablet can be convenient for block programming. However, **USB flashing from Android, offline compilation, and background synchronization are not guaranteed**; verify these capabilities on the specific device and browser before relying on them in a classroom.

## Project storage and sign-in

Projects can be retained locally in the browser and exported as files. Because this is a customized, statically hosted MakeCode editor, **Microsoft/Google cloud sign-in and cross-device project synchronization are not currently provided as supported features**.

For important projects, keep an exported backup. Browser storage can be lost if site data is cleared or if a different device/browser is used.

## About this repository

This repository, **[Gigasitron-xcross.github.io](https://github.com/Gigasitron-xcross/Gigasitron-xcross.github.io)**, hosts the **published GitHub Pages website**. It includes the generated editor and static assets; it should not be confused with the complete PXT/CODAL development source tree.

Key paths:

```text
Gigasitron-xcross.github.io/
├── README.md                  # This project overview
├── index.html                 # Root landing/redirect page
├── .nojekyll                  # Publish static files without Jekyll processing
├── xcgui-makecode-web/        # Customized MakeCode editor
│   ├── index.html
│   ├── target.json
│   ├── hexcache/               # Precompiled native firmware images
│   └── docs/                   # Published editor documentation
├── docs/static/               # Assets used by documentation URLs
└── static/                    # Shared gallery and tutorial images
```

> The directory structure is important: some MakeCode gallery and tutorial image URLs resolve from the domain root (`/docs/static/` or `/static/`). Do not remove these folders simply because copies also exist under the editor directory.

### Maintainer notes

- The deployed editor is configured for the **`mbcodal` (micro:bit V2)** variant.
- Firmware compilation depends on the **prebuilt HEX cache** distributed with the static site. When publishing an updated editor, ensure the required cache files are included.
- **External extensions are not supported** in the published editor. Merely downloading extension source files or changing GitHub proxy settings does not create the required native firmware cache for new C++ extension combinations.
- Do not advertise compatibility with third-party extensions until a complete extension-plus-XC_GUI native build and HEX-cache delivery workflow has been implemented and verified.
- Regenerate the static site using the separate PXT development environment, then publish its output under `xcgui-makecode-web/` in this repository.
- Preserve the root-level gallery and documentation assets when updating the generated site.
- After each deployment, test an XC_GUI LCD project, tutorial images, and HEX download on actual micro:bit V2 hardware.

## Acknowledgements

This editor is built on the open-source **Microsoft MakeCode / PXT** ecosystem and the **micro:bit CODAL** runtime. Thanks to their contributors and the wider micro:bit community.

- [Microsoft MakeCode](https://makecode.com/)
- [Microsoft PXT](https://github.com/microsoft/pxt)
- [MakeCode for micro:bit](https://github.com/microsoft/pxt-microbit)
- [micro:bit CODAL V2](https://github.com/lancaster-university/codal-microbit-v2)
- [XC_GUI graphics library](https://github.com/Gigasitron-xcross/XC_GUI)

**XC_GUI MakeCode is an independent customization and is not an official Microsoft or Micro:bit Educational Foundation editor.**

## Licensing

The site incorporates components developed by different projects, each subject to its respective license. **Do not assume the entire repository or the precompiled XC_GUI native library is licensed under one open-source license.** Refer to the relevant upstream projects and any license files supplied with this repository for applicable terms.

## Feedback

For issues relating to the XC_GUI hosted editor, open a [GitHub issue](https://github.com/Gigasitron-xcross/Gigasitron-xcross.github.io/issues) and include the browser, device, project steps, and any error messages. For LCD-related issues, include the LCD module and hardware connection details.

---

**GIGASITRON X-Cross** · [Open XC_GUI MakeCode](https://gigasitron-xcross.github.io/xcgui-makecode-web/)
