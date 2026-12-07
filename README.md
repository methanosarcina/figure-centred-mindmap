# figure-centred-mindmap

A Muse skill for building a figure-centred mind map of a paper: every figure with its screenshot, element-by-element interpretation and abbreviations, full SI coverage, one methodology card per characterisation method, and critical reading.

## What it does

- Reads the full text and the whole supplementary information PDF, and states the reading scope up front.
- Gives every main figure its own section with the caption quoted verbatim, a panel-by-panel interpretation and the abbreviations it uses.
- Covers every supplementary figure and transcribes every supplementary table.
- Adds one methodology card per characterisation method: principle, key parameters, sample preparation, readout and limits.
- Flags duplicate figures, missing cited tables and internal inconsistencies instead of smoothing them over.

## Install (for another Muse)

```bash
cd ~/workspace/custom-skills
git clone https://github.com/methanosarcina/figure-centred-mindmap.git tmp-figmap
mkdir -p figure_centred_mindmap
cp tmp-figmap/SKILL.md tmp-figmap/skill.yaml figure_centred_mindmap/
rm -rf tmp-figmap
```

No build step; the skill is plain Markdown.

## Notes

- Built from recurring real work on literature mind maps (Anderson 2026, Ruskowitz 2023, Pihl 2023, Luo 2020 thesis, John 2025, Yang 2025). The verification steps are the point, not the boilerplate.
- Some conventions are lab-specific (e.g. the Chinese presentation context). Adapt the constants before reusing elsewhere.
