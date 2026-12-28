# Bamboo Studio Addon

**Spot the layers where a print could tip or break loose.** A cat’s tail may print on a tiny patch of support for dozens of layers before joining the body. The finished cat looks stable, but the tail can fall off halfway through.

Bamboo Studio Addon checks an editable 3MF layer by layer, adds support where needed on a copy, then uses your installed Bambu Studio to reslice it. See the new support paths and compare time and filament costs before you print.

[**Download for Windows x64**](https://github.com/shuaigejiushizhu-png/Bamboo-Studio-Addon/releases/latest) · [Quick start](#quick-start) · [Before and after](#support-comparisons) · [Limits](#limits-and-feedback) · [License](LICENSE.md)

**v1.1.2** · English and Simplified Chinese · Portable · Free for non-commercial use  
Requires **Bambu Studio** installed separately on Windows x64. Analysis runs locally. No Python installation, AI account or printer connection required.

![English workbench showing support settings, estimated print time and filament changes, added supports in purple and the selected part’s stability chart](assets/overview-v1.1.0-en.png)

*Example plate in the v1.1.0 English workbench. Light blue shows existing or shared support paths. Bright purple highlights added paths.*

## What you can check before printing

1. **Find the weak moment.** Drag the layer slider to see how the estimated center of mass moves relative to the base and supports already in place. Open **Islands** for features that start separately. Check these even if the whole part is green.
2. **See what changed after slicing.** A painted mark asks Bambu Studio for support. The slicer decides where the branches go. **Paint supports** adds targeted marks and reslices the copy. Inspect the new paths in **Support edits** and the estimated contact beneath isolated features in **Islands**.
3. **Decide whether the change is worth it.** Compare the original plate, the change and the combined estimate for time and filament. Open **Time breakdown** to see where time went. Export an editable 3MF copy when you are satisfied. Your input file stays intact.

## Which setting should I try?

Start with **Keep original (if unsure)** under **Support settings**. Then choose the lowest level of **Prevent tipping** that addresses the problem. Each level builds on the previous one.

| What you see | Try | What changes |
| --- | --- | --- |
| Little bed contact | **1 · Local brim** | Adds or widens a brim on selected parts. Inspect the sliced first layer for nearby parts and plate edges that limit the brim. |
| Weak first layer | **2 · Reinforce** | Can widen the brim further and slow the first layer. With **Keep original**, support wall and gap settings stay as they were. |
| An isolated feature or a tall, narrow section | **3 · Paint supports** | Adds support paint where needed and checks the resliced paths. With **Keep original**, only parts that already have supports enabled are eligible for paint. |

**Support removal.** Tight, standard and easy-release settings account for layer height and material. A wider gap can make removal easier but leave a rougher underside. Review small islands after changing the contact settings, especially with PETG.

**Surface and motion.** Use **Surface quality** for overhangs, outer walls and top surfaces. **Slow down tall, thin parts** is a separate option, off by default. Check the time estimate before enabling it.

## Quick start

1. **Prepare the project.** Open Bambu Studio once and configure your printer and nozzle. Set the actual material for each object and select the base process and layer height. Save a backup of the editable 3MF.
2. **Launch the app.** Extract the entire Windows x64 ZIP to a writable folder. Run `BambooStudioAddon.exe` and leave its console open. If prompted, locate `bambu-studio.exe`. The workbench opens in your browser. Switch languages in the top bar.
3. **Import 3MF.** Use a trusted project without post-processing scripts. Choose a single-material plate set to print by layer, then choose your settings. If automatic calculation is off, click **Calculate selection**.
4. **Review and export.** Use **Compare original** and the layer slider. For multiple plates, use **Save plate** for individual settings or **Batch** for one setup across the project. Export a copy and reopen it in Bambu Studio.
5. **Slice again before printing.** Check the printer, filaments, first layer, support placement and removal clearance. **Reinforce** and **Paint supports** can change first-layer speeds across every plate in the copy. The app never starts a print.

## Support comparisons

These GIFs compare slicer previews. Viewing angles and layers may differ slightly. Captions are in Chinese.

### Cat tail · Before it joins the body

Follow the tail from its first independent layers to the point where it meets the body. Look for support under the base of that separate section.

![Comparison of the support beneath the separate start of a cat tail](assets/03-cat-tail-v2.gif)

### Back cannon · Tall, narrow parts

Compare the extra bracing along the tall sections. Similar parts can end up with different support paths, so inspect each one.

![Support paths on the back cannon plate before and after reinforcement](assets/02-back-cannon-v2.gif)

### AC06 · A small local feature

Look at the paths immediately below the feature. A nearby branch may still leave the underside exposed.

![AC06 support paths before and after local reinforcement](assets/01-ac06-v2.gif)

## Limits and feedback

- **Risk colors are estimates.** The app cannot measure real bed adhesion, nozzle strikes, vibration or support strength. Green parts can still fail. The GIFs show slicing results and do not establish a print success rate.
- **Extra analysis takes time.** Testing alternative support paths can require several local slices. Complex plates may take longer to analyze than a single slice in Bambu Studio. Time and filament figures are slicer estimates.
- **Compatibility varies.** Check the result on your printer, material and Bambu Studio version. Keep private models, device IDs and the `local` folder out of issue reports. Include the app version, printer model, filament, layer height, affected layers and steps to reproduce.

## What's new in v1.1.2

**Support settings**, **Prevent tipping** and **Surface quality** stay available after slicing and when you reopen a saved analysis. This fixes a v1.1.1 issue that replaced the three menus with older comparison cards and could incorrectly show “Result missing”.

Extract the new ZIP into a separate folder. To keep saved analyses, close both versions and copy the old `local` folder into the new installation before first launch. Keep the old folder as a backup. Do not merge two existing `local` folders.

Find the running version in the top bar. Open **Creator** for GitHub, Douyin and a QR code. **Check for updates** queries GitHub only on request, without sending models or analysis records. A download button appears only for a newer stable Windows x64 ZIP. Installation stays manual. Slicing rules are unchanged.

## Use and sharing

Bamboo Studio Addon is an independent project by [shuaigejiushizhu-png](https://github.com/shuaigejiushizhu-png). It works with Bambu Studio and is unaffiliated with Bambu Lab.

The proprietary part is closed source. Individuals and organizations may download, extract, install, run and back up the portable edition for non-commercial use free of charge. **Paid printing and paid printing services are prohibited**, including preparing paid orders in the app. Other commercial use is not authorized.

Share only the [official release page](https://github.com/shuaigejiushizhu-png/Bamboo-Studio-Addon/releases) free of charge. Reposting, mirroring or forwarding the package is not authorized. See the [full license in Chinese](LICENSE.md). Third-party licenses take precedence within their scope and statutory rights are preserved.

The ZIP includes third-party notices and license texts. Review is still pending for the provenance of the support paint encoding implementation and AGPL scope, Microsoft runtime redistribution, complete corresponding GEOS source and library replacement, and the completeness of third-party notices.
