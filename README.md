<div align="center">

<img width="750" height="260" alt="iconAppli png" src="https://github.com/user-attachments/assets/2da848a9-3c45-4f24-a4e5-f3ceeefeb4d0" />

# FolderColor

### Give every folder its own identity.

<p align="center">
  <img src="https://img.shields.io/badge/Windows-11-0078D4?style=flat&logo=windows&logoColor=white&labelColor=252A34&color=0078D4&logoWidth=14" />
  <img src="https://img.shields.io/badge/Language-C%23-239120?style=flat&logo=csharp&logoColor=white&labelColor=252A34&color=239120" />
  <img src="https://img.shields.io/badge/Framework-.NET%20%7C%20WPF-512BD4?style=flat&logo=dotnet&logoColor=white&labelColor=252A34&color=512BD4" />
  <img src="https://img.shields.io/badge/Installer-MSIX-0078D4?style=flat&logo=windows&logoColor=white&labelColor=252A34&color=0078D4" />
  <img src="https://img.shields.io/badge/Release-v1.2.5.8-16A36A?style=flat&logo=github&logoColor=white&labelColor=252A34&color=16A36A" />
</p>


**A Windows desktop utility for customizing folder icons directly from File Explorer.**

Created with care by **FLYFLEX**.

· [**Download**](https://github.com/pacomebufquin-coder/Foldify/releases/tag/Release_V1.2.5.8) 
· [Report a bug](https://github.com/pacomebufquin-coder/Foldify/issues) 
· [License](https://github.com/pacomebufquin-coder/Foldify/blob/main/FolderColor-License.txt)


<!-- Add screenshots to the repository (for example, in assets/screenshots/) and replace this comment with:
<img src="assets/screenshots/foldercolor-main.png" alt="FolderColor customizer window" width="720">
-->

</div>

---

## About FolderColor

FolderColor makes it easier to visually organize folders in Windows. Instead of relying on the standard folder appearance, you can choose a distinctive icon style or colour for a folder from File Explorer and recognize it at a glance.

FolderColor combines a Windows Explorer context-menu integration with a compact desktop customizer. It is designed to keep the familiar Windows folder shape while changing its colour or icon appearance.

## Features

- **File Explorer integration** — open FolderColor from a folder's context menu using **Choose Icon**.
- **Custom folder appearance** — personalize folder icons without changing the folder's contents.
- **Quick colour presets** — choose from a collection of ready-made colours.
- **Custom HEX colours** — enter a HEX colour value for more precise customization.
- **Fine adjustments** — adjust hue, saturation and brightness.
- **Live preview** — preview the selected appearance in the customizer.
- **Multiple icon sizes** — icon resources are generated for common Windows shell sizes, from 16 px up to 256 px.
- **Persistent customization** — selected folder appearances are intended to remain applied after File Explorer or Windows is restarted.
- **Folder-focused** — FolderColor is designed for folders, not for changing ordinary file icons.

> **Note:** The exact appearance of context-menu entries and folder icons can vary with the Windows version, Explorer settings and icon cache.

## Screenshots

### Main Interface

<img width="417" height="642" alt="Screenshot 2026-11-28 135745" src="https://github.com/user-attachments/assets/74485f4b-4a3c-48ef-b8a7-8e0195829931" />


![FolderColor Main Interface](https://raw.githubusercontent.com/pacomebufquin-coder/Foldify/images/image_2026-11-28_011433991.png)

### Folder Customization

![Folder Customization](https://raw.githubusercontent.com/pacomebufquin-coder/Foldify/images/image_2026-11-28_011538438.png)

### Color Presets

<img width="1412" height="265" alt="Screenshot 2026-11-28 140707" src="https://github.com/user-attachments/assets/01eccd5d-6500-4175-b9aa-8daf0007e179" />

And more...

## System requirements

| Requirement | Details |
|---|---|
| Operating system | Windows 11 (64-bit) is the target environment |
| Architecture | x64 |
| Windows components | File Explorer and MSIX app deployment support |
| Permissions | Administrator approval is required by the installer for machine-wide certificate trust; the application package is installed for the Windows user running the installer |
| Internet connection | Not required for the basic local folder-customization workflow after the installer has been downloaded |

Windows 10 compatibility has not been confirmed. Other Windows versions, ARM devices and non-Windows operating systems are not currently listed as supported targets.

## Download and installation

1. Open the **[Releases](https://github.com/pacomebufquin-coder/Foldify/releases/tag/Release_V1.2.5.8)** page.
2. Download the latest `FolderColor-Setup.exe` release asset from the official repository.
3. Run the installer. Windows may ask for administrator approval through User Account Control (UAC).
4. Read the FolderColor End User License Agreement and select **I accept the agreement** to continue.
5. Review the certificate confirmation. The current MSIX package uses a **self-signed certificate**. The installer asks Windows to trust that certificate so the package can be installed.
6. Complete the installation. The MSIX application is installed for the Windows account running the installer.
7. In File Explorer, right-click a folder and select **Choose Icon**. Depending on the Windows context-menu layout, the entry may be inside **Show more options**.

> [!CAUTION]
> End of support for v1.2.5.8 is scheduled for January 2027!
### Important certificate notice

The current installer imports FolderColor's self-signed certificate into the computer's **Local Machine\TrustedPeople** certificate store. This is a machine-wide trust change and requires administrator permission. Only install the certificate when you have obtained the installer and certificate from a source you trust. Do not install certificates from unknown or unofficial copies of FolderColor.

Windows may also display security or reputation warnings for an installer that is not signed with a broadly trusted commercial code-signing certificate. A self-signed package certificate and Windows SmartScreen reputation are separate mechanisms; trusting the package certificate does not guarantee that SmartScreen warnings will disappear.

## How to use FolderColor

1. Open **File Explorer**.
2. Right-click the folder you want to customize.
3. Choose **Choose Icon** from the FolderColor context-menu entry.
4. Select a colour preset, or enter your own HEX colour.
5. Fine-tune the result with the hue, saturation and brightness controls.
6. Check the preview and apply/save the selection using the action provided in the app.

FolderColor is intended to customize the selected folder only. It does not move, rename or delete the folder's files as part of the colour-selection workflow.

## Troubleshooting

### The installer reports `0x80073CFB` or says an unpackaged development version is already installed

Windows can block an MSIX installation when a development deployment with the same package identity is already registered. This can happen on a machine that has previously run a development build from Visual Studio.

- Remove the old development deployment using the development environment or deployment method that installed it.
- Check **Settings → Apps → Installed apps** for an existing FolderColor installation.
- Run the installer again after the conflicting development deployment has been removed.

Do not manually delete WindowsApps files or registry entries to work around this error.

### The certificate step fails

- Confirm that you downloaded the complete installer from the official release page.
- Run the installer and approve the administrator prompt when you intend to install FolderColor.
- Check that the `.cer` file is included with the installer build and matches the certificate used to sign the MSIX package.

### The MSIX installation fails

The installer log is written to:

```text
C:\Users\Public\Documents\FolderColor-Setup.log
```

For detailed Windows package-deployment diagnostics, open PowerShell and use the Activity ID shown in the installation error:

```powershell
Get-AppxLog -ActivityID "PASTE-ACTIVITY-ID-HERE"
```

### The context-menu entry does not appear

- Confirm that FolderColor finished installing for the Windows account currently using File Explorer.
- Restart Windows Explorer from Task Manager, or sign out and sign back in.
- Check both the regular context menu and **Show more options**.

If the issue continues, open a GitHub issue and include your Windows version and the relevant part of the installer log. Remove personal information from logs before sharing them.

## How it works

FolderColor is built as a Windows application with several cooperating components:

| Component | Responsibility |
|---|---|
| `FolderColor.UI` | WPF desktop interface and user interaction |
| `FolderColor.Core` | Folder customization logic, colour data and icon generation |
| `FolderColor.ShellExtension` | C# shell-extension integration layer |
| `FolderColorShellExtension` | Native C++ / ATL Explorer context-menu component |
| `FolderColor.Package` | MSIX application packaging and Windows integration declarations |
| Inno Setup installer | User-facing EXE bootstrapper that extracts the package files and runs the setup script |
| `Install_FolderColor.ps1` | Certificate-trust and MSIX installation steps |

The icon generator creates resources for common shell icon sizes. FolderColor stores its working data under the current user's local application-data area.

## Privacy

FolderColor is designed as a local Windows utility. A cloud account is not needed for the basic folder-customization workflow. The installer makes local Windows changes required for package certificate trust and application deployment.

Any telemetry, diagnostics collection, network functionality or other data handling introduced in a particular release must be described in that release's documentation. Review the source code and release notes before installing a build if you need to verify its exact data-handling behaviour.

## License and permissions

FolderColor is distributed under a **proprietary End User License Agreement (EULA)**, not an open-source software license. The source code being hosted on GitHub does not, by itself, grant permission to modify, adapt, repackage or distribute modified versions.

You may use FolderColor subject to the terms in [`FolderColor-License.txt`](FolderColor-License.txt). The EULA also describes the limited conditions under which an unmodified installer may be shared. Third-party components, if any, remain subject to their own licenses.

For permission requests, contact the creator through the repository's GitHub issue page. Do not post private information in a public issue.

## Bug reports and feedback

Found a bug or have an idea for an improvement?

1. Check the existing [GitHub issues](https://github.com/FlyFlex/FolderColor/issues).
2. Open a new issue with a clear title and reproduction steps.
3. Include your Windows version, FolderColor release version and relevant error messages.
4. Attach screenshots only when they do not expose personal files, usernames or other private information.

Please do not upload private signing keys, passwords, personal certificates or unredacted diagnostic files.

## Credits

**Created and developed by FLYFLEX.**

FolderColor is an independent Windows utility project. Windows, Microsoft, Visual Studio, .NET, MSIX and Inno Setup are names and technologies belonging to their respective owners; this project is not affiliated with or endorsed by Microsoft.

---

<div align="center">

**FolderColor** · Designed by **FLYFLEX**

*Make your folders unmistakably yours.*

</div>

<!-- MAINTAINER CHECKLIST BEFORE PUBLISHING
- Replace every FlyFlex occurrence with the actual GitHub account or organization.
- Add real screenshots under assets/screenshots/ and update the Screenshots section.
- Ensure FolderColor-License.txt has no [YOUR NAME / COPYRIGHT HOLDER] or [YOUR CONTACT EMAIL OR PROJECT WEBSITE] placeholders.
- Verify the exact Windows versions supported by the release.
- Verify and document the release's privacy/data-handling behaviour.
- Publish the installer, MSIX, certificate and checksums together in the official GitHub Release.
- Confirm that the certificate distributed with the installer matches the MSIX package publisher certificate.
-->
