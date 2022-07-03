# Info

<p>Script for quickly importing and exporting item categories to/from JSON files.</p>


# How to install

<p>Run the following commands in-game:</p>
- <p>```/carpet scriptsAppStore ???```</p>
- <p>```/script download itemCategories.sc```</p>


# Commands
<p>
```/help``` - Print usage.
```/import <sourceFile> [<container>] [<shulkerFillLevel>] [<itemCount>]``` - Import item categories from JSON file. Reads files from <em>shared/categories/</em> directory. File should follow this structure:
<b>
{
  "categories": ["Category 1", "Category 2", "Category 3", ...],
  "colors": ["color of category 1", "color of category 2", "color of category 3", ...],
  "items": [
    ["Item 1 of category 1", "Item 2 of category 1", ...],
    ["Item 1 of category 2", ...],
    ...
  ]
}
</b>
"categories" and "colors" objects are optional, order doesn't matter.
```/export <destinationFile> <from_pos> <to_pos>``` - Export item categories <em>shared/categories/</em> directory as JSON file.
```/create_folders``` - Utility for creating the <em>shared/categories/</em> directory.
</p>