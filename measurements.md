# Measurements (generalized)

## Muse egress IP measurement (summary)

We measured the egress IP of two cloud-browser execution environments and of the user's own device browser, up to 100 times per route. Environment 1 used data-center IPs and stayed the same throughout the measurement. Environment 2 used a pool of domestic residential lines — high purity, but the egress was not fixed and could switch in the middle of the same task. The device browser used the user's own line and stayed fixed throughout. The claim "a clean residential IP gets you through certain sites" did not hold in measurement.

## Voice-training measurement (summary)

Style-Bert-VITS2 did not reach real time on CPU inference; generation took about 3.1× the audio length. We built a custom voice by synthesizing seed audio, reading a 424-sentence corpus with it, and training on that, settling on pitch +4 semitones and speed −12%. Only the numbers and the procedure are published — not the audio itself or any personal material.
