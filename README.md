# Personal Portfolio

A personal website presenting my product work, engineering experience, and professional background.

Designed in Figma and implemented in React.

[View live site](https://thaelr.com/)

## Layout and typography

The interface follows an editorial layout with typography, spacing, and content proportions that scale continuously across viewport sizes.

Desktop and mobile compositions are adapted independently while maintaining a common visual hierarchy. Layout and typography are controlled through CSS variables, fluid scaling, and breakpoint-specific rules.

## Navigation

Navigation reflects the current section based on its position in the viewport and synchronizes with URL hashes.

Scroll updates are batched through `requestAnimationFrame`. Direct section links, smooth scrolling, and responsive navigation share the same interaction logic.

## Implementation

The site was designed in Figma and refined directly in code to account for browser behavior, responsive constraints, and typography.

Built with React, TypeScript, Vite, and CSS. Deployed to GitHub Pages through GitHub Actions.
