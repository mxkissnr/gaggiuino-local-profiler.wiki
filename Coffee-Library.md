> **Language:** **English** | [Deutsch](Coffee-Library-de)

# Coffee Library

The **Bibliothek** tab in the top navigation opens the library. The **☕ Bibliothek** shortcut button in the annotation panel jumps there directly.

## Beans

Store coffee beans with:
- **Name** — used for autocomplete in the annotation field
- **Roaster** — optional
- **Roast date** — auto-fills the annotation field when a matching bean is selected and the field is empty
- **Notes** — free text

Saved beans appear as autocomplete suggestions in the **Coffee / Bean** annotation field. Selecting a matching entry auto-fills the roast date if the field is empty.

## Grinders

Store grinder names for quick selection in the **Grinder** annotation field.

## Storage

The library is saved to `/data/coffee_library.json` and persists across add-on updates and restarts.

## Field limits (server-side)

| Field | Max length |
|---|---|
| Name | 200 characters |
| Roast date | 10 characters |
| Notes | 1000 characters |
