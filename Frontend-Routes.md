## HTML
* `Root`
  * `App`
    * `Search/Greeting Bar` (includes session forms)
    * `Nav Bar` (bonus feature with dropdowns)
    * `<Root Component>`
    * `Footer`

## Components to be rendered in Root Component area:

**/**
  * `BottlesContainer`
    * index view of `BottleCard` components

**/:userId/profile**
  * `ProfileContainer`
  * `UserBottlesContainer`
    * `BottleCard` components for bottles the current user added and/or rated
  * `RegionsContainer` displaying user's most-reviewed regions (Bonus Feature)

**/bottles/:bottleId**
  * `BottleContainer`
  * `ReviewsContainer`
  * `ReviewForm`

**/bottles/create**
  * `BottleForm`

**/bottles/:bottleId/edit**
  * `BottleForm` (accessible if current user created bottle)

**/distilleries/:distilleryId** (bonus feature)
  * `DistilleryContainer`
  * `BottlesContainer`
    * `BottleCard` components

**/regions/:regionId/** (bonus feature)
  * `BottlesContainer`
    * `BottleCard` components