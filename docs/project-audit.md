# Project Audit

## Executive Summary

- This repository is a legacy SCORM learning module, not a general web app.
- The architecture is Backbone + Handlebars + jQuery + global EventBus, with SCORM persistence layered on top.
- The build stack is old: Gulp 3, Webpack 1, Babel 6, Bootstrap 3, jQuery 2, Font Awesome 4, GSAP 1, ScrollMagic 2.
- The content model is small and finite: 3 chapters, 8 sections, with one custom completion section.
- There is no visible test coverage or lint/format configuration.
- The codebase is maintainable for small content edits, but brittle for platform upgrades.

## Architecture Overview

### High-level system

- `src/app/main.js` initializes the app and viewport workaround.
- `src/app/App.js` creates the navigation model, SCORM service, cover view, navbar, and section controller.
- `src/app/core/navigation/NavModel.js` parses course metadata from `src/app/AppConfig.json`.
- `src/app/core/section/SectionController.js` renders sections, manages chapter transitions, and binds scroll scenes.
- `src/app/core/scorm/ScormService.js` encapsulates LMS communication.
- `src/app/content` contains the cover and section templates.

### Key flows

1. App bootstraps.
2. SCORM initializes and suspend data is loaded if available.
3. Cover screen renders.
4. User starts the course.
5. Section controller renders chapter sections and navigation.
6. Progress is saved back into SCORM suspend data.
7. Final section sets score and completes the lesson.

### Red flags

- Global EventBus coupling across views, controller, and persistence.
- Mutation of course data while parsing navigation.
- Duplicated section templates with very similar structure.
- No router or history layer despite hash-style links in templates.

## Library and Dependency Review

### Major dependencies

| Package | Version | Role | Risk |
|---|---:|---|---|
| backbone | 1.3.3 | View/model layer | Legacy MV* architecture |
| jquery | 2.2.4 | DOM/event layer | Old major line |
| bootstrap-sass | 3.3.7 | UI/layout | Bootstrap 3-era stack |
| font-awesome | 4.7.0 | Icons | Old icon set |
| gsap | 1.19.0 | Animation | Legacy API surface |
| scrollmagic | 2.0.5 | Scroll-driven navigation | Niche dependency risk |
| gulp | 3.8.11 | Build runner | Deprecated task runner |
| webpack | 1.13.3 | Bundling | Very old config model |
| babel-* | 6.x | Transpilation | Pre-modern Babel toolchain |
| viewport-units-buggyfill | 0.6.0 | Mobile viewport workaround | Compatibility patch for older browsers |
| html5shiv | 3.7.3 | IE<9 support | Obsolete browser support path |
| bootstrap-tour | 0.11.0 | Declared only | Appears unused in source scan |

### Tooling gaps

- No lockfile was present in the repository scan.
- No ESLint or Prettier config was found.
- No tests were found.
- No TypeScript usage was found.

### Compatibility pressure

- The build still targets old browsers in autoprefixer and HTML5 shiv logic.
- `user-scalable=no` is set in the viewport meta tag, which is poor for accessibility.

## Concept / Domain Understanding

- The app is an UNBOX-branded training course distributed as a SCORM SCO.
- The learner starts on a cover screen, then proceeds through chapters and sections.
- A menu shows chapter thumbnails and section entries.
- A chapter guide and a section guide show progress and allow navigation.
- Completion state is persisted so the learner can resume later.

## Metrics and Evidence

| Metric | Value | Why it matters |
|---|---:|---|
| Total files | 80 | Small repo, but still enough surface for maintenance drift |
| JS files | 23 | Main implementation surface |
| Handlebars templates | 17 | Content and UI are template-heavy |
| SCSS files | 14 | Styling is centralized but Bootstrap-based |
| JSON files | 2 | Course data/config is lightly externalized |
| Test files | 0 | No visible regression safety net |
| Dependency count | 48 | Large stack for a small app |
| Source LOC | 3,465 | Moderate size with concentrated hotspots |
| Largest source file | `src/app/libs/ScormApi.js` at 845 LOC | Vendored wrapper adds audit burden |
| Largest app modules | `NavModel.js` 212 LOC, `SectionController.js` 200 LOC | Likely complexity hotspots |
| TODO markers | 5 | Legacy/refactor debt in core navigation |
| Chapters / sections | 3 / 8 | Small fixed content model |
| TypeScript files | 0 | No typed boundary for future refactors |

## Risks and Technical Debt

1. Legacy build and runtime stack
   - Gulp 3, Webpack 1, Babel 6, Bootstrap 3, jQuery 2, Font Awesome 4, GSAP 1.
2. SCORM cleanup bug risk
   - `ScormService.quit()` checks `this.isActive`, but the class uses `isAvailable` and `scorm.connection.isActive`.
3. No automated tests
   - No test files or test script were found.
4. Global event coupling
   - Most state transitions are coordinated through EventBus string events.
5. Duplicated course templates
   - Most sections share the same template structure with minimal variation.
6. Accessibility and browser debt
   - Old browser shims and disabled viewport zoom indicate stale compatibility assumptions.

## Modernization Opportunities

### Immediate safe wins

- Add a lockfile and pin the runtime/build environment.
- Add a small test suite for `NavModel` and `ScormService`.
- Fix the `quit()` path in `ScormService`.
- Remove unused dependencies after confirming source usage.

### Medium-term refactors

- Replace Gulp 3 / Webpack 1 / Babel 6 with a modern build pipeline.
- Reduce global EventBus usage.
- Deduplicate section rendering patterns.
- Separate SCORM persistence into a smaller adapter layer.

### Larger changes to defer

- Migrate off Backbone/jQuery only if the course will continue to grow.
- Externalize course content if the content model becomes dynamic.
- Remove legacy browser shims only after confirming the LMS browser matrix.

## Unknowns / Insufficient Data

- Runtime behavior was not executed in a browser during this audit.
- SCORM integration was not verified against a live LMS.
- No production build artifacts were available.
- No CI/CD or deployment workflow was present in the repository scan.
- The intended browser support matrix is not documented.
