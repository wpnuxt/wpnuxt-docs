<script setup lang="ts">
// Overrides the Docus component to show several link groups (toc.wpnuxt, toc.wpnuxtCommunity and toc.bottom in app.config.ts)
import type { PageLink } from '@nuxt/ui'

type LinkGroup = { title: string, links: PageLink[] }

const route = useRoute()

const pageUrl = route.path
const appConfig = useAppConfig()
const linkGroups = computed(() => {
  const toc = appConfig.toc as typeof appConfig.toc & { wpnuxt?: LinkGroup, wpnuxtCommunity?: LinkGroup }
  return [toc.wpnuxt, toc.wpnuxtCommunity, toc.bottom].filter(group => !!group?.links?.length) as LinkGroup[]
})
const { t } = useDocusI18n()
const { isEnabled, isStudioExpanded, open } = useAssistant()

const showExplainWithAi = computed(() => {
  return isEnabled.value && appConfig.assistant?.explainWithAi !== false && !isStudioExpanded.value
})

const explainIcon = computed(() => appConfig.assistant?.icons?.explain || 'i-lucide-brain')
</script>

<template>
  <div
    v-if="linkGroups.length || showExplainWithAi"
    class="space-y-6"
  >
    <template
      v-for="group in linkGroups"
      :key="group.title"
    >
      <USeparator type="dashed" />

      <UPageLinks
        :title="group.title"
        :links="group.links"
      />
    </template>

    <USeparator
      v-if="showExplainWithAi"
      type="dashed"
    />

    <UButton
      v-if="showExplainWithAi"
      :icon="explainIcon"
      :label="t('assistant.explainWithAi')"
      size="sm"
      variant="link"
      class="p-0 text-sm"
      color="neutral"
      @click="open(`Explain the page ${pageUrl}`, true)"
    />
  </div>
</template>
