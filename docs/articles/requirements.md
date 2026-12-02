# Requirements

These should only need to be installed once on a fresh new system, and are not required if simply refreshing the install or deploying to a new folder.

- Windows 10 or 11

- Run the following script to automatically install dependencies:

    ```powershell
    Write-Host "Installing dependencies..." -ForegroundColor White
    $autoaccept = @("--accept-package-agreements", "--accept-source-agreements")

    winget install -e --id 7zip.7zip @autoaccept
    winget install ffmpeg -v 7.0 @autoaccept
    winget install -e --id Git.Git @autoaccept
    winget install -e --id Python.Python.3.13 --scope user @autoaccept
    winget install -e --id Microsoft.VisualStudioCode --scope user @autoaccept --override '/SILENT /mergetasks="!runcode,addcontextmenufiles,addcontextmenufolders"'
    winget install -e --id Microsoft.DotNet.Framework.DeveloperPack_4 @autoaccept
    Winget install "Microsoft Visual C++ 2012 Redistributable (x64)" --force @autoaccept
    winget install -e --id Nvidia.GeForceExperience @autoaccept
    winget install -e --id Nvidia.CUDA -v 11.3 @autoaccept
    winget install -e --id Notepad++.Notepad++ @autoaccept
    winget install --id=Microsoft.DotNet.SDK.8  -e @autoaccept
    winget install --id=astral-sh.uv  -e @autoaccept

    ## Install dotnet tools

    dotnet tool install --global Bonsai.Sgen
    dotnet tool install --global Harp.Toolkit

    ## Install vscode extensions
    $extensions =
        "eamodio.gitlens",
        "donjayamanne.python-extension-pack"
        "redhat.vscode-yaml"

    $cmd = "code --list-extensions"
    Invoke-Expression $cmd -OutVariable output | Out-Null
    $installed = $output -split "\s"

    foreach ($ext in $extensions) {
        if ($installed.Contains($ext)) {
            Write-Host $ext "already installed." -ForegroundColor Gray
        } else {
            Write-Host "Installing" $ext "..." -ForegroundColor White
            code --install-extension $ext
        }
    }
    ```

- The following dependencies should be manually installed:
  - [Spinnaker SDK 1.29.0.5](https://www.teledynevisionsolutions.com/support/support-center/software-firmware-downloads/iis/spinnaker-sdk-download/spinnaker-sdk--download-files/#anchor6) (device drivers for FLIR cameras)

    - On FLIR website: `Download > archive > 1.29.0.5 > SpinnakerSDK_FULL_1.29.0.5_x64.exe`

## Deployment

Once the requirements above are installed, run `uv sync` from the root of the repository to create the Python environment. Experiment repositories that build on this package typically provide their own `scripts/deploy.ps1` to bootstrap the full environment (a `uv`-managed Python environment and a version-pinned Bonsai runtime).
