<script lang="ts">
    import { vi } from "vitest";
    import { createForm } from "felte";
    import { reporter } from "#lib/reporter.ts";
    import ValidationMessage from "#lib/ValidationMessage.svelte";
    import { fromAction } from "svelte/attachments";
    import type { ValidationFunction } from "@felte/common";

    const { form } = createForm({
        onSubmit: vi.fn(),
        extend: reporter,
        validate: vi.fn(() => ({
            multiple: {
                test: Array.from({ length: 3 }).fill("An error message"),
            },
        })) as ValidationFunction<any>,
    });
</script>

<form {@attach fromAction(form)} name="test-form">
    <fieldset name="multiple">
        {#each [0, 1, 2] as index}
            <label>
                test
                <input type="text" name="multiple.test.{index}" />
            </label>

            <ValidationMessage for="multiple.test.{index}">
                {#snippet children(message)}
                    <span data-testid="validation-message-{index}">
                        {message || ""}
                    </span>
                {/snippet}
            </ValidationMessage>
        {/each}
    </fieldset>
</form>
