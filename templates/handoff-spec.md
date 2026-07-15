# Component spec: [name]

**Purpose.** 1 sentence: what problem this component solves and where it appears.

**Anatomy.** The named parts (container, label, icon slot, helper text), each mapped to a token: color, space, radius, type, motion.

**States.** Default, hover, focus visible, active, disabled, loading, error, empty. Every state has a visual definition and a token, or it does not ship.

**Keyboard.** Tab order, arrow key behavior, Enter and Space activation, Escape behavior, where focus goes on open and where it returns on close.

**Screen reader.** Role, accessible name source, ARIA wiring (controls, labelledby, describedby), and what is announced on state change.

**Responsive.** Behavior at the layout breakpoints, minimum touch target (44px), and what truncates or wraps first.

**Motion.** Which duration and easing tokens apply, and what the reduced motion experience is.

**Edge cases.** Longest realistic content, empty content, RTL if applicable, and the slowest realistic data state.

**Out of scope.** What this component deliberately does not do, so nobody extends it sideways.
