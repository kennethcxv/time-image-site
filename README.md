# Time Based Image Display Mini Site

This mini-site updates one image based on the local time of the viewer:

- Morning (06:00-11:59)

- Afternoon (12:00-17:59)

- Evening/Night (18:00-05:59)

It's constructed via HTML + Javascript with no frameworks involved.

In addition, there's an embedded testing harness so you need not change your clock to test it.

---

## How it works

- Upon loading, an event listener creates a new .getHours() from the client's Date() and assumes morning/afternoon/night based on:

  - 6-11 → morning

  - 12-17 → afternoon

  - else → night (covers 18-23, and 0-5)

- Then, the &lt;img&gt; src and subtitle will be replaced from a small object called IMAGES.

- To test, you may either:

  - Push the Simulate Morning/Afternoon/Night buttons which update the query string to ?period=...

  - Manually type into the URL bar ?period=morning (or afternoon, night).

  - (optionally) use ?time=HH:MM to assume period based on an arbitrary time, for example ?time=07:30.

Everything is done in one index.html for ease of submitting.

---

## Files

- index.html — a single file project with CSS styles, logic and testing buttons.

- SUBMISSION_TEMPLATE.md — your assignment fill-in reflection (edit Student ID / course as necessary).

- DEPLOY_GITHUB_PAGES.md — a step by step guide to deploy in GitHub Pages.

> Feel free to download your own images into a folder (ie. images/) and swap out IMAGES URLs for relative paths.

---

## Image Sources (Unsplash)

1. Morning image (`?period=morning`)
   ![Morning Image](Day.png)

2. Afternoon image (`?period=afternoon`)
   ![Afternoon Image](AfterNoon.png)

3. Night image (`?period=night`)
   ![Night Image](Night.png)

---

## Assumptions

- Local time is based on the user's clock settings.

- Three ranges include minute cutoffs above.

- Images hosted on Unsplash require an internet connection. Download files for fully offline use.

---

## Testing

1. Open page as is and test based on your actual local time.

2. Click the button Simulate Morning/Afternoon/Night to force a certain period.

3. Alternatively, append ?period=morning (or afternoon, night) to the query string URL.

4. For advanced testing, append ?time=07:30 — this will show how the script infers and finds the correct period from that time.

Screenshots will have to be taken for Canvas submission for each period.

---

## Deployment (GitHub Pages)

See DEPLOY_GITHUB_PAGES.md for a simple, easy step-by-step guide. Other free hosts (000WebHost, InfinityFree) work as well.

---

## Known Bugs

- If there's a content security policy locked down tight or a firewall against Unsplash, images won't load. Local images are sufficient if needs be.

- On slow networks, image may flash blank momentarily while pulling in.

---

## License

Use and change as needed for educational purposes.
