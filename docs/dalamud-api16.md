# Dalamud API 16 readiness: Chat2

## Build check: 2026-12-05

- Plugin commit: [`4d4827e`](https://github.com/itsaygea/myChat2/commit/4d4827e639b8a9d17a3c663159bb350eb87b891f).
- Stable Dalamud (API 15): built successfully.
- API 16 preview: did not compile unchanged. Tested distribution revision 7753 ([Dalamud commit `8dc1f50`](https://github.com/goatcorp/Dalamud/commit/8dc1f50e58bfabdd72278a007ca2be6ae350013d)) with .NET SDK 10.0.404. This was a build-only check.
- The first pass reported 113 compiler errors, many cascading from the removal of the mutable `SeString` and payload classes. Affected areas include chat rendering, message storage, and custom quick reply. The Excel sheet namespace also changed.

## Migration checklist

- [ ] Check [upstream ChatTwo](https://github.com/Infiziert90/ChatTwo) for an API 16 port before duplicating work. No public port was visible at the time of the check. Preserve this fork's custom quick-reply behavior if adopting upstream changes.
- [ ] Migrate chat strings and payloads using Dalamud's [API 16 guide](https://dalamud.dev/versions/v16/). Audit message serialization and verify that existing saved chat history still opens. Update the sheet imports to `Dalamud.Excel.Sheets`.
- [ ] Build with the intended API 16 SDK and distribution in a preview branch. Keep packaging and release publishing separate from the compatibility check.
- [ ] In game, verify incoming and outgoing chat, rendering of item/player links, saved-history reload, and quick replies to both same-world and cross-world players.
- [ ] Publish only after the preview build and in-game checks pass on the intended release tooling. Do not use the live release ZIP or shared Dalamud feed for preview builds.

The preview APIs and toolchain can change. Recheck against the supported API 16 SDK and release binaries before shipping.
