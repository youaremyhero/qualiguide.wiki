
# How to Update QualiGuide

This guide is written for non-coders who need to keep the QualiGuide guide data up to date on GitHub. It focuses on common changes such as editing application periods and adding or removing qualifications.
 
## 1) What you need
- A GitHub account with permission to edit this repository.
- A web browser. All steps below use the GitHub web editor—no local tools required.
 
## 2) File cheat sheet (where to edit what)
- `js/qualifications.js` – Application periods and the master list of local, international, and transfer qualifications.
- `js/resources.js` – Link lists shown on the results screen (common links and qualification-specific links).
- `js/surveyFlow.js` – The quiz questions and routing. Update this if you add/remove a qualification so the dropdown stays in sync.
 
> Formatting rules: follow the project style (two-space indentation, double quotes in JavaScript). Keep the `localQualifications` and `internationalQualifications` arrays alphabetical by `name`.
 
## 3) How to edit an existing application period
1. In GitHub, open `js/qualifications.js` and click **Edit** (pencil icon).
2. Find the qualification entry you need. Use the `name` or `id` to locate it.
3. Update the dates:
- `timeline.start` and `timeline.end` use the format `YYYY-MM-DD` (e.g., `2026-02-25`).
- `displayPeriod` and `openPeriodText` / `closedPeriodText` are the human-readable strings shown on the site.
4. For the Transfer pathway, edit the `periods` list instead of `timeline`.
5. Click **Preview** to double-check, then **Commit changes** with a short note like "Update A-Level dates for AY2026/2027".
 
## 4) How to add a new qualification
1. Open `js/qualifications.js` and locate the correct array:
- Local entries go inside `localQualifications`.
- International entries go inside `internationalQualifications`.
2. Copy an existing object as a template and paste it in alphabetical order by `name`.
3. Fill in the fields:
- `id`: unique, lowercase-with-dashes (e.g., `my-new-qual`).
- `name`: the display label users will see.
- `type`: `"local"` or `"international"`.
- `timeline`: `start` and `end` dates in `YYYY-MM-DD`.
- `openPeriodText`, `closedPeriodText`, and `displayPeriod`: plain text ranges (e.g., `"17 December 2025 to 23 March 2026"`).
- Optional flags: `standardisedTest`, `englishRequirement`, or `mtlUrl` if applicable.
4. Add matching resources in `js/resources.js`:
- Under `uniqueResources`, add a new section whose key matches your new `id`, and include at least one admission link.
- Reuse `commonResources` and `conditionalResources` where possible to avoid duplicates.
5. Keep the dropdown list in sync:
- `surveyFlow.js` builds options automatically from the arrays, so no extra step is needed unless you remove something (see below).
6. Commit the change with a clear message like "Add <Qualification Name> entry".
 
## 5) How to remove a qualification
1. Delete the object from `localQualifications` or `internationalQualifications` in `js/qualifications.js`.
2. Delete its matching block from `uniqueResources` in `js/resources.js`.
3. Confirm the qualification `id` is no longer referenced in `surveyFlow.js` (search for `end_<id>`). The dropdown will update automatically once the entry is removed from the arrays.
4. Commit with a message like "Remove <Qualification Name>".
 
## 6) Updating resource links only
- Edit `js/resources.js`.
- For links shown to everyone, update `commonResources`.
- For qualification-specific links, edit the matching `uniqueResources` block.
- Keep labels short and ensure URLs start with `https://`.
 
## 7) Quick QA checklist before saving
- Dates use `YYYY-MM-DD` in the `timeline`, and the visible strings match those dates.
- Arrays stay alphabetical by `name`.
- No trailing commas removed/added—keep the same style as neighboring lines.
- Resources use double quotes and include `label` and `url` keys.
 
## 8) Previewing your change (optional but recommended)
If you want to see the quiz with your changes:
1. From the repository root, click **Code** ▸ **Download ZIP**, then unzip locally.
2. Open a terminal and run `python3 -m http.server 4173` inside the folder.
3. Visit `http://localhost:4173/index.html` in your browser and click through a sample path to confirm the new dates or qualification appear.
 
Once ready, publish your updates to the GitHub wiki or keep this file linked there so others can follow the same steps.

<!--EndFragment-->
</body>
</html>