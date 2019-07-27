## HTML
* `Root`
  * `App`
    * `Search/Greeting Bar`
    * `Nav Bar`
    * `<Root Component>`
    * `Footer`

## Components to be rendered in Root Component area:

**/**
  * Hero Image 
  * `SliderWindow` components
    * `BottleCard` components (2-4 depending on window size)

**/signup**
  * `SessionForm`
  
**/login**
  * `SessionForm`

**/profile**
  * `ProfileContainer`
  * `UserBottlesContainer`
    * `BottleCard` components for bottles the current user added and/or rated
  * `RegionsContainer` displaying user's most-reviewed regions (Bonus Feature)

**/bottles**
  * `BottlesContainer`
    * index view of `BottleCard`components

**/bottles/:bottleId**
  * `BottleContainer`
  * `ReviewsContainer`
  * `ReviewForm`

**/bottles/add_bottle**
  * `BottleForm`

**/bottles/edit_bottle**
  * `BottleForm` (accessible if current user created bottle)

**/distilleries/:distilleryId**
  * `DistilleryContainer`
  * `BottlesContainer`
    * `BottleCard` components

**/regions/:regionId/**
  * `BottlesContainer`
    * `BottleCard` components