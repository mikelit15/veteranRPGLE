# Veteran registration on IBM i

Two RPGLE programs provide 5250 access to a veteran registration file. The inquiry program looks up an existing record by numeric ID and allows edits. The search program reads a surname index and pages through matching records.

## Follow a surname search in the source

Start with [VTLF01A](VTLF01A). Its two keys order the underlying records by last name and then first name. In [VTR110](VTR110), the surname from the display is used to position the file and read equal keys. `LoadSubfile` writes up to 13 entries per page, including an end marker when it reaches the end of the matches.

![Source definitions showing the physical file keyed by veteran ID, and the logical file over the same records keyed by surname and given name.](docs/screenshots/record-keys.png)

*The DDS definitions for the two access paths. Both refer to record format VREC.*

| Member | Purpose |
| --- | --- |
| [VTPF01](VTPF01) | Physical file containing IDs, names, dates, service fields, cemetery, and an image reference. |
| [VTLF01A](VTLF01A) | Logical file over `VTPF01` used by the surname search. |
| [VTD100](VTD100) / [VTR100](VTR100) | Inquiry display and RPG program. Enter an ID to retrieve a record. F1 writes field changes, F12 resets, and F3 exits. |
| [VTD110](VTD110) / [VTR110](VTR110) | Search display and RPG program. Enter a surname, then page through IDs, names, death years, and cemeteries. The program reads the surname field for filtering. |

## Prepare an IBM i test library

You need an IBM i system with DDS and ILE RPG compilation tools, a 5250 session, and test records. The repository contains six source members. Preserve their source columns when transferring them. The following example assumes a new test library called `VETTEST`, with the four DDS members in `QDDSSRC` and both RPG members in `QRPGLESRC`.

```cl
ADDLIBLE LIB(VETTEST)
CRTPF FILE(VETTEST/VTPF01) SRCFILE(VETTEST/QDDSSRC)
CRTLF FILE(VETTEST/VTLF01A) SRCFILE(VETTEST/QDDSSRC)
CRTDSPF FILE(VETTEST/VTD100) SRCFILE(VETTEST/QDDSSRC)
CRTDSPF FILE(VETTEST/VTD110) SRCFILE(VETTEST/QDDSSRC)
```

Two source requirements affect compilation. `VTR100` uses an additional keyed file, `RGPF00`, for the site label. Supply the site's matching file definition in the library list. `VTR110` starts with `**FREE` and also contains three fixed-form D declarations. Convert those declarations to free form in the test member before compiling it. See [IBM's fully free-form RPG rules](https://www.ibm.com/docs/en/i/7.5.0?topic=statements-fully-free-form).

Compile the prepared programs with `CRTBNDRPG PGM(VETTEST/VTR100) SRCFILE(VETTEST/QRPGLESRC)` and the equivalent command for `VTR110`. Once the objects build, call `VETTEST/VTR110` in a 5250 session. Enter a surname from the test file and press Enter. To edit one of those records, call `VETTEST/VTR100` and enter its ID. The update path writes directly to `VTPF01`.
