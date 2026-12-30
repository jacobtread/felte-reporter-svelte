<script lang="ts">
    import type { Snippet } from "svelte";
    import type { FieldValue, PartialWritableErrors } from "@felte/common";

    import { onMount, tick } from "svelte";
    import { _get, getPath } from "@felte/common";
    import { errorStores, warningStores } from "./stores.js";

    type ErrorValue = FieldValue | FieldValue[] | null;

    interface Props {
        for: string;
        level?: "error" | "warning";
        children: Snippet<[ErrorValue]>;
        placeholder?: Snippet;
    }

    const {
        level = "error",
        for: errorFor,
        children,
        placeholder,
    }: Props = $props();

    let errors: PartialWritableErrors<any> | undefined = $state();
    let errorPath: string | undefined = $state();
    let element: HTMLElement | undefined = $state();

    function populateErrorData() {
        if (!element) return;
        const path = errorFor;
        errorPath = getPath(element, path);
        const formElement = element.closest("form");
        if (!formElement) return;

        const formId = formElement.dataset.felteReporterSvelteId;
        if (!formId) return;

        if (level === "error") {
            errors = errorStores[formId];
        } else {
            errors = warningStores[formId];
        }
    }

    onMount(() => {
        tick().then(() => {
            populateErrorData();
        });
    });

    const messages: ErrorValue = $derived.by(() => {
        if (!errorPath || !errors) return null;
        return _get($errors, errorPath);
    });
</script>

<!-- Hidden element to grab the nearest parent <form/> element -->
<div bind:this={element} style="display: none;"></div>

{#if messages || !placeholder}
    {@render children(messages)}
{:else}
    {@render placeholder()}
{/if}
