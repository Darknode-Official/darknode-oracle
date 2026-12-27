# ORACLE

Threat intelligence platform with IOC management, APT tracking, and STIX 2.1 visualization.

Part of [Darknode](https://darknode.ai)'s team training.

## Features

ORACLE is a browser-based threat intelligence platform built entirely in vanilla JavaScript. It teaches intelligence analysis, indicator management, and adversary tracking through interactive, data-rich scenarios.

### 7 Intelligence Tabs

- **Intel Dashboard** -- Threat landscape overview with active campaigns, top threat actors, trending IOCs, and regional attribution map
- **IOC Manager** -- Add, import, search, and manage indicators of compromise (IP, domain, hash, URL, email, CVE) with CSV/JSON import/export
- **Threat Actors** -- 29 APT group profiles with aliases, nation-state attribution, MITRE ATT&CK TTPs, target sectors, and notable campaigns
- **Campaign Tracker** -- Link IOCs to campaigns with timeline view, Diamond Model analysis (Adversary, Infrastructure, Capability, Victim), and Kill Chain mapping
- **STIX Viewer** -- Parse STIX 2.1 JSON bundles and render interactive relationship graphs with draggable SVG nodes and object inspector
- **Feed Aggregator** -- Reads CISA KEV, ThreatFox, URLhaus and botnet C2 feed files from the host site (`/data/feeds/*.json`) and correlates them with the IOC database; when they are missing, as in a standalone copy, it shows built-in sample entries. MalwareBazaar is listed but has no feed
- **Reports** -- Generate 4 report types (Executive Brief, Technical Analysis, IOC Report, Campaign Report) with JSON export

### Key Capabilities

- 29 APT group profiles with TTPs, aliases, and MITRE ATT&CK technique IDs
- 105 sample IOCs across 7 types (IP, domain, MD5, SHA256, URL, email, CVE)
- 12 campaign records with Diamond Model and Kill Chain visualization
- STIX 2.1 parser with a sample bundle of 18 objects and 14 relationships
- Interactive SVG relationship graph with draggable nodes
- Bulk CSV import and JSON/CSV export for IOC data
- Inline CSS that follows the host page's theme variables
- ES module with `renderOracle(container)` and `cleanupOracle()` exports
- Zero external dependencies

## Usage

ORACLE is designed to run inside the Darknode web platform. It can also be imported as a standalone ES module:

```js
import { renderOracle, cleanupOracle } from './oracle.js';
renderOracle(document.getElementById('app'));
```

## License

MIT -- see [LICENSE](LICENSE) for details.

---

Built by [Darknode](https://darknode.ai)
