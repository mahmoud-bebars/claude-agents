# How to Report a Bug — {{PROJECT_NAME}}

A 5-minute guide for testers. Follow it and we can fix your bug without coming back to
ask questions.

---

## Before you start (one time only)

1. Create a free account at [github.com](https://github.com/signup).
2. Send your GitHub username to the project team so they can give you access to the repo.
3. Bookmark this link — it's where every report goes:
   **https://github.com/{{OWNER}}/{{REPO}}/issues**

---

## Step 1 — Check it's not already reported (30 seconds)

1. Open the Issues link above.
2. Type 1–2 keywords in the search box (e.g. `invoice total`, `login`).
3. **Found the same problem?** Don't make a new one — leave a comment with anything new
   (e.g. "also happens on my phone"), or just add a 👍 reaction.
4. **Not found?** Go to Step 2.

## Step 2 — Open a new report

1. Click the green **New issue** button.
2. Choose **🐞 Bug report** and click **Get started**.
3. Fill in the form (see Step 3 for what "good" looks like).
4. Click **Submit new issue**. Done.

## Step 3 — Fill in the form well

| Field                  | What to write                                            | Example                                                                                                  |
| ---------------------- | -------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| **Title**              | *Where* + *what's wrong*, in one line                    | ✅ `Orders: "Save" button does nothing on new order`<br>❌ `Bug` / `Not working` / `Urgent!!` |
| **Where in the app**   | The page/screen name — or paste the address bar link     | `Orders → New order`                                                                 |
| **Steps to reproduce** | Numbered clicks, from the start, so we can do the same   | `1. Log in as Staff` `2. Open Orders` `3. Click "New"` `4. Fill all fields, click Save`   |
| **What happened**      | What you actually saw — copy any error message exactly   | `Nothing happens. A red message says "Something went wrong".`                                            |
| **What you expected**  | What should have happened                                | `The order is saved and I go back to the list.`                                                        |
| **Screenshot / video** | Drag & drop the image or video right into the box        | *(see below)*                                                                                             |
| **Role you logged in as** | Your user type                                        | `Admin`, `Staff`, `Customer`…                                                                  |
| **Device & browser**   | What you used                                            | `Laptop, Chrome` / `Android phone, Chrome`                                                               |
| **App version**        | The number in the **footer at the bottom** of the app    | `v0.4.2`                                                                                                 |
| **How bad is it?**     | Pick one from the list                                   | *(see below)*                                                                                             |

### How bad is it? — pick honestly

- **🔴 Blocker** — I can't continue at all, and there's no way around it.
- **🟠 Major** — A feature is broken or shows wrong data (e.g. wrong totals, wrong stock counts).
- **🟡 Minor** — It works, but something is off or annoying and there's a workaround.
- **⚪ Cosmetic** — Looks wrong only (text, spacing, colors, typos).

---

## Screenshots & videos — the fastest way to help us

- **Windows:** `Win + Shift + S` → select the area → paste (`Ctrl + V`) into the form.
- **Mac:** `Cmd + Shift + 4` → drag the file into the form.
- **Phone:** take a screenshot normally, then attach it from your gallery.
- **Video** (best for "I click X and then Y breaks"): Windows `Win + Alt + R`, Mac
  `Cmd + Shift + 5`, or your phone's screen recorder. Keep it under 1 minute.

Show the **whole screen** (including the address bar) when you can — not a tiny crop.

---

## The golden rules

1. **One bug = one issue.** Found 3 problems? Make 3 issues. Mixed reports get lost.
2. **Try it twice.** If it only happened once and you can't make it happen again, still
   report it — but say *"happened once, couldn't repeat it"*.
3. **Facts, not guesses.** "The total shows 150 but the lines add to 200" beats
   "the calculation is broken".
4. **Never paste passwords** or real customers' private data. Blur them in screenshots.
5. **Watch your notifications.** If we comment with a question, please answer within a
   day or two — an unanswered issue can't move forward.

## Not a bug? Still tell us.

Ideas, confusing screens, or "it would be nice if…" are welcome too — open a
**New issue**, choose **💡 Suggestion / feedback**, and describe it in your own words.

---

## What happens after you submit

1. We read it and add labels (e.g. `bug`, `confirmed`).
2. If we need more info, we'll **comment and mention you** — you'll get an email.
3. When it's fixed, the issue gets **Closed**. Please re-test it on the next version and
   comment if it's still broken.

**Thank you — good reports save everyone hours.** 🙏
