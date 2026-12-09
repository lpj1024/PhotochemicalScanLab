# Photochemical Scan Lab

DaVinci Resolve OpenFX film-process simulation prototype for Windows 11 x64.

## Next step

Upload `PhotochemicalScanLab_Win11_OFX_Source.zip` to the repository root (the top level, alongside this README). A push to `main` will automatically start the Windows x64 build workflow.

1. Open the repository on GitHub.
2. Select **Add file → Upload files**.
3. Upload `PhotochemicalScanLab_Win11_OFX_Source.zip` without extracting it.
4. Commit the upload to the `main` branch.
5. Open the **Actions** tab and select **Build Windows OFX installer** to watch the build.

If the build succeeds, open its run, scroll to **Artifacts**, and download `PhotochemicalScanLab-Win11-Installer`. The ZIP contains `Setup.exe` and Chinese installation instructions.

## Project scope and limitations

The prototype models a parameterized photochemical chain: exposure and push/pull, negative-film density response, optional print-film stage, scanner response, grain, halation, and bloom. It is not a measured emulation of a specific Kodak or Fuji stock. The Windows build and DaVinci Resolve loading still need validation.
