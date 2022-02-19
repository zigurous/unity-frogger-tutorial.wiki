## Links

- [Tutorial Video](https://youtu.be/GxlxZ5q__Tc)
- [Source Code](https://github.com/zigurous/unity-frogger-tutorial)
- [Discord](https://discord.gg/DdYyWVb)

## FAQs

- [My sprites are not displaying in the game](#my-sprites-are-not-displaying-in-the-game)

---

### My sprites are not displaying in the game

There could be a few different reasons for this, but the main reason is likely that you have not changed the `Sorting Layer` and/or `Order in Layer` properties on your `SpriteRenderer` component. These properties determine the order in which sprites are rendered. Your sprites might just be rendering behind your background elements, causing them not to be seen.

I would recommend using the following `Order in Layer` values for your sprites:
- `1`: Frogger
- `-1`: Road/Water
- `0`: Everything else