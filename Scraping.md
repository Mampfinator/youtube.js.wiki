## Using high-level methods (the easy way)

The `ScrapingClient` exposes several high level methods that are Good Enough™ for a majority of use cases. These are the preferred way of fetching data as they are usually safe, straightforward to use and abstracted neatly.

```ts
import { ScrapingClient } from "@sireatsalot/youtube.js";

// we'll use this client throughout this page.
const client = new ScrapingClient();

const result = await client.channel({tag: "@Rizuna_Ch"}).fetchPosts();
if (result.isErr()) return console.error(result.error);
console.log(result.value);
```

## Using `Context`s (the detailed way)

If you need to have more control over when and how requests are made, you can use `Context`s. They abstract a YouTube page and all its data and are automatically created from URLs.

> :bulb: you can implement your own `Context`s with custom behavior. See the section below for details.

```ts
import { CommunityContext } from "@sireatsalot/youtube.js";

const context = await client.contextFromUrl<CommunityContext>(
    "https://youtube.com/@Rizuna_Ch/community"
);
if (context.isErr()) return console.error(context.error);

// for ElementContext#fetchAll doesn't return anything useful in the successful case.
const fetchAllResult = await context.value.fetchAll();
if (fetchAllResult.isErr()) return console.error(fetchAllResult);

const posts = context.value.get();
// prints a Map<string, CommunityPost>
console.log(posts);
```

### Implementing custom `Context`s

You can implement custom `Context`s! It's not *too* hard, but it comes with some caveats.
You define a class as a `Context` by decorating it with the `Context` decorator:

```ts
import { Context } from "@sireatsalot/youtube.js";

@Context(/a/, 5)
class AContext {}
```
`@Context` takes two arguments: 
- A regular expression matching the requested URL or a function `(url: string) => boolean`.
- The *weight* of this context. Because different `Context`s can correspond to the same requests, this is used to determine their matching order. `Context`s with higher weight take precedence. Only the first (successful, more below) `Context` is returned.

> :bulb: Internal methods (like the high-level methods on the client) will always use the default `Context`s.

The `ContextFactory` will attempt to construct a matching `Context` in one of two ways:
- If the constructor has a static `from` method, it will call that method with `ContextOptions` and expect a `Result<Context, any>`. If the returned value is `Err`, it will discard the result and try to match another `Context`.
- If the constructor does **not** have a `from` method, it will simply construct the `Context` with `new`. If the constructor throws anything, the method returns with an `Err`, wrapping whatever you threw.

You will need to parse the incoming data yourself. Should you need it, `DataExtractors` is a namespace with functions for extracting the most commonly needed objects (`ytInitialData` and `ytInitialPlayerresponse`).

## `IRequestOrchestrator#fetch` and `DataExtractors` directly (the masochist way)
This is undocumented. You *can* do this, and if you're interested in doing it, you should probably have a good reason to do so. If it's because you're missing a feature in the base library, feel free to [Open an Issue](https://github.com/Mampfinator/youtube.js/issues/new) or start writing your own implementations and [Open a Pull Request](https://github.com/Mampfinator/youtube.js/compare).


## Other important tidbits

### Implementing your own `RequestOrchestrator`
The default `RequestOrchestrator` is good enough for a majority of use cases. However, if you need high distributed throughput, it may not suffice. In this case, you can implement your own:

```ts
import { 
    ScrapingClient,
    IRequestOrchestrator,
    FetchTransform,
    FetchReturn 
} from "@sireatsalot/youtube.js";
import { ok } from "neverthrow";

class CustomOrchestrator implements IRequestOrchestrator {
    public async fetch(options: FetchOptions<any>): Promise<Result<string, any>> {
        return ok("I'm doing my best :)" as any);
    }
}


const client = new ScrapingClient({ useOrchestrator: new CustomOrchestrator() });
```

An orchestrator should have the following behavior:
 - If no `transform` function is passed, `Ok<string, never>` should be returned, with the string being the requested page's raw text response.
 - If a `transform` function is passed, it should instead return `Ok<ReturnType<typeof transform>, never>`
   - If a transform method returns an `Err` or if it throws, it should either retry or eventually return an `Err<never, FetchError>` with an appropriate error code.


Sometimes, certain pages may not load correctly or they're missing certain parts of their internal state for some reason. In those cases, `transform` should either throw or return an `Err` so the orchestrator can try again.