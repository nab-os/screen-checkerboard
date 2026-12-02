# Screen checkerboard

A checkerboard drawn 1:1 in device pixels, to use a screen (laptop, tablet, phone) as a calibration target.

Open the page, set the square size, go fullscreen, hide the panel (H or tap).

- **Ruler mode**: measure the length of the ruler with a caliper to get the screen's pixel pitch (stored in the browser).
- **Board bitmap**: PNG with one pixel per square, for fmac.
- **fmac yml**: marker size and origin in mm from the pitch.

Settings can be passed in the URL: `?sq=64&cols=12&rows=8&pitch=0.1`.

Set OS display scaling and browser zoom to 100% when possible. The board is drawn in device pixels anyway, but some browsers resample the canvas at non-integer scales.
