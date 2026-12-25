# netvet plugin for Claude Code

This plugin lets Claude look up public facts about domains, hosts, URLs and IP addresses with [netvet](https://netvet.sh).

## Install

Run these commands in Claude Code:

```text
/plugin marketplace add vhild/netvet-handbook
/plugin install netvet@netvet
```

Claude Code 2.1.275 or later can do it in one step:

```text
/plugin install netvet --marketplace vhild/netvet-handbook
```

## Content

| Part | Task |
| --- | --- |
| Skill `netvet` | Tells Claude when netvet helps, which request to use, and how to read the results. |
| MCP server `netvet` (`https://netvet.sh/mcp`) | Gives 9 tools: `lookup`, `lookup_domain`, `lookup_ip`, `domain_findings`, `domain_subdomains`, `domain_history`, `check_website`, `pq_domain` and `get_incident`. |

Then ask Claude, for example: "Who runs example.com, and where is it hosted?"

## Data use

- Claude sends the names and addresses of your questions to `netvet.sh`. The plugin sends nothing on its own.
- netvet needs no account and no key. The rate limit is 30 lookups per minute.
- netvet stores no address of a client and no looked-up name. See the [privacy policy](https://netvet.sh/privacy).

## More

- [For AI agents](../../docs/for-agents.md): the API, the MCP server and `/llms.txt`.
- [Lookup](../../docs/lookup.md): the facts of a lookup and their sources.

## License

The plugin uses the [MIT license](LICENSE). It covers only the files in this folder.
