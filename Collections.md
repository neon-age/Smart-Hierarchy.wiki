![Collections](https://github.com/neon-age/Smart-Hierarchy/blob/master/.github/images/Collections.png)

`GameObject / Create Collection`

Collection is used to organize game-objects in Editor.\
Unlike game-object parent, it does not affect runtime transform hierarchy.

[Best Practices: Transforms Optimization](https://unity.com/ru/how-to/best-practices-performance-optimization-unity#transforms) \
[Best Practices: Optimizing the Hierarchy](https://blogs.unity3d.com/ru/2017/06/29/best-practices-from-the-spotlight-team-optimizing-the-hierarchy/)

### Color Tags
Click on collection icon to bring up popup with color bar.

### Stripping
Children are detached during build process or while entering playmode.\
Because of that, scene hierarchy will be **flattened at runtime**.

> Note: There is an option in `Preferences` to keep collections in Playmode.

**Important!** When collection is disabled and `Keep Transform Hierarchy` is unchecked — children would be **stripped** from build!


### Attaching Components
Because collections are being stripped in build, attaching components is not allowed.\
If you want collection to behave like a regular game-object, use `Keep Transform Hierarchy` option.

![](https://i.imgur.com/iAYrDjA.png)

### Unsupported (yet)
- Stripping in Prefabs
- Entities transform optimizations