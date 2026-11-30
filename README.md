# MTZ → HWT icon converter

Browser-based converter for icon PNGs from MIUI/MTZ themes into Huawei/Honor HWT themes. Optionally uses an HWT base theme and replaces icon foreground/background files.

## Publish using GitHub Pages

1. Create a new GitHub repository (for example `mtz-to-hwt`).
2. Upload the contents of this folder to the repository root (`index.html`, `.github/workflows/pages.yml`, and this README).
3. Open **Settings → Pages** and choose **GitHub Actions** as the publishing source.
4. Push to the `main` branch. The workflow deploys the site.
5. Open the Pages URL shown in the repository's Settings → Pages.

The page loads JSZip 3.10.1 from jsDelivr, so the browser needs internet access to load that library. Conversion itself runs locally in the browser; selected files are not uploaded by the converter.

## Usage

- Select an MTZ, ZIP, PNG set, or icon folder.
- Optionally select an HWT base theme.
- Choose background mode and output size.
- Click **Собрать .hwt** and save the generated file.

## License

MIT license for the repository's original code. JSZip is an external dependency, governed by its own license.
