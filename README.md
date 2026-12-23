# AeroVision | UAV flight tracking and signal analysis

## [Open AeroVision website](https://joelakanbi68-ui.github.io/AeroVision/)

Tap the link above to launch AeroVision in your browser.

AeroVision tracks a drone’s blue LEDs in video and plots their movement alongside the audio spectrum. It runs locally in a browser with no installation or server required.

## Try it

[Open the website](https://joelakanbi68-ui.github.io/AeroVision/) to start. You can also download [index.html](index.html) and open it locally in Chrome or Edge.

- Expand **Flight analysis & comparison** to explore two simulated flights. Demo 01 includes a one-second signal dropout so you can see how the filter handles missing data. Both datasets are synthetic and contain no recorded footage.
- Select **Open video** to analyze a local recording. Use a fixed landscape camera with the blue LEDs visible. Play the entire clip once before comparing results.
- Toggle **Smooth motion** and export the CSV to compare raw and filtered coordinates. Reloading clears local analysis.

## Engineering approach

| Stage | Method |
| --- | --- |
| Optical detection | Sample a 400 × 225 frame and identify pixels whose blue channel exceeds 155 and exceeds both red and green by more than 80. |
| Position estimation | Weight pixels by squared blue excess and map their centroid to an 800 × 450 image. |
| Digital filtering | Apply a trailing five-sample moving average. Reset at missing detections to avoid bridging gaps. |
| Acoustic analysis | Use an 8192-point Web Audio FFT and search 100–4000 Hz for the strongest tone. The spectrogram shows how the spectrum changes over time. |
| Comparison | Report detection coverage and the median of available peak frequencies for each clip. |

## Interpreting the results

Coverage measures how often the detector finds blue light. Reflections or other blue objects may shift the estimate. Pixel displacement depends on camera geometry. Audio includes environmental noise and harmonics, so a spectral peak alone cannot identify motor RPM. Browser playback performance and seeking affect sample counts.

CSV columns include elapsed seconds, raw and filtered image coordinates, and peak frequency in Hz. Image coordinates increase downwards, while the displacement plot shows upward movement as positive.
