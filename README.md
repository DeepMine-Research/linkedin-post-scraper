# LinkedIn Post Scraper

Read individual public LinkedIn posts by URL, including text and available engagement counts. The examples call the hosted [Apify Actor](https://apify.com/deepmine/linkedin-post-scraper) and return its default dataset as JSON.

## Quick start

Set `APIFY_TOKEN` in your shell using your [Apify integrations settings](https://console.apify.com/settings/integrations). Run one example from the repository root. Each live invocation starts a separate run and may incur charges.

| Client | Install | Run |
| --- | --- | --- |
| [Python 3.11+](examples/python/run.py) | `python3 -m pip install 'apify-client>=3,<4'` | `python3 examples/python/run.py` |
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

Pricing checked on 2026-11-30 UTC. Prices are in USD per 1,000 events. Your Apify plan determines the tier. Check [current pricing](https://apify.com/deepmine/linkedin-post-scraper/pricing) before running at scale.

| Event | FREE | BRONZE | SILVER | GOLD | PLATINUM | DIAMOND | When charged |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Post | $0.95 | $0.79 | $0.69 | $0.59 | $0.59 | $0.59 | One post delivered to the dataset (its first comments, repost count and reactions by kind included). Each post is charged once per run; posts that are gone, hidden or not posts, and repeated URLs, are free. |

## SDK examples

The [Python](examples/python/run.py) and [Node.js](examples/node/run.mjs) scripts load [the example JSON](examples/input.json) and read the token from `APIFY_TOKEN`. These are the functions they use to start a run and read its dataset.

**Python**

```python
def run_actor(payload, token):
    from apify_client import ApifyClient

    client = ApifyClient(token=token)
    run = client.actor("deepmine/linkedin-post-scraper").call(run_input=payload)
    if run is None or run.status != "SUCCEEDED" or not run.default_dataset_id:
        raise RuntimeError("Actor run did not succeed; check Apify Console.")
    return list(client.dataset(run.default_dataset_id).iterate_items())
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
