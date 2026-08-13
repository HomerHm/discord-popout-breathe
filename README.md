# discord-popout-breathe

Discord's popout call window keeps a fixed band of padding above and below the
video. These two CSS rules give that space back.

```
            before                                after
┌──────────────────────────────┐    ┌──────────────────────────────┐
│                              │    │   ┌──────────┐┌──────────┐   │
│                              │    │   │          ││          │   │
│                              │    │   │          ││          │   │
│           ┌──┐┌──┐           │    │   │          ││          │   │
│           └──┘└──┘           │    │   │          ││          │   │
│                              │    │   │          ││          │   │
│                              │    │   │          ││          │   │
│                              │    │   └──────────┘└──────────┘   │
└──────────────────────────────┘    └──────────────────────────────┘
```

## Install

### Vencord

1. Install [Vencord](https://vencord.dev) if you haven't already.
2. Open Discord, go to **Settings → Vencord**.
3. Click **Open QuickCSS File**.
4. Paste in the contents of [`popout-fix.css`](popout-fix.css).
5. Save. It applies immediately — no restart needed.

### BetterDiscord

Supposed to work, but untested — I don't run BetterDiscord.

1. Save [`popout-fix.css`](popout-fix.css) into your themes folder as
   `popout-fix.theme.css`.
2. Add a `@name` meta header at the top of the file.
3. Enable it in **Settings → Themes**.

## Notes

Tested on Discord stable (0.0.406) on macOS, with Vencord.

## License

[Unlicense](LICENSE) — public domain, do whatever you want with it.

## Keywords

The stuff people actually search when this bugs them: discord popout padding,
discord popout video too small, discord popout window tiny video, remove padding
discord popout, unpad discord popout, discord call popout black bars, discord
popout wasted space, discord picture in picture padding, discord popout css fix,
discord popout theme, vencord quickcss, betterdiscord theme.
