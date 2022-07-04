# Info

Script for quickly importing and exporting item categories to/from JSON files.


# How to install

Run the following commands in-game:
- `/carpet scriptsAppStore ???`
- `/script download itemCategories.sc`


# Commands
- `/help` - Print usage.
- `/import <sourceFile> [<container>] [<shulkerFillLevel>] [<itemCount>] [<proportionalStackSize>]` - Imports item categories from JSON file. Reads files from *shared/categories/* directory. File should follow this structure:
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
`"categories"` and `"colors"` objects are optional, order doesn't matter. If `proportionalStackSize` is **true**, 16 stackables have their item counts adjust proportionally with the item counts of 64 stackables, useful if output signal strength matters.

- ```/export <destinationFile> <from_pos> <to_pos>``` - Exports item categories to *shared/categories/* directory as JSON file. Place items into shulker boxes and place shulker boxes down in a 1x1 row, with the first box at from_pos and the last box at to_pos. One category may stretch across multiple shulker boxes. Colors of shulker boxes are used to detect where categories start and end, however, colors may be reused. Only the box color changing matters to indicate the start of a new category, not which color is used or which colors have already been used. Set category names by renaming the boxes, note that if a category streches across multiple boxes, only the name of the first box of that category is used.
- ```/create_folders``` - Utility for creating the *shared/categories/* directory.

# Example Category Layouts

- [example_minimal.json](https://github.com/FIdoubleN/scarpet/blob/main/resources/itemCategories/example_minimal.json)
- [example_all_stackables.json](https://github.com/FIdoubleN/scarpet/blob/main/resources/itemCategories/example_all_stackables.json)