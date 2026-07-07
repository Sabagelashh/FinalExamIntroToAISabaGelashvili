# Introduction to AI — Final Exam Answers
**Saba Gelashvili**

---

## Task 1 — Using Generative AI

Picture generated using **Google Gemini**, with a hippopotamus added to the original template picture.

![](picture-with-hippo.png)

---

## Task 2 — Creating a User Manual

*(See below for the full step-by-step manual for signing up on Google Gemini and adding the hippopotamus to the picture.)*

# User Manual: Adding a Hippopotamus to a Picture Using Google Gemini

This manual explains, step by step, how to sign up for Google Gemini and use it to add a hippopotamus to an existing picture.

## Step 1: Sign up for Google Gemini

1. Open your browser and go to **https://gemini.google.com**.
2. Click **Sign in** in the top-right corner.
3. If you already have a Google account, log in with it. If not, click **"Create account"** and follow Google's sign-up steps (name, birthday, email/username, password).
4. After signing in, you may see a short welcome/onboarding screen introducing Gemini's features — click through it.
5. You'll land on the main Gemini chat screen, ready to start a new conversation.

![](screenshot-signup.png)
*(Screenshot: the Gemini sign-in screen)*

## Step 2: Start a New Chat and Upload the Picture

1. Click **"New chat"** in the left sidebar (or the pencil/new-chat icon).
2. Click the **"+" (Insert assets)** icon in the message box.
3. Select **"Upload files"** and choose the picture template you downloaded from the exam link (`picture-template.jpeg`).
4. Wait for the image thumbnail to appear in the message box, confirming the upload succeeded.

![](screenshot-upload.png)
*(Screenshot: uploading the picture into the chat)*

Here is the original picture before editing:

![](picture-template-original.jpeg)

## Step 3: Ask Gemini to Add the Hippopotamus

1. In the message box, next to the uploaded image, type a clear instruction, for example:
   > "Add a realistic hippopotamus lying in a mud puddle in this picture, keeping the rest of the scene (mountains, lake, cows, sheep, man, dog) unchanged."
2. Press **Enter** or click the **send** button.
3. Gemini will generate an edited version of the image with the hippopotamus added. This usually takes just a few seconds to about a minute.

![](screenshot-prompt.png)
*(Screenshot: the prompt asking Gemini to add the hippopotamus)*

## Step 4: Review and Download the Result

1. Once the image is generated, click on it to view it full-size.
2. If the result isn't satisfactory, you can ask Gemini to regenerate it or refine it further (e.g., "make the hippopotamus bigger" or "move it closer to the shepherd").
3. When you're happy with the result, hover over the image and click the **download icon** to save it to your computer.

![](screenshot-result.png)
*(Screenshot: the final generated image inside Gemini)*

Here is the final result with the hippopotamus added:

![](picture-with-hippo.png)

## Summary

| Step | Action |
|---|---|
| 1 | Sign up / sign in at gemini.google.com |
| 2 | Start a new chat and upload the original picture |
| 3 | Type a prompt asking Gemini to add a hippopotamus |
| 4 | Review and download the edited picture |

**Note:** Replace the placeholder screenshot files (`screenshot-signup.png`, `screenshot-upload.png`, `screenshot-prompt.png`, `screenshot-result.png`) with your own real screenshots of the process before final submission.

---

## Task 3 — Finding the Graph

The graph below was reconstructed from the Navigator Bot's full node/edge data (start node **QORI**, goal node **YARA**). Directed edges are shown with a single arrowhead, undirected edges (`--`) as plain lines, and bidirectional edges (`<>`) with arrowheads on both ends and highlighted in gold.

![](graph.svg)

**Nodes:** QORI, GLOOM, QUEST, DELTA, ORIN, MIRA, JARO, MIST, XENON, YARA

**Edges:**
- QORI → GLOOM (weight 1)
- QORI → QUEST (weight 1)
- GLOOM → DELTA (weight 2)
- GLOOM — ORIN (weight 1, undirected)
- QUEST → MIRA (weight 1)
- QUEST ⟷ ORIN (weight 1, bidirectional)
- DELTA → JARO (weight 1)
- ORIN → MIST (weight 2)
- ORIN — XENON (weight 1, undirected)
- MIRA ⟷ XENON (weight 1, bidirectional)
- JARO → YARA (weight 1)
- MIST → YARA (weight 1)
- XENON → YARA (weight 2)
- DELTA → MIST (weight 2)
- ORIN → MIRA (weight 1)

---

## Task 4 — GPA Web Application

The application is committed under the `gpa/` directory of this repository as a single file: [`gpa/index.html`](./gpa/index.html).

It includes:
- **Subtask 1:** Auto-loaded course table (course, credit, grade, passed) from the Argus transcript plus 5 additional program courses.
- **Subtask 2:** Program name ("Computer Science") displayed at the top.
- **Subtask 3:** An info icon with a hover/click tooltip containing the translated (English) GPA calculation rules from Ilia State University's official document.
- **Subtask 4:** "Calculate" button — computes GPA from the courses shown, using the official GP conversion formula.
- **Subtask 5:** "Calculate with Introduction to AI" button — recalculates GPA assuming the Introduction to AI final score = current accumulated points (58) + 30 final exam points = 88.
