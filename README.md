<p align="center">
  <img src="assets/duly-icon.png" width="92" height="92" alt="">
</p>
<h1 align="center">Duly</h1>
<p align="center">English dictation for your Mac. Press a shortcut, speak, and paste your words where you’re typing.</p>
<p align="center"><strong><a href="https://github.com/justintylerm/duly/releases/latest">Download Duly for Mac</a></strong><br>
Apple silicon (M1 or later) · macOS 13 or later</p>

## Your first dictation

1. Open the downloaded **DMG**, drag **Duly** into **Applications**, eject the disk image, and open Duly from Applications.
2. On first open, Duly offers to download the English speech model (501 MB). Choose **Download** to get it. If you choose **Not Now**, you can download it later from **Settings → Speech model**. Duly reuses the model for future updates.
3. Allow **Microphone** to capture your voice and **Accessibility** to use the global shortcut and paste text.
4. Click where you want to type. Press **backtick** (&#96;) to record, then press it again to paste the transcript. Press **Esc** during recording to discard the take.

**First open.** This friends build is unnotarized, so macOS may ask for an extra confirmation. If you trust the download, follow Apple’s instructions for opening it. [Apple’s first-open guide](https://support.apple.com/en-us/102445)

## What you can do

| Feature | How it works |
| --- | --- |
| Dictate offline | After the one-time model download, your Mac can transcribe even while disconnected from the internet. The finished transcript also stays on your clipboard. |
| Pick your shortcut | Click **Recording shortcut** in Settings and press a key or combination. |
| Place the waveform | Click **Waveform position** to see nine guides on your display. Drag the waveform to a guide to save its position. Duly remembers a spot for each display. |
| Pause media while you speak | Duly can pause Apple Music, Spotify, Apple TV, and saved QuickTime files, then resume playback when you finish. macOS may ask for Automation permission for each player. |
| Use Bluetooth headphones | Right-click the menu bar icon and enable **Use Mac Mic with Bluetooth Headphones** to record through the built-in mic while keeping headphone playback in stereo. |
| Keep Duly handy | Close Settings and Duly stays in the menu bar. Click the three bars to reopen Settings, or turn on **Start at Login**. |

<p align="center"><img src="assets/settings.png" width="376" alt="Duly Settings with recording shortcut, waveform position, microphone and accessibility permissions, and Start at Login"></p>

## Updates

Right-click the three bars in the menu bar and choose **Check for Updates…**. Enable **Automatically Check for Updates** if you want Duly to check in the background. Update checks connect to GitHub. Duly verifies the signed feed and update before installation and waits for active dictation to finish before restarting.

**Already on 1.5.0?** Use the in-app updater. Install 1.5.1 and let it reopen to save your existing model. Choose **Check for Updates…** again for the current version. Replacing 1.5.0 yourself before this step can mean downloading the model again.

If you have an older ZIP installation, quit Duly and replace it once with the app from the DMG. macOS may ask you to approve Microphone or Accessibility again after an update.

Duly uses Parakeet Unified EN 0.6B, licensed by NVIDIA Corporation under the NVIDIA Open Model License. Duly verifies the model download and stores it in your user Library. The model uses about 663 MB on disk. Model attribution and the license are included in the app. [Model information](https://huggingface.co/nvidia/parakeet-unified-en-0.6b) · [Model license](https://www.nvidia.com/en-us/agreements/enterprise-software/nvidia-open-model-license/)

You can report a security issue privately through GitHub. [Report a vulnerability](https://github.com/justintylerm/duly/security/advisories/new)

## Download

<p><a href="https://github.com/justintylerm/duly/releases/download/v1.6.1/Duly-1.6.1.dmg"><img src="assets/download.png" width="224" height="46" alt="Download Duly 1.6.1 for Mac"></a></p>

**Duly 1.6.1** · 11.1 MB installer · 501 MB one-time model download · Apple silicon · macOS 13 or later

[Latest release and installation notes](https://github.com/justintylerm/duly/releases/latest)
