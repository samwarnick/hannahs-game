<script lang="ts">
  const keyRows = [
    ["q", "w", "e", "r", "t", "y", "u", "i", "o", "p"],
    ["a", "s", "d", "f", "g", "h", "j", "k", "l"],
    ["z", "x", "c", "v", "b", "n", "m", "del"],
  ];
  const validKeys = keyRows.flatMap((r) => r);

  interface Props {
    keyPressed: (key: string) => void;
    hintCharacters?: string[];
  }

  const {keyPressed, hintCharacters = []}: Props = $props();

  function onkeydown(event: KeyboardEvent) {
    const key = event.key === "Backspace" ? "del" : event.key;
    const isModified = event.metaKey || event.altKey || event.shiftKey;
    if (validKeys.includes(key) && !isModified) {
      event.preventDefault();
      keyPressed(key);
    }
  }
</script>

<svelte:window {onkeydown}/>

<div class="keyboard" aria-label="Game Keyboard">
  {#each keyRows as row}
    <div class="row">
      {#each row as key}
        <button
                aria-label={key === "del" ? "Delete" : `Add ${key.toUpperCase()}`}
                class="key"
                class:hint={hintCharacters.includes(key)}
                class:wide={key === "del"}
                onclick={() => {
            keyPressed(key);
          }}
        >
          {#if key === "del"}
            <span class="icon backspace-icon"></span>
          {:else}
            {key}
          {/if}
        </button>
      {/each}
    </div>
  {/each}
</div>

<style>
  .keyboard {
    display: flex;
    flex-direction: column;
    gap: 4px;
    padding-bottom: 72px;
    container: keyboard / inline-size;
    max-width: 450px;
    width: 100%;
    margin-inline: auto;
  }

  .row {
    display: flex;
    justify-content: center;
    gap: 4px;
  }

  .key {
    font-family: var(--font);
    background-color: light-dark(#f2f2f7, #48484a);
    color: light-dark(black, white);
    border: none;
    padding: 0.5em;
    border-radius: 8px;
    font-weight: 600;
    font-size: 4cqw;
    height: 10cqw;
    width: 8cqw;
    text-transform: uppercase;
    display: flex;
    justify-content: center;
    align-items: center;
    transition: all 200ms ease-in;
    position: relative;
    -webkit-user-select: none;
    user-select: none;

    &:active {
      scale: 0.8;
    }

    &.wide {
      width: 11cqw;
    }

    &.hint {
      background: color-mix(in srgb, var(--green), transparent 70%);
      color: var(--green);

      &:after {
        opacity: 1;
      }
    }

    &:after {
      content: "";
      position: absolute;
      inset: 0;
      border: 2px solid #4ade80;
      border-radius: 8px;
      opacity: 0;
      transition: all 200ms ease-in;
    }
  }
</style>
