<script lang="ts" setup>
import * as livephotoskit from 'livephotoskit';

const { src, depthUrl, alt, live } = defineProps<{
    src: string;
    depthUrl: string;
    alt: string;
    live?: Photo['live'];
}>();

const { augmentElementAsPlayer } = livephotoskit;
const livePhotoRef = useTemplateRef<HTMLDivElement>('livePhotoRef');
/** Live Photo 角标 DOM，仅整体替换 */
const btn = shallowRef<Element | null>(null);

function handleClick(e: Event) {
    e.stopImmediatePropagation();
}

watchEffect(() => {
    nextTick(() => {
        if (!live) return;
        const el = livePhotoRef.value;
        if (!el) return;

        augmentElementAsPlayer(el, {
            photoSrc: src,
            videoSrc: live?.url,
            autoplay: true,
        });

        const badge = document.querySelector('.lpk-badge');
        if (!badge) return;

        badge.removeEventListener('click', handleClick, true);
        badge.addEventListener('click', handleClick, true);

        btn.value = badge;
    });
});

onBeforeUnmount(() => {
    btn.value?.removeEventListener('click', handleClick, true);
});
</script>

<template>
    <div v-if="live" ref="livePhotoRef" class="relative h-full w-full" />
    <img-auto-parallax
        v-else
        :src
        :src-depth="depthUrl"
        focus-blur="0.3"
        focus-blur-on="hover"
        smoothing="400"
        :alt
        loading="lazy"
        decoding="async"
        class="z-2 h-full max-h-screen w-full max-w-[100vw] object-contain"
    />
</template>

<style lang="postcss" scoped></style>
