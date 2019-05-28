# FDS Processes
## Introduction
This document describes the processes when developing, testing af releasing new versions on dkfds.
## Development
Development is done by committing changes to the forked repositories owned by the GitHub account DKFDSdevelop.
- https://github.com/DKFDSdevelop/dkfds-docs
- https://github.com/DKFDSdevelop/dkfds-components
- https://github.com/DKFDSdevelop/dkfds-plugins

Changes ready for testing is committed and pushed, and can then be reviewed here: https://dkfdsdevelop.github.io/dkfds-docs/

## Deploying to GitHub Pages
Follow these steps in order to commit your changes and update GitHub Pages.
- Open cmd and navigate to your local DKFDSdevelop/dkfds-docs project.
- Run the command: npm run build – wait for it to finish.
- Run the command: npm run publish – wait for it to finish.
- Check your unstaged files with git status.
- If everything matches – run git add --all to stage your changes.
- Commit your files: git commit -m “Your commit message”.
- Run command: git push.
- Wait a minute or two and then check your changes on https://dkfdsdevelop.github.io/dkfds-docs/
## Testing
The docs site functions as both a documentation site – but also a testing site for ourselves. The entire site is built with dkfds and dkfds-plugins. So every change should be visible on the docs site too. It’s an example in itself.
### Mastertest
Other than the docs site we have the mastertest page (https://dkfdsdevelop.github.io/dkfds-docs/mastertest), where every component is visible on a single page – it’s a little heavy, so performance is not tested here. 

This page is used to test every component with browserstack using the browsers and devices below.

Browsers we support include:
- Chrome
- Safari
- Firefox
- Edge
- Internet Explorer 11

Devices we support:
- Windows
- Mac
- IOS (iPhone, iPad)
- Android
### Accessibility testing
Accessibility testing include the following:
- Test the flow of the site using a screen reader (NVDA is free – but in english).
- Test the flow of the site with a tabulator (Tab through the page – can you do everything on the page without a mouse?)
- Test the flow of the site with screenreader AND tabulator. Some screenreaders mess with tab when active.
- Is WCAG 2.1 level AA (as of 2019) upheld? Contrast colors etc?
