# ALLY sheet (FINAL, locked 2026-09-25)

Fixed: veteran operator late 50s, warm smile, dark work coat with chest pockets, no suit, no tie. Gold #FFBD59 on one collar dot plus proof object only. Grayscale people always.

Masters: F04-flux-v2.png 24/25 LOCK (Gemini never locked T04 across v1 14, v2 14, v3 17, so Flux wins outright, built on Gemini v4 one-hand plus yellow-paper learnings in test-pack-v4.md). Thu print master stays T06-gemini.jpg 23/25, exact wording test-pack.md T06. Wed print master T05-gemini-v2.jpg 24/25, exact wording test-pack-v2.md T05v2.

## Exact prompt blocks (Flux, fal-ai/flux-dev, Steps 30, Guidance 3.5)

Tue F04 handoff: flux-pack-v2.md F04. Winner F04-flux-v2.png. Work coat plus hand span envelope plus collar dot all held. Thin purple in mask pass.

Thu F06 v3 (gold isolation fix, run once):
```
High contrast black and white noir illustration, hand drawn ink style, never photorealistic, square 1:1, edge to edge, no border. Close portrait, veteran operator clearly in his late 50s with warm expression sharp in foreground, holding a completely blank pure white receipt with no markings and zero color on it toward camera, receipt paper pure white with nothing on it at all, both hands grayscale. Behind in soft shadow stands the hero investigator, back to camera, no hat, short gray hair visible, face never shown, coat fully dark with no glow visible. The foreground operator wears a dark work coat with one small gold collar dot in color #FFBD59 on his coat collar as his only color, no gold anywhere else, no gold on the background figure, no gold on the receipt. Ledger screen dark and fully blurred behind them with no readable rows, no text. Grayscale skin hair and hands, neutral interior light never orange. Do not render any text, logo, watermark, letters, numbers, or brand name. No gore, no cigarettes, no alcohol, no vices of any kind.
```
Why it works: preserves the three traits that earned Gemini T06 its 23 (blank receipt, small gold collar, blurred ledger), plus hero glow removed entirely so purple cannot flood, receipt zeroed before gold is named, gold fenced to one collar with two nowhere else orders. This is the third attempt at this sentence order. If gold still drifts, lock Gemini T06 and fix Flux color in the mask pass. No fourth text variant.

Wed F05: flux-pack-v2.md F05. Print master T05-gemini-v2.jpg 24/25 until Flux F05 runs once.

## Negative prompts
See tech-spec.md block. Inline in every prompt already.

## SAM masks plus Canny
See tech-spec.md. Tue masks: lining, collar dot, envelope. Thu masks: collar dot, dimmed lining at half opacity. Canny 100/200, depth strength 0.65.
