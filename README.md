![Field testers wanted for Frame Cut List and Frame Workshop for SolidCraft. A labelled steel frame and its cut sheet.](assets/Frame-Tools-Field-Test.png)

# SolidCraft Frame Tools

**Field test 2** · Two companion plug-ins for producing saw schedules, labelling a frame in 3D and identifying laser parts in SolidCraft.

**[Download the field test](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/tag/field-test-2)** · [Supported features](SUPPORTED-FEATURES.md) · [Report a result](https://github.com/carl160269/solidcraft-frame-tools-testing/issues/new/choose)

This is a prerelease. Please start with an example or a copy of a design. Check measurements against approved drawings before ordering material or cutting. Labels add notes to the open design.

## Install both plug-ins

**Upgrading from Field Test 1?** Update both plug-ins together and approve the new versions. Refresh the lists, regenerate labels and export again. The new builds recognise centred double fishmouths on smaller tubes meeting larger rails at right angles.

| Download | What it does |
| --- | --- |
| [Frame Cut List 0.6.11](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Frame-Cut-List-0.6.11.zip) | Lists visible members and laser parts, summarises stock and manages 3D labels. |
| [Frame Workshop 0.2.11](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Frame-Workshop-0.2.11.zip) | Exports A4 PDF schedules, assembly illustrations and three CSV formats. |

1. Download the two named ZIPs above. Keep them zipped. GitHub's automatic source archives contain the documentation for this distribution repository.
2. Open **SolidCraft → Preferences → Plugins** and install each ZIP. Review the requested permissions. The panel uses model information, note controls and storage. Workshop reads geometry and uses the clock for the date.
3. Open **Weldments** and look for **Frame Cut List** and **Frame Workshop**. You can also find the exports under **File → Export**.

The same ZIPs are intended for Windows, macOS and Linux. Automated checks passed on Windows with SolidCraft 0.67.1. Please tell us which operating system and SolidCraft version you used.

## Example 1 · Five-minute frame check

Open the [example frame](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Example-Frame.sc) in SolidCraft. It measures 1000 × 600 mm over the outside corners and uses 40 × 40 × 3 mm SHS.

1. Open Frame Cut List and refresh visible members. Expect two 1000 mm pieces and two 600 mm pieces, all with opposed 45° mitres. The net length should be **3200 mm** with zero reviews.
2. Choose **Label members**. Check that each long member carries S01 and each short member S02. Run it again and check that there are still four labels.
3. Hide one short member and refresh. Expect **2600 mm**. Restore it, refresh and regenerate labels. Expect **3200 mm** again.
4. Export a PDF and the three CSVs with all four members visible. Compare the references, lengths and quantities with the examples below. Dates and job details may differ.

[Example PDF](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Example-Cut-List.pdf) · [Grouped cuts](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Example-Grouped.csv) · [Individual pieces](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Example-Pieces.csv) · [Material summary](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Example-Materials.csv)

## Example 2 · Industrial workbench

[Download the mixed-diameter workbench](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Industrial-Workbench-Mixed-Diameter.sc) · [PDF](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Workbench-Cut-List.pdf) · [Grouped cuts](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Workbench-Grouped.csv) · [Individual pieces](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Workbench-Pieces.csv) · [Material summary](https://github.com/carl160269/solidcraft-frame-tools-testing/releases/download/field-test-2/Workbench-Materials.csv)

This bench combines a mitred SHS perimeter, RHS joists, round shelf rails, gussets and drilled feet. It is a demonstration model with no load rating.

1. Leave all bodies visible and refresh the saw list. Expect **20 measured members totalling 18,080.92 mm**. The worktop and shelf boards are outside the saw list.
2. Choose **Label members**. Find the five Ø32 × 2 mm bearers beneath the shelf. All five should carry **S06**. Each end fits a Ø42.4 mm rail. The rails are 700 mm apart on centre, but the longest tips of each bearer span **672.18 mm**. Group totals use unrounded lengths.
3. Check the PDF and CSV outputs. Both ends of S06 should read **Fish Ø42.4**. The five **See drawing** flags are expected. All five lengths count towards the total, and the drawing supplies the cope detail.
4. Open **Laser parts**. Expect 12 parts in three groups: four 120 × 120 × 10 mm mounting plates with four Ø14 holes each, four 110 × 110 × 6 mm gussets and four 160 × 160 × 6 mm gussets. Check that the laser labels can be hidden or removed independently of the saw labels.

## Tell us how it went

Successful checks are useful too. [Open a field test report](https://github.com/carl160269/solidcraft-frame-tools-testing/issues/new/choose) with your platform, versions and results. We are especially interested in unusual mitres, coping, mounting plates and large frames. A measured part marked **See drawing** still contributes to stock length. An unmeasured review row does not.

Reports are public. Remove customer details, job numbers and private file paths. Share only examples you have permission to publish.

## Licence and credits

Copyright © 2026 Carl Barker. Original project work is available under [MIT](LICENSE-MIT) or [Apache 2.0](LICENSE-APACHE), at your option. See [credits and AI assistance](CREDITS.md), [third-party notices](THIRD-PARTY-NOTICES.md) and the [cJSON licence](cJSON-LICENSE.txt).
