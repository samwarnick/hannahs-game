<script lang="ts">
  import {fade} from "svelte/transition";
  import {onMount} from "svelte";

  interface Props {
    disableForReducedMotion?: boolean;
    birthRate?: number;
    shapeArray: string[];
    colorArray: string[];
  }

  interface Confetti {
    type: "square" | string;
    id: Date;
    burst: boolean;
  }

  const {
    disableForReducedMotion = true,
    birthRate = 8,
    colorArray,
    shapeArray,
  }: Props = $props();

  let lastUpdated = new Date().getTime();
  let outstandingConfetti = 0;
  let inBurstMode = $state(false);
  let burstTimeout: number | undefined;
  let confetti: Confetti[] = $state([]);
  let paused = $state(false);

  function randomBetween(min: number, max: number) {
    return Math.random() * (max - min) + min;
  }

  onMount(() => {
    document.addEventListener("visibilitychange", visibilityChange);

    let rid = requestAnimationFrame(function createParticles() {
      const currentTime = new Date().getTime();
      const delta = currentTime - lastUpdated;
      lastUpdated = currentTime;
      let birthRateModifier = inBurstMode ? 10 : confetti.length < 30 ? 2 : 1;
      outstandingConfetti += (birthRate * delta * birthRateModifier) / 1000;

      if (outstandingConfetti >= 1) {
        let confettiToCreate = outstandingConfetti;

        for (let i = 0; i < Math.floor(confettiToCreate); i++) {
          confetti.push({
            type: getShape(),
            id: new Date(),
            burst: $state.snapshot(inBurstMode),
          });
        }

        outstandingConfetti -= Math.floor(confettiToCreate);
      }

      rid = requestAnimationFrame(createParticles);
    });
    let iid = setInterval(() => {
      const now = new Date().getTime();
      confetti = confetti.filter((c) => {
        const diff = Math.abs(c.id.getTime() - now) / 1000;
        return diff < 5;
      });
    }, 5000);
    return () => {
      cancelAnimationFrame(rid);
      clearInterval(iid)
      document.removeEventListener("visibilitychange", visibilityChange);
    };
  });

  function visibilityChange() {
    if (document.visibilityState === "visible") {
      lastUpdated = new Date().getTime();
    }
  }

  function getColor() {
    return colorArray[Math.round(Math.random() * (colorArray.length - 1))];
  }

  function getShape() {
    return shapeArray[Math.round(Math.random() * (shapeArray.length - 1))];
  }

  export function burst() {
    inBurstMode = true;
    if (burstTimeout) {
      clearTimeout(burstTimeout);
    }
    burstTimeout = window.setTimeout(() => {
      inBurstMode = false;
    }, 200);
  }
</script>

<div
        class="confetti-holder"
        class:reduced-motion={disableForReducedMotion}
        class:paused
        transition:fade={{ duration: 200 }}
        aria-hidden="true"
>
  {#each confetti as c (c.id)}
    {@const x = c.burst ? randomBetween(40, 60) : randomBetween(0, 100)}
    {@const burst = c.burst }
    <div
            class="confetti {c.type}"
            style:--rotation-xyz={`${randomBetween(0, 1)} ${randomBetween(0, 1)} ${randomBetween(0, 1)}`}
            style:--rotation-deg={`${randomBetween(0, 360)}deg`}
            style:--rotation-speed={randomBetween(1, 3)}
            style:--fall-speed={burst ? randomBetween(2, 4) : randomBetween(3, 5)}
            style:--translate-x={`${x}vw`}
            style:--x-drift={`${burst ? (x - 50) * 4 : randomBetween(-5, 5)}vw`}
            style:--color={getColor()}
    >
      {#if c.type !== "square"}
        {c.type}
      {/if}
    </div>
  {/each}
</div>

<style>
  @keyframes rotate {
    0% {
      rotate: var(--full-rotation);
    }

    100% {
      rotate: var(--rotation-xyz) calc(var(--rotation-deg) + 360deg);
    }
  }

  @keyframes translate {
    0% {
      translate: var(--translate-x) -50px;
    }
    100% {
      translate: calc(var(--translate-x) + var(--x-drift)) calc(100vh + 150px);
    }
  }

  .confetti-holder {
    position: relative;
    width: 100%;
    perspective: 500px;
  }

  .confetti {
    --full-rotation: var(--rotation-xyz) var(--rotation-deg);
    height: 20px;
    width: 20px;
    translate: var(--translate-x) -50px 0px;
    rotate: var(--full-rotation);
    animation: rotate calc(var(--rotation-speed) * 1s) linear infinite,
    translate calc(var(--fall-speed) * 1s) cubic-bezier(0, 0.19, 0.3, 0.45);
    position: absolute;
    color: var(--color);
    font-size: 30px;
    font-weight: 900;
    line-height: 0.8;
    user-select: none;
  }

  .square {
    background-color: var(--color);
    scale: 0.8;
  }

  @media (prefers-reduced-motion) {
    .confetti-holder.reduced-motion .confetti {
      animation: none;
    }
  }

  .confetti-holder.paused .confetti {
    animation-play-state: paused;
  }
</style>
