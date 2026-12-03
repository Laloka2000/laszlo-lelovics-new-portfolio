<template>
    <div class="boot fixed inset-0 z-50 flex items-center justify-center bg-terminal-bg px-[8vw] pointer-events-none"
        :class="{ wiping }" role="status" aria-live="polite" :aria-label="$t('boot.ariaLabel')">
        <div class="w-full max-w-[420px]">
            <p class="boot-name">
                <span class="first">{{ $t('home.firstName') }}</span>
                <span class="last">{{ $t('home.lastName') }}</span>
            </p>
            <p class="boot-role">{{ $t('home.role') }}</p>

            <div class="boot-bar" aria-hidden="true">
                <div class="boot-fill" />
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, onMounted, onBeforeUnmount } from 'vue'

const emit = defineEmits(['done'])

// the progress bar fills via CSS in 1.4s (.boot-fill); the fade-out starts right after it
const wipeStart = 1500
const wipeDone = 1900

const wiping = ref(false)

let timers = []

onMounted(() =>
{
    if (window.matchMedia('(prefers-reduced-motion: reduce)').matches)
    {
        emit('done')
        return
    }

    timers.push(setTimeout(() => { wiping.value = true }, wipeStart))
    timers.push(setTimeout(() => emit('done'), wipeDone))
})

onBeforeUnmount(() =>
{
    timers.forEach(clearTimeout)
})
</script>

<style scoped>
.boot {
    transition: opacity 0.4s ease, transform 0.4s ease;
}

.boot.wiping {
    opacity: 0;
    transform: scale(1.02);
}

/* same treatment as the hero name */
.boot-name {
    font-size: clamp(40px, 7vw, 64px);
    font-weight: 900;
    line-height: 0.95;
    letter-spacing: -0.04em;
    animation: boot-rise 0.5s ease-out both;
}

.boot-name .first {
    display: block;
    color: var(--color-terminal-accent);
}

.boot-name .last {
    display: block;
    color: var(--color-terminal-fg);
}

.boot-role {
    margin-top: 16px;
    font-size: 14px;
    color: rgba(232, 255, 232, 0.72);
    animation: boot-rise 0.5s ease-out 0.12s both;
}

.boot-bar {
    margin-top: 28px;
    height: 2px;
    overflow: hidden;
    background: rgba(232, 255, 232, 0.08);
}

/* 1.4s: keep in sync with wipeStart in the script */
.boot-fill {
    height: 100%;
    background: var(--color-terminal-accent);
    transform-origin: left;
    animation: boot-fill 1.4s cubic-bezier(0.4, 0, 0.2, 1) both;
}

@keyframes boot-rise {
    from {
        opacity: 0;
        transform: translateY(10px);
    }

    to {
        opacity: 1;
        transform: none;
    }
}

@keyframes boot-fill {
    from {
        transform: scaleX(0);
    }

    to {
        transform: scaleX(1);
    }
}
</style>
