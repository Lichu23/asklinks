# asklinks

A small file that tells AI assistants which links answer your customers' questions, with standard parameters for each type of business.

> **Status: early prototype.** A first benchmark has been run on mock websites, but the code is not in this repo yet. It has not been tested with real AI assistants or real companies.

## Why

Customers ask AI assistants things like "How much is it to send 5 kg to Valencia?". Many websites hide the answer behind several steps, so the AI has to guess its way through. That is slow, and it often fails.

With asklinks, the website says exactly where the answer is.

## How it works

1. The website publishes a file called `asklinks.txt`.
2. The customer asks their AI a question.
3. The AI reads the file and either opens the right link or explains the steps.

## Example

```
asklinks 1 hotel
price /rooms?arrival={checkin:date}&departure={checkout:date}&adults={guests:int} # Price of a stay for given dates
search /search?q={text} # Search the website
hours /hours?date={date:date} # Opening hours on a date
```

The first line gives the version and the type of business. Each other line is one question: its name, the link, and a short description. In `{checkin:date}`, `checkin` is the standard name and `date` is the type. Each site keeps its own parameter names, such as `arrival`.

Types: `date`, `time`, `int`, `kg` and `string` (the default).

## Link or guide

The company chooses one for each question.

| Mode | Use it when | The customer gets |
|---|---|---|
| `link` | The site has a URL for the answer | The answer, plus a link to check it |
| `guide` | There is no direct URL, or you want customers to use your website | A start page and short steps |

**Guides are planned, but not supported yet.**

With `guide`, the AI must say that the answer is on the website, and must never guess it.

## Rules

- Links only **read** information. They never buy, book or change anything.
- Never ask for personal details in a link.
- The file is public. Don't put private links in it.
- Answers should show the price, currency, taxes and how long they are valid.

## Try it

Coming soon. The reader and the benchmark are not published yet.

## First results

Average for one question to one site, over five types of company:

| Method | File size (tokens) | Requests | Total tokens |
|---|---|---|---|
| Normal website, clicking | none | 4.6 | 1,062 |
| OpenAPI | 207 | 2 | 424 |
| agents.txt | 166 | 2 | 383 |
| Agent Deep Link Protocol | 144 | 2 | 360 |
| **asklinks** | **61** | **2** | **277** |
| asklinks, plus plain-text answers | 61 | 2 | 74 |

Read these with care:

- **You can't reproduce them yet,** because the benchmark code is not published.
- **It measures cost, not whether an AI understands the file.** It uses mock websites and a script that never makes a mistake, so every method was 100% correct.
- **The 74-token result is not a fair win for the format.** Most of that saving comes from the website sending plain text instead of a full page, which would help the other formats too.
- With normal pages, asklinks used 23% fewer tokens than the closest competitor. That is **below our 30% target**.
- Schema.org Actions, WebMCP, guides and real AI assistants have not been tested.

## Types of business

| Type | Standard parameters |
|---|---|
| Courier | `from`, `to`, `weight` |
| Shop | `product`, `city` |
| Hotel | `checkin`, `checkout`, `guests` |
| Restaurant | `date`, `time`, `people` |
| Clinic or salon | `service`, `city` |
| Home services (not in the benchmark yet) | `service`, `city` |

## Roadmap

- [x] First format, reader and safety checks
- [x] Cost benchmark on 50 mock websites, five types of company
- [ ] Publish the reader and benchmark code
- [ ] Test plain-text answers with every format, for a fair comparison
- [ ] Add guides
- [ ] Test accuracy with a real AI, starting with 20 courier questions
- [ ] Compare with Schema.org Actions and WebMCP
- [ ] Add home services and test more AI assistants
- [ ] Try it with a real company
