<p align="center">
  <img src="assets/kickfold.png" width="112" alt="Kickfold icon">
</p>

<h1 align="center">Kickfold</h1>

<p align="center">
  <b>Start, track and tidy every project.</b><br>
  Right-click a folder, pick a template, and your whole project structure is ready,
  with After Effects and Premiere Pro projects already sorted into bins.
  Then see every project in one place: its status, the space you can free and any files gone missing.
</p>

<p align="center">
  <a href="https://github.com/damhmahdi/Kickfold-Releases/releases/latest"><b>⬇ Download the latest Kickfold</b></a>
</p>

---

<p align="center">
  <img src="assets/quick-create.png" width="420" alt="Kickfold Quick Create">
</p>

## Features

**Create from the right-click menu.** In File Explorer, right-click any folder, or empty space inside one, and
choose **Kickfold › Create Project**. Type the project name, pick a template, press Enter. Every folder of the
template is made in one go, named the way you want.

**Clean up a finished project.** Right-click a project folder and choose **Kickfold › Clean Up Project**. Kickfold
finds what After Effects and Premiere Pro made on their own (previews, auto-saves, media cache, proxies) and shows
how much space each takes. Tick what goes, then move it to the Recycle Bin or delete it for good. Your footage,
project files and exports are never touched. Switch on **Make a zip** for one file of the whole project, read back
and checked, for a backup drive or a client.

**Every project in one place.** Open the **Projects** page with the Projects button at the top of Kickfold, or *Kickfold Projects* in the Start menu.
It lists every project in the folders you choose (whole drives too) with its size, what can be freed and when you
last worked on it. Give each project a status (Active, In review, Delivered, On hold), a client and a due date,
then filter, search and sort. Delivered projects you haven't touched for three months are marked
*Ready to archive*. Open the folder or the project in After Effects or Premiere Pro straight from the list.

<p align="center">
  <img src="assets/projects.png" width="560" alt="Kickfold Projects page: every project with its status, client, due date, size and what can be freed">
</p>

**Clean up all projects at once.** Click **Clean up all…** at the top of the Projects page. Tick what goes
(previews, auto-saves, media cache, proxies) and which projects, then send it all to the Recycle Bin or delete it
for good. Projects open in After Effects or Premiere Pro are left alone. Projects you worked on in the last few
days start unticked, because their auto-saves may still be useful.

<p align="center">
  <img src="assets/clean-up-all.png" width="560" alt="Clean up all projects: what goes, where it goes, and which projects">
</p>

**Find files gone missing.** A project whose After Effects or Premiere Pro file looks for files that aren't there
shows **⚠ files not found**. Only files a comp or sequence actually uses are counted, and each shows where it's
used. Click it to see where files of those names are on your PC, with their folder, size and date. Open one to
check it, choose the right one, and **Put back** copies it to where the project looks. The original stays where it
is, and nothing is ever copied over another file.

<p align="center">
  <img src="assets/files-not-found.png" width="560" alt="Files not found: where each missing file is used, and where files of that name are on this PC">
</p>

**Templates that fit your work.** A template is a folder tree plus the details you fill in each time (client,
date, version…) and a pattern for the project's name. Add, edit, duplicate and reorder templates, choose your
default, or start from the built-in ones: General Studio, Commercial Motion Graphics, Video Post-Production
and Minimal.

**After Effects and Premiere Pro panel.** Open *Window › Extensions › Kickfold* in either app:

- **Click** the icon to make all the bins of your bin template and file the selected items into them.
- **Shift+click** to make only the bins your selection needs.
- **Ctrl+click** to choose another bin template.
- **Alt+click** to import the new files in the project folder, each into the right bin.

After Effects and Premiere Pro each keep their own bin template, or share one.

**Open the new project straight away.** If an Adobe app is installed, Quick Create lists your After Effects,
Premiere Pro, Photoshop and Illustrator (Ae 2025, Pr 2026…), and remembers your pick for each template. Pick one:
once the folders are made, the app opens with a new file named after the project folder, saved in the right
subfolder. After Effects and Premiere Pro projects get their bins already in place; each template can choose
which folder project files go in. Not working with Adobe apps? One switch in Settings hides all of it.

**Photoshop and Illustrator canvas.** Pick the size right in Quick Create: Full HD, 4K, social posts and covers,
print sizes (CMYK, 300 ppi) or any size in px, mm or inches. Kickfold remembers the last one for each app.

**Fast and light.** One small program (about 4 MB). It opens instantly from the right-click menu, uses no CPU while
it waits in the background, and needs no graphics card.

**Updates itself.** Kickfold checks for a new version once a day, checks that it is genuine, and switches to it
when you close the window. When an update is waiting, a green dot shows on Settings and Quick Create offers
**Update** in one click. You can turn automatic updates off in Settings; Kickfold then only lets you know.

<p align="center">
  <img src="assets/settings.png" width="300" alt="Kickfold Settings">
</p>

## Install

1. Open the [latest release](https://github.com/damhmahdi/Kickfold-Releases/releases/latest) and download
   **`Kickfold.exe`**.
2. Run it. The first time, Windows will most likely show a blue or purple **“Windows protected your PC”**
   window. This is expected: see [the next section](#windows-protected-your-pc) for the two clicks that get past it.
3. Choose **OK** to install. Kickfold installs for your Windows user only; no administrator account is needed.
4. Windows asks **once** for permission (a UAC prompt) to trust Kickfold’s right-click menu. Choose **Yes**;
   without it the menu entry cannot appear.
5. Right-click any folder and choose **Kickfold › Create Project**.

The After Effects and Premiere Pro panel comes with Kickfold. To use it, open Kickfold’s Settings, switch on
**After Effects & Premiere Pro → Integration**, and restart After Effects or Premiere Pro.

### Windows protected your PC

Kickfold is new and is not signed with a paid code-signing certificate, so Microsoft Defender SmartScreen does
not recognise it yet and stops it the first time it runs. It looks like this:

<table>
  <tr>
    <td align="center" width="50%"><b>Step 1</b>: click <b>More info</b></td>
    <td align="center" width="50%"><b>Step 2</b>: click <b>Run anyway</b></td>
  </tr>
  <tr>
    <td><img src="assets/smartscreen-step1.png" alt="Windows protected your PC: click More info"></td>
    <td><img src="assets/smartscreen-step2.png" alt="Windows protected your PC: App Kickfold.exe, Unknown publisher, click Run anyway"></td>
  </tr>
</table>

1. Click **More info** (under the message). Do not click *Don’t run*.
2. Check that it says **App: Kickfold.exe**, then click **Run anyway**.

Windows remembers the choice, so it asks only this once. Updates install without it.

Only do this for a `Kickfold.exe` you downloaded from this repository’s
[Releases page](https://github.com/damhmahdi/Kickfold-Releases/releases). To be sure the file is genuine, compare
its SHA-256 with the one in the release notes; in PowerShell:

```powershell
Get-FileHash "$env:USERPROFILE\Downloads\Kickfold.exe"
```

Your browser may also ask whether to keep the download; choose **Keep**.

### Requirements

- Windows 11, 64-bit
- For the panel: After Effects or Premiere Pro 2021 or newer

## Coming from ProjectNest

Kickfold was called **ProjectNest** before version 3.0.0. Installing Kickfold, or letting ProjectNest update
itself, moves your templates and settings to Kickfold and removes ProjectNest: its program, shortcuts, right-click
menu and After Effects panel. Nothing needs to be done by hand.

## Privacy

Kickfold has no accounts, no tracking and no ads. Your templates and settings stay on your PC in
`%APPDATA%\Kickfold`. The only connection it makes is the daily update check to this GitHub repository, which you
can switch off.

## Uninstall

*Settings → Apps → Installed apps → Kickfold → Uninstall.* The program, the right-click menu, the panel, the
shortcuts and the startup entry are removed. Your templates and settings are kept in `%APPDATA%\Kickfold`; delete
that folder too if you want them gone.

## Feedback and bug reports

Email **info@larncer.com**. Please include your Windows version, your Kickfold version (Kickfold → About) and the
steps that lead to the problem. Never send passwords, keys or other private information.

## License

Kickfold is proprietary software. © Larncer. All rights reserved.

You may download and use Kickfold. Unless you have written permission, you may not redistribute, sublicense,
modify, reverse engineer or sell it, except where the law expressly allows it. This repository holds release
downloads and documentation only; it grants no rights to the source code and no open-source licence.

---

<p align="center">Made by <a href="https://larncer.com">Larncer</a></p>
