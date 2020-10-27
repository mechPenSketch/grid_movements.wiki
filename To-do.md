# This Project
## Bugs to Fix
- [ ] Newly-created shapes are not re-adjusted to match snap settings.
 * Possible reason: set_shape(value) is not its set value.
- [X] `cell_width` and `cell-height` seem to return to default values when the project is run.
 * It seems to be because `set_grid_x(gx)` is called during the run, though `cell_width` is already set to default at the call.
 * That is because `set_cell_width(w)` cannot set it value when that step is reserved together with signal sent to the plugin.

## Minor Adjustments

## Features to Add

# This Wiki