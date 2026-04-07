# Nielsen's 10 Usability Heuristics -- Evaluation Checklist

For each heuristic, use the checklist questions to guide your evaluation. Not every question applies to every UI -- skip those that are irrelevant and mark the heuristic N/A if none apply.

---

## #1 Visibility of System Status

The system should keep users informed about what is going on through timely, appropriate feedback.

### Checklist
- Does the UI show the current state clearly? (selected filters, active tab, applied settings)
- When a user action triggers data loading, is there a loading indicator?
- After an action completes, is there confirmation or visible change?
- Are there stale-state risks? (e.g. UI shows old data after a filter change)
- Do controls reflect their current value at all times?

---

## #2 Match Between System and Real World

Use language and concepts familiar to the target user. Information should appear in a natural, logical order.

### Checklist
- Are labels and terms in the user's vocabulary, not developer jargon?
- Is the order of controls and information natural to the user's mental model and task flow?
- Do icons and visual metaphors align with their real-world meaning?
- Are units and formats appropriate? (dates, numbers, percentages)
- Would a first-time user of this domain understand the terminology without external help?

---

## #3 User Control and Freedom

Users need a clear "emergency exit" to leave unwanted states without extended effort.

### Checklist
- Can users undo or revert filter/control changes easily?
- Is there a "reset to defaults" option if multiple controls exist?
- Can users navigate away and return without losing context?
- Are there dead-end states where the user gets stuck?
- Do modal dialogs have clear close/cancel actions?

---

## #4 Consistency and Standards

Users should not wonder whether different words, situations, or actions mean the same thing.

### Internal Consistency (always evaluate)
- Are similar controls styled and behaved consistently across the page?
- Is terminology consistent? (same concept always uses the same word)
- Do similar interactions produce similar results?
- Are spacing, typography, and color usage systematic or ad-hoc?
- Are control types consistent for similar functions? (e.g. all filters use dropdowns, not a mix of dropdowns and toggles without reason)
- For repeated components (e.g. KPI cards, dashboard panels, list items): consistency means following the same structural pattern (e.g. header + value + visualization), not identical appearance. Variations in content type (sparkline vs. gauge vs. stacked bar) are expected when each instance represents different data. Flag only when an instance breaks the shared structural pattern (e.g. a card that omits the visualization slot entirely) -- and mark it as Minor for human judgment, not as a definitive defect.

### External Consistency (evaluate only if platform context provided)
- Does the UI follow the platform's established design system?
- Are common patterns (navigation, filtering, data display) consistent with sibling products?
- Does the UI follow widely-adopted industry conventions for this type of application?

---

## #5 Error Prevention

Good design prevents problems before they occur, rather than relying on error messages.

### Checklist
- Do interdependent controls constrain each other? (e.g. invalid options disabled when a parent control changes)
- Are sensible defaults provided to reduce the chance of misconfiguration?
- Are destructive or irreversible actions guarded with confirmation?
- Does the UI prevent invalid input rather than accepting and then showing an error?
- Are there edge cases where controls can reach an impossible or meaningless combination?

---

## #6 Recognition Rather Than Recall

Minimize the user's memory load by making elements, actions, and options visible.

### Checklist
- Are all available options visible or easily accessible? (no hidden functionality)
- Do users need to remember information from one part of the UI to use another part?
- Are labels present on all controls, or do some rely on positional memory?
- Is the current context (page, section, applied filters) always visible?
- Are tooltips or inline descriptions available for non-obvious concepts?

---

## #7 Flexibility and Efficiency of Use

Shortcuts and accelerators should be available for expert users without cluttering the novice experience.

### Checklist
- Are there shortcuts for frequent actions? (keyboard shortcuts, quick filters)
- Can expert users bypass or skip steps that novices need?
- Are there power-user features that don't interfere with the basic experience?
- Can users customize or save preferred configurations?
- Is the UI efficient for the user's most common task? (minimize clicks for the 80% case)

---

## #8 Aesthetic and Minimalist Design

Every extra element competes with relevant content and diminishes its relative visibility.

### Checklist
- Does every visible element serve a purpose? Are there decorative-only elements that add noise?
- Is the visual hierarchy clear? (most important information is most prominent)
- Is the information density appropriate -- not too sparse, not overwhelming?
- Are controls grouped logically, or scattered without clear organization?
- Does whitespace guide the eye effectively?

---

## #9 Help Users Recognize, Diagnose, and Recover from Errors

Error messages should be in plain language, indicate the problem precisely, and suggest a solution.

### Checklist
- When something goes wrong (no data, failed load, invalid state), is the error message clear and helpful?
- Are error states visually distinct from normal states?
- Do error messages suggest what to do next?
- Are empty states handled gracefully? (no data available, no results matching filter)
- Are errors expressed in user language, not technical codes or stack traces?

---

## #10 Help and Documentation

Even if the system can be used without documentation, it may be necessary to provide help.

### Checklist
- Are complex or domain-specific concepts explained? (tooltips, descriptions, info icons)
- Is contextual help available near the elements that need it?
- Are descriptions concise and task-oriented?
- For multi-step workflows, is there guidance on what to do next?
- Placeholders that indicate intent to add help should be noted in the finding text, not penalized as design flaws.
