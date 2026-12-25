# Routing examples

Use the smallest relevant reference set. The owner can invoke `$rungsmith-google-design` explicitly, or a compatible agent may select it automatically.

| Request | Read / route | Evidence to return |
| --- | --- | --- |
| Existing component family needs consistent UI tokens | Extract-design-md + DESIGN.md spec; existing project CSS/theme; optionally Rungsmith themes-tokens | Token table with source location, roles, light/dark and actual applied classes |
| Design a compact valve/motor faceplate | Existing native engineering and faceplates first; Gemini frontend design only for hierarchy and craft; accessibility source | Clear live feedback versus commands, Auto/Manual, alarm and quality, relevant units; same native view instantiated twice; actual interaction evidence where available |
| Recreate a web design as Perspective | Existing web-to-native first; DESIGN.md and one or two relevant Modern Web Guidance guides | Mapping of each pattern to supported native feature, partial or unsupported patterns flagged, native proof separately |
| Fix clipped charts, overflow or dark/light mismatch | Relevant modern CSS layout/overflow/themes guide plus Rungsmith Perspective CSS, if available | Actual computed/renders, narrow and wide, no hidden important content, contrast and focus |
| Improve modal, notification center or button interaction | Dialog, motion, toast, accessibility guides; existing overlay and notifications rules | Keyboard, Escape/focus return, state and error/empty tests, reduced motion |
| Write a media brief rather than build UI | Relevant official image/video article in SOURCES; keep provider choice explicit | Original prompt/shot list, no generation or external calls implied |

Inspect project rights before extracting any external site's design or copying assets. For native HMI, no generic visual example overrides operational readability, semantic alarm colors, safe command gating or real quality states. Current web features need browser support evidence; native Perspective must be checked against its installed version. For responsive behavior, use actual target widths, zoom/text scaling and the relevant input method rather than a single screenshot.

## Quick review matrix

- **Token integrity:** semantic references resolve, required values exist in both themes; contrast measured on rendered surfaces.
- **Composition:** align titles, values, controls and status; avoid redundant cards, clipped labels, invisible controls.
- **Interaction:** keyboard, touch, accessible name, focus visible, status announced; disabled/busy states and actual failure paths.
- **Operational meaning:** actual vs command and unknown/bad quality distinct; never infer or fabricate a healthy value.
- **Native evidence:** component schema, import, editing, hot refresh, multiple instances and viewport screenshots when scope allows. A static mock is a static mock.
