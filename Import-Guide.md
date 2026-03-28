## Collection Import

The Collection page has an Import button in the upper right, next to the '+ Add Card' button. 

### Supported Formats

This importer supports Moxfield, MTGO, or plain text card list. The input field parses lines individually, not as a group. This means that an input can have mixed formats, and will still import just fine.

The set code and collector number are optional but recommended. They let OpenMTG send the proper card printing to Scryfall, otherwise the card entered will be the default printing returned by Scryfall.

### Import Options

- Default Condition
Sets the condition for every card in the list. Options are NM, LP, MP, HP, and DMG. Defaults to NM.

- Mark all as Foil
If checked, every card in the import is flagged as foil. Useful when importing a foil-only list separately.

### After-Import

OpenMTG looks up each line against Scryfall. Large lists may take a moment due to rate limiting. When complete, the modal shows:

- Cards Imported
How many lines were successfully added to your collection

- Skipped
How many lines failed, highlighted in red if any

Any lines that could not be imported are listed individually so you can correct and re-import them
