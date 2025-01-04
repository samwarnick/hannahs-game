<script lang="ts">
  import {fade, scale} from "svelte/transition";
  import type {Question} from "./questions";

  interface Props {
    question: Question;
    answer: string[];
  }

  let {question, answer}: Props = $props();
  let wordCharacters = $derived(question.word.split(""));
</script>

<div class="question-wrapper">
  <div class="emoji">{question.emoji}</div>
  <div class="answer-blocks">
    {#each wordCharacters as c, i}
      <div class="answer-block-wrapper">
        <div class="sizer" aria-hidden="true">w</div>
        {#if answer[i] === c}
          <div class="answer-block correct" transition:fade={{duration: 200}}>
            <span transition:scale>{c}</span>
          </div>
        {:else if !!answer[i] && answer[i] !== c}
          <div class="answer-block incorrect" transition:fade={{duration: 200}}>
            <span transition:scale>{answer[i]}</span>
          </div>
        {/if}
      </div>
    {/each}
  </div>
</div>


<style>
  .question-wrapper {
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 16px;
  }

  .emoji, .answer-blocks {
    display: flex;
    justify-content: center;
    gap: 4px;
  }

  .emoji {
    font-size: 100px;
  }

  .answer-block-wrapper {
    background-color: light-dark(#F2F2F7, #48484A);
    border-radius: 12px;
    position: relative;
    font-size: 60px;
    line-height: 1;
    font-weight: 900;
    transition: background-color ease 0.3s;
    -webkit-user-select: none;
    user-select: none;

    .answer-block {
      content: '';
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
      transition: opacity ease .3s;

      &.hidden {
        opacity: 0;
      }
    }
  }
</style>
