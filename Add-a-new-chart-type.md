# Adding a new chart type

## Outside ParaChart

### 1. Add the new chart type to the manifest schema in `ParaManifest`
  - a. Add the name of the chart type to the manifest JSON schema in the file `./schema/manifest.schema.json`. The relevant field is `$defs.dataset.properties.type.enum`
  - b. Run `npm run build:types`. This converts the manifest JSON schema into the TypeScript file `./lib/manifest.ts`, which contains type definitions for all the manifest types. Note that this must 
  - c. Add the chart to its appropriate family in `CHART_FAMILY_MAP` in `./lib/chart_types.ts`. The only rule with chart families at the moment is that every chart type member of a family must be able to use the same datasets (e.g. bar charts and lollipop charts can use the same datasets, so they are in the same family). It may be necessary to add a new family for the new chart type. (TODO @simonvarey: Document how to add a new chart type family).
  - d. Build the module with `npm run build` and then publish it.
### 2. Add chart type to `Jimerator`
  - see https://github.com/fizzstudio/jimerator/issues/7
### 3. Upgrade relevant modules in `ParaModel`
### 4. Add chart type summaries in `ParaSummary`
  - TODO (@simonvarey): add details
### 5. Add example manifests in `chart-data`
  - See [this](https://github.com/fizzstudio/ParaCharts/wiki/Add-a-new-story#in-chart-data) for details

## In ParaChart

### 6. Set up rendering for the new chart type
  - TODO: add details
### 7. Set up keyboard nav for the new chart type
  - TODO: add details
### 8. Set up highlighting for the new chart type
  - TODO: add details
### 9. Set up narrative tours for the new chart type
  - TODO: add details
### 10. Set up sonification for the new chart type
  - TODO: add details
### 11. Set up popups for the new chart type
  - TODO: add details
### 12. Set up annotations for the new chart type
  - TODO: add details
### 13. Set up animation for the new chart type
  - TODO: add details
### 14. Set up chord mode for the new chart type
  - TODO: add details
### 15. Set the color palette type for the new chart type
  - TODO: add details
### 16. Add api methods for the new chart type
  - TODO: add details
### 17. Rebuild stories in `ParaChart`
  - See [this](https://github.com/fizzstudio/ParaCharts/wiki/Add-a-new-story#in-paracharts) for details