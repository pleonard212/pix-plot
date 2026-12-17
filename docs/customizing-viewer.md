# Customizing Viewer Settings

Nearly all aspects of the viewer are customizable by editing HTML, JavaScript, or WebGL code, but we provide an easy way to adjust some settings. These are specified in the `viewer` section of `output/data/manifest.json`. To see the effect of different choices quickly, you can edit that section and refresh your browser, but processing the images again will replace it.

To persist your choices, copy any values you want to keep into a standalone settings file:

```json
{
  "initial_layout": "alphabetic",
  "cluster_border_color": "red",
  "lasso_border_color": "#eab755",
  "border_width": 0.3
}
```

...and then specify this file when you're (re)building future pixplots:

```bash
pixplot --images "path/to/images/*.jpg" --viewer_settings "path/to/my-settings.json"
```

Invalid values are ignored, with a warning in your browser's developer console.


| *Setting*                | *Description*                                                                   | *Default*           |
| ------------------------ | ------------------------------------------------------------------------------- | ------------------- |
| **initial_layout**       | first layout shown when the viewer opens                                        | `"umap"`            |
| **cluster_border_color** | border color of images belonging to a cluster when you hover over its thumbnail | `"#ffffff"` (white) |
| **lasso_border_color**   | border color of images selected with the lasso                                  | `"#eab755"` (gold)  |
| **border_width**         | border width, as fraction of an image's size (0 to 1)                           | `0.15`              |

Colors can be any CSS color, such as `"red"`, `"#ff0000"`, or `"rgb(255, 0, 0)"`. Colors that contrast with most of your images, such as `"red"` or `"cyan"`, could make cluster members easiest to see.

The available values for **initial_layout** are:

| *Layout*        | *Description*                                       | *Requires*               |
| --------------- | --------------------------------------------------- | ------------------------ |
| **alphabetic**  | grid sorted by filename (unless `--shuffle` is used)|                          |
| **umap**        | similar images appear near each other               |                          |
| **grid**        | the umap layout, 'gridified' by RasterFairy         |                          |
| **categorical** | images grouped into boxes by category               | a `category` column      |
| **date**        | images arranged in a timeline                       | a `year` column          |
| **geographic**  | images placed on a map                              | `lat` and `lng` columns  |
| **custom**      | images placed at coordinates you provide            | `x` and `y` columns      |

See [Adding Metadata](../README.md) for the metadata file format.

If you specify a layout your data doesn't support, the viewer opens with **umap** instead.

Plots built with older versions of PixPlot don't have a viewer section. To add one:

1. Update the plot's viewer code by running `pixplot --copy_web_only` in the folder that contains your output folder. This replaces the viewer's files but leaves your images and data untouched. 
2. Add the viewer section shown above to `output/data/manifest.json`, for example just after the ``"initial_layout"`` line. Make sure it ends with a comma, like the other entries.
