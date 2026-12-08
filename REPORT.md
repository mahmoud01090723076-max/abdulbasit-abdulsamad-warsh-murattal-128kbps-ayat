# Abdul Basit Warsh murattal, edge and sample check

## Result
A 200-ayah sample had **188 both-end matches, 0 one-end failures, 0 both-end failures, and 12 uncertain transcripts**. No ayah-boundary defect was confirmed. One sample file, `001001.mp3`, contains a prefatory ta'awwudh before the expected Basmala; the ayah text itself and ending were present, so it was counted as a match.

## Method
- Sampled 60 valid ayah files evenly across the 6,236 ayahs, then 140 evenly from the remaining ayahs, disjoint from the first sample.
- Transcribed each full file and compared normalized first and last words against the attached Uthmani text, using a 0.6 similarity threshold.
- Normalized diacritics, waqf marks, punctuation and common letter/clitic variants; treated unusable, empty or non-Arabic transcripts as uncertain, and exempted muqatta'at openings.

## Edge-silence screen
The earlier range scan measured 6,348 files and flagged 1,302 under the <=120 ms edge threshold. None was confirmed as a defect. Full-file decodes for 43 sampled files matched ffprobe durations to 0.000 seconds at displayed precision, so the zero-edge measurements were not caused by early decode termination. Silence at joined ayah edges is normal in this recitation; the edge screen is retired as a defect detector and should not be repeated for that purpose.

## Limits
This is a sample-based check of ayah opening and ending words, not a full content or listening audit. ASR uncertainty does not establish an audio defect. No audio files were changed.
