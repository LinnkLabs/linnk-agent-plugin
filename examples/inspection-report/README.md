# My translated PDF lost its photo. Can I get it back?

If the file came from Linnk, check the completed job for a second copy before you upload it again. A translated PDF can include the right instructions and still leave you wondering which part to check.

[Watch the 40-second walkthrough](https://youtu.be/UcFZzIDsdXg) · [Open the recovery guide and both PDFs](https://linnk.ai/support/recover-pdf-photos/) · [Download the video and English captions](https://github.com/LinnkLabs/linnk-agent-plugin/releases/tag/v0.1.1)

## Can you identify the hole that needs measuring again?

Open these two files from a single English translation of a fictional Chinese inspection report. No account is needed to inspect the PDFs.

| Check | [Standard PDF](standard.pdf) | [Illustrated PDF](illustrated.pdf) |
| --- | --- | --- |
| Figure 1 | A description in an empty box | A photo of the plate and caliper |
| Figure 2 | Two holes labeled A1 and A2 | Same drawing and labels |
| Measured value | 9.86 circled in the A2 row | 9.86 circled in the A2 row |
| Table headings | Crowded | Still crowded |

The right-hand hole is A2. On this page the drawing alone still tells you which hole to check. The photograph helps identify the part on the bench. Switching copies recovered that photograph without fixing the overlapping text. Review critical numbers against the [original scan](https://linnk.ai/document-stories/scans/inspection.pdf).

This is one example prepared by the Linnk team using fictional material. [See the separate comparison with other services](https://linnk.ai/support/examples/inspection-drawing-callouts/).

## Retrieve an existing file

Ask your assistant to “Retrieve the illustrated PDF from my completed Linnk job. Keep the standard copy too. Check the photo, the A2 label and the circled number. Do not translate it again.”

Or use Node 18 or later with the same Linnk account that started the job. Replace JOB_ID with the private job ID and use an unused output path.

```sh
npx -y @getlinnk/cli@0.5.4 result JOB_ID --variant visual --out inspection-illustrated.pdf
```

If an illustrated result is unavailable, inspect the standard file. The result command only fetches an existing job. It cannot recover a photo from a PDF made by a different service.

## Start with the original

To try a new translation, download the fictional scan above as inspection.pdf. The following command sends that page to Linnk and can consume trial or account credits. Ask the document owner before uploading any other file.

```sh
npx -y @getlinnk/cli@0.5.4 translate inspection.pdf --pages 1 --to en --out inspection-en.pdf --json
```

Keep the job ID private. The default prefers the illustrated PDF when available. Open the result and check both figures. For Word, Excel and PowerPoint keep the editable output in the original format.

[Assistant instructions](https://linnk.ai/agents.md) · [Another check for scanned newspapers](https://linnk.ai/support/examples/scanned-newspaper-chart-labels/)
