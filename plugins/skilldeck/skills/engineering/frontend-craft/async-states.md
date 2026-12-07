# Async states

Read this when a screen or component waits on a request the person can see, on the web or in React Native. Skip a static view. The four states are the same on both. What changes is how the platform announces them.

A form's field validation, submit pending, and preserved input belong to forms. Call the Skill tool with "forms" for those. Timeout, retry, and an unknown outcome (a dropped connection that may have succeeded) stay in [resilient-client.md](resilient-client.md). This file is what the person sees while a read, or a mutation that is not a form submit, is in flight or has failed.

The loaded case is the least common state the layout has to survive. A success-only render jumps when data arrives, invites a second submit, or paints a failure as an empty list.

## Four states, kept distinct

- **First load, no data yet.** Reserve the layout of the region on the page or screen. Blocks match the rows, cards, or title that will arrive, and content replaces them in place. A centered spinner is for a region whose shape is unknown, or for pending on the control that was activated. Do not shimmer the whole surface. A looping shimmer ignores a reduced-motion preference: `prefers-reduced-motion` on the web, the reduce-motion flag on React Native.
- **Refresh or stale, data already shown.** Keep the last good content, including on a pull-to-refresh. A quiet indicator is enough. Replacing a list the person is scanning throws away their place. Mark the content stale when the read is old, and block a write that needs the server. Do not pretend a write succeeded.
- **Empty.** The request succeeded and there is nothing. Say what belongs in the region and offer the action that fills it. An empty list is not an error.
- **Error.** The request failed. Say so in the region that failed, in plain language, with one next step: retry when the read is safe to repeat, or the specific thing to fix. A toast is not the only signal. No status code and no stack. Do not clear what the person typed. An unknown outcome is not this state: show the checking state from [resilient-client.md](resilient-client.md) and do not invite a second submit.

Do not flash a placeholder for a wait the person will not perceive. Past a few seconds, show that work continues. Show a fraction only when the client knows one.

## How the platform says it

- **The busy region exposes that it is busy, and the outcome is announced.** On the web that is `aria-busy` and a live region. On React Native it is the accessibility props (`accessibilityState.busy`, a live region or an announcement). A skeleton is not a focus stop and not an element a screen reader lands on. Status is not colour or motion alone.
- **Branch on the cache.** The server-state cache already has loading, error, and stale. Call the Skill tool with "state-management" for that split. Do not copy the response into a parallel `isLoading` flag.
- **No loading library by default.** The project's existing pattern wins. A new dependency is a separate decision. Call the Skill tool with "dependency-choice".
- **An unattended or shared device still recovers alone.** When the brief named that kind, read [unattended.md](unattended.md): one action, plain language, and the idle countdown stays paused while the outcome is unknown.

## Before this file is done

Three failures: a region that renders only when the request succeeds, an error that looks like an empty state, and a refetch that throws away the content the person was looking at.
