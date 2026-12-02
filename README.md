# GivingTuesday 2026 Nonprofit Map

This is a static, single-page map of the nonprofits my LinkedIn network shared on GivingTuesday 2026. It has no build step and needs no API keys.

| File | What it is |
| --- | --- |
| `index.html` | The whole page: layout, styles and map code (Leaflet + CARTO/OpenStreetMap tiles, loaded from cdnjs) |
| `nonprofits.json` | The data. Edit this file to add or change organizations. |

## Add an organization

Add an object to the array in `nonprofits.json`. Watch the commas between entries.

```json
{
  "name": "Example Food Bank",
  "location": "Austin, TX",
  "category": "food",
  "region": "us",
  "pins": [{ "city": "Austin, TX", "lat": 30.2672, "lng": -97.7431 }],
  "mission": "One sentence: what they do and for whom.",
  "website": "https://example.org",
  "donate": "https://example.org/donate"
}
```

| Field | Required | Notes |
| --- | --- | --- |
| `name` | yes | Shown in bold on the card and in the list. |
| `location` | yes | Text shown under the name, for example `Chicago, IL & Dallas, TX`. |
| `category` | yes | The type of work. It sets the icon on the pin, list item and card. Use one of the keys below. |
| `region` | yes | `"us"` or `"international"`. This drives the filter and the list sections. |
| `pins` | yes | One `{ city, lat, lng }` per place. Add several pins for multi-city organizations; they all open the same card. Optional `zoom` (default `11`) sets how far the map zooms in when someone picks the organization from the list. Use about `6` or `7` for a state or country, and `4` for national. |
| `national` | no | `true` lists the organization under **National** and draws a hollow ring pin. |
| `mission` | yes | The hero line on the card. Keep it to one sentence. |
| `website` | no | Leave it as `""` to hide the **Visit website** button. |
| `donate` | no | Leave it as `""` to hide the **Donate** button. |
| `note` | no | Internal note. It isn't displayed on the page. |

### Categories

| Key | Label shown |
| --- | --- |
| `arts` | Arts |
| `homelessness` | Homelessness Services |
| `climate` | Climate Action |
| `economic` | Economic Opportunity |
| `domestic-violence` | Domestic Violence Support |
| `mental-health` | Mental Health |
| `youth` | Youth & Play |
| `education` | Education |
| `humanitarian` | Humanitarian Aid |
| `community` | Community Development |
| `women-girls` | Women & Girls |
| `food` | Food Access |
| `workforce` | Workforce & Careers |

To add a new category, add an entry to the `CATEGORIES` list near the top of the script in `index.html`. Each entry has a label and a 24×24 SVG line icon. An unknown key falls back to a plain dot icon labeled "Community".

To find coordinates, search the address on [openstreetmap.org](https://www.openstreetmap.org), right-click the spot, choose **Show address**, and copy the latitude and longitude.

Pins only cluster when they overlap on screen. The map fits itself to every pin when it loads, so new locations anywhere in the world just work.

## Preview locally

Browsers block `fetch()` for files opened straight from disk (`file://`), so serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy to GitHub Pages

1. Create a new public repository on GitHub, for example `givingtuesday-2026`.
2. Upload `index.html`, `nonprofits.json` and `README.md` to the repository root. You can use **Add file → Upload files** on github.com, or run `git push`.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, the branch to **main**, and the folder to **/ (root)**, then click **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/givingtuesday-2026/`.

To update the site later, edit `nonprofits.json` on github.com and commit. Pages redeploys automatically.

**Netlify alternative:** drag the folder onto https://app.netlify.com/drop.

## Optional footer credit

`index.html` has a hidden Daybreak Collaborative credit in the footer. To show it, replace `#DAYBREAK-URL` with the real link and delete the `hidden` attribute from `<span id="credit" hidden>`.
