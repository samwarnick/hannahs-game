<script lang="ts">
  import {fade, scale} from "svelte/transition";
  import type {Question} from "./questions";

  interface Props {
    question: Question;
    answer: string[];
    gameState: "in-progress" | "completed" | "incorrect";
  }

  let {question, answer, gameState}: Props = $props();
  let wordCharacters = $derived(question.word.split(""));
  let emoji: HTMLElement | null = $state(null)

  $effect.pre(() => {
    if (emoji && gameState !== "completed") {
      const style = getComputedStyle(emoji);
      const matrix = new DOMMatrixReadOnly(style.transform);
      const translateY = matrix.m42;
      const scaleY = matrix.m22;
      const rotate = Math.atan2(matrix.m21, matrix.m11) * (180 / Math.PI);
      emoji.style.transform = `translateY(${translateY}px) scaleY(${scaleY}) rotate(${-rotate}deg)`;
      requestAnimationFrame(() => {
        if (emoji) {
          emoji.style.transform = `translateY(0) scale(1, 1) rotate(0deg)`;
        }
      })
    }
  })
</script>

<div class="question-wrapper">
  <div class="emoji" class:dance={gameState === "completed"} bind:this={emoji}>{question.emoji}</div>
  <div
          class="answer-blocks"
          class:correct={gameState === "completed"}
          class:incorrect={gameState === "incorrect"}
  >
    {#each wordCharacters as c, i}
      <div class="answer-block-wrapper" class:has-char={!!answer[i]}
           style:--animation-delay={wordCharacters.length - 1 - i}>
        <div class="sizer" aria-hidden="true">w</div>
        {#if answer[i] === c}
          <div class="answer-block correct" transition:fade={{ duration: 200 }}>
            <span transition:scale>{c}</span>
          </div>
        {:else if wordCharacters.includes(answer[i]) && answer[i] !== c}
          <div class="answer-block almost" transition:fade={{ duration: 200 }}>
            <span transition:scale>{answer[i]}</span>
          </div>
        {:else if !!answer[i]}
          <div class="answer-block incorrect" transition:fade={{ duration: 200 }}>
            <span transition:scale>{answer[i]}</span>
          </div>
        {/if}
      </div>
    {/each}
  </div>
</div>

<style>
  @keyframes shake {
    0% {
      translate: 0;
    }
    20% {
      translate: 5px;
    }
    40% {
      translate: -5px;
    }
    60% {
      translate: 5px;
    }
    80% {
      translate: -5px;
    }
    100% {
      translate: 0;
    }
  }

  @keyframes bounce {
    0% {
      translate: 0;
    }
    50% {
      translate: 0 -10px;
    }
    100% {
      translate: 0;
    }
  }

  @keyframes emojiDance {
    0%, 50%, 100% {
      transform: translateY(0) scale(1, 1) rotate(0deg);
    }
    12.5%, 37.5%, 62.5%, 87.5% {
      transform: translateY(5px) scale(1, 0.7) rotate(0deg);
    }
    25% {
      transform: translateY(-50px) scale(1, 1.1) rotate(10deg);
    }
    75% {
      transform: translateY(-50px) scale(1, 1.1) rotate(-10deg);
    }
  }

  .question-wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 16px;
  }

  .emoji,
  .answer-blocks {
    display: flex;
    justify-content: center;
    gap: 4px;
    -webkit-user-select: none;
    user-select: none;
  }

  .emoji {
    font-size: 100px;
    transform-origin: bottom;
    transition: transform .2s ease-out;
  }

  .dance {
    animation-name: emojiDance;
    animation-duration: 2s;
    animation-iteration-count: infinite;
  }

  .answer-blocks.incorrect {
    animation-name: shake;
    animation-duration: 500ms;
    animation-iteration-count: 1;
    animation-timing-function: cubic-bezier(.5, .75, .75, 1.25);
  }

  .answer-blocks.correct .answer-block-wrapper {
    animation-name: bounce;
    animation-duration: 500ms;
    animation-iteration-count: 1;
    animation-delay: calc(var(--animation-delay) * 100ms);
    animation-timing-function: cubic-bezier(.5, .75, .75, 1.25);
  }

  .answer-block-wrapper {
    border-radius: 12px;
    position: relative;
    font-size: 60px;
    line-height: 1;
    font-weight: 900;
    overflow: hidden;

    &:after {
      content: '';
      inset: 0;
      position: absolute;
      background-color: light-dark(#f2f2f7, #48484a);
      transition: opacity 300ms ease-out;
    }

    &.has-char {
      &:after {
        opacity: 0;
      }
    }

    .answer-block {
      content: "";
      position: absolute;
      inset: 0;
      justify-content: center;
      display: flex;
      align-items: center;
      border-radius: 12px;
    }

    .correct {
      background: color-mix(in srgb, var(--green), transparent 70%);
      color: var(--green);
    }

    .almost {
      background: color-mix(in srgb, var(--orange), transparent 70%);
      color: var(--orange);
    }

    .incorrect {
      background-color: light-dark(#f2f2f7, #48484a);
      color: color-mix(in srgb, CanvasText, transparent 50%);
    }

    .sizer {
      padding: 10px;
      opacity: 0;
    }
  }
</style>
