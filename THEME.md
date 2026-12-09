# Local theme

This site owns its templates and assets. There is no theme submodule, Hugo
module, package install, or separate theme repository to update before editing.

The starting point is LofiCode by Diana (MIT):
https://github.com/madebydia/loficode-hugo-theme

Copied from commit `057f660ce81d6cc725ec7f1a5537f1cb26d13bae`.
The required copyright notice and license are in `LICENSE.loficode`.

Templates are in `site/layouts/`; CSS, JavaScript, images, and sound files are
in `site/static/`. Local changes include configuration-driven homepage links,
homepage Markdown rendering, a compatible HTML language attribute, and a
separate stylesheet for site customizations.

The prior custom fonts and Calendly accent are retained in `custom.css`.
To incorporate future upstream changes, compare and copy the desired files
manually; nothing automatically overwrites your changes.
