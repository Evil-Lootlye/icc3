<div class="freeform-editor" bind:this={container}>
    <div
        class="freeform-canvas"
        bind:clientWidth={canvasWidth}
        role="application"
        style="height: {data.containerHeight}px; position: relative;"
        ondrop={handleDrop}
        ondragover={(e) => e.preventDefault()}
    >
        {#each data.images as img, i (img.id)}
            <div
                class="freeform-image"
                style="
                    left: {img.x}%;
                    top: {img.y}%;
                    width: {img.width}%;
                    height: {img.height}%;
                    z-index: {img.zIndex ?? i};
                    position: absolute;
                "
                onpointerdown={(e) => startDrag(e, i)}
            >
                {#if img.image}
                    <button type="button" class="image-btn" onclick={(e) => { e.stopPropagation(); imgDialog.currentDialog = 'appImageUpload'; imgDialog.data = img; imgDialog.imgProp = 'image'; }}>
                        <img src={img.image} alt="" style="width: 100%; height: 100%; object-fit: contain; opacity: {(img.opacity ?? 100) / 100};" draggable="false" />
                    </button>
                {:else}
                    <button type="button" class="placeholder" onclick={(e) => { e.stopPropagation(); imgDialog.currentDialog = 'appImageUpload'; imgDialog.data = img; imgDialog.imgProp = 'image'; }}>
                        Click to add Image {i + 1}
                    </button>
                {/if}
                <div class="resize-handle" onpointerdown={(e) => { e.stopPropagation(); startResize(e, i); }}></div>
                <div class="image-controls" onclick={(e) => e.stopPropagation()} onpointerdown={(e) => e.stopPropagation()}>
                    <button class="z-handle" aria-label="Move forward" onclick={() => moveForward(i)}>
                        <span class="mdi mdi-arrow-up"></span>
                    </button>
                    <button class="z-handle" aria-label="Move backward" onclick={() => moveBackward(i)}>
                        <span class="mdi mdi-arrow-down"></span>
                    </button>
                    <label class="opacity-label">
                        <span class="mdi mdi-opacity"></span>
                        <input type="range" min="0" max="100" bind:value={() => img.opacity ?? 100, (v) => img.opacity = v} class="opacity-slider" />
                    </label>
                </div>
                <button class="delete-handle" aria-label="Remove image" onclick={() => removeImage(i)}>
                    <span class="mdi mdi-close"></span>
                </button>
            </div>
        {/each}
    </div>
    <div class="freeform-controls">
        <label class="height-label">
            Container Height:
            <input type="number" bind:value={data.containerHeight} min={100} max={2000} class="height-input" />
        </label>
        <button class="add-image-btn" onclick={addImage}>
            <span class="mdi mdi-plus"></span> Add Image
        </button>
    </div>
</div>

<script lang="ts">
    import type { FreeFormElement } from '$lib/store/types';
    import { imgDialog } from '$lib/store/store.svelte';

    let { data = $bindable() }: { data: FreeFormElement } = $props();

    let container: HTMLDivElement;
    let canvasWidth = $state(0);

    $effect(() => {
        if (canvasWidth > 0) {
            data.containerWidth = canvasWidth;
        }
    });

    let dragIndex = -1;
    let resizeIndex = -1;
    let startX = 0;
    let startY = 0;
    let startPosX = 0;
    let startPosY = 0;
    let startW = 0;
    let startH = 0;

    function addImage() {
        const id = 'ff-' + Date.now() + '-' + Math.random().toString(36).substring(2, 6);
        data.images = [...data.images, {
            id,
            image: '',
            x: 10,
            y: 10,
            width: 20,
            height: 20,
            zIndex: data.images.length,
        }];
    }

    function removeImage(index: number) {
        data.images = data.images.filter((_, i) => i !== index);
    }

    function moveForward(index: number) {
        data.images[index].zIndex = (data.images[index].zIndex ?? index) + 1;
    }

    function moveBackward(index: number) {
        data.images[index].zIndex = Math.max(0, (data.images[index].zIndex ?? index) - 1);
    }

    function startDrag(e: PointerEvent, index: number) {
        dragIndex = index;
        startX = e.clientX;
        startY = e.clientY;
        startPosX = data.images[index].x;
        startPosY = data.images[index].y;
        (e.target as HTMLElement).setPointerCapture(e.pointerId);
        window.addEventListener('pointermove', onDrag);
        window.addEventListener('pointerup', stopDrag);
    }

    function onDrag(e: PointerEvent) {
        if (dragIndex < 0 || !container) return;
        const canvas = container.querySelector('.freeform-canvas') as HTMLElement;
        if (!canvas) return;
        const rect = canvas.getBoundingClientRect();
        const dx = ((e.clientX - startX) / rect.width) * 100;
        const dy = ((e.clientY - startY) / rect.height) * 100;
        data.images[dragIndex].x = Math.max(0, Math.min(100 - data.images[dragIndex].width, startPosX + dx));
        data.images[dragIndex].y = Math.max(0, Math.min(100 - data.images[dragIndex].height, startPosY + dy));
    }

    function stopDrag() {
        dragIndex = -1;
        window.removeEventListener('pointermove', onDrag);
        window.removeEventListener('pointerup', stopDrag);
    }

    function startResize(e: PointerEvent, index: number) {
        resizeIndex = index;
        startX = e.clientX;
        startY = e.clientY;
        startW = data.images[index].width;
        startH = data.images[index].height;
        (e.target as HTMLElement).setPointerCapture(e.pointerId);
        window.addEventListener('pointermove', onResize);
        window.addEventListener('pointerup', stopResize);
    }

    function onResize(e: PointerEvent) {
        if (resizeIndex < 0 || !container) return;
        const canvas = container.querySelector('.freeform-canvas') as HTMLElement;
        if (!canvas) return;
        const rect = canvas.getBoundingClientRect();
        const dw = ((e.clientX - startX) / rect.width) * 100;
        const dh = ((e.clientY - startY) / rect.height) * 100;
        data.images[resizeIndex].width = Math.max(5, startW + dw);
        data.images[resizeIndex].height = Math.max(5, startH + dh);
    }

    function stopResize() {
        resizeIndex = -1;
        window.removeEventListener('pointermove', onResize);
        window.removeEventListener('pointerup', stopResize);
    }

    function handleDrop(e: DragEvent) {
        e.preventDefault();
    }
</script>

<style>
    .freeform-editor {
        border: 1px solid #ccc;
        border-radius: 4px;
        overflow: hidden;
    }
    .freeform-canvas {
        background: repeating-conic-gradient(#f0f0f0 0% 25%, transparent 0% 50%) 0 0 / 20px 20px;
        min-height: 200px;
        overflow: hidden;
    }
    .freeform-image {
        border: 1px dashed #999;
        cursor: move;
        user-select: none;
        touch-action: none;
    }
    .freeform-image:hover {
        border-color: var(--mdc-theme-primary, #6200ee);
    }
    .placeholder {
        width: 100%;
        height: 100%;
        display: flex;
        align-items: center;
        justify-content: center;
        background: rgba(0,0,0,0.05);
        font-size: 12px;
        color: #999;
        border: none;
        cursor: pointer;
        padding: 0;
    }
    .placeholder:hover {
        background: rgba(0,0,0,0.1);
        color: #666;
    }
    .image-btn {
        width: 100%;
        height: 100%;
        padding: 0;
        border: none;
        background: transparent;
        cursor: pointer;
    }
    .resize-handle {
        position: absolute;
        right: 0;
        bottom: 0;
        width: 12px;
        height: 12px;
        background: var(--mdc-theme-primary, #6200ee);
        cursor: se-resize;
        touch-action: none;
    }
    .delete-handle {
        position: absolute;
        top: -8px;
        right: -8px;
        width: 20px;
        height: 20px;
        border-radius: 50%;
        background: #d32f2f;
        color: white;
        border: none;
        cursor: pointer;
        font-size: 12px;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 0;
        line-height: 1;
    }
    .image-controls {
        position: absolute;
        top: -8px;
        left: -8px;
        display: flex;
        gap: 2px;
        align-items: center;
        z-index: 10;
    }
    .z-handle {
        width: 20px;
        height: 20px;
        border-radius: 50%;
        background: #1565c0;
        color: white;
        border: none;
        cursor: pointer;
        font-size: 11px;
        display: flex;
        align-items: center;
        justify-content: center;
        padding: 0;
        line-height: 1;
    }
    .z-handle:hover {
        background: #1976d2;
    }
    .opacity-label {
        display: flex;
        align-items: center;
        gap: 2px;
        font-size: 11px;
        color: #555;
        background: rgba(255,255,255,0.9);
        border-radius: 10px;
        padding: 1px 4px;
    }
    .opacity-slider {
        width: 50px;
        height: 12px;
        cursor: pointer;
    }
    .freeform-controls {
        display: flex;
        align-items: center;
        gap: 12px;
        padding: 8px;
        background: var(--mdc-theme-surface, #fafafa);
        border-top: 1px solid #eee;
    }
    .height-label {
        font-size: 12px;
        display: flex;
        align-items: center;
        gap: 4px;
    }
    .height-input {
        width: 80px;
        padding: 2px 6px;
        font-size: 12px;
        border: 1px solid #ccc;
        border-radius: 4px;
    }
    .add-image-btn {
        display: flex;
        align-items: center;
        gap: 4px;
        padding: 4px 12px;
        font-size: 12px;
        background: var(--mdc-theme-primary, #6200ee);
        color: white;
        border: none;
        border-radius: 4px;
        cursor: pointer;
    }
</style>
