![Activation Toggle](https://github.com/neon-age/Smart-Hierarchy/blob/master/.github/images/ActivationToggle.png)

This feature lets you (de)activate game-objects while keeping your selection.

### Activation Swiping 

![Activation Swiping](https://i.imgur.com/wzSsNOb.gif)

Swipe to affect multiple game-objects at once!\
Once you press and start swiping, you don't need to aim at toggle - move your mouse freely. 

> Note: Activation Swiping takes depth, selection and initial state into account.

Design:
- Swipe started inside _multiple selection_ will not affect other objects. 
- Swipe started on _disabled_ object will not affect _active_ objects, and vice versa.
- Swipe will only affect objects of the same _depth_, so you won't accidentally disable children or parents.
- Press `Esc` to cancel swiping.