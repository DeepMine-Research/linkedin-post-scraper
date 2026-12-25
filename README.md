# LinkedIn Post Scraper

## Switch from Supreme Coder in 10 seconds

**From $0.29/1K LinkedIn posts, all-in, $0 start, no login. 5x cheaper than the most used LinkedIn post scraper on Apify.** Change one Actor ID if your input holds post links or LinkedIn content search links:

```diff
- run = client.actor("supreme_coder/linkedin-post").call(run_input=run_input)
+ run = client.actor("deepmine/linkedin-post-scraper").call(run_input=run_input)
```

<!-- price-sync: actor=deepmine/linkedin-post-scraper -->
| Price per 1,000 posts | This Actor | `supreme_coder/linkedin-post` | Cheaper |
| --- | ---: | ---: | ---: |
| Free | **$0.39** | $2.00 | 5x |
| Starter | **$0.39** | $2.00 | 5x |
| Scale | **$0.34** | $2.00 | 5x |
| Business | **$0.29** | $2.00 | 6x |
| Start fee | **$0** | $0.00005 per GB of memory | |

USD per 1,000 posts, Apify Store list prices checked December 24, 2026. The headline is the smallest gap of the four plans, rounded down. Add-ons of the other Actor are left out. You need an Apify account and token to run it.

**Profile or company links in your input?** This Actor skips them and does not charge for them. Use [LinkedIn Profile Posts](https://github.com/DeepMine-Research/linkedin-profile-posts) for profiles and [LinkedIn Company Posts](https://apify.com/deepmine/linkedin-company-posts) for company pages.

**Input mapping:** `urls`, `startUrls` and `post_urls` are read as `postUrls`, `maxPosts` and `limitPerSource` as the result limit, and `scrapeComments` as `includeComments`. Date filters are accepted but not applied, so filter on `postedAt`. Moving from `harvestapi/linkedin-profile-posts`? It reads whole profiles, and this Actor reads post links and searches. Switch to [LinkedIn Profile Posts](https://github.com/DeepMine-Research/linkedin-profile-posts), which keeps that input.

**Ready to import:** the [n8n workflow](n8n/workflow.json) and [MCP config](mcp/config.json) in this repo. More n8n, Make and MCP files are in [our templates](https://github.com/Preternix/apify-n8n-templates) and on [preternix.com](https://preternix.com/templates/).

Read individual public LinkedIn posts by URL, including text and available engagement counts. The examples call the hosted [Apify Actor](https://apify.com/deepmine/linkedin-post-scraper) and return its default dataset as JSON.

> **Running 100k+ rows a month?** Email [enterprise@preternix.com](mailto:enterprise@preternix.com) for a free 1,000-row side-by-side test and a Business plan cost projection.

## Copy-paste quickstart

Each snippet runs [LinkedIn Post Scraper](https://apify.com/deepmine/linkedin-post-scraper) by its permanent Actor ID, `cNX3uXdx33JUe0L70`, which stays the same even if the Actor is renamed. `maxTotalChargeUsd` stops the run at $0.05, well above what this small test costs at the price above.

Copy your `APIFY_TOKEN` from the [Apify integrations settings](https://console.apify.com/settings/integrations) first.

**Python** (`pip install "apify-client>=2.5"`)

```python
import os
from decimal import Decimal

from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("cNX3uXdx33JUe0L70").call(  # LinkedIn Post Scraper
    run_input={
        "postUrls": ["https://www.linkedin.com/posts/alitajran_windows11-microsoft-activity-7413933831029682176-nmqQ"],
        "includeComments": False,
    },
    max_total_charge_usd=Decimal("0.05"),
)
if not isinstance(run, dict):  # apify-client 3 returns an object
    run = {"defaultDatasetId": run.default_dataset_id}
for item in client.dataset(run["defaultDatasetId"]).iterate_items():
    print(item)
```

**Node.js or TypeScript** (`npm install apify-client`, save as `quickstart.mjs` or `quickstart.mts`)

```typescript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('cNX3uXdx33JUe0L70').call( // LinkedIn Post Scraper
  {
    postUrls: ['https://www.linkedin.com/posts/alitajran_windows11-microsoft-activity-7413933831029682176-nmqQ'],
    includeComments: false,
  },
  { maxTotalChargeUsd: 0.05 },
);
const { items } = await client.dataset(run.defaultDatasetId).listItems();
console.log(items);
```

**cURL** (waits for the run, then prints the dataset as JSON)

```bash
curl -sS -X POST "https://api.apify.com/v2/acts/cNX3uXdx33JUe0L70/run-sync-get-dataset-items?maxTotalChargeUsd=0.05" \
  -H "Authorization: Bearer $APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"postUrls":["https://www.linkedin.com/posts/alitajran_windows11-microsoft-activity-7413933831029682176-nmqQ"],"includeComments":false}'
```

**n8n** (copy the block, click the canvas, press Ctrl+V)

```json
{
  "nodes": [
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.apify.com/v2/acts/cNX3uXdx33JUe0L70/run-sync-get-dataset-items?maxTotalChargeUsd=0.05",
        "authentication": "genericCredentialType",
        "genericAuthType": "httpBearerAuth",
        "sendBody": true,
        "specifyBody": "json",
        "jsonBody": "{\"postUrls\":[\"https://www.linkedin.com/posts/alitajran_windows11-microsoft-activity-7413933831029682176-nmqQ\"],\"includeComments\":false}",
        "options": {
          "timeout": 310000
        }
      },
      "id": "d1d3fbfc-d788-5378-a016-30aedf3132cc",
      "name": "LinkedIn Post Scraper",
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4.2,
      "position": [
        0,
        0
      ]
    }
  ],
  "connections": {}
}
```

Open the node and create a **Bearer Auth** credential with your Apify token. Every result row becomes one n8n item.

**Make** (add the **HTTP** app, module **Make a request**)

| Setting | Value |
| --- | --- |
| URL | `https://api.apify.com/v2/acts/cNX3uXdx33JUe0L70/run-sync-get-dataset-items?maxTotalChargeUsd=0.05` |
| Method | `POST` |
| Header | Name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` |
| Body type | `Raw`, content type `JSON (application/json)` |
| Request content | `{"postUrls":["https://www.linkedin.com/posts/alitajran_windows11-microsoft-activity-7413933831029682176-nmqQ"],"includeComments":false}` |
| Parse response | `Yes` |
| Timeout | `300` |

Add an **Iterator** on `Data` to get one bundle per row. The n8n node and the Make module wait up to 5 minutes. For longer runs, start the run with `/runs` and read its dataset when it has finished.

**Claude, Cursor and other MCP clients** (sign in to Apify when asked)

```json
{
  "mcpServers": {
    "apify-linkedin-post-scraper": {
      "type": "http",
      "url": "https://mcp.apify.com/?tools=call-actor,deepmine/linkedin-post-scraper"
    }
  }
}
```

`call-actor` is the tool that accepts a spend cap, so ask your assistant to cap the run at $0.05.

Ready inputs in [examples/presets](examples/presets), each checked against the Actor's input schema on December 24, 2026:

- [`quickstart.json`](examples/presets/quickstart.json): the input above, one public post by URL.
- [`keyword-posts.json`](examples/presets/keyword-posts.json): 20 public posts for one phrase.
- [`post-with-comments.json`](examples/presets/post-with-comments.json): one post with its public comments.

The same ID is on the Actor's **API** tab in Apify Console. The name `deepmine/linkedin-post-scraper` works too (`deepmine~linkedin-post-scraper` in REST URLs).

## Quick start

Set `APIFY_TOKEN` in your shell using your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one example from the repository root. Each live invocation starts a separate run and may incur charges.

| Client | Install | Run |
| --- | --- | --- |
| [Python 3.11+](examples/python/run.py) | `python3 -m pip install 'apify-client>=2.5,<4'` | `python3 examples/python/run.py` |
| [Node.js 20+](examples/node/run.mjs) | `npm install --no-save --package-lock=false apify-client@2` | `node examples/node/run.mjs` |
| [curl 7.55+ and Bash](examples/curl/run.sh) | Use the system curl and Bash | `bash examples/curl/run.sh` |

Use `--dry-run` to print the input without installing the SDK, setting a token, or starting a run. To use your own input, pass its JSON file path as an argument. The SDK examples wait for the run to finish. For runs that could take more than five minutes, use an SDK or the [asynchronous runs API](https://docs.apify.com/api/v2/act-runs-post) instead of the synchronous HTTP request.

## Example input

Read one public post supplied in the Actor’s example without requesting comment text. See the [Actor input form](https://apify.com/deepmine/linkedin-post-scraper/input-schema) for more options.

```json
{
  "postUrls": [
    "https://www.linkedin.com/posts/alitajran_windows11-microsoft-activity-7413933831029682176-nmqQ"
  ],
  "includeComments": false
}
```

## Output fields

Selected dataset fields. Availability varies by record and input settings.

| Field | Meaning |
| --- | --- |
| `postUrl` | Post URL |
| `text` | Full post text when available |
| `authorName` | Author’s name when available |
| `postedAt` | When the post was published |
| `reactions` | Reaction count when shown |
| `comments` | Comment count when shown |
| `contentType` | Type of content attached to the post |

## Pricing

USD per 1,000 events, checked December 24, 2026. Your Apify plan sets the price. Check [current pricing](https://apify.com/deepmine/linkedin-post-scraper/pricing) before running at scale.

| Event | Free | Starter | Scale | Business | Platinum | Diamond | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Post | $0.39 | $0.39 | $0.34 | $0.29 | $0.29 | $0.29 | One post delivered to the dataset (its first comments, repost count and reactions by kind included). Each post is charged once per run; posts that are gone, hidden or not posts, and repeated URLs, are free. |

## SDK examples

The [Python](examples/python/run.py) and [Node.js](examples/node/run.mjs) scripts load [the example JSON](examples/input.json) and read the token from `APIFY_TOKEN`. These are the functions they use to start a run and read its dataset.

**Python**

```python
def run_actor(payload, token):
    from apify_client import ApifyClient

    client = ApifyClient(token=token)
    run = client.actor("deepmine/linkedin-post-scraper").call(run_input=payload)
    # apify-client 3 returns the run as an object, older versions as a dict
    if run is not None and not isinstance(run, dict):
        run = {"status": run.status, "defaultDatasetId": run.default_dataset_id}
    if not run or run["status"] != "SUCCEEDED" or not run["defaultDatasetId"]:
        raise RuntimeError("Actor run did not succeed; check Apify Console.")
    return list(client.dataset(run["defaultDatasetId"]).iterate_items())
```

**Node.js**

```javascript
export async function runActor(payload, token) {
  const { ApifyClient } = await import('apify-client');
  const client = new ApifyClient({ token });
  const run = await client.actor("deepmine/linkedin-post-scraper").call(payload);
  if (run?.status !== 'SUCCEEDED' || !run.defaultDatasetId) {
    throw new Error('Actor run did not succeed; check Apify Console.');
  }
  const dataset = client.dataset(run.defaultDatasetId);
  const records = [];
  for (let offset = 0; ; ) {
    const { items, total } = await dataset.listItems({ offset, limit: 1000 });
    records.push(...items);
    offset += items.length;
    if (items.length === 0 || offset >= total) return records;
  }
}
```

## MCP

Merge [mcp/config.json](mcp/config.json) into your MCP client configuration and replace `YOUR_APIFY_TOKEN` in your local copy. The [Apify MCP server](https://docs.apify.com/mcp) runs via `npx` with Node.js 22 or later.

```json
{
  "mcpServers": {
    "linkedin-post-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server@0.23.0",
        "--tools",
        "deepmine/linkedin-post-scraper",
        "--no-telemetry-enabled"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Example prompt: Read the LinkedIn post from the sample input and return its text and available engagement counts.

## n8n

Import [n8n/workflow.json](n8n/workflow.json). In **Run Actor**, select a Header Auth credential with header name `Authorization` and value `Bearer YOUR_APIFY_TOKEN`, using your own token. Start the manual trigger to run the HTTP Request node and read the dataset.

## FAQ

**Does the Actor return every comment?**  
No. With `includeComments` on, `topComments` contains only the comments shown on the public page.

**Can I preview the input without a run?**  
Yes. Append `--dry-run` to any command in the quick start.

The example code is available under the [MIT License](LICENSE).
