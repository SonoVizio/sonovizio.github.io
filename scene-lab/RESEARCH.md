# Scene Encoding Lab — research protocol

## Objective

Develop a stable, non-semantic visual-to-auditory code for active exploration of arbitrary images. Increasing detail should refine familiar perceptual regularities rather than replace them. The magnifier and peripheral field are established SonoVizio concepts, not new inventions. Depth and semantic object recognition are outside this iteration.

## Listening observations (developer, uncontrolled pilot)

- A: apple/background separation begins at level 1; finer levels are helpful. Leaf/background or leaf/apple separation requires a smaller magnifier. Level 0 originally does not respond to its movement.
- A: higher detail sounds higher in pitch. This is intentional in the existing scale-to-carrier mapping, not a necessary perceptual principle.
- A: overlapping focus and peripheral information is difficult to separate.
- B: sounds like a global overview with localized detail changes; possibly useful for finer structure. A seems easier for search. These impressions are not yet measured performance differences.
- C: weak response to attention and unpleasant output. Retain only as a control.
- A and B encourage exploration and sound more promising than the previous spot-based experiments.

## Current hypotheses

| ID | Hypothesis | Comparison | Outcome |
| --- | --- | --- | --- |
| H1 | Local patterns support faster spatial search than global patterns. | A original vs B, same visual settings | Two-choice target-side accuracy and response time |
| H2 | Global spatial modes preserve useful structural detail. | A vs B, same detail and coefficient budget | Stripe-orientation accuracy, then generalization to new patterns |
| H3 | Separating attention and periphery reduces interference. | A original vs A separated; equal listening comfort | Search and binding accuracy, response time, subjective workload |
| H4 | A local focus combined with a global peripheral representation improves exploration. | A original, A separated, B, D hybrid | Search, binding, detail performance and subjective comfort |
| H5 | Learned rules survive increased detail and new contexts. | Train at lower level; score at that level and then higher levels; simple vs varied backgrounds | Accuracy retention, new detail accuracy, learning time |

## Pilot procedure

1. Enable audio at a comfortable volume, preferably with stereo headphones. Keep device, volume, browser, task and scene settings consistent within comparisons.
2. Use unscored visible practice to understand the target property. Record approximate practice duration manually. Do not tune the encoder during a scored block.
3. Run a balanced randomized 20-trial block. The participant chooses between two alternatives; chance accuracy is 50%. Move the magnifier on the blank canvas. Feedback is off by default.
4. Repeat for the comparison encoder or rendering. Counterbalance order across sessions. For transfer, use unfamiliar backgrounds and distractors; train on simple backgrounds first.
5. Export the JSON. It stores truth, choice, correctness, seed, initial/final settings, approximate response time, sample rate and block metadata. Record comfort, fatigue, perceived stability and any problems separately.
6. Analyze accuracy and uncertainty (e.g. exact binomial intervals); compare response times only on correct trials, with adequate repeats. Twenty trials are a quick screen, not a definitive study. Future studies should recruit blind participants and include natural scenes, continuous tracking and detail transfer tasks.

## Implementation notes and limitations

- A uses multiscale local coefficients; its original rendering is monaural despite the two-channel buffer. The separated mode uses coefficient-center membership, narrow central panning and wide peripheral panning with a small interchannel phase/delay difference. It approximates complementary regions: a coarse coefficient may span both regions. It is not a literal mid/side decoder or a spatially exact image crop.
- B uses signed 2D cosine coefficients of the shared reconstructed image. Its original output is monaural. D uses A inside the magnifier and a masked B representation outside; the wide B spectral buses do not represent a literal left/right location. D is an exploratory combination, not a validated improvement.
- A and B are hand-designed algorithmic synthesis, not neural networks. Level 0 in original modes is a global base; changing focus has no effect at that level. C is deliberately retained as a comparison.
- Continuous AudioWorklet playback morphs periodic wave tables while retaining a sample index. Browsers without AudioWorklet support use the previous crossfade. This should reduce restart artifacts but does not establish perceptual continuity.
- Test blocks reuse the exploration engine through the dedicated tests URL. They are pilot two-choice tasks, not a clinical assessment. Practice is unscored. The transfer contexts are synthetic; they do not establish real-world generalization. Response time includes exploration and is not an audio-calibrated reaction time. Scores are stored locally.
- Technical waveform differences and spectral-bin counts are not human discriminability metrics. No claim of vision-equivalent information capacity is made.
