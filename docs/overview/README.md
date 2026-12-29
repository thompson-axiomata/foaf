# FOAF at a glance

![FOAF overview: Agents; Work; Accounts](overview.svg)

Drawn from FOAF vocabulary, repository copy. Counts include imported terms where the release contains them.

## What is inside

| Layer | Parts |
| --- | --- |
| Agents | Person (1), Organization (1), Group (1), Agent (1) |
| Work | Document (2), Image (1), Project (1) |
| Accounts | Online account (4) |

## Relationships on the map

- Person → `publications` → Document
- Person → `img` → Image
- Agent → `weblog` → Document
- Agent → `account` → Online account
- Online account → `accountServiceHomepage` → Document

## Specializations on the map

- Person is mostly a kind of Agent
- Organization is mostly a kind of Agent
- Group is mostly a kind of Agent

## Browse the graph

[`webvowl/`](webvowl/) holds a static [WebVOWL](https://github.com/VisualDataWeb/WebVOWL) graph of the main terms. It needs no server code. From the repository root:

```bash
python -m http.server -d docs/overview/webvowl 8000
```

Then open <http://localhost:8000>. It also works as it is on GitHub Pages. WebVOWL keeps its MIT license.
