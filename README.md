# da0x downloads

Beta builds of da0x's apps, for testing: lyric, mural, noir, studio, vanta and vectra.
Each app's builds are in its release, like `vanta-0.1.3`, one file per system. The newest
Windows builds are also in the [windows](windows) folder, each with its SHA-256 in
[windows/SHA256SUMS](windows/SHA256SUMS). The page that lists them is
[da0x.com/downloads](https://da0x.com/downloads).

These are betas: they may have bugs, and they may lose what you make with them, so keep
your own copies of anything that matters. **Downloading, installing or using them means
you agree to the [EULA](EULA.md).** The software and fonts by others that they include
are listed, with their licenses, in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
Each download carries both files.

This repository holds only the builds and these files. The apps' source isn't here.

## Windows

Download the `.zip` for your PC: `windows-x86_64` for most PCs, or `windows-arm64` for
an ARM PC, like a Surface Pro X or a Snapdragon laptop. Settings, System, About says
which under "System type".

1. If you like, check it came through whole: in PowerShell,
   `Get-FileHash vanta-0.1.5-windows-x86_64.zip` should print the same SHA-256 as
   `SHA256SUMS` gives it, in capitals.
2. Unzip it anywhere, like your Documents folder.
3. Open the folder and run the app's `.exe`, like `vanta-desktop.exe`.
4. The builds aren't signed yet, so the first time, Windows may say it protected your
   PC. Choose **More info**, then **Run anyway**.

Nothing is installed: to remove an app, delete its folder. What you make is kept in your
own AppData folder, not in the app's, so deleting the app doesn't delete your work.

## macOS

Download the `macos-arm64` `.zip`. It runs on a Mac with Apple silicon (M1 or later)
and macOS 27 or later. Apple menu, About This Mac says which chip and which macOS. Builds
for Intel Macs aren't made yet.

1. Open the `.zip` to unpack it, and move the app inside, like `vanta.app`, to your
   Applications folder.
2. Open the app. The builds aren't notarized by Apple yet, so the first time, macOS says
   it can't check the app, and won't open it. Choose **Done**.
3. Open System Settings, then Privacy & Security, and scroll down to where it names the
   app. Choose **Open Anyway**, then **Open Anyway** again, and give your password if
   asked. From then on the app opens like any other.

To remove an app, move it to the Trash. Each app keeps what you make in its own folder in
your Library, like `~/Library/Containers/org.uione.vanta` for vanta, not in the app
itself, so deleting the app doesn't delete your work.

## Linux

Linux builds are on their way.

## Reporting a problem

Open an issue here, saying which app and version, which system, what you did, and what
happened.
