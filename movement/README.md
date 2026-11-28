# Movement
A Luau reimplementation of the C# movement system. It *should* have full parity with the C# version, except external velocity (discarded due to it's issues), and climbing, which requires deeper engine interfaces to use as intended (or my Luau workaround).

# Setup
1. Set `MovementMode` to Scripted in PlayerDefaults.
2. Make sure you have the inputs `Horizontal`, `Vertical`, `Jump` and `Sprint`
3. Put `init.luau` under anything, as a **client script**, and name it appropriately.

## AI Usage:
Majority of the code was written by me. AI was used to help me understand Vectors (eg. Slide, Dot, etc). Was also used to fix the climbing stop logic.
