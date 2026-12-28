# Schema Mapper client setup

Review a flat-file mapping and its scope before using the approved mapping with another delivery. Use Python 3.12 on Apple Silicon macOS or x86_64 Linux for the packaged downloads. Review the exact mapping fingerprint and scope before transforming a file. A new set of headers needs a new review.

## Optional Studio prerelease

[Version 1.0.2](https://github.com/SameagolStudios/schema-mapper-examples/releases/tag/v1.0.2) includes the local MCP bundle and Gemini CLI archives for Apple Silicon macOS and x86-64 Linux. Verify the downloaded file before opening it. Test in a separate client profile and keep your stable configuration until the new setup works.

~~~text
7372bd422f3a6c8164737b740c1962865c4ab8adc177e02cc9fec1fcf589f55e  schema-mapper-1.0.2.mcpb
~~~

## Stable 1.0.1 MCP bundle

Download the [v1.0.1 MCP bundle](https://github.com/SameagolStudios/schema-mapper-examples/releases/download/v1.0.1/contentsweep-schema-mapper-1.0.1.mcpb) and check its SHA-256 before opening it in a compatible client.

~~~text
d5c43868c0f4d7f307a0059994046fd6f4670c2f137ceddcfb69f63586903d1f  contentsweep-schema-mapper-1.0.1.mcpb
~~~

## Gemini CLI

Review the [release files, checksums and permissions](https://github.com/SameagolStudios/schema-mapper-examples/releases/tag/v1.0.1). In a trusted project, run the following commands.

~~~sh
gemini extensions install https://github.com/SameagolStudios/schema-mapper-examples --ref=v1.0.1
gemini mcp list
~~~

## Claude Code and Codex

The skill contains instructions. Configure the local server separately using the [setup guide](skills/review-schema-mapping/AGENT_SETUP.md). Review the command, paths and permissions before enabling it. Keep unrelated settings intact.

For Claude Code, add the shared marketplace once, then install this plugin.

~~~sh
claude plugin marketplace add SameagolStudios/supplier-feed-examples
claude plugin install contentsweep-schema-mapper@contentsweep
~~~

For a manual install, copy [the entire skill directory](skills/review-schema-mapping) into the intended project's `.agents/skills/review-schema-mapping/` for Codex or `.claude/skills/review-schema-mapping/` for Claude Code.

## First check

Use [the synthetic example](README.md#run-the-example-locally) before working with your own files. Installing the skill gives no permission to upload data, approve business decisions, spend credits or write to another system. Your client may send tool results to its model provider.
