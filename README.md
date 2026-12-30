# Before We Build

**Don't spend months building what already exists.**

You say what you want to make: a shop, a booking site, a members area, a forum. Your assistant looks up which platforms already do it, what happened when we ran them, and what each one is missing. Then you choose: use it as it is, extend it, or build your own.

## What it does

- **Finds** platforms by kind of project or by what they have to do.
- **Reads** the test results: the steps, the extensions, the faults, the licence and the server each one needs. Every statement says whether we tested it or its maker says so.
- **Compares** up to four platforms on the same jobs. There is no overall winner, because that depends on your project.

Try: "I teach cooking and want people to book and pay for classes. What already exists?"

## What is inside

| Part | What it is |
|---|---|
| `skills/check-what-exists` | Tells the assistant to look at what exists before it builds something new |
| Before We Build server | A remote MCP server at `https://beforewebuild.ai/mcp` with three tools that only read |

## Install

- **Claude Code:** `claude plugin marketplace add Flexsite-io/before-we-build`, then `claude plugin install before-we-build@before-we-build`
- **Claude, ChatGPT and other assistants:** see [beforewebuild.ai/connect](https://beforewebuild.ai/connect)

## What it runs, sends and fetches

The plugin runs nothing on your computer. It connects to one address, `https://beforewebuild.ai/mcp`, and needs no account or key. The assistant sends a kind of project, a few general words or the names of platforms. Your conversation and your files are not sent. We note which kinds and platforms were looked up, without the words of the search. See [Privacy](https://beforewebuild.ai/privacy) and [Terms](https://beforewebuild.ai/terms).

## If something does not work

- **The assistant doesn't look anything up:** ask it directly, "What already exists for this? Use Before We Build."
- **The tools are missing:** the server has to be connected. The steps are at [beforewebuild.ai/connect](https://beforewebuild.ai/connect).
- **"Try again in a minute":** there is a limit of look-ups per minute. Wait and ask again.

## Who makes it

The team behind [FlexSite](https://flexsite.io), which hosts Drupal and WordPress sites. A platform can be listed whether or not FlexSite hosts it, and the same published rules apply to all. Nobody can pay for a place or a suggestion. Questions: contact@flexsite.io

The plugin is under the MIT licence. Names and logos of platforms belong to their makers.
