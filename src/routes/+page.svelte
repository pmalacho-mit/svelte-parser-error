<script lang="ts">
  import { GenericBase } from ".";

  class Subclass extends GenericBase<string> {
    constructor(value: string) {
      super(value);
    }
  }
</script>

<h1>Welcome to SvelteKit</h1>
<p>
  Visit <a href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the
  documentation
</p>
