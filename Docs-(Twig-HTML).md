- The Style Inventory displays the code and an example of the components available in your project.
- To get to the Style Inventory, go to `/dev/inv/index.html` or `/dev/inv/` in a Craft 3 project.
- In Craft websites, the Style Inventory section is available based on a setting in your `.env` file. This allows you to turn it off in production environments.
- The Style Inventory is generated from settings in the `package.json`, `styleInventory.pages` object, and the `demo.ejs` files in component folders.
- Based on this code snippet:
    ```json
    {
      "globals": {
        "label": "Globals",
        "components": [
          "@colors",
          "header"
        ]
      }
    }
    ```
  - The URL for each page is generated using the key in the `styleInventory.pages` object. In the code above, the URL of this page would be `/dev/inv/globals.html`
  - In `components`, the item `@colors` will pull its code from WB Starter, from `_starter/style_inventory/defaults/colors.ejs`
    - Files in this directory shouldn‘t be edited, but they can serve as examples as to what can be done in `demo.ejs` files.
  - The `header` item will pull from the `_source/_components/header/demo.ejs` file.
    - This file can be changed as needed to fit your project.