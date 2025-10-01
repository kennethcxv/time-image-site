Assignment Submission Template

1. Assignment Information and Submission Details (0.5 Points)

Name: Kenneth Camacho

Student ID: KC23BV

Course: COP 4813

Professor: Dr Ahsan Abdullah

Due Date (mm-dd-yyyy): 10-01-2025

1. Problem and Purpose of the Program (0.5 Points)

Name: Time‑Based Image Display Webpage

Purpose: Create a simple webpage using HTML and JS that switches one image in response to the time of day someone is viewing it (morning/afternoon/evening), host it on a free site, and prepare a write‑up justifying how it works and what assumptions were made.

2. Files and Code (2.0 Points)

Code exists in a single index.html file which is clearly commented on. The images are compiled into a small configuration object.

Indenting/formatting are per HTML/CSS/JS standards.

An internal testing method exists for each time period (render by button click or URL query param).

Submission includes:

- index.html (working, commented)

- README.md (how it works, what assumptions were made, who to credit)

- DEPLOY_GITHUB_PAGES.md (how to see it hosted)

- SUBMISSION_TEMPLATE.md (this template)

3. Screenshots of Results (1.0 Point)

At least three screenshots evidencing:

1. Morning image (`?period=morning`)
   ![Morning Image](Day.png)

2. Afternoon image (`?period=afternoon`)
   ![Afternoon Image](AfterNoon.png)

3. Night image (`?period=night`)
   ![Night Image](Night.png)

4. Data or Output Results (2.0 Points)

The final output is the displayed webpage with the rendered output deduced as:

Period badge selected (MORNING / AFTERNOON / NIGHT);

The image associated to that time period;

The caption rendered under the image (i.e., "Good afternoon -- bright look of day (12:00-17:59)");

The time at the top of the screen.

These confirm the logic is properly working, visible in screenshots, and praised.

5. Evaluation of Data or Output Results (1.5 Points)

Validation of Corrections: Period assignment was verified through query overrides and manual experimenting. Assuming [6,12) = morning, [12,18) = afternoon, else night — is accurate as [0, 6) detects night through assumed user sleeping hours.

Problems Encountered: Hot‑linking to images might only work while online. If the user has CSP against chosen images or a VPN/network in which they cannot view images, those hot‑links will not work. This is solved by allowing local images.

Learned for Next Time: Putting images into a configuration object was tedious at first, but allowed for optional source swapping or even additional times of day ("late night") without needing to adjust the rendered logic.

6. Summary of Project (1 Point)

Project Summary: Created an accessible single‑page site that dynamically renders based on user time assumed by their device, redirecting/adjusting images in a straightforward manner that could be easily tested.

Future Improvements: Give time to preload images instead of showing blank white if loading slowly; animate image swap; geo-locate user for sunrise/sunset ranges instead of static day/night breaks.

7. Reflective Assignment Questions (1.5 Points)

Most Difficult Part: Testing without adjusting system time. Solved with user query parameters ?period=morning|afternoon|night or ?time=HH:MM) plus buttons on the page which modifies URL, for easy observability/repeatability.

Where It'd Be Best to Add New Functionality: If I were to make a feature that logs every time a period change occurs, I'd put it after the loading phase in render() since that's where time is determined to see what needs to happen next, and would allow for automatic and manual simulation of testing queries to see if it worked.

Mistake I Made: Initially excluded [0-5) from being night because an off-by-one check was created mistakenly. By explicitly returning "night" as the last option cleared up my misunderstanding and made sure I learned my boundary checks needed testing!

8. Optional Bonus Question(s) for an Additional .5 Points (0.5 Points)

The fact that it's a single‑file page with no extra bells/whistles was intentional to keep easier for grading and seeing it all on one page!

Design wise, there are HTML labels that allow for ARIA components to speak text to visually impaired users; the current time being rendered each second as live region helps dynamically update what needs to stay correct; clear buttons serve their purpose without much help!
