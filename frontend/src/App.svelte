<script lang="ts">
  import logo from "./assets/images/logo-universal.png";
  import { Greet } from "../wailsjs/go/main/App.js";

  let resultText: string = $state("Please enter your name below 👇");
  let name: string = $state("");

  function greet(): void {
    Greet(name).then((result) => (resultText = result));
  }
</script>

<main
  class="bg-gray-800 flex justify-center items-center h-screen p-12 text-white"
>
  <div class="space-y-8">
    <div class="space-y-12">
      <img src={logo} alt="Wails Logo" class="size-44 mx-auto" />

      <h1 class="font-bold text-4xl text-center">
        Wails + Svelte 5 + Tailwind CSS 4
      </h1>
    </div>

    <div class="text-center space-y-3 max-w-xl mx-auto">
      <p>
        {resultText}
      </p>

      <div class="flex items-center gap-x-2">
        <input
          id="inputName"
          type="text"
          class="bg-gray-600 rounded-md w-full border-none ring-white focus:ring-2"
          bind:value={name}
        />
        <button
          class="font-medium text-sm hover:bg-red-600 rounded-md bg-red-500 px-4 py-2"
          onclick={greet}
        >
          Check
        </button>
      </div>
    </div>
  </div>
</main>
