# ALBERTH CANVAS
Original lavender/ivory visual design studio. Create a poster or social graphic, add text, rectangles, circles and local images, edit geometry, colors and text, drag objects, reorder and hide layers, duplicate/delete, undo/redo, resize/zoom the artboard, save in browser and export PNG/SVG. No account, collaboration or cloud database; an artboard-based editor rather than a truly infinite canvas.
## Use case / recruiter case study
Problem: creators need a lightweight way to assemble visual assets without desktop tools. Solution: direct manipulation, layers, responsive inspector, templates, portable export. Figma, Framer and Spline public marketing pages were reviewed for broad design-tool ideas; the implementation is original. Images uploaded by the user remain in the browser; file size limited to 2 MB.
## Run
Serve index.html with any static web server.

## Live
https://alberth-canvas-b01-farrellalberth-hues-projects.vercel.app

QA: templates, layer insertion/duplication/delete, undo/redo, text regression fixed and persisted after reload, responsive widths 390/768 without horizontal overflow. PNG/SVG download and image upload not yet independently verified; browser media AbortError observed, source unclear.
