# CRISPR Cut Accuracy Predictor

Check how well a guide RNA matches a DNA target, and whether Cas9 might cut the wrong place by accident.

## Will Cas9 cut where you mean it to?

CRISPR-Cas9 uses a short guide RNA to find a matching spot in DNA. If the match is imperfect, it can sometimes cut the wrong place. This project lets you test guides, compare them and learn why some mismatches matter more than others.

## Predictor

Score one guide against one target and see the alignment.

## Batch Check

Paste several candidate guides and rank them for one target.

## Learn

How guides, PAMs and the seed region work, plus a short quiz.

## Lab Notebook

Write down what you tried and keep results with your notes.

Try an example:

Guide RNA (20 nt)

20/20 ✓

Target DNA (20 nt)

20/20 ✓

PAM (3 nt)

3/3 ✓

## Letter-by-letter alignment

The guide is compared with the target strand, read 5′ to 3′. The PAM sits right after position 20.

Match Mismatch Valid PAM (NGG) Weak PAM (NAG) Unrecognized PAM

## Plain-English verdict

## Batch guide check

Enter one target site, then list candidate guides (one per line, 20 letters each). Guides are ranked by cut score, then efficiency.

Target DNA (20 nt)

PAM (3 nt)

Candidate guides

## How Cas9 picks its target

Guide RNA

A 20-letter RNA that matches the DNA site you want to cut. Cas9 carries it like a search query.

PAM (the “permission” signal)

Cas9 only cuts next to a short motif called a PAM. For the common Cas9, NGG works well, NAG is weak, and other motifs rarely work.

Seed region (positions 13–20)

The 8 letters closest to the PAM. Mismatches here usually stop Cas9 from binding, so they matter most.

Distal region (positions 1–12)

Mismatches far from the PAM are often tolerated, which is how off-target cuts can happen at look-alike sites.

GC content and repeats

Guides with 40–70% G and C tend to work better. Long runs like TTTT or GGGG can lower guide quality.

## Test yourself

One mismatch at position 3, far from the PAM. What is most likely?

Mismatches at positions 17 and 19, right next to the PAM. What is most likely?

Which PAM gives the strongest cutting?

## Lab notebook

Record what you tried and what you noticed. Entries are saved in this browser only.

Title Notes [ ] Attach the current Predictor result

## Saved entries

No entries yet. Save your first note above.

This app uses simplified, educational rules inspired by published guide-design scoring ideas. It is not a clinical or genome-wide off-target predictor and should not be used to plan real experiments or treatments.