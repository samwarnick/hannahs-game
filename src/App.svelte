<script lang="ts">
  import Keyboard from "./lib/Keyboard.svelte";
  import Question from "./lib/Question.svelte";
  import {QUESTIONS} from "./lib/questions";
  import {getDayOfYear} from "./dates";
  import {onMount} from "svelte";
  import InfiniteConfetti from "./lib/InfiniteConfetti.svelte";

  let dayOfYear = getDayOfYear();

  let currentQuestion = $state(QUESTIONS[dayOfYear % QUESTIONS.length]);
  let answer: string[] = $state([]);
  let showHints: boolean = $state(false);
  let rotated: boolean = $state(false);
  let gameState: "in-progress" | "completed" | "incorrect" = $derived.by(() => {
    if (currentQuestion.word === answer.join("")) {
      return "completed";
    } else if (currentQuestion.word.length === answer.length) {
      return "incorrect";
    } else {
      return "in-progress";
    }
  });
  let wordArray = $derived(currentQuestion.word.split(""));
  let hintCharacters: string[] = $derived.by(() => {
    if (showHints) {
      return findRemainingCharacters(wordArray, answer);
    }
    return [];
  });

  function findRemainingCharacters(word: string[], answerSoFar: string[]): string[] {
    const remaining = [...word];

    for (const char of answerSoFar) {
      const index = remaining.indexOf(char);
      if (index !== -1) {
        remaining.splice(index, 1);
      }
    }

    return remaining;
  }

  $effect(() => {
    if (gameState === "completed") {
      localStorage.setItem("lastCompleted", String(dayOfYear));
    }
  });

  $effect(() => {
    if (!showHints) {
      showExtraHints = false;
    }
  });

  onMount(() => {
    document.addEventListener("visibilitychange", checkForNewQuestion);
    return () =>
            document.removeEventListener("visibilitychange", checkForNewQuestion);
  });

  function checkForNewQuestion() {
    if (document.visibilityState === "visible") {
      let previous = localStorage.getItem("lastCompleted");
      if (previous !== String(dayOfYear)) {
        currentQuestion = QUESTIONS[dayOfYear];
        answer = [];
      }
    }
  }

  function keyPressed(key: string) {
    if (gameState === "completed") {
      return;
    }
    if (key !== "del" && answer.length < currentQuestion.word.length) {
      answer.push(key);
    } else if (key === "del") {
      answer.pop();
    }
  }

  async function share() {
    const squares = new Array(currentQuestion.word.length).fill("🟩").join("");
    try {
      await navigator.share({
        text: `Hannah's Game #${dayOfYear}\n${currentQuestion.emoji} ${squares}`,
      });
    } catch (error) {
    }
  }

  function reset() {
    rotated = true;
    setTimeout(() => {
      rotated = false;
    }, 500);
    answer = [];
    showHints = false;
  }

  let confetti: InfiniteConfetti | null = $state(null);
</script>

<main>
  <header>
    <!--    <img src="/icon.svg" alt="Hannah" height="64">-->
    <div>
      <label class="show-hints">
        Show Hints
        <input type="checkbox" switch bind:checked={showHints}/>
      </label>
    </div>
  </header>

  <div class="game-wrapper">
    <Question question={currentQuestion} {answer} {gameState}/>
    <div class="completion" style:opacity={gameState === "completed" ? 1 : 0}>
      <button class="confetti-trigger" onclick={() => confetti?.burst()}>Good Job!</button>
      <div class="actions">
        {#if !!navigator.canShare}
          <button
                  aria-label="Share"
                  onclick={share}
                  disabled={gameState !== "completed"}
          >
            <span class="icon share-icon"></span>
          </button>
        {/if}
        <button
                aria-label="Try Again"
                onclick={reset}
                class:rotated
                disabled={gameState !== "completed"}
        >
          <span class="icon undo-icon"></span>
        </button>
      </div>
    </div>
  </div>

  <Keyboard {keyPressed} {hintCharacters}/>
</main>

<div
        style="
 position: fixed;
 top: -50px;
 left: 0;
 height: calc(100vh + 100px);
 width: 100vw;
 display: flex;
 justify-content: center;
 overflow: hidden;
 pointer-events: none;"
>
  {#if gameState === "completed"}
    <InfiniteConfetti
            shapeArray={["square", "square", ...wordArray, currentQuestion.emoji]}
            colorArray={[
        "var(--orange)",
        "var(--green)",
        "var(--yellow)",
        "var(--cyan)",
        "var(--purple)",
        "var(--pink)",
      ]}
            bind:this={confetti}
    ></InfiniteConfetti>
  {/if}
</div>

<style>
  main {
    display: grid;
    grid-template-rows: min-content 1fr min-content;
  }

  header {
    padding-block: 2em;
    padding-inline: 1em;
    display: flex;
    align-items: center;
    justify-content: flex-end;
  }

  .show-hints {
    display: flex;
    justify-content: flex-end;
    align-items: center;
    gap: 0.5em;
    font-family: var(--font);
    font-weight: 600;
    -webkit-tap-highlight-color: transparent;
    margin-bottom: 0.5em;
  }

  .game-wrapper {
    display: flex;
    flex-direction: column;
    justify-content: center;
  }

  .completion {
    display: flex;
    flex-direction: column;
    align-items: center;
    font-size: 60px;
    line-height: 1;
    font-weight: 900;
    transition: opacity 300ms ease-in;

    .confetti-trigger {
      font-family: var(--font);
      font-weight: 900;
      margin: 0;
      margin-block: 40px;
      background: linear-gradient(
              90deg,
              var(--cyan),
              var(--purple),
              var(--pink),
              var(--orange)
      );
      color: transparent;
      background-clip: text;
    }

    button {
      font-size: 40px;
      border: none;
      background: none;
      rotate: 0;
      transition: rotate 500ms ease-in,
      scale 200ms ease-out;
      -webkit-tap-highlight-color: transparent;
      user-select: none;

      &:active {
        scale: 0.8;
      }

      &.rotated {
        rotate: -720deg;
      }
    }
  }

  .actions {
    display: flex;
    gap: 64px;
  }

  @media screen and (orientation: landscape) {
    .completion {
      flex-direction: row;
      gap: 64px;
      justify-content: center;
      align-items: center;
    }
  }
</style>
