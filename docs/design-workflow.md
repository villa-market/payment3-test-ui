# Design for Payment3 Test UI

This process applies to visual and interaction changes in the static harness.

- Design owner: Villa Payment3 maintainers
- Reference system and component rules: [the pinned Villa design reference](https://github.com/villa-market/villa-brand/blob/2ae30c0c7763059ff604119d6e1bdbc1abd37539/design-system/surfaces/payment3-test-ui/DESIGN.md) and the existing inline styles in [index.html](../index.html). No tweak bar implementation is present.

## Wireframe first

1. Add a wireframe to the design issue before changing implementation. Show the current and proposed flow, affected routes, breakpoints and loading, empty, error and success states. Describe keyboard and assistive-technology behavior.
2. Link the design system and reusable components. Document any departure, options considered and the evidence. The design owner must approve a design change before it is built. Record who approved what and when, linked from the issue and the dated decision.
3. Implement the approved design in small changes. If the approved change introduces a tweak bar for visible design alternatives, label its controls and verify it does not hide the primary task or break keyboard navigation.
4. Attach side-by-side before/after stills at 1440 px and 390 px. Add a recording if timing, motion or an interaction is the point. Capture representative data and key UI states without showing personal data.
5. In the PR, link the design approval and evidence. Any divergence from the approved wireframe must be documented and re-approved before merge.
