Freedom Kids Equation Generator — Phase 1 PWA

Files:
- index.html          standalone equation generator
- manifest.json       installable web-app metadata
- service-worker.js   offline cache
- icon.svg            app icon

How to test locally:
Service workers do not run by double-clicking index.html as a file.
Serve this folder over localhost, for example:
  python3 -m http.server 8080

Then open:
  http://localhost:8080

How to test offline:
1. Open the app once while online.
2. Wait until the status says "Available offline".
3. Reload once.
4. Turn off the network.
5. Reload/open the app again.

For production:
Upload all four files together to the same HTTPS folder/path.


v0.9 adds direct browser-based PDF generation with A4/US Letter, portrait/landscape, optional title/name/date, and an optional answer key.


v1.0 adds Solve for x with one-step, two-step and mixed linear equations.


v1.1 adds dynamic previews when switching practice/algebra type and clarifies the algebra level as the maximum value of x.


v1.2 makes Numeric equations reactive too: operation, zero, repetition, equation-style and number-level changes refresh the preview immediately.


v1.3 adds x² practice with whole-number roots, ± answer keys, and restores the browser PDF helper.


v1.4 moves Allow repetition into the shared controls so it works for both Numeric equations and Solve for x, including x².

v1.5 final free-layout revision:
- Numeric order: Equation style, Include operations, Numbers up to, Include zero, Include negative numbers, Allow repetition, Questions.
- Solve for x order: Equation type, Include operations, Value of x up to, Include zero, Include negative numbers, Allow repetition, Questions.
- Zero and negative-number controls now work in both practice modes.


v1.5.1 fixes the Numeric 'Include negative numbers' control and the Solve-for-x zero selector by wiring their DOM selectors correctly.


v1.5.2 restores the initial generated preview on first page load.

v1.5.3 fixes Numeric mode:
- Answer / First number / Second number / Mixed now regenerate and render explicitly.
- Include negative numbers now deliberately includes negative-number equations in the generated set instead of only adding them to the random pool.
- Numeric controls are wired independently from Solve-for-x controls.

v1.5.4 rebuilds all UI event bindings in one block.
Fixes:
- initial numeric preview on load
- Generate equations button
- numeric operation toggles
- equation style buttons
- numeric negative numbers
- repetition
- question count controls

v1.5.5 cleanup:
- removed duplicate generator event bindings left by earlier patches
- removed a stray generate() call from the PWA/offline script
- generator now has one initializer, one listener set, and one initial preview call
