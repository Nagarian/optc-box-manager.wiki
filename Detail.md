# Detail

Now that's your collection have been replicated into OPTC-BM, you'll certainly want to edit the detail of your unit adjust their special level, support, potentials... That's only a few parts of what you will find on this page! To access it, just go with your box and click on the unit you want.

NB: if you prefer watching video to learn how to edit your unit, please check out this official one: [Edit your unit progression ?](https://www.youtube.com/watch?v=N9NX-BYk5bI&t=63s)

## The interface

Detail is composed with 2 sections: Recapitulative box and Tracking section.

You can also find two special buttons, the first one `See on OPTC-DB`, as its name implied it, let you see the full information available on the Database directly like swapping, ATK/HP/RCV statistics, Cost ...
The second one is `[Delete]`, this button will allow you to remove completely the unit from your box, **this is a one-way operation**. When you confirm you will not be able to undo it!

On the detail page, (apart Delete) you can make all the modifications you want **none of them will be saved until you click on the ![Confirm button](images/icons/validate.png "Confirm button")**. If you click outside of the popup or on the ![Cancel button](images/icons/cancel.png "Cancel button") all the modifications will be discarded!

## Recapitulative box

Located at the top of the page, you can find basic information about your unit like:

- his name
- his game ID
  - there is a known issue where global exclusive units (i.e.: Kung-fu Luffy) don't have the right unit ID or are only available with their japan ID, sorry for the inconvenience
- his rarity and where you can find him
- his classes
  - dual units show their classes as :

```text
  [Unit #1 - class #1] [Unit #2 - class #1]  [Combined - class #1]
  [Unit #1 - class #2] [Unit #2 - class #2]  [Combined - class #2]
```

- its current tracked statistics level progression
  - they are real-time updated from your modification in the tracking section
  - Rainbow status is also computed like on the game (based above Limit Break Level, Potentials maxed out and Key unlocked)

![Recapitulative box](images/details/Recap-box.jpg "Recapitulative box")

## Tracking section

This section is composed of collapsible panels, one for every statistic available for tracking from this list:

- Special Level
- Cotton Candies
  - ATK
  - HP
  - RCV
- Limit Break level
  - when the unit has **Captain Ability** amelioration, you are also informed about its current and max state
  - when the unit has locked **Sailor Ability**, they will appear as greyed until you gain them following the LB level
  - you can click on the little icons (socket/special/sailor...) to update the level at the corresponding level
  - when you key unlocked the unit, the color of the limit break is updated to red like in the game
- Potentials Abilities level
- Support level
- Pirate Festival
  - Special Level
  - Ability Level
- Evolution (see below for more details)

> Concerning the tracking of Pirate Fest Ability level and Special an issue is open and should be completed when we will understand how they worked! So probably when they will be available on global. You can subscribe to [this issue](https://github.com/Nagarian/optc-box-manager/issues/49) to be warned when they will be released.

As you can notice, `Unit Level` and `Sockets` are not present into this list. The main reason behind this decision is driven by the unecessity for the authors of the application to track them. Indeed, nowadays it's pretty easy to maxed out the level as needed or filled up/replaced sockets as required. In addition, there resources (books, turtle, ) are all stackable compared to cotton candy.

However, if you feel we are wrong and we should change our mind please get in touch, we are open to suggestions/ideas!😉

![Edit unit detail demo](images/details/edit-details.gif "Edit unit detail demo")

### Evolution

When a unit can evolve or super-evolve, you will find the corresponding panel on his detail page. On it, you will be able to choose between its different available evolutions and when you click on the desired one, the evolution is applied. Here are some tips:

- if you click by mistake or "just to see", you can still click on ![Cancel button](images/icons/cancel.png "Cancel button"), the modifications will be discarded as the evolution
- on the game, some evolution resets the special level of the unit (i.e.: Gold Pound Usopp), we have also implemented that behaviour on OPTC-BM, if you found an issue, please inform us!

![Edit evolution demo](images/details/edit-evolution.gif "Edit evolution demo")
