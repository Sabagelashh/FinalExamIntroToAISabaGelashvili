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

## Step 1: Sign up / Sign in to Google Gemini

1. Open your browser and go to **https://gemini.google.com**.
2. Click **Sign in** in the top-right corner.
3. If you already have a Google account, choose it from the account picker. If not, click **"Use another account" → "Create account"** and follow Google's sign-up steps (name, birthday, email/username, password).
4. Google will show your list of signed-out accounts to choose from (or let you add a new one).
5. Once signed in, you'll land on the main Gemini chat screen, ready to start a new conversation.

![](screenshot-signup.png)
*(Screenshot: the Google account picker used to sign in to Gemini)*

## Step 2: Upload the Picture and Ask Gemini to Add the Hippopotamus

1. Start a new chat and upload the picture template downloaded from the exam link.
2. Type an instruction asking Gemini to add a hippopotamus, for example:
   > "add a Hippopotamus to this picture"
3. Gemini generates a first attempt. In this case, the first attempt added a hippo to a *different, unrelated water scene* rather than into the uploaded shepherd picture, and a second attempt edited the correct picture but only rearranged a wooden post/photo panel — without actually adding a hippo yet.

![](screenshot-prompt.png)
*(Screenshot: the chat showing the initial prompt and Gemini's first — inaccurate — attempts)*

Here is the original picture before editing:

![](picture-template-original.jpeg)

## Step 3: Refine the Prompt Until the Result Is Correct

AI image edits don't always get it right on the first try — refining your prompt is a normal part of the process.

1. When the result isn't what you wanted, reply with a clearer, more specific instruction. For example, after Gemini only modified the photo panel instead of adding an animal:
   > "not a photo pannel add real hippo in an enviroment"
2. Gemini then generated a new version with an actual hippopotamus lying in a mud puddle in the grass, in front of the shepherd and his animals — matching the original scene correctly this time.
3. Review the result carefully. If it's still not right, keep giving more specific feedback (mention exact placement, size, or pose) until the picture matches what you need.

![](screenshot-result.png)
*(Screenshot: the follow-up prompt correcting Gemini, and the resulting image with the hippo correctly added)*

## Step 4: Download the Final Result

1. Once satisfied with the generated image, hover over it and click the **download icon** to save it to your computer.
2. Insert the saved image into your `answer.md` file for Task 1.

Here is the final result with the hippopotamus added:

![](picture-with-hippo.png)

## Summary

| Step | Action |
|---|---|
| 1 | Sign in to gemini.google.com with a Google account |
| 2 | Upload the original picture and ask Gemini to add a hippopotamus |
| 3 | Refine the prompt if the first attempt is wrong (as happened here — it took two corrections) |
| 4 | Download the final, correct image |

**Note:** This manual documents the actual back-and-forth used to produce the Task 1 image — the first two attempts didn't add a real hippo, and it took a more specific follow-up prompt to get the correct result.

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
