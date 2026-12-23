<p align="right"><b>English</b> &nbsp; / &nbsp; <a href="README.tr.md">Türkçe</a></p>

<img src="assets/cover-en.png" width="100%" alt="Converto — One ring. Every revision.">

<p align="center"><strong>Compare cuts, pull frames and convert media straight from File Explorer or Finder.</strong></p>

<p align="center">
<a href="https://github.com/itsenesyalcin/Converto/releases/download/ring-settings/Converto-Windows.exe"><img src="assets/win.png" width="31%" alt="Windows x64 · Converto-Windows.exe"></a>
<a href="https://github.com/itsenesyalcin/Converto/releases/download/ring-settings/Converto-macOS-Apple-Silicon.dmg"><img src="assets/arm.png" width="31%" alt="Mac · Apple Silicon · Converto-macOS-Apple-Silicon.dmg"></a>
<a href="https://github.com/itsenesyalcin/Converto/releases/download/ring-settings/Converto-macOS-Intel.dmg"><img src="assets/intel.png" width="31%" alt="Mac · Intel · Converto-macOS-Intel.dmg"></a>
</p>

**Mac preview builds** · Both target macOS 13+. Neither has been tested on a physical Mac. They lack Apple Developer ID signing and notarization, so macOS may block launch.

## Start with one shot

Select a clip in your file manager. Press <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>Q</kbd> to open the **action ring**. On Mac, use **Control**. Choose a segment or press its key. The ring adapts to videos, photos, mixed selections and folders with nothing selected. Press <kbd>Esc</kbd> to go back or close it.

1. **Pull a frame.** Press **F**, choose a frame by number and press **S**. Frame 42 of `SHOT_03.mp4` becomes a PNG such as `SHOT_03_kare_42.png`.
2. **Check a revision.** Select two cuts, reopen the ring and press **C**. Pause with **Space**, step with **← / →** and drag the wipe across the shot.
3. **Send the comparison.** Put the preferred cut first. Choose **Export → Save MP4** to share both cuts side by side. You can include audio from the first video.

## Compare 2–20 files

Drag one card onto another to swap positions. Click a filename to enlarge its image. Edit the labels to say *Before* and *After* without renaming anything on disk.

| Selection | Review | Export |
| --- | --- | --- |
| Videos | Play in sync, toggle looping or step frame by frame on the shared timeline. | Side-by-side MP4 |
| Photos | Put two versions over each other and drag the wipe to inspect a retouch. | PNG comparison |
| Videos and photos | Check a render against a still reference. | Review only |

**Difference view** lets you reorder or hide layers. Select a layer, nudge it with the arrow keys and scale it with **+ / −**. Press **0** to reset alignment. Use **Fit** to see the full frame. **Fill** may crop edges.

The MP4 rebuilds the grid from the source clips. It does not record the wipe or difference layers. Clips at different frame rates can show different frame numbers at the same time.

## Prepare your media

Conversions create new files in the source folder.

| Task | Result |
| --- | --- |
| Prepare an edit or a review copy | Choose MOV with Apple ProRes 422 for editing or MP4 with H.264 for review. ProRes files can be large. |
| Remove audio | Save a silent MOV or MP4. Some inputs require re-encoding. |
| Convert stills | Choose JPEG, PNG, TIFF or HEIC where supported by the selection and system. Use PNG for transparency. |
| Extract frames and shots | Save the first, last or a numbered frame. Scan a single clip for cuts, review the thumbnails and save one PNG per selected shot. Detection may miss cuts. |
| Trim a clip | Set the start and end. Check the range with playback and looping on Windows or frame and time fields on Mac. |
| Reach four seconds | Press **4** on a 3.2-second clip to add 0.8 seconds of held footage or black. This works on clips shorter than four seconds. |

### Organize a project

- Clear the selection to create a folder, open a path or move files from Downloads. Preview the ten most recent downloads and move only the ones you choose into the open folder.
- Group related cuts in a new folder or batch rename them with a common name and sequence numbers.
- Open a shared path, revisit recent network projects and mark favorites with the heart. Local folders stay out of this history.

> **Check linked media first.** Moving or grouping changes file locations. Batch renaming changes filenames on disk. Your editing project may need to relink the media.

## Customize the ring

Right-click Converto in the Windows system tray or open its Mac menu bar icon. In **Settings → Ring segments**, hide any of the 13 main tools and choose **Save**. The remaining segments redistribute. Choose **Defaults → Save** to restore them.

| Setting | What it controls |
| --- | --- |
| Preview | Source, 540p, 720p, 1080p or 2160p per video, starting with the next comparison. Smaller clips stay at their original size. |
| MP4 canvas | 1280 × 720, 1920 × 1080 (default) or 3840 × 2160 for the entire grid. Preview at 720p and export at 4K. |
| F9 and clip endings | Small, normal or large preview panel. Freeze the last frame or append black when extending clips. |
| Folders and notifications | Set a suggested folder name and toggle success notifications. Disable new network history entries without deleting old ones. |

<details>
<summary><b>Automatic previews and shared drives</b></summary>

Windows defaults to Auto. It targets Source for 1–4 videos, 1080p for 5–8, 720p for 9–12 and 540p for 13–20. Mac defaults to Source.

Windows uses mapped drives and tracks network project folders. On Mac, map Y, A and Z to your own SMB shares in Settings. These fields start empty. Mac records eligible projects when you open the ring or a path through Converto. You still need network access and folder permissions.

</details>

## Keyboard shortcuts

| Context | Keys in order | Actions in order |
| --- | --- | --- |
| File manager | **Ctrl + Shift + Q** · **F9** | Action ring · Quick preview (hold on Windows, toggle on Mac, sometimes with Fn) |
| Ring | **D** · **F** · **T** | Convert · Frame tools · Trim |
| Ring | **C** · **G** · **4** | Compare · Group · Extend to four seconds |
| No selection | **K** · **Y** · **İ** (Mac **I**) | New folder · Open path · Move from Downloads |
| New folder | **1** · **2** · **3** · **Enter** | FROM_AI · TO_AI · Date (YYMMDD) · Confirm name |
| Frame picker | **Number** · **S** | Go to frame · Save PNG |
| Comparison | **Space** · **← / →** · **L** | Play or pause · Step one frame · Loop |
| Comparison | **B** · **F** | Toggle info · Fit or fill |
| Difference | **Arrows** · **+ / −** · **0** | Align layer · Scale · Reset alignment |
| Windows | **Ctrl + Shift + F10** · **Ctrl + Shift + F11** | Favorite projects · Open path |

## Installation and requirements

**Windows x64** — Run `Converto-Windows.exe` and let the first launch unpack components and download the media engine. Keep Microsoft Edge installed for comparisons. A minimum Windows version has not been specified.

**Mac · macOS 13+ target** — Open **Apple menu → About This Mac**. Choose Apple Silicon for an M-series chip or Intel for an Intel processor. Open the DMG, drag Converto into Applications and launch it. Finder may request Automation permission to read your selection. You can also open the ring from the menu bar.

Have an internet connection ready for setup. FFmpeg handles media processing. Mac checks for a suitable local copy before downloading one. Launch, permissions and encoding remain unverified on physical Macs.

## FAQ

<details>
<summary><b>Why does a comparison take time to open?</b></summary>

Some clips need playable copies. Try 720p for a large selection, then switch back to Source and reopen the comparison for fine detail.

</details>

<details>
<summary><b>Do I need Adobe Media Encoder?</b></summary>

FFmpeg covers the basic tools. For optional Adobe workflows, open Media Encoder setup from the icon menu. Assign QuickTime / Apple ProRes 422 to the AME-Gelen watch folder and H.264 to AME-MP4. Set each destination to its own Output subfolder.

</details>

<details>
<summary><b>Why is a tool missing?</b></summary>

Check the selection and the visible ring segments. For folder tools, clear the selection. For an MP4 comparison, select only videos.

</details>

### Known limits

Some HDR files and custom color profiles may be unsupported. Check critical color and transparency against the source. Performance depends on the number and resolution of clips and the computer running them.

## Release notes

This update adds visibility controls for 13 ring segments, separate preview and MP4 sizes, and preferences for F9, clip endings, folders, notifications and network history. Mac users can configure drive mappings.

[Full release notes and files](RELEASE.md)
