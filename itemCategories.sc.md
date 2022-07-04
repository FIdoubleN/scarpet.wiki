# Info

Script for quickly importing and exporting item categories to/from JSON files.


# How to install

Run the following commands in-game:
- `/carpet scriptsAppStore ???`
- `/script download itemCategories.sc`


# Commands
- `/help` - Print usage.
- `/import <sourceFile> [<container>] [<shulkerFillLevel>] [<itemCount>]` - Import item categories from JSON file. Reads files from *shared/categories/* directory. File should follow this structure:
```JSON
  {
    "categories": ["Category 1", "Category 2", "Category 3", ...],
    "colors": ["color of category 1", "color of category 2", "color of category 3", ...],
    "items": [
      ["Item 1 of category 1", "Item 2 of category 1", ...],
      ["Item 1 of category 2", ...],
      ...
    ]
  }
```
"categories" and "colors" objects are optional, order doesn't matter.

- ```/export <destinationFile> <from_pos> <to_pos>``` - Export item categories to *shared/categories/* directory as JSON file. Place items into shulker boxes and place shulker boxes down in a 1x1 row. One category may stretch across multiple shulker boxes. Colors of shulker boxes are used to detect where categories start and end, however, colors may be reused. Only the color changing to start a new category matters, not which color is used or which colors have already been used.
- ```/create_folders``` - Utility for creating the *shared/categories/* directory.

# Example Category Layouts

- [example_minimal.json](https://github.com/FIdoubleN/scarpet/blob/main/resources/itemCategories/example_minimal.json)
- [example_all_stackables.json](https://github.com/FIdoubleN/scarpet/blob/main/resources/itemCategories/example_all_stackables.json)