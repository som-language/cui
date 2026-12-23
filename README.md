# cui

An immediate-mode user interface: CUI, a C library of some 200 components, drawn by wgpu in an sdl window.

A package for [som](https://github.com/Somfic/som). Name it in your `@package.som`:

```som
Package { name: "game", uses: [git("github.com/som-language/cui", "main")] }
```

Then `use cui`. The doc at the top of `cui.som` has an example.

It needs SDL3 and wgpu-native installed: `brew install sdl3 wgpu-native`.
