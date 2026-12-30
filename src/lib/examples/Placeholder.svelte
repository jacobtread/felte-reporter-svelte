<script lang="ts">
    import { vi } from "vitest";
    import { createForm } from "felte";
    import { reporter } from "#lib/reporter.js";
    import ValidationMessage from "#lib/ValidationMessage.svelte";
    import { fromAction } from "svelte/attachments";

    const { form } = createForm({
        onSubmit: vi.fn(),
        extend: reporter,
        validate: vi.fn(() => ({})),
    });
</script>

<form {@attach fromAction(form)} name="test-form">
    <label for="test">test</label>
    <input type="text" name="test" id="test" />
    <ValidationMessage for="test">
        {#snippet children()}
            <span></span>
        {/snippet}

        {#snippet placeholder()}
            <span data-testid="placeholder"> Placeholder text </span>
        {/snippet}
    </ValidationMessage>
</form>
