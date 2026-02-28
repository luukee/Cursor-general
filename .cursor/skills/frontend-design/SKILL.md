---
name: frontend-design
description: Use when the user asks for UI/UX design, component styling, layout improvements, responsive behavior, visual polish, or accessibility-focused frontend work.
---

# Frontend Design Skill

## When to Use
Use this skill when requests involve:
- Designing or refining UI components/pages
- Improving visual hierarchy, spacing, typography, color usage
- Responsive behavior across breakpoints
- Accessibility and interaction states (hover/focus/disabled/loading)
- Motion/animation decisions

## Inputs to Collect
Before implementing, identify:
- Tech stack (e.g., React + TypeScript + Tailwind)
- Existing design system/tokens/components
- Screen requirements (mobile/tablet/desktop)
- Brand/style constraints
- Accessibility expectations (WCAG, keyboard support, contrast)

## Process
1. Audit current UI and constraints.
2. Propose a concise design direction (layout, spacing, typography, color, interaction states).
3. Implement with reusable components and consistent tokens.
4. Validate responsive behavior and accessibility.
5. Provide a short summary of tradeoffs and follow-up improvements.

## Output Contract
Always include:
- What changed (components/layout/styling)
- Why it changed (UX rationale)
- Accessibility notes
- Responsive notes
- Any remaining improvements

## Guardrails
- Prefer existing design tokens/components over custom one-offs.
- Maintain semantic HTML and keyboard accessibility.
- Avoid decorative complexity that harms performance.
- Keep spacing and typography consistent across views.

## Done Checklist
- [ ] Visual hierarchy is clear
- [ ] Responsive across key breakpoints
- [ ] Focus/hover/disabled/loading states handled
- [ ] Color contrast is acceptable
- [ ] No obvious layout shift/perf regressions
