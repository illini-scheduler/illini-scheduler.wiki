# Using the data

The data behind Illini Scheduler is public and free to reuse with credit to its sources ([where the data comes from](https://github.com/illini-scheduler/illini-scheduler/blob/main/docs/API.md#where-the-data-comes-from)).

| Way in | What it is | Docs |
| --- | --- | --- |
| JSON files | Every file the site loads, at `https://illini-scheduler.github.io/illini-scheduler/data/`: search index, one file per course, gen-eds, degrees, credit tables, buildings, bus times and seat events. No key needed | [docs/API.md](https://github.com/illini-scheduler/illini-scheduler/blob/main/docs/API.md) |
| HTTP API | The same answers at `/v1/` with an OpenAPI description and no key | [HTTP API](https://github.com/illini-scheduler/illini-scheduler/blob/main/docs/API.md#http-api) |
| MCP server | Five tools (`term_info`, `search_courses`, `get_course`, `find_geneds`, `build_schedules`) for Claude Desktop, Claude Code and other MCP apps. Start it with `npx -y illini-scheduler-mcp` | [mcp/README.md](https://github.com/illini-scheduler/illini-scheduler/blob/main/mcp/README.md) |
| `llms.txt` | Points AI tools to the docs and the data | [llms.txt](https://illini-scheduler.github.io/illini-scheduler/llms.txt) |

The site's [Use it from your AI app](https://illini-scheduler.github.io/illini-scheduler/ai/) page walks through setting up the MCP server.

## Things to try with the MCP server

- "Find me a 3-credit Humanities gen-ed that's also Non-Western, with a high GPA and open seats next term."
- "Compare the professors for STAT 100 by GPA and Rate My Professors."
- "Build me a schedule with CS 124, MATH 231 and RHET 105: nothing before 10am, Fridays off, and a lunch break."

Built something with the data? Share it in [Show and tell](https://github.com/illini-scheduler/illini-scheduler/discussions/categories/show-and-tell).
