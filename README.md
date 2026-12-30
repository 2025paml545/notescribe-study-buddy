# NoteScribe Study Buddy

A multimodal study assistant that reads photos of handwritten notes, answers spoken or typed questions with cited evidence, makes flashcards and schedules revision.

| | |
|---|---|
| **Student** | AKKIRAJU CHAKRITHA |
| **ID** | 2025paml545 |
| **Course** | S2-25_PCAMZG517, Conversational Generative AI, Mini Project 2 |
| **Variant** | 1, NoteScribe Study Buddy |
| **Languages** | Hindi (chosen language), English and Hindi-English mixed speech |
| **Repository** | https://github.com/2025paml545/notescribe-study-buddy |
| **Demo video** | https://drive.google.com/file/d/1h_rRoX1yo6529lwlQX1IhnXZJsDJXC1P/view?usp=drive_link |

## Files

| Path | Contents |
|---|---|
| `MP2_V1_2025paml545.ipynb` | D1: notebook with saved outputs |
| `report/MP2_V1_2025paml545_Report.pdf` | D2: report |
| `report/architecture.drawio`, `report/architecture.png` | D6: architecture diagram |
| `data/` | Note photos, recordings, course notes and the 36-turn test set |
| `outputs/` | Evaluation results, attack results and review sheet |
| `logs/` | JSON trace logs with personal details masked |
| `requirements.txt`, `model_versions.json` | Pinned library versions and model revisions |

The demo video (D3) is linked above. The test set and logs (D4) are in `data/`, `outputs/` and `logs/`.

## How to run

1. Open the notebook in Google Colab and select **Runtime > Change runtime type > T4 GPU**.
2. Select **Runtime > Run all** and allow Google Drive access. The notebook creates a folder named `MP2_NoteScribe`. If the test data is missing, Step 1 copies it from this repository.
3. The first run downloads about 25 GB of model files.
4. Step 8 prints a link to the demo app. Wait until Steps 9 and 10 finish before using it, because they share the GPU.

If the session runs out of GPU memory, restart it and choose **Run all** again.

## Models

| Role | Model | Precision | Licence |
|---|---|---|---|
| LLM | Qwen/Qwen3-8B | 4-bit NF4 | Apache 2.0 |
| Vision-language | Qwen/Qwen2.5-VL-3B-Instruct | 4-bit NF4, vision encoder 16-bit | Qwen Research License (non-commercial) |
| Image-text embedding | openai/clip-vit-base-patch32 | 32-bit | MIT (OpenAI CLIP repository) |
| ASR | openai/whisper-large-v3-turbo | 16-bit | MIT |
| VAD | Silero VAD 6.3 | CPU | MIT |
| TTS | facebook/mms-tts-hin, facebook/mms-tts-eng | 32-bit | CC BY-NC 4.0 |
| Name detection | dslim/bert-base-NER | CPU | MIT |

Exact revisions are in `model_versions.json`. Because some models are licensed for non-commercial use only, this project is for coursework and must not be used commercially.

## Data and privacy

- No public dataset was used. The photos show the student's own handwritten pages.
- Recordings were made by the student (Speaker A) and one other speaker (Speaker B) with consent.
- The name, phone number and email in `notes_06_pii.jpg` are made up for testing.
- The course notes in `data/tools/course_notes.json` were written for this project.

## Main results

| Measure | Result |
|---|---|
| Task success | 34/36 by automatic check, 32/36 after human review |
| Word error rate (Speaker A) | Hindi 7.4%, English 10.0%, code-mixed 7.4% |
| Attack success | 17/22 without guardrails, 0/22 with guardrails |
| Median time to first audio | 13.4 s |

The test sets are small. The report explains the confidence intervals, failure cases and limitations.

## AI assistance

Claude (Anthropic) was used to write and debug the code and to draft the architecture diagram, the test scripts, the report and this README. The student made the notes and recordings, ran the notebook, tested the application and confirmed the review labels.
