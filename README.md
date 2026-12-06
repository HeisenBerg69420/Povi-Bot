# Povi-Bot

## Vision commands

- `vision_status`: active detector/action implementations and stream state
- `vision_process_frame`: validate and process one RGB frame through both stages
- `vision_reset`: clear detector background and temporal action state
- `movinet_status`, `movinet_classify_frame`, `movinet_reset`: legacy prototype

The regular pet window never starts the webcam automatically. Product UI must
call `WebcamVisionStream.start(...)` from an explicit user action and show that
the camera is active.

During development, `ENABLE_VISION_DEBUG_VIEW` in `src/config.ts` controls a
second window next to the pet. When enabled, it shows the local camera stream and more Debug-Pars

## Development

Install Node.js, npm and the Rust toolchain, then run:

```sh
npm install
npm test
npm run tauri dev
```

Use `npm run build` for the frontend bundle and `npm run tauri build` for the
native package. Native packages must be built and checked on both target
operating systems.

## Controls

- Left-drag the pet to reposition it.
- Right-click the pet to close the application.
- Enable the operating system's reduced-motion setting to disable movement and
  animation.

The sprite sheet is 1536 × 2288 pixels and uses an 8 × 11 grid. Each frame is
192 × 208 pixels. Update `src/spritesheet.ts` and the mappings in
`src/animation.ts` when replacing the artwork.


## LOOK AT DOCS FOR FURTHER DOCUMENTATION Yippie
