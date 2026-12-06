<!--
  The virtualised conversation.

  Only the visible window of messages exists in the DOM, which is what makes opening a
  five-thousand-message conversation a bounded amount of work rather than a
  proportional one.

  Two behaviours are subtler than the virtualisation itself:

  **Scroll correction.** When a message above the viewport is measured and turns out
  taller than estimated, everything below it shifts. Left alone, the text under the
  reader's eyes jumps. The list reports the delta and `scrollTop` is adjusted by the
  same amount, so nothing appears to move.

  **Bottom anchoring, but only when wanted.** A conversation is read at its end, so a
  streaming reply should keep the view pinned there. If the reader has scrolled up to
  re-read something, it must not yank them back down — so anchoring is tracked as
  state, set by whether they are near the bottom, and dropped the moment they scroll
  away.
-->
<script lang="ts">
  import { VirtualList } from "$lib/virtual/list";
  import type { RenderedMessage } from "$lib/stores/conversation.svelte";
  import { app } from "$lib/stores/app.svelte";
  import Message from "./Message.svelte";

  interface Props {
    messages: RenderedMessage[];
    /** Set while a reply is streaming, so the view follows the new text. */
    streaming: boolean;
    /** Set while an earlier page is being fetched. */
    loadingOlder?: boolean;
    /** Called when the reader nears the top, to fetch the page before it. */
    onreachtop?: () => void;
  }

  let { messages, streaming, loadingOlder = false, onreachtop }: Props = $props();

  /** How close to the top, in pixels, the next page starts loading. */
  const LOAD_OLDER_MARGIN = 800;

  const list = new VirtualList({ estimatedItemHeight: 132, overscan: 3 });

  let viewport: HTMLElement | undefined = $state();
  let viewportHeight = $state(0);
  /** Width of the viewport's own scrollbar, so the rail sits beside it, not over it. */
  let scrollbar = $state(0);
  let scrollTop = $state(0);
  let anchored = $state(true);
  /** Finger down on the list. Writing `scrollTop` mid-gesture kills iOS momentum. */
  let touching = false;
  let deferredShift = 0;

  /**
   * Bumped whenever a measurement changes the layout.
   *
   * `VirtualList` is a plain object, deliberately: it is pure, unit-tested, and knows
   * nothing about Svelte. That means mutating it is invisible to the reactivity graph,
   * so without this counter a height measurement would update the list's internals and
   * nothing would recompute -- which showed up as the last message being clipped
   * behind the composer once its final formatting made it taller.
   */
  let revision = $state(0);

  /**
   * Older pages are inserted at the start. Detected by the first message changing to
   * one that precedes the previous first, so the list can shift its measurements
   * instead of treating it as a different conversation. Plain variables, not state:
   * they are bookkeeping between two renders, and making them reactive would loop.
   */
  let firstId: string | null = null;
  let pendingShift = 0;

  let window_ = $derived.by(() => {
    void revision;
    const first = messages[0]?.id ?? null;
    if (firstId !== null && first !== firstId && messages.length > list.count) {
      const shifted = messages.findIndex((message) => message.id === firstId);
      if (shifted > 0) pendingShift += list.prepend(shifted);
    }
    firstId = first;
    list.setCount(messages.length);
    return list.windowFor(scrollTop, viewportHeight);
  });

  /** Keep the message under the reader's eyes still when a page is prepended. */
  $effect(() => {
    void window_.totalHeight;
    if (pendingShift === 0 || !viewport) return;
    const shift = pendingShift;
    pendingShift = 0;
    viewport.scrollTop += shift;
    scrollTop = viewport.scrollTop;
  });

  let visible = $derived(messages.slice(window_.start, window_.end));

  /** Track the viewport's own size; a window resize changes what is visible. */
  $effect(() => {
    if (!viewport) return;
    let lastWidth = viewport.clientWidth;
    const observer = new ResizeObserver(() => {
      viewportHeight = viewport?.clientHeight ?? 0;
      scrollbar = viewport ? viewport.offsetWidth - viewport.clientWidth : 0;
      const width = viewport?.clientWidth ?? lastWidth;
      if (width === lastWidth) return;
      // A width change invalidates every measured height — messages reflow, so
      // the cached heights describe a layout that no longer exists. Only the
      // rendered items would otherwise re-measure, leaving the rest wrong and
      // the scroll position drifting (rotating a phone mid-conversation).
      lastWidth = width;
      list.invalidateMeasurements();
      revision += 1;
      if (anchored && viewport) {
        queueMicrotask(() => {
          if (viewport && anchored) viewport.scrollTop = list.bottomScrollTop(viewport.clientHeight);
        });
      }
    });
    observer.observe(viewport);
    viewportHeight = viewport.clientHeight;
    scrollbar = viewport.offsetWidth - viewport.clientWidth;
    return () => observer.disconnect();
  });

  /** Follow the end of the conversation while anchored. */
  $effect(() => {
    // Reading these keeps the effect subscribed to growth during streaming.
    void messages.length;
    void window_.totalHeight;
    void streaming;
    if (!anchored || !viewport) return;
    queueMicrotask(() => {
      if (!viewport || !anchored || touching) return;
      viewport.scrollTop = list.bottomScrollTop(viewport.clientHeight);
    });
  });

  /**
   * The reader's questions, as an index to jump through. Only loaded messages are
   * listed; earlier pages join the index as they are fetched.
   */
  let questions = $derived(
    messages.flatMap((message, index) =>
      message.role === "user" ? [{ index, id: message.id, label: summarise(message.content) }] : [],
    ),
  );

  let indexOpen = $state(false);

  function summarise(content: string): string {
    const line = content.trim().split("\n", 1)[0] ?? "";
    return line.length > 90 ? `${line.slice(0, 90)}…` : line || "…";
  }

  function jumpTo(index: number): void {
    indexOpen = false;
    if (!viewport) return;
    // Leaving the bottom must also drop anchoring, or the follow-the-end effect
    // would pull the view straight back during a stream.
    anchored = false;
    viewport.scrollTop = list.offsetOf(index);
    scrollTop = viewport.scrollTop;
  }

  /** Ticks shown on the rail at once; a long conversation shows a window around the reader. */
  const RAIL_TICKS = 9;
  /** Slack, in pixels, so a question already at the top edge counts as "here", not "next". */
  const EDGE = 8;

  /** Index into `questions` of the last question at or above the top of the view. */
  let currentQuestion = $derived.by(() => {
    void revision;
    let found = 0;
    for (let number = 0; number < questions.length; number++) {
      if (list.offsetOf(questions[number]!.index) <= scrollTop + EDGE) found = number;
      else break;
    }
    return found;
  });

  let railTicks = $derived.by(() => {
    const total = questions.length;
    const size = Math.min(RAIL_TICKS, total);
    const from = Math.max(0, Math.min(currentQuestion - Math.floor(size / 2), total - size));
    return questions.slice(from, from + size).map((question, offset) => ({ question, number: from + offset }));
  });

  function stepQuestion(direction: -1 | 1): void {
    if (questions.length === 0) return;
    let target: number;
    if (direction < 0) {
      // Back to the start of the current question first, then to the one before it.
      const here = list.offsetOf(questions[currentQuestion]!.index);
      target = here < scrollTop - EDGE ? currentQuestion : Math.max(0, currentQuestion - 1);
    } else {
      target = Math.min(questions.length - 1, currentQuestion + 1);
      if (currentQuestion === questions.length - 1) {
        scrollToBottom();
        return;
      }
    }
    jumpTo(questions[target]!.index);
  }

  function scrollToBottom(): void {
    if (!viewport) return;
    anchored = true;
    viewport.scrollTop = list.bottomScrollTop(viewport.clientHeight);
    scrollTop = viewport.scrollTop;
  }

  function onScroll(): void {
    if (!viewport) return;
    scrollTop = viewport.scrollTop;
    // Re-deciding on every scroll is what lets the reader take control by scrolling
    // up and hand it back by scrolling down, with no button to press.
    anchored = list.isAtBottom(scrollTop, viewport.clientHeight);
    if (scrollTop < LOAD_OLDER_MARGIN) onreachtop?.();
  }

  function measure(index: number, height: number): void {
    const delta = list.measure(index, height);
    if (delta === 0) return;
    revision += 1;
    if (!viewport) return;
    // Only a change above the viewport shifts what is on screen. A change below it
    // moves content the reader cannot see.
    if (list.offsetOf(index) < scrollTop) {
      if (touching) {
        deferredShift += delta;
        return;
      }
      viewport.scrollTop += delta;
      scrollTop = viewport.scrollTop;
    }
  }

  function onTouchStart(): void {
    touching = true;
  }

  function onTouchEnd(): void {
    touching = false;
    if (deferredShift !== 0 && viewport) {
      viewport.scrollTop += deferredShift;
      scrollTop = viewport.scrollTop;
      deferredShift = 0;
    }
  }
</script>

{#if loadingOlder}
  <div class="older" role="status"><span class="spinner"></span></div>
{/if}
<svelte:window
  onclick={(event) => {
    if (indexOpen && !(event.target as Element).closest(".question-index")) indexOpen = false;
  }}
  onkeydown={(event) => {
    if (event.key === "Escape") indexOpen = false;
  }}
/>

{#if questions.length > 1}
  <div class="question-index">
    <button
      class="btn btn-ghost"
      class:open={indexOpen}
      onclick={() => (indexOpen = !indexOpen)}
      aria-haspopup="menu"
      aria-expanded={indexOpen}
      type="button"
      data-testid="question-index-toggle"
    >
      {app.t("chat.index")} ({questions.length})
    </button>
    {#if indexOpen}
      <ol class="menu" role="menu" data-testid="question-index">
        {#each questions as question, number (question.id)}
          <li role="none">
            <button class="btn btn-ghost" role="menuitem" type="button" onclick={() => jumpTo(question.index)}>
              <span class="num">{number + 1}</span>{question.label}
            </button>
          </li>
        {/each}
      </ol>
    {/if}
  </div>
{/if}
<div class="stage">
<!-- svelte-ignore a11y_no_static_element_interactions -->
<div class="viewport" bind:this={viewport}
  onscroll={onScroll}
  ontouchstart={onTouchStart}
  ontouchend={onTouchEnd}
  ontouchcancel={onTouchEnd}
>
  <div class="content" style:height="{window_.totalHeight}px">
    <div class="window" style:transform="translateY({window_.offsetTop}px)">
      {#each visible as message, offset (message.id)}
        <Message
          {message}
          onmeasure={(height) => measure(window_.start + offset, height)}
        />
      {/each}
    </div>
  </div>
</div>

{#if questions.length > 1}
  <nav class="rail" style:right="calc({scrollbar}px + 0.5rem)" aria-label={app.t("chat.index")} data-testid="question-rail">
    <button class="rail-btn" type="button" onclick={() => stepQuestion(-1)}
      aria-label={app.t("chat.prevQuestion")} title={app.t("chat.prevQuestion")}>
      <svg viewBox="0 0 16 16" width="14" height="14" aria-hidden="true"><path d="M3 10l5-5 5 5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" /></svg>
    </button>
    <div class="ticks">
      {#each railTicks as tick (tick.question.id)}
        <button class="tick" class:active={tick.number === currentQuestion} type="button"
          onclick={() => jumpTo(tick.question.index)}
          aria-label={tick.question.label} aria-current={tick.number === currentQuestion}
          title={tick.question.label}><span></span></button>
      {/each}
    </div>
    <button class="rail-btn" type="button" onclick={() => stepQuestion(1)}
      aria-label={app.t("chat.nextQuestion")} title={app.t("chat.nextQuestion")}>
      <svg viewBox="0 0 16 16" width="14" height="14" aria-hidden="true"><path d="M3 6l5 5 5-5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" /></svg>
    </button>
  </nav>
{/if}

{#if !anchored}
  <button class="to-bottom" type="button" onclick={scrollToBottom}
    aria-label={app.t("chat.scrollBottom")} title={app.t("chat.scrollBottom")} data-testid="scroll-bottom">
    <svg viewBox="0 0 16 16" width="16" height="16" aria-hidden="true"><path d="M3 6l5 5 5-5" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" /></svg>
  </button>
{/if}
</div>

<style>
  .stage {
    position: relative;
    flex: 1;
    min-height: 0;
    display: flex;
    flex-direction: column;
  }

  .rail {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    z-index: 4;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 0.15rem;
    padding: 0.25rem 0.1rem;
    border-radius: 999px;
    background: var(--bg-raised);
    border: 1px solid var(--border);
    opacity: 0.55;
    transition: opacity 0.15s;
  }

  .rail:hover,
  .rail:focus-within {
    opacity: 1;
  }

  .rail-btn,
  .tick {
    display: grid;
    place-items: center;
    border: 0;
    background: none;
    color: var(--text-faint);
    cursor: pointer;
    padding: 0;
  }

  .rail-btn {
    width: 1.5rem;
    height: 1.5rem;
  }

  .rail-btn:hover {
    color: var(--text);
  }

  .ticks {
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .tick {
    width: 1.5rem;
    height: 0.9rem;
  }

  .tick span {
    display: block;
    width: 0.75rem;
    height: 2px;
    border-radius: 1px;
    background: currentColor;
  }

  .tick.active {
    color: var(--text);
  }

  .tick.active span {
    width: 1rem;
    height: 3px;
  }

  .to-bottom {
    position: absolute;
    left: 50%;
    bottom: 0.75rem;
    transform: translateX(-50%);
    z-index: 4;
    display: grid;
    place-items: center;
    width: 2rem;
    height: 2rem;
    border-radius: 50%;
    border: 1px solid var(--border);
    background: var(--bg-raised);
    color: var(--text);
    cursor: pointer;
    box-shadow: 0 2px 10px rgb(0 0 0 / 0.25);
  }

  .older {
    display: flex;
    justify-content: center;
    padding: 0.35rem;
    color: var(--text-faint);
  }

  .question-index {
    position: relative;
    align-self: flex-end;
    z-index: 5;
    padding: 0.25rem var(--gutter) 0;
  }

  .menu {
    position: absolute;
    right: var(--gutter);
    top: 100%;
    margin: 0;
    padding: 0.25rem;
    list-style: none;
    width: min(28rem, calc(100vw - 2 * var(--gutter)));
    max-height: 60vh;
    overflow-y: auto;
    background: var(--bg-raised);
    border: 1px solid var(--border);
    border-radius: 0.5rem;
    box-shadow: 0 6px 24px rgb(0 0 0 / 0.25);
  }

  .menu .btn {
    display: flex;
    gap: 0.5rem;
    width: 100%;
    justify-content: flex-start;
    text-align: left;
    white-space: normal;
  }

  .num {
    flex: none;
    min-width: 1.5em;
    color: var(--text-faint);
  }

  .viewport {
    flex: 1;
    overflow-y: auto;
    overscroll-behavior: contain;
    -webkit-overflow-scrolling: touch;
    /* Vertical pans only; stops iOS from treating a diagonal drag as a page pan. */
    touch-action: pan-y;
  }

  .content {
    position: relative;
    width: 100%;
    max-width: var(--content-width);
    margin: 0 auto;
    /* Same gutter as the composer and the status line, so message text lines up
       with the input below it at every width. */
    padding: 0 var(--gutter);
  }

  .window {
    /* Absolutely positioned inside the padded `.content`, so it already starts at the
       content edge; repeating the padding here would inset the text twice. */
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
  }
</style>
