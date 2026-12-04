<!-- Fonts:  · body-sha256:f3f8a0baf2c1a4f79934023019544a066cfbb961641a814beae88f7858e3acd8 -->
---
version: alpha
name: "T.C. Burgin, CPA, PC"
description: "Design system for the T.C. Burgin, CPA, PC website rebuild."
colors:
  primary: "#8B1F03"
  secondary: "#6B2956"
  complementary: "#D69F0F"
  action: "#8B1F03"
  near-black: "#333333"
  near-white: "#F2F2F2"
  on-action: "#F2F2F2"
  on-primary: "#F2F2F2"
typography:
  h1:
    fontFamily: "Inter"
    fontSize: "3rem"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.02em"
  h2:
    fontFamily: "Inter"
    fontSize: "2rem"
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: "Open Sans"
    fontSize: "1rem"
    lineHeight: 1.6
  body-sm:
    fontFamily: "Open Sans"
    fontSize: "0.875rem"
  label-caps:
    fontFamily: "Inter"
    fontSize: "0.75rem"
    letterSpacing: "0.08em"
rounded:
  none: "0px"
  sm: "4px"
  md: "8px"
  lg: "16px"
  pill: "8px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "16px"
  lg: "24px"
  xl: "48px"
  2xl: "96px"
components:
  button-primary:
    backgroundColor: "{colors.action}"
    textColor: "{colors.on-action}"
    typography: "{typography.label-caps}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
  button-primary-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.near-white}"
  button-secondary:
    backgroundColor: "{colors.near-white}"
    textColor: "{colors.primary}"
    rounded: "{rounded.pill}"
    padding: "12px 24px"
  card:
    backgroundColor: "{colors.near-white}"
    rounded: "{rounded.md}"
    padding: "{spacing.lg}"
  link:
    textColor: "{colors.action}"
  badge:
    backgroundColor: "{colors.complementary}"
    textColor: "{colors.near-white}"
    rounded: "{rounded.sm}"
    padding: "4px 8px"
  hero:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.near-white}"
    padding: "{spacing.2xl} {spacing.lg}"
  footer:
    backgroundColor: "{colors.near-black}"
    textColor: "{colors.near-white}"
---

## Overview

T.C. Burgin, CPA, PC in Oklahoma City, OK founded 1990 should feel measured, trustworthy, and clear. A trusted, experienced financial partner: approachable, attentive and dependable, more than just accountants.

Visual direction is classic: restrained typography, sturdy structure, considered detailing.

## Voice & Tone

**Tone:** Trusted, personal, knowledgeable, reassuring, collaborative.

**Current voice:** Warm, reassuring, professional and partnership-oriented, with plain-language explanations..

**In their words:** "We believe a rising tide raises all ships. More than just accountants, we’re trusted partners who take the time to understand your unique goals and challenges."

## Colors

The palette is rooted in **Deep Red** as the structural primary and **Deep Red** as the action color used sparingly for CTAs. Near-black (#333333) and near-white (#F2F2F2) provide high-contrast surface pairings. The complementary accent (#D69F0F) is reserved for badges and visual punctuation — never large fills.

## Typography

Inter for headlines, Open Sans for body copy.

## Layout

Spacing scale is **balanced**: 16px unit, 48px section gutter, 96px between major sections. Default for marketing layouts. Container max-width 1200px. Single-column on mobile, two-column at md+.

## Elevation & Depth

Use navy-tinted shadows, not pure black. At rest: `0 1px 2px rgba(0, 59, 113, 0.08)` for cards. On hover or raised state: `0 8px 24px rgba(0, 59, 113, 0.12)`. Avoid deep drop shadows; the system reads as flat-with-lift, not skeuomorphic.

## Shapes

Soft 8px corners give the system a current, approachable feel without going soft. Cards and inputs use 8px; buttons use the pill scale. Badges always use the smallest scale (4px) for typographic anchoring.

## Components

Button-primary is the action color with on-action text and pill (or roundness-scaled) corners. On hover it shifts to the primary color. Button-secondary inverts: white surface, primary text, same shape. Cards sit on near-white with a soft navy-tinted shadow. Links use the action color and are always underlined within body copy. Badge uses the complementary accent at the smallest radius. Hero blocks fill with the primary color and use the largest spacing scale. The Client Center (`data-block="client-center"`) is a header-triggered modal of grouped external-portal link tiles on card surfaces — style it to match cards and the primary accent.

## Do's and Don'ts

**Do**
- Use the action color for one CTA per screen
- Keep typography restrained — let structural choices carry the brand
- Pair CTAs against high-contrast backgrounds

**Don't**
- Don't put the action color on the primary background
- Don't use generic black shadows
- Don't introduce a third heading font
