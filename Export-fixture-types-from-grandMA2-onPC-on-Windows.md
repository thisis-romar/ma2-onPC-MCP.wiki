# Export fixture types from grandMA2 onPC on Windows

**Scope:** grandMA2 onPC 3.9 on Windows, using a disposable offline copy. This guide was checked against the MA Lighting 3.9 manual. The command example and exact Windows folder have not been tested on onPC 3.9.60.50.

## Identify a fixture type

1. Save a separate offline copy of the show. Do not join a live console session or change the production patch.
2. Open **Setup → Patch & Fixture Schedule → Fixture Types**. Record the **fixture type ID**, manufacturer, model, exact mode, and DMX footprint. If the type has multiple instances, record the instance count too. The type ID is not a patched fixture ID or a DMX address.
3. To browse the library instead of the show’s current types, open **Add Fixtures → From Library** in the Fixture Wizard. Choose the drive and filter by manufacturer or fixture name. The library entry may differ from the copy in your show if someone changed it locally.

## Export one type

1. Use the **Backup** menu to check the currently selected drive. Choose your intended drive before exporting. Return to the offline copy’s **Patch & Fixture Schedule** / Edit Setup context.
2. Use `FixtureType` as the object keyword for **one** type. This is a documentation-derived example; replace `1` with the type ID you recorded and use a new filename:

```text
Export FixtureType 1 "pilot-fixture-type"
```

3. MA Lighting documents `FixtureType` exports in the selected drive’s **library** folder. On a prepared USB drive, check `gma2\library`. On the Windows internal drive, open `%ProgramData%\MA Lighting Technologies\grandMA` in File Explorer and check the installed version’s data tree for `library`. The manual shows an older versioned onPC path for general exports; do not assume that example path is exact for your installation. If you cannot find the XML, recheck the selected drive and the console’s export feedback before retrying.
4. Match the new XML file to the type and mode you intended. If a round-trip check is useful, import it into a disposable offline test show and compare the model, mode, footprint, and instances. Do not use an overwrite option for this test.

## Share only what is needed

Start with the manufacturer, model, and exact mode in plain text. Share fixture type XML only if you are authorized to share it and have agreed on a private transfer method. Do not upload a show file, patch, customer identifiers, or a proprietary library to this public Wiki. A fixture type describes capabilities; a separate expected grouping or preset example helps test remapping behavior.

## Sources

- [MA Lighting: Anatomy of a Fixture Type](https://help.malighting.com/grandMA2/en/help/key_adv_fixture_anatomy.html)
- [MA Lighting: Adding fixtures to the show](https://help.malighting.com/grandMA2/en/help/key_patch_add_fixtures.html)
- [MA Lighting: FixtureType keyword](https://help.malighting.com/grandMA2/en/help/key_keyword_fixturetype.html) and [Export keyword](https://help.malighting.com/grandMA2/en/help/key_keyword_export.html)
- [MA Lighting: Export and Import](https://help.malighting.com/grandMA2/en/help/key_export_and_import.html)
