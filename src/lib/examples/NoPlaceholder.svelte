<script lang="ts">
    import { vi } from "vitest";
    import { createForm } from "felte";
    import { reporter } from "#lib/reporter.js";
    import ValidationMessage from "#lib/ValidationMessage.svelte";
    import { fromAction } from "svelte/attachments";

    const { form, errors } = createForm({
        onSubmit: vi.fn(),
        extend: reporter,
        validate: vi.fn(() => ({
            test: "An error message",
        })),
        warn: vi.fn(() => ({
            test: "A warning message",
        })),
    });
</script>

<form {@attach fromAction(form)} name="test-form">
    <label for="test">test</label>
    <input type="text" name="test" id="test" />
    <ValidationMessage for="test">
        {#snippet children(message)}
            <span data-testid="validation-message">{message || ""}</span>
        {/snippet}
    </ValidationMessage>
    <ValidationMessage level="warning" for="test">
        {#snippet children(message)}
            <span data-testid="warning-message">{message || ""}</span>
        {/snippet}
    </ValidationMessage>
</form>
