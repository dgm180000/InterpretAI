# InterpretAI 4.0

**An offline ASL recognition prototype for healthcare communication**

**2nd place out of 23 teams** · 2026 AIMD Premier Case Competition · UT Dallas · Team 22

**[Watch our 2026 AIMD case competition video on YouTube (4:59)](https://www.youtube.com/watch?v=Mv5D5vkJKFw)**

[Download the prototype](./InterpretAI-4.0-source.zip) · [Try the demo](#try-the-demo) · [Original repository](https://github.com/asad4mohamed/InterpretAI-2)

Our team explored a question about rural healthcare access. When a qualified American Sign Language (ASL) interpreter is delayed, how can a Deaf patient communicate a request while retaining control over what a clinician sees?

InterpretAI suggests English words for individual signs. The person signing can review, correct, or reject those suggestions before sharing them. That choice matters because a confident prediction can still be wrong.

> **Research prototype only.** InterpretAI recognizes isolated signs and static fingerspelling. It cannot translate full ASL sentences, has not been clinically validated, and cannot replace a qualified interpreter. Use simulated information for demonstrations.

## My contribution

I worked with three teammates on the competition proposal. My focus was evaluating the prototype from the perspective of patient–clinician communication and presenting our team’s work.

- Tested the ASL recognition prototype for technical errors and assessed its suitability for communication between Deaf patients and clinicians.
- Challenged design assumptions as we considered where automated recognition could help and when a human interpreter should take over.
- Wrote the team’s video script, designed the slide deck, and coordinated rehearsals for a judging panel that included representatives from IBM and UT Southwestern Medical Center.

This is [Durga Mandadapu’s portfolio fork](https://github.com/dgm180000/InterpretAI) of [Asad’s original repository](https://github.com/asad4mohamed/InterpretAI-2). The source archive contains the team prototype.

## Try the demo

The quickest way to see how the system handles uncertainty is to replay a recorded sign and review the result. No webcam or cloud credentials are required for this walkthrough.

1. Download [InterpretAI-4.0-source.zip](./InterpretAI-4.0-source.zip) and extract it.
2. Install [Node.js](https://nodejs.org/) 22 or later. Open a terminal in the extracted `InterpretAI-4.0` folder, where `package.json` is located.
3. Run these commands in order. The first build needs internet access to download the tracking models.

```sh
npm ci
npm run build
npm run start
```

4. Open [http://127.0.0.1:3000](http://127.0.0.1:3000) in Chrome or Edge. Keep the terminal open.
5. Select **Sign recognition** → **Download sign recognition** (about 48 MB) → **Show replay clips**. Choose one of six recordings.
6. Review the prediction in **Recognised signs, in order**. Try correcting a suggestion, undoing a selection, or rejecting the text. In the communication workspace, only confirmed text enters the conversation.

For live input, grant camera permission and keep your head and shoulders in view. Sign one word, then pause or lower your hands before the next. Press `Ctrl+C` in the terminal to stop the server.

## How recognition works

| Stage | Implementation |
| --- | --- |
| Capture | MediaPipe Holistic tracks hand, pose, and lip landmarks across video frames. |
| Classify | A transformer runs in the browser through ONNX Runtime Web and ranks candidates from a vocabulary of 250 isolated signs. |
| Review | The interface flags uncertain predictions and lets the signer edit the sequence. A small set of predefined phrase mappings can suggest short English phrases. |
| Fingerspell | A separate model recognizes 24 static ASL letters. J and Z require motion and are excluded. |
| Work offline | The Next.js and TypeScript app caches the interface and downloaded recognition tools. Optional cloud integrations require connectivity and separate configuration. |

## What the evaluation shows

In the bundled evaluation, the model’s first choice matched the recorded label for **72.1% of 14,396 isolated-sign clips** from three signers excluded from training. The correct label appeared among the top three predictions **85.3%** of the time.

That gap helps explain why the interface offers alternatives. Even with three choices, the intended sign was sometimes missing. These results measure isolated-sign classification on a dataset. They do not establish accuracy in clinical conversations or across regional signing variations.

The archive includes the evaluation details in `public/models/asl-signs-v1/model-meta.json` and `metrics.json`. The prototype credits GestureSign for the recognition model and Google’s Isolated Sign Language Recognition dataset for the training data.

## What we proposed for rural healthcare

Our competition proposal went beyond the software demo. We outlined safeguards and a plan to evaluate them with Deaf patients and clinicians before considering clinical use.

| Proposed safeguard | What we would evaluate |
| --- | --- |
| Keep interpreter access available throughout the visit and escalate uncertain or high-stakes exchanges. | Time to reach an interpreter, missed escalations, and differences in escalation rates across groups. |
| Use teach-back to check whether the clinician and patient share an understanding of the next step. | How often misunderstandings are identified and resolved before the visit ends. |
| Involve Deaf community members in oversight and review performance across signing variations. | Which signs or workflows lead to repeated corrections, and whether those patterns differ across groups. |

For a future pilot, we would also track screening and vaccination completion. The question is whether patients can follow through on care, even when the technology makes mistakes.

## Developer notes

See `START-HERE.md` inside the archive for camera setup, optional integrations, and model evaluation instructions. Run `npm test` for unit tests. For browser tests, run `npm run test:setup` followed by `npm run test:e2e`.

The bundled build flagged Next.js 16.4.2 for a security update. Review and update the dependency before deploying the prototype publicly.
