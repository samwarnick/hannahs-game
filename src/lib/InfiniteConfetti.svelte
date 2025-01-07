<script lang="ts">
  import {fade} from "svelte/transition";

  let {
    size = 10,
    x = [-0.5, 0.5],
    y = [0.25, 1],
    duration = 2000,
    delay = [0, 50],
    colorArray = [],
    shapeArray = [],
    amount = 50,
    fallDistance = "100px",
    xSpread = 0.15,
    disableForReducedMotion = false,
  } = $props();

  function randomBetween(min: number, max: number) {
    return Math.random() * (max - min) + min;
  }

  function getColor() {
    return colorArray[Math.round(Math.random() * (colorArray.length - 1))];
  }

  function getShape() {
    return shapeArray[Math.round(Math.random() * (shapeArray.length - 1))];
  }
</script>

<div class="confetti-holder" class:reduced-motion={disableForReducedMotion} transition:fade={{duration: 200}}>
  {#each { length: amount } as _}
    {@const shape = getShape()}
    <div
      class="confetti"
      style="
      --fall-distance: {fallDistance};
      --size: {size}px;
      --color: {getColor()};
      --background-color: {!shape && getColor()};
      --skew: {randomBetween(-45, 45)}deg,{randomBetween(-45, 45)}deg;
      --rotation-xyz: {randomBetween(-10, 10)}, {randomBetween(
        -10,
        10,
      )}, {randomBetween(-10, 10)};
      --rotation-deg: {randomBetween(0, 360)}deg;
      --translate-y-multiplier: {randomBetween(y[0], y[1])};
      --translate-x-multiplier: {randomBetween(x[0], x[1])};
      --scale: {0.1 * randomBetween(4, 12)};
      --transition-duration: {`calc(${duration}ms * var(--scale))`};
      --transition-delay: {randomBetween(delay[0], delay[1])}ms;
      --transition-iteration-count: {'infinite'};
      --x-spread: {1 - xSpread}"
      data-content={shape}
    ></div>
  {/each}
</div>

<style>
  .confetti-holder {
    position: relative;
  }

  @keyframes rotate {
    0% {
      transform: skew(var(--skew)) rotate3d(var(--full-rotation));
    }

    100% {
      transform: skew(var(--skew))
        rotate3d(var(--rotation-xyz), calc(var(--rotation-deg) + 360deg));
    }
  }

  @keyframes translate {
    0% {
      opacity: 1;
    }

    8% {
      transform: translateY(calc(var(--translate-y) * 0.95))
        translateX(calc(var(--translate-x) * (var(--x-spread) * 0.9)));
      opacity: 1;
    }

    12% {
      transform: translateY(var(--translate-y))
        translateX(calc(var(--translate-x) * (var(--x-spread) * 0.95)));
      opacity: 1;
    }

    16% {
      transform: translateY(var(--translate-y))
        translateX(calc(var(--translate-x) * var(--x-spread)));
      opacity: 1;
    }

    100% {
      transform: translateY(calc(var(--translate-y) + var(--fall-distance)))
        translateX(var(--translate-x));
      opacity: 0;
    }
  }

  .confetti {
    --translate-y: calc(-200px * var(--translate-y-multiplier));
    --translate-x: calc(200px * var(--translate-x-multiplier));
    position: absolute;
    height: calc(var(--size) * var(--scale));
    width: calc(var(--size) * var(--scale));
    animation: translate var(--transition-duration) var(--transition-delay)
      var(--transition-iteration-count) linear;
    opacity: 0;
    pointer-events: none;
    font-weight: 900;
  }

  .confetti::before {
    --full-rotation: var(--rotation-xyz), var(--rotation-deg);
    content: attr(data-content);
    display: block;
    width: 100%;
    height: 100%;
    color: var(--color);
    background: var(--background-color);
    background-size: contain;
    transform: skew(var(--skew)) rotate3d(var(--full-rotation));
    animation: rotate var(--transition-duration) var(--transition-delay)
      var(--transition-iteration-count) linear;
  }

  @media (prefers-reduced-motion) {
    .reduced-motion .confetti,
    .reduced-motion .confetti::before {
      animation: none;
    }
  }
</style>
