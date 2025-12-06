<template>
  <div class="flex flex-col h-screen">
    <header
      class="flex items-center justify-between px-4 py-3 border-b"
      style="background: var(--md-bg-secondary); border-color: var(--md-border)"
    >
      <div class="flex items-center gap-3">
        <span class="text-lg font-semibold" style="color: var(--md-text-primary)">MDViewer</span>
      </div>
    </header>

    <div class="flex flex-1 overflow-hidden">
      <div class="w-1/2 editor-panel">
        <div class="panel-header">
          <span>Markdown Input</span>
        </div>
        <textarea
          v-model="markdown"
          placeholder="# Comece a digitar seu Markdown aqui..."
          class="flex-1 resize-none p-4 font-mono text-sm focus:outline-none"
          style="background: var(--md-bg-secondary); color: var(--md-text-primary)"
        />
      </div>

      <div class="w-1/2 preview-panel">
        <div class="panel-header">
          <span>Preview</span>
        </div>
        <div class="flex-1 overflow-auto p-6">
          <p style="color: var(--md-text-secondary)">Preview will appear here...</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const markdown = ref('# Bem-vindo ao MDViewer\n\nComece a digitar seu Markdown aqui....');
</script>

<style scoped>
.editor-panel {
  display: flex;
  flex-direction: column;
  height: 100%;
  background: var(--md-bg-secondary);
  border-right: 1px solid var(--md-border);
}

.preview-panel {
  display: flex;
  flex-direction: column;
  height: 100%;
  overflow: hidden;
  background: var(--md-bg-primary);
}

.panel-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 0.5rem 1rem;
  font-size: 0.875rem;
  font-weight: 500;
  background: var(--md-bg-tertiary);
  border-bottom: 1px solid var(--md-border);
  color: var(--md-text-secondary);
}

textarea::placeholder {
  color: var(--md-text-muted);
}
</style>
