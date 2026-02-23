<div class="freeform-viewer" class:freeform-overlay={overlay} bind:clientWidth={actualWidth}
     style="{overlay ? '' : `height: ${scaledHeight}px; position: relative;`}">
    {#if data.containerWidth}
        <div
            class="freeform-scale-wrapper"
            style="
                width: {data.containerWidth}px;
                height: {data.containerHeight}px;
                transform: scale({scaleFactor});
                transform-origin: top left;
            "
        >
            {#each data.images as img, i (img.id)}
                {#if img.image}
                    <img
                        src={img.image}
                        alt=""
                        style="
                            position: absolute;
                            left: {img.x}%;
                            top: {img.y}%;
                            width: {img.width}%;
                            height: {img.height}%;
                            z-index: {img.zIndex ?? i};
                            object-fit: contain;
                            opacity: {(img.opacity ?? 100) / 100};
                        "
                        loading="lazy"
                    />
                {/if}
            {/each}
        </div>
    {:else}
        {#each data.images as img, i (img.id)}
            {#if img.image}
                <img
                    src={img.image}
                    alt=""
                    style="
                        position: absolute;
                        left: {img.x}%;
                        top: {img.y}%;
                        width: {img.width}%;
                        height: {img.height}%;
                        z-index: {img.zIndex ?? i};
                        object-fit: contain;
                        opacity: {(img.opacity ?? 100) / 100};
                    "
                    loading="lazy"
                />
            {/if}
        {/each}
    {/if}
</div>

<script lang="ts">
    import type { FreeFormElement } from '$lib/store/types';

    let { data, overlay = false }: { data: FreeFormElement; overlay?: boolean } = $props();

    let actualWidth = $state(0);
    let scaleFactor = $derived(data.containerWidth && data.containerWidth > 0 ? actualWidth / data.containerWidth : 1);
    let scaledHeight = $derived(data.containerHeight * scaleFactor);
</script>

<style>
    .freeform-viewer {
        position: relative;
        width: 100%;
        overflow: hidden;
    }
    .freeform-overlay {
        position: absolute;
        top: 0;
        left: 0;
        width: 100%;
        height: 100%;
        z-index: 0;
        pointer-events: none;
    }
    .freeform-scale-wrapper {
        position: relative;
    }
</style>
