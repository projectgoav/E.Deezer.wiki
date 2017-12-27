# Breaking API Changes

- Method overloads are now optional parameters.
- `_Method_(uint aCount)` no longer exists, please use: `_Method_(aCount: [val])` instead
- PictureSize enum is now PascalCase, was ALLCAPS

```C#
PictureSize.SMALL == PictureSize.Small;
PictureSize.MEDIUM == PictureSize.Medium;
PictureSize.LARGE == PictureSize.Large;
```