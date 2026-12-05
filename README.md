# LinkedIn Roulette 🎰

A silly web app for reconnecting with your LinkedIn network.

### ▶️ Play it now: **[paulajgriffin.github.io/li-roulette](https://paulajgriffin.github.io/li-roulette/)**

Load your `Connections.csv`, pull the slot machine lever, and get challenged to reach out to a random connection with a prompt like **THROWBACK**, **CONGRATS**, or **GOSSIP**.

## How to play

1. Open the [live site](https://paulajgriffin.github.io/li-roulette/), or open `index.html` in a browser. It's a single file with no build step or install.
2. Load your `Connections.csv` (see below for how to get it).
3. Optionally filter by job title, company, or the year you connected.
4. Hit **SPIN!** (or pull the lever). The top reel picks your mystery guest and the bottom reel picks your challenge.
5. Reach out, then click **I did it! 🎉** to add them to the **Hall of Fame**. Or click **Chicken out 🐔**, enjoy the chicken stampede, and they land in the **Chickens of Shame** (you can redeem yourself later).

To try it without your own data, click **play with sample data instead**.

## Getting your Connections.csv

1. On LinkedIn, go to **Settings & Privacy → Data privacy → Get a copy of your data**.
2. Choose **Connections** and request the archive.
3. When LinkedIn emails you, download and unzip it. The file you want is `Connections.csv`.

## Privacy

Your file is read entirely in your browser. Nothing is uploaded, sent anywhere, or saved, not even to browser storage. Closing or refreshing the tab clears everything. Use **Copy** or **Download CSV** in the Hall of Fame if you want to keep your list.

## Customizing the challenges

The challenges live in the `WEDGES` list in `index.html`. Each one has a short `label` (shown as a colored tag on the reel) and a `tpl` prompt. Prompts can use these placeholders:

- `{first}`: the person's first name
- `{company}`: their company
- `{aPosition}`: their job title with "a" or "an" in front
- `{yearsPhrase}`: how long you've been connected, like "3 years"

---

Made for fun. Not affiliated with LinkedIn.
