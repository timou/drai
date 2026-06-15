# Medical Research Guide Using AI

This guide outlines how to strategically use frontier AI models for medical research. It's targeted as a self-help guide for someone carrying out medical research for themselves, or for someone close. I've been asked for what I have done by friends, neighbours and colleagues, so I am sharing my process here.

The goal is not self-diagnosis or determining treatment. Instead, it is designed to help you prepare for a medical appointment as an informed patient with highly specific questions. The models can give you new ideas for both diseases and treatment plans that a busy medical system may overlook. You are your own best advocate, and frontier models can help you prepare.

That said, models can be wrong (and very confidentally wrong) and doctors can be wrong. Critical thinking is probably the most important skill in an AI age. If you come out of an AI session with a new conviction, ask yourself what would change your mind.

## Models and Setup

*   **Tool Selection:** Use Gemini, Claude, and ChatGPT. These are today's frontier models. Their orchestrators may have access to grounding data (like medical journals and data) that you do not.
*   **Tier:** Subscribe to the minimum paid tier for each to access the latest models, largest context windows, and advanced reasoning capabilities. 
*   **Settings:** Set all models to utilize maximum reasoning.
*   **Workspace:** Keep each model open in a separate browser tab.
*   **Scratchpad:** Use a text editor for notes and to record successful prompts for reuse.
*   **Data Management:** Maintain a folder of relevant artifacts, such as scan results and blood test histories. Transcribing longitudinal blood test results into a spreadsheet for upload is often more efficient than attaching raw documents. This also helps maintain some degree of confidentiality.

## Privacy and Safety

Consumer-tier AI products are not private. You should implement data hygiene:

*   **Opt-Out:** Check the settings for each model and enable options to exclude your conversations from AI training.
*   **Aggressive Anonymization:** Medical exports and scans often contain identifying metadata, such as names, dates of birth, and facility locations. Completely strip this metadata before uploading. Using a spreadsheet that removed names, dates of birth (keep, say, 45 year old female). 
*   **Handling Scans:** Steer away from raw image files of CT, MRI, or ultrasound scans, as general AI cannot reliably read medical imaging pixels. Always use the transcribed text-based radiologist's report instead.

## Prompting Strategy: Education Over Diagnosis

Use a structured prompt similar to this:

> "I am researching diagnoses for a 45-year-old male patient who presented with `<clinical symptoms>`. He underwent a CT scan on `<date>`; the transcribed radiologist's report findings are `<findings>`. The primary doctor recommended `<treatment/dose>`. Critically review this information and provide a ranked differential diagnosis, explicitly including common and benign possibilities. For the top candidates, explain the specific tests or findings that would distinguish between them. Finally, state plainly what you cannot determine from this data and explain your overall level of confidence."

## Highlighting Uncertainty

Forcing the model to articulate its blind spots is critical. A response that honestly identifies missing data and acknowledges an inability to assess prognosis is far more valuable than a confident, fabricated narrative built on limited data points.

## Cross-Checking Models

Do not feed an impressive-sounding answer from one model into the others to build consensus. This creates a dangerous echo chamber for several reasons:

*   **Drama Bias:** It selects for dramatic, rare outcomes over likely ones.
*   **Sycophancy:** Models are inherently agreeable and will simply confirm your leading prompt.
*   **False Consensus:** The models share overlapping training data and biases, meaning agreement carries unwarranted emotional weight and is closer to a single opinion than three independent ones.

Instead, force the models to argue by playing devil's advocate. Use an adversarial prompt:

> "Another analysis proposed `<diagnosis X>` based on `<reasoning>`. Make the strongest possible clinical case that X is completely wrong. What more common conditions present exactly the same way? What specific evidence would I expect to see if X were true that is currently absent here?"

## Verifying Literature and Treatments

*   **Citations:** AI models will fabricate highly realistic but entirely fake citations, including plausible authors and invented numbers. Treat any uncited claim as fiction until you verify it yourself using an actual search tool and the primary source material. You can use a conversation with another model as a fact-checker, asking it to critically verify the sources from actual papers, and if the content of the paper actually supports the argument or not.

## Going to the Doctor

The objective is some solid questions for a discussion with a medical professional. Bring your differential list and targeted questions. In particular, a battle plan for tests and evidence that would confirm or deny some of the hypothesis.

## Critical thinking

When you feel like you've had a breakthrough, remember that AI can be wrong, and it has a tendency towards sycophancy that can make you very confident in something that's wrong. We asked the models above to challenge each other; also challenge yourself. Have in your mind what would convince you a hypothesis is wrong, and pursue that.
