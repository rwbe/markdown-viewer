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

renderer.table = (token: any) => {
  let headerRow = '<tr>';
  token.header.forEach((cell: any) => {
    const align = cell.align ? ` style="text-align: ${cell.align}"` : '';
    headerRow += `<th${align}>${cell.text}</th>`;
  });
  headerRow += '</tr>';

  let bodyRows = '';
  token.rows.forEach((row: any) => {
    bodyRows += '<tr>';
    row.forEach((cell: any) => {
      const align = cell.align ? ` style="text-align: ${cell.align}"` : '';
      bodyRows += `<td${align}>${cell.text}</td>`;
    });
    bodyRows += '</tr>';
  });

  return `<table class="md-table"><thead>${headerRow}</thead><tbody>${bodyRows}</tbody></table>`;
};

renderer.checkbox = (token: any) => {
  return `<input type="checkbox" ${
    token.checked ? 'checked' : ''
  } disabled class="task-checkbox" />`;
};

marked.use({ renderer });

const markdown = ref(`# Bem-vindo ao MDViewer

Um editor Markdown moderno, com visualização em tempo real.

## Funcionalidades

- **Visualização ao vivo** - Veja seu conteúdo formatado em tempo real
- **Destaque de sintaxe** - Blocos de código bonitos
- **Suporte a tabelas** - Tabelas completas em GFM
- **Listas de tarefas** - Suporte a checkboxes

## Lista de tarefas

- [x] Tarefa concluída
- [ ] Tarefa pendente
- [ ] Outra tarefa

## Exemplo de tabela

| Funcionalidade | Status | Observações |
|----------------|--------|------------|
| Tabelas | Suportado | GFM completo |
| Listas de tarefas | Suportado | Checkboxes |
| Blocos de código | Suportado | Destaque de sintaxe |

## Exemplo de código

\`\`\`javascript
function cumprimentar(nome) {
  console.log(\`Olá, \${nome}!\`)
}
\`\`\`
`);

const renderedHtml = computed(() => {
  const rawHtml = marked(markdown.value) as string;
  return DOMPurify.sanitize(rawHtml, {
    ALLOWED_TAGS: [
      'h1',
      'h2',
      'h3',
      'h4',
      'h5',
      'h6',
      'p',
      'br',
      'strong',
      'em',
      'u',
      's',
      'del',
      'a',
      'ul',
      'ol',
      'li',
      'blockquote',
      'pre',
      'code',
      'hr',
      'table',
      'thead',
      'tbody',
      'tr',
      'th',
      'td',
      'img',
      'input',
    ],
    ALLOWED_ATTR: [
      'href',
      'target',
      'rel',
      'alt',
      'src',
      'class',
      'style',
      'type',
      'checked',
      'disabled',
    ],
  });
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

:deep(.md-table) {
  width: 100%;
  border-collapse: collapse;
  margin: 1rem 0;
}

:deep(.md-table th),
:deep(.md-table td) {
  border: 1px solid var(--md-border);
  padding: 0.5rem 0.75rem;
  text-align: left;
}

:deep(.md-table th) {
  background: var(--md-bg-tertiary);
  font-weight: 600;
}

:deep(.md-table tr:nth-child(even)) {
  background: var(--md-bg-secondary);
}

:deep(.task-checkbox) {
  width: 1rem;
  height: 1rem;
  margin-right: 0.5rem;
  vertical-align: middle;
  accent-color: var(--md-accent);
}
</style>
