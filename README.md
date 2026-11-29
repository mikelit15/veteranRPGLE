# Veteran registration on IBM i

A records clerk can look up a veteran by ID or find an ID by surname on a 5250 terminal. Two ILE RPG programs share the same registration records. The search displays names, death years, cemeteries and IDs, giving the clerk enough information to pick a record and open it in the inquiry program.

![Source definitions showing the physical file keyed by veteran ID, and the logical file over the same records keyed by surname and given name.](docs/screenshots/record-keys.png)

## One file, two ways to find a record

| Source members | What they do |
| --- | --- |
| [VTPF01](VTPF01) and [VTLF01A](VTLF01A) | IBM i Data Description Specifications (DDS) define the physical file keyed by veteran ID and a logical file keyed by last name and first name. Both expose the same record format, `VREC`. |
| [VTD110](VTD110) and [VTR110](VTR110) | The display accepts a surname. The RPG program positions the logical file on that key, reads matching entries, and writes up to 13 subfile rows per page, including an end marker when it reaches the last match. |
| [VTD100](VTD100) and [VTR100](VTR100) | The inquiry display retrieves one ID with its names, dates, service fields, cemetery, and a display link. F1 writes changes to the physical file. F12 resets the display and F3 exits. |

The terminal screens are DDS display files. The RPG source handles keystrokes and file access on the IBM i host. The inquiry program also reads a site label from `RGPF00`, a separate keyed file supplied at the installation.

## Inquiry screen and update behavior

The inquiry screen starts with a numeric record ID of up to six digits. Entering an existing ID causes `CHAIN` to position the physical file on that key and populate the detail fields. An unknown ID displays **Invalid Record Number**. Once a record is open, Enter leaves the clerk in the detail screen. F1 copies the edited first and last names, birth and death dates and years, war record, branch and cemetery back into `VREC`. F12 clears the ID and returns to lookup. [Inquiry display](VTD100) · [Update routine](VTR100)

There are more fields in storage than on that screen. The file has separate middle name and suffix fields, raw and cleaned service text, and an image reference. The F1 routine writes only the editable subset listed above. The inquiry program assigns a fixed IBM URL to its on-screen link, so opening this program does not retrieve a scanned card from the record's `VIMG` value. Dates and four-character year fields are stored separately. The source's field-validation calls are commented out.

## What survives a lookup and an F1 update

A surname hit supplies the six-digit ID used by the other program. For example, if two people share a surname and birth year, a clerk can note the ID alongside the cemetery and death year on the result row, leave search, and enter that ID in the inquiry. The ID is the physical record key, so changing the person's spelling through the inquiry makes the corrected spelling available through the logical surname index.

Three fields deserve attention when saving an older record. The physical file allows 75 characters for each raw war record and service branch, and 30 for the cemetery. The display fields accept only 40, 40 and 23 characters respectively. The RPG program assigns the stored values to those shorter display fields on lookup, then assigns them back on F1. Even a clerk editing only the surname can shorten a previously longer service description on that update. Viewing and leaving with F12 bypasses the F1 write. The separate cleaned service fields are outside this assignment list.

![Physical-file widths, inquiry-display widths and the corresponding F1 assignments from the DDS and RPG source.](docs/screenshots/inquiry-field-widths.png)

These are excerpts from the host source. The field widths and assignments can be inspected from a checkout. Exercising the update on a registration record requires an IBM i test library.

## Following a surname across pages

For a surname search the program positions the logical file with `SETLL`, then uses `READE` to read equal surnames in given-name order. The display defines both surname and first-name inputs, but the search routine uses the surname for its filter. Results show each record's numeric ID, surname, given name, death year and cemetery. Two people with the same names still have distinct IDs.

Page Down loads more matches into the subfile. Page Up repositions using saved keys and reloads earlier entries. At the end the program writes `** END OF SEARCH **` into a row and suppresses further Page Down requests. The subfile displays results and the separate ID inquiry performs edits. [Search display](VTD110) · [Paging procedures](VTR110)

## Try it in a test library

After compiling the six source members in an IBM i test library, call `VETTEST/VTR110` in a 5250 session and enter a surname from the test data. Open `VETTEST/VTR100` and enter one of the resulting IDs on its inquiry screen. For a source build, supply `RGPF00` and convert the three fixed-form declarations in `VTR110` for its `**FREE` source mode. [Test library and compilation commands](https://github.com/mikelit15/veteranRPGLE/blob/14ed047654e49f1b31ae3bc9df07770bfc2695d3/README.md) · [IBM's fully free-form RPG rules](https://www.ibm.com/docs/en/i/7.5.0?topic=statements-fully-free-form)
