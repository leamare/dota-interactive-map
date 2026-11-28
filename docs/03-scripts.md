# Scripts and additional tools

Below is the list of useful `npm run` commands.

* `generatejson PATCH_TAG` - generates mapdata geoJSON files (to `assets/data`) based on the image for the selected patch (from `assets/img`). If `assets/data/PATCH_TAG/worlddata.json` exists, its grid bounds and dimensions are used; otherwise the current Dota defaults apply. The map-data image dimensions are checked before conversion. Outputs `ent_fow_blocker_node.json`, `elevation.json`, `no_wards.json`
* `build` - builds the application
* `watch` - runs watch mode
* `dist` - runs production build

## Partial routines

* `render` - renders HTML from template
* `markdown:help` - renders help page from markdown
* `preprocess:html` - HTML preprocessing