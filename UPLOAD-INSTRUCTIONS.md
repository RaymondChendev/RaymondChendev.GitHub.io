# Install the ME360 portfolio in your existing GitHub Codespaces repository

The package is a static site; no Node.js, build step, database, external CDN or API is required. It is not published.

## 1. Back up the existing repository
Open your existing repository in Codespaces. In its terminal, confirm you're at the root:
```bash
git status
git rev-parse --show-toplevel
```
Commit or otherwise back up any existing changes before merging. Do not delete your existing assignment folders.

## 2. Upload and merge
Download and extract the supplied ZIP on your computer. The ZIP contains the website files at its root. In the Codespaces Explorer, use Upload or drag the extracted files into the repository root. If uploading the ZIP instead, upload it to the repository root and use:
```bash
mkdir -p /tmp/me360-portfolio-import
unzip ME360-Engineering-Portfolio.zip -d /tmp/me360-portfolio-import
cp -rn /tmp/me360-portfolio-import/. .
```
The `-n` flag avoids overwriting existing files. Compare any duplicate files (especially README.md and index.html) and merge intentionally. If your existing Assignment-* folder names differ, either use the exact names listed below or update all corresponding links; GitHub Pages paths are case-sensitive. Preserve your existing Images, Files, and README.md. Remove the uploaded ZIP from the repo before committing so it isn't duplicated.

Expected structure:
```text
index.html
.nojekyll
README.md
UPLOAD-INSTRUCTIONS.md
assets/style.css
Assignment-1-Pen-Plotter/{index.html,README.md,Images/,Files/}
Assignment-2-2.5-DOF-System/{index.html,README.md,Images/,Files/}
Assignment-3-Mechanism/{index.html,README.md,Images/,Files/}
Assignment-4-Four-Bar-Mechanism/{index.html,README.md,Images/,Files/}
Assignment-5-Motor-Speed-Control/{index.html,README.md,Images/,Files/}
```

## 3. Preview privately before publishing
Run:
```bash
python3 -m http.server 8000
```
In the Codespaces Ports panel, open the forwarded port 8000 using its private preview. Verify the homepage, each project, images, videos, and downloads. Stop the server with Ctrl+C. Do not change the port visibility to public. You can also open index.html from the extracted folder directly.

## 4. Review privacy and grading evidence
The mechanism recording was cropped and shortened to remove the engraved identifier and account UI. Photos and video were re-encoded without source metadata; audio was removed. The data-only spreadsheets are regenerated from exported values. Instructor handouts and private emails are not included. The source CAD archives retain proprietary binary contents: inspect custom properties, configurations, annotations, sketches and motion studies locally in SolidWorks before making the repository public, because these were not verifiable with the tools used to assemble this package. Likewise review all pre-existing files already in your repository for student identifiers. If you cannot verify the CAD archives, keep them private and send them directly to your professor through the course's approved submission channel; remove public links to them. No results have been invented. Missing items and simulation limitations are explicitly identified on the project pages.

Add an author name only if you wish to share it. Do not add a student ID. If your professor needs the unredacted mechanism video, submit it through the university's private channel, not as part of public Pages.

## 5. Only when ready, commit and publish
The website package itself does not publish or change your GitHub repository. When you have completed the privacy review and wish to submit:
```bash
git status
git add index.html .nojekyll assets Assignment-* README.md UPLOAD-INSTRUCTIONS.md
git diff --cached --stat
git commit -m "Build ME360 engineering portfolio"
git push
```
In your repository on GitHub, go to Settings → Pages, choose Deploy from a branch, select the appropriate branch (usually main) and / (root), then save. Use the Pages URL GitHub displays. Your account/repository configuration may differ. Do not enable Pages until you are ready for that visibility. Check all pages from the resulting project URL, including video playback and file downloads.

## Evidence pending
- Pen plotter: G-code file and separate video if available.
- Mechanism: original skeleton screenshot/file, full clearance verification, private unredacted video if required.
- Four-bar tutorial: X/Y velocity exports, torque and force curves, verification at 600 rpm.
- Motor speed control: corrected vertical support forces, nonredundant model, verified complete cycle and competition record.
- Formal reports were not supplied; the project pages serve as the written portfolio narratives, supplemented by original calculations and sketches.
