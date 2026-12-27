# Zenodo DOI plan: three manuscript versions

## Recommended structure

Create **one Zenodo record with three versions**, rather than three unrelated records or three GitHub releases that each archive the entire current repository.

Zenodo versioning creates:
- one DOI for each specific published version; and
- one concept DOI representing the record across all versions and resolving to the latest version.

The target is therefore **three version-specific DOIs (V1, V2, V3), plus one concept DOI**. The concept DOI is not a fourth manuscript version.

Official documentation:
- DOI versioning: https://support.zenodo.org/help/en-gb/1/97
- Manage versions: https://help.zenodo.org/docs/deposit/manage-versions/
- Create an upload: https://help.zenodo.org/docs/deposit/create-new-upload/

## The three manuscript versions

### V1 — early manuscript

- Historical date: 2026-08-29 (SSRN posting date).
- File: `manuscript_ijet.pdf`
- PDF file metadata in the working archive indicates 2026-08-28; preserve that distinction in the description.
- Title on the PDF: *Closure and Curvature in Sparse Compensated Comparisons*.

### V2 — October SSRN revision

- Historical date: 2026-10-20 (SSRN record revision date).
- File: `SSRN_Main_Paper_v7_20261007.pdf`
- The manuscript PDF is dated 2026-10-07.
- Title: *What Do Finite Compensation Comparisons Reveal?*
- Existing SSRN record: https://doi.org/10.2139/ssrn.7363901 (SSRN abstract: https://ssrn.com/abstract=7363901).

### V3 — November JET manuscript

- Historical date: 2026-11-03 (JET submission date).
- File: `Manuscript_with_refined_figures_CHECK_BEFORE_UPLOAD.pdf`
- This is the clean 53-page manuscript. Do not upload the 61-page Editorial Manager system PDF, cover letter, highlights, or confidential editorial materials.
- Title: *What Do Finite Compensation Comparisons Reveal?*

## Publishing sequence

1. Sign in to https://zenodo.org.
2. Create a new upload. Upload **only the V1 PDF**; do not upload all three PDFs in the first version.
3. Set the resource type to **Publication → Preprint** (or the closest available manuscript/preprint type). Enter Yushang Cheng as the sole creator and add ORCID `0009-0001-3218-6423`, affiliation, title, abstract/description, and keywords.
4. Use the historical date of the version in the description. For the record's publication date, follow Zenodo's date definition and avoid presenting the later deposit date as the original SSRN posting date.
5. Save, review the preview, and publish. Copy the **V1 version DOI** and the **concept DOI**.
6. Open the published Zenodo record and choose **New version**. Import or replace the files so the new version contains **only the V2 PDF**. Update title/description and historical version information. Add the existing SSRN DOI as a related identifier only after checking that it identifies this same October PDF; do not claim the SSRN DOI identifies the JET manuscript. Publish and copy the **V2 version DOI**.
7. Create another **New version** from that same Zenodo record. Replace the file with **only the clean V3 manuscript PDF**. Update the description to identify the 2026-11-03 JET submission version. Publish and copy the **V3 version DOI**.
8. Add the three version DOIs and the concept DOI to the GitHub README. Cite a version-specific DOI when citing one exact manuscript; use the concept DOI only when referring generally to the evolving archive.

## Important distinction: Zenodo GitHub integration

The GitHub integration is designed around archiving GitHub **releases**. Each release can generate a new Zenodo version DOI, but each snapshot is an archive of the repository at that release. Since the current GitHub repository already contains all three PDFs, simply creating three releases now would cause each release archive to contain all three files. That is not the clean one-PDF-per-version archive intended above.

For this manuscript archive, the manual Zenodo version sequence above is preferable: each version DOI points to a record containing exactly the corresponding manuscript PDF. Do not enable the GitHub integration and publish releases until the release contents and desired archive structure are settled.

## Metadata / publication safeguards

- Do not upload the full Editorial Manager submission package, cover letter, reviewer reports, editorial correspondence, passwords, or submission credentials.
- Do not claim that V3 has been accepted or published by JET; it is a submitted manuscript version.
- Do not overwrite V1 or V2 when adding later versions.
- Do not write placeholder DOI strings into the README.
- A Zenodo DOI is registered only after the corresponding record/version is published.
