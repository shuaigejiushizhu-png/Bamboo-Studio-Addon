# Bamboo Studio Addon

**Find unstable parts before you print.** Inspect a Bambu Studio plate layer by layer, see where extra supports would land, and compare the estimated time and filament cost before exporting a new 3MF.

[**Download for Windows x64**](https://github.com/shuaigejiushizhu-png/Bamboo-Studio-Addon/releases/latest) · [All releases](https://github.com/shuaigejiushizhu-png/Bamboo-Studio-Addon/releases) · [License](LICENSE.md)

**v1.1.1** · English and Simplified Chinese · Portable · Runs locally · Free for non-commercial use

![English workbench showing support settings, estimated print time and filament changes, added supports in purple and the selected part’s stability chart](assets/overview-v1.1.0-en.png)

*A sliced example plate in the v1.1.0 English workbench. The analysis view is unchanged in v1.1.1. Blue paths show existing supports and purple paths highlight additions. The chart tracks the selected part as it grows.*

## What's new in v1.1.1

- **See your version** next to the app name, even when reviewing a plate analyzed in an older version.
- **Open Creator** for the developer’s GitHub and Douyin profiles. Scan the QR code to open Douyin on your phone.
- **Check for updates** in the Creator menu. The app contacts GitHub only when you request a check. It sends no models or analysis records. A download button appears only when a newer stable Windows x64 ZIP is available. Installation stays manual.

The slicing and support rules are unchanged from v1.1.0.

## What to look for

A figure’s hand might start printing on supports long before the arm joins the body. During those layers, the hand is an **island**. It can shift even if the finished figure looks stable.

- **Find the vulnerable layers.** Use the layer slider to see when an island starts and joins the main part. Check the center of mass and support margin as the part grows. A low whole-part risk can still hide a local warning.
- **Check the actual support paths.** The app marks selected areas on a copy of your project, then asks your installed Bambu Studio to slice it again. Check whether the new paths reach the target and leave enough clearance for removal.
- **Compare the cost.** See the original estimate, the change and the combined result together. Open **Time breakdown** for details. Time and filament figures are slicer estimates.

## Quick start

1. **Set up Bambu Studio.** Install it separately on Windows x64 and open it once. Configure your printer, nozzle and filament presets. You do not need Python, an AI account or a connected printer.
2. **Open the workbench.** Extract the full ZIP to a writable folder. Run `BambooStudioAddon.exe` and keep its console open. If prompted, locate `bambu-studio.exe`. The app opens in your browser on this computer.
3. **Choose a language.** The default follows your Windows display language. Chinese uses Simplified Chinese and other languages use English. Switch at any time from the top bar. Choose **System** to follow Windows again.
4. **Prepare your 3MF.** Assign the actual material to each part in Bambu Studio, choose the base process and layer height, and save a backup. Use **Import 3MF** to open a trusted, editable project without post-processing scripts. Select a single-material plate set to print by layer.
5. **Select a support setting.** If unsure, choose **Keep original**. Then choose a **Prevent tipping** level and, optionally, a surface quality setting. With automatic calculation disabled, click **Calculate selection**.
6. **Review the result.** Use **Compare original**, **Plate overview** and **Islands**. Level 3, **Paint supports**, can add marks to eligible parts. With **Keep original**, only parts with supports enabled receive marks. Open **Support edits** to inspect them. Use **Slice details** to compare time and filament.
7. **Export a copy.** Reopen and slice it in Bambu Studio before printing. Check printer, filament, first layer, support placement and removal clearance. **Reinforce** and **Paint supports** can change first-layer speeds on every plate in the copy.

For a multi-plate project, use **Save plate** for individual settings or **Batch** to apply one setup across all plates. The app does not send print jobs. Wait for work to finish and press Ctrl+C in the console to exit.

## Support comparisons

These three previews show local changes after reslicing. The viewing angle and layer may differ slightly between views. The original GIF captions are in Chinese.

### AC06 · Extra support under a local feature

![AC06 support paths before and after local reinforcement](assets/01-ac06-v2.gif)

### Back cannon · Added bracing for tall parts

![Support paths on the back cannon plate before and after reinforcement](assets/02-back-cannon-v2.gif)

### Cat tail · Support before the tail joins the body

![Comparison of the support beneath the separate start of a cat tail](assets/03-cat-tail-v2.gif)

## Limits and feedback

**Always inspect the result before printing.** The app estimates risk. It cannot measure actual bed adhesion, material behavior or support strength. Print success, surface quality and compatibility across computers, printers and slicer versions remain unverified.

For an issue report, include the app version, printer model, filament, layer height, affected layers and steps to reproduce. Hide usernames, paths and device IDs in screenshots. Keep private projects and the app’s `local` folder off public issue threads.

## Use and sharing

Bamboo Studio Addon is an independent project by [shuaigejiushizhu-png](https://github.com/shuaigejiushizhu-png). It works with Bambu Studio and is unaffiliated with Bambu Lab.

The proprietary part is closed source. Individuals and organizations may download, extract, install, run and back up the portable edition for non-commercial use free of charge. **Paid printing and paid printing services are prohibited**, including preparing paid orders in the app. Other commercial use is not authorized.

Share only the [official release page](https://github.com/shuaigejiushizhu-png/Bamboo-Studio-Addon/releases) free of charge. Reposting, mirroring or forwarding the package is not authorized. See the [full license in Chinese](LICENSE.md). Third-party licenses take precedence within their scope and statutory rights are preserved.

The ZIP includes third-party notices and license texts. Review is still pending for the provenance of the support paint encoding implementation and AGPL scope, Microsoft runtime redistribution, complete corresponding GEOS source and library replacement, and the completeness of third-party notices.
