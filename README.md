# Nostalgic Video Prompts

An open collection of prompts and workflows for recreating 1980s–1990s Chinese rural life in AI short videos.

The goal is not a glossy, cinematic version of the past. It is the feeling of people in an old photograph: grey, faded, grainy, and unposed.

## Style guide

- Grey, faded, low-saturation old-photo texture with visible film grain
- Realistic, unposed people; no cinematic gloss, no subtitles, no watermark
- Period-correct clothing, tools, and buildings; nothing modern in frame
- Southern Anhui (Wannan) details where the scene calls for them: Huizhou white walls and black tiles, horse-head walls, stone-slab roads, small stone bridges, terraced fields, bamboo groves, misty green mountains

## Workflow

1. Generate a static first frame to lock the period texture before animating.
2. Animate with low motion amplitude so faces and clothing stay stable.
3. Build longer stories by stitching roughly 10-second segments (for example, three segments for a 30-second short).
4. Check colour across segments before stitching; regrade any segment that looks warmer or brighter than the rest.

## Prompts

- [Early-1990s rice harvest](prompts/rice-harvest-1990s.md) — a junior-high student helping his parents harvest rice during summer vacation
- [1980s winter village clinic](prompts/winter-clinic-1980s.md) — a rural child's winter visit to a village clinic
- [Late-1980s ice cracking](prompts/ice-cracking-1980s.md) — children cracking ditch ice on a snowy field ridge

## Contributing

New scenes are welcome. Please keep the period details specific (place, decade, clothing, tools) and note the segment structure you used. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

MIT — see [LICENSE](LICENSE).
