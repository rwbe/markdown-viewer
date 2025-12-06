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
          <article class="prose prose-sm max-w-none prose-invert" v-html="renderedHtml" />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import DOMPurify from 'dompurify';
import hljs from 'highlight.js';
import 'highlight.js/styles/github-dark.css';
import { marked } from 'marked';
import { computed, ref } from 'vue';

marked.setOptions({
  breaks: true,
  gfm: true,
});

const renderer = new marked.Renderer();

renderer.code = (token: any) => {
  const language = token.lang || 'plaintext';
  const code = token.text;
  let highlighted = code;

  try {
    highlighted = hljs.highlight(code, { language, ignoreIllegals: true }).value;
  } catch {
    highlighted = DOMPurify.sanitize(code);
  }

  return `<pre style="background: var(--md-bg-secondary); border-color: var(--md-border);"><code class="hljs language-${language}">${highlighted}</code></pre>`;
};

renderer.codespan = (token: any) => {
  return `<code style="background: var(--md-bg-tertiary); color: var(--md-accent);">${DOMPurify.sanitize(
    token.text
  )}</code>`;
};

marked.use({ renderer });

const markdown = ref(`# Bem-vindo ao MDViewer

Um editor Markdown moderno, com visualização em tempo real.

## Funcionalidades

- **Visualização ao vivo** - Veja seu conteúdo formatado em tempo real
- **Destaque de sintaxe** - Blocos de código bonitos

## Exemplo de código

\`\`\`javascript
function cumprimentar(nome) {
  console.log(\`Olá, \${nome}!\`)
}

cumprimentar('MDViewer')
\`\`\`

Código inline \`code\` fica assim.
`);

const renderedHtml = computed(() => {
  const rawHtml = marked(markdown.value) as string;
  return DOMPurify.sanitize(rawHtml);
});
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

:deep(.prose pre) {
  padding: 1rem;
  border-radius: 0.5rem;
  overflow-x: auto;
}

:deep(.hljs) {
  background: transparent;
}
</style>
