# Veteran registration on IBM i

A records clerk can look up a veteran by ID or find an ID by surname on a 5250 terminal. Two ILE RPG programs share the same registration records. The search displays names, death years, cemeteries and IDs, giving the clerk enough information to pick a record and open it in the inquiry program.

![Source definitions showing the physical file keyed by veteran ID, and the logical file over the same records keyed by surname and given name.](docs/screenshots/record-keys.png)

## One file, two ways to find a record

| Source members | What they do |
| --- | --- |
| [VTPF01](VTPF01) and [VTLF01A](VTLF01A) | IBM i Data Description Specifications (DDS) define the physical file keyed by veteran ID and a logical file keyed by last name and first name. Both expose the same record format, `VREC`. |
| [VTD110](VTD110) and [VTR110](VTR110) | The display accepts a surname. The RPG program positions the logical file on that key, reads matching entries, and writes up to 13 subfile rows per page, including an end marker when it reaches the last match. |
| [VTD100](VTD100) and [VTR100](VTR100) | The inquiry display retrieves one ID with its names, dates, service fields, cemetery, and image reference. F1 writes changes to the physical file. F12 resets the display and F3 exits. |

The terminal screens are DDS display files. The RPG source handles keystrokes and file access on the IBM i host. The inquiry program also reads a site label from `RGPF00`, a separate keyed file supplied at the installation.

## Try it in a test library

After compiling the six source members in an IBM i test library, call `VETTEST/VTR110` in a 5250 session and enter a surname from the test data. Open `VETTEST/VTR100` and enter one of the resulting IDs on its inquiry screen. For a source build, supply `RGPF00` and convert the three fixed-form declarations in `VTR110` for its `**FREE` source mode. [Test library and compilation commands](https://github.com/mikelit15/veteranRPGLE/blob/14ed047654e49f1b31ae3bc9df07770bfc2695d3/README.md) · [IBM's fully free-form RPG rules](https://www.ibm.com/docs/en/i/7.5.0?topic=statements-fully-free-form)
