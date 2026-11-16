The `!Config` section is used for general configuration of the `panacus` run. Please note that each YAML file can only have a single `!Config` section. `panacus` will quit with an error otherwise.

Current options:
- `output`: can be set to either `Txt`, `Html` or `Json` (default: `Html`) and will decide what the output format of the run is. In case `Txt` is selected a single txt-file will be outputted that is a concatenation of all of the individual analysis-tables. In case this output is made up of multiple tables, each section will be prefixed with a line `# <AnalysisName>-<RunningNumber>`. In case `panacus report --json` is run, the `--json` will take precedence over this option.

```yaml
- !Config
  output: Txt
```