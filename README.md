# ebook-js

SCORM 1.2 learning module built with Backbone, Handlebars, jQuery, Bootstrap 3, GSAP, and ScrollMagic.

## What this project is

- A branded e-learning package for the UNBOX Learning Experience.
- It boots a cover screen, loads course state from the LMS, and tracks progress/completion through SCORM suspend data.
- Navigation is chapter- and section-based, with a menu, chapter guide, and section progress indicator.
- The app is packaged as a browser-ready SCO and intended to run inside an LMS.

## Architecture

- `src/app/main.js` initializes the app and viewport workaround.
- `src/app/App.js` wires the cover view, navbar, navigation model, SCORM service, and section controller.
- `src/app/core/navigation/NavModel.js` parses `src/app/AppConfig.json` into chapters and sections, tracks progress, and serializes suspend data.
- `src/app/core/scorm/ScormService.js` wraps the SCORM API wrapper and handles load, save, finish, and quit.
- `src/app/core/section/SectionController.js` renders sections, manages chapter transitions, and binds ScrollMagic scenes.
- `src/app/content` contains the cover templates and section templates.
- `src/scss` contains Bootstrap-based layout and component styling.
- `src/static` contains the HTML shell, LMS manifest files, icons, fonts, and compatibility shims.

## Key stack

- Backbone for view/model structure.
- Handlebars for templates.
- jQuery for DOM and event work.
- Bootstrap 3 and Font Awesome 4 for layout and UI primitives.
- GSAP 1 and ScrollMagic for motion and scroll-driven navigation.
- Gulp 3 and Webpack 1 for build and bundling.
- SCORM 1.2 via the vendored pipwerks wrapper in `src/app/libs/ScormApi.js`.

## Repository layout

- `src/app/` application code
- `src/scss/` styles
- `src/static/` static assets and LMS packaging files
- `DOCS/` project analysis and notes

## Local development

1. Install dependencies with `npm install`.
2. Start the build/dev workflow with `npm start`.
3. The app shell is served from the generated `dist/` output.

## Notes

- This repository uses an older toolchain and browser compatibility model.
- The course content is mostly static and content-driven, so changes should preserve SCORM behavior and section ordering.
