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
</script>

<div class="question-wrapper">
  <div class="emoji">{question.emoji}</div>
  <div
          class="answer-blocks"
          class:correct={gameState === "completed"}
          class:incorrect={gameState === "incorrect"}
  >
    {#each wordCharacters as c, i}
      <div class="answer-block-wrapper">
        <div class="sizer" aria-hidden="true">w</div>
        {#if answer[i] === c}
          <div class="answer-block correct" transition:fade={{ duration: 200 }}>
            <span transition:scale>{c}</span>
          </div>
        {:else if !!answer[i] && answer[i] !== c}
          <div
                  class="answer-block incorrect"
                  transition:fade={{ duration: 200 }}
          >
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

  @keyframes grow {
    0% {
      scale: 1;
      rotate: 0deg;
    }
    50% {
      scale: 1.2;
      rotate: 2deg;
    }
    100% {
      scale: 1;
      rotate: 0deg;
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
  }

  .answer-blocks.incorrect {
    animation-name: shake;
    animation-duration: 500ms;
    animation-iteration-count: 1;
    animation-timing-function: cubic-bezier(.5, .75, .75, 1.25);
  }

  .answer-blocks.correct {
    animation-name: grow;
    animation-duration: 500ms;
    animation-iteration-count: 1;
    animation-timing-function: cubic-bezier(.5, .75, .75, 1.25);
  }

  .answer-block-wrapper {
    background-color: light-dark(#f2f2f7, #48484a);
    border-radius: 12px;
    position: relative;
    font-size: 60px;
    line-height: 1;
    font-weight: 900;
    transition: background-color ease 0.3s;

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
      background: #dcfce7;
      color: #16a34a;
    }

    .incorrect {
      background: #ffedd5;
      color: #f97316;
    }

    .sizer {
      padding: 10px;
      opacity: 0;
    }

    .answer-character {
      position: absolute;
      inset: 0;
      display: flex;
      justify-content: center;
      align-items: center;
      transition: opacity ease 0.3s;

      &.hidden {
        opacity: 0;
      }
    }
  }
</style>
