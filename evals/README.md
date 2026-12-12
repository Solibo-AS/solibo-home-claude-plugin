# Local plugin evaluations

The suite covers eight skills with 40 cases, 165 graders and 79 mocked MCP tools. The prompts and responses use fictional people, companies, addresses, documents, financial records and payment identifiers. All links resolve under reserved example domains. The mock tool catalog supplies names, argument shapes and a short label for each tool.

## Run a case

From the repository root, stage the plugin and its evals in a temporary directory. Set the staged manifest's enablement flag so the eval can load the plugin. The directory submitted to Claude is `solibo-home/`.

```sh
stage=$(mktemp -d)
cp -R solibo-home "$stage/solibo-home"
cp -R evals "$stage/solibo-home/evals"
python3 - "$stage/solibo-home/.claude-plugin/plugin.json" <<'PY'
import json
import sys
from pathlib import Path

manifest = Path(sys.argv[1])
data = json.loads(manifest.read_text())
data["defaultEnabled"] = True
manifest.write_text(json.dumps(data, indent=2) + "\n")
PY
claude plugin eval "$stage/solibo-home" --case 'meeting-agenda/*' --runs 1 --mocks record --no-publish --max-cost-usd 5
```

Claude Code runs the prompts and graders using your signed-in model account. The mocked MCP responses supply all company data. Remove the case filter to run the full suite and adjust the cost limit for the larger run. Claude Code prints the results directory when the run finishes.
