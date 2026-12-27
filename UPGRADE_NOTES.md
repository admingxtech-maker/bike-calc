# BIKE CALC 1.1.0 upgrade notes

## Visual refresh
- Changed the dark header and orange styling to a clean white, soft-blue and blue-accent visual system.
- Updated dashboard cards and quick-action icon backgrounds to match the light design.

## Feature additions
- Dashboard now includes a current-month spending total.
- Trip estimator now also displays estimated cost per kilometre.
- Maintenance checklist selections are saved locally and restored when the screen is reopened or the app restarts.
- Settings screen can scroll on smaller devices.

## Build details
- Application ID remains `in.bikecalc.app`.
- Version code increased to 2 and version name to 1.1.0.
- No new permissions or network dependencies were added.

## Important calculation note
The dashboard average is calculated from the sum of the distances and litres entered in fuel records. For best results, enter distance travelled since the previous fill and the litres purchased for each corresponding record. A full-tank-to-full-tank method gives the most meaningful real-world mileage estimate.
