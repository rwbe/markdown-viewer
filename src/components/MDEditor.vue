<template>
  <div class="flex flex-col h-screen" :class="isLight ? 'light' : ''">
    <header
      class="flex items-center justify-between px-4 py-3 border-b"
      style="background: var(--md-bg-secondary); border-color: var(--md-border)"
    >
      <div class="flex items-center gap-3">
        <svg
          class="w-6 h-6"
          style="color: var(--md-accent)"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
        >
          <path d="M14.5 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7.5L14.5 2z" />
          <polyline points="14,2 14,8 20,8" />
          <line x1="16" y1="13" x2="8" y2="13" />
          <line x1="16" y1="17" x2="8" y2="17" />
          <line x1="10" y1="9" x2="8" y2="9" />
        </svg>
        <span class="text-lg font-semibold" style="color: var(--md-text-primary)">MDViewer</span>
      </div>
      <div class="flex items-center gap-2">
        <a
          href="https://github.com/luckhassel"
          target="_blank"
          rel="noopener noreferrer"
          class="toolbar-btn flex items-center justify-center"
          title="View on GitHub"
        >
          <svg class="w-5 h-5" viewBox="0 0 24 24" fill="currentColor">
            <path
              d="M12 0c-6.626 0-12 5.373-12 12 0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23.957-.266 1.983-.399 3.003-.404 1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576 4.765-1.589 8.199-6.086 8.199-11.386 0-6.627-5.373-12-12-12z"
            />
          </svg>
        </a>
        <button
          @click="toggleTheme"
          class="toolbar-btn flex items-center justify-center"
          :title="isLight ? 'Dark mode' : 'Light mode'"
        >
          <svg
            v-if="isLight"
            class="w-5 h-5"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <path d="M21 12.79A9 9 0 1 1 11.21 3 7 7 0 0 0 21 12.79z" />
          </svg>
          <svg
            v-else
            class="w-5 h-5"
            viewBox="0 0 24 24"
            fill="none"
            stroke="currentColor"
            stroke-width="2"
          >
            <circle cx="12" cy="12" r="5" />
            <line x1="12" y1="1" x2="12" y2="3" />
            <line x1="12" y1="21" x2="12" y2="23" />
            <line x1="4.22" y1="4.22" x2="5.64" y2="5.64" />
            <line x1="18.36" y1="18.36" x2="19.78" y2="19.78" />
            <line x1="1" y1="12" x2="3" y2="12" />
            <line x1="21" y1="12" x2="23" y2="12" />
            <line x1="4.22" y1="19.78" x2="5.64" y2="18.36" />
            <line x1="18.36" y1="5.64" x2="19.78" y2="4.22" />
          </svg>
        </button>
      </div>
    </header>

    <div class="flex flex-1 overflow-hidden">
      <div class="w-1/2 editor-panel">
        <div class="panel-header">
          <span>Markdown Input</span>
          <div class="flex items-center gap-2">
            <button
              @click="clearContent"
              class="toolbar-btn flex items-center justify-center"
              title="Clear"
            >
              <svg
                class="w-4 h-4"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <line x1="18" y1="6" x2="6" y2="18" />
                <line x1="6" y1="6" x2="18" y2="18" />
              </svg>
            </button>
            <button
              @click="undoAction"
              class="toolbar-btn flex items-center justify-center"
              title="Undo"
            >
              <svg
                class="w-4 h-4"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <polyline points="1,4 1,10 7,10" />
                <path d="M3.51 15a9 9 0 1 0 2.13-9.36L1 10" />
              </svg>
            </button>
            <button
              @click="copyMarkdown"
              class="toolbar-btn flex items-center justify-center"
              :title="copyMessage"
            >
              <svg
                class="w-4 h-4"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
              >
                <rect x="9" y="9" width="13" height="13" rx="2" ry="2" />
                <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
              </svg>
            </button>
          </div>
        </div>
        <textarea
          ref="editorRef"
          v-model="markdown"
          spellcheck="false"
          placeholder="# Comece a digitar seu Markdown aqui...

**Texto em negrito** e *texto em itálico*

- Item da lista 1
- Item da lista 2

> Citação

```javascript
console.log('Olá, Mundo!')
```"
          class="flex-1 resize-none p-4 font-mono text-sm focus:outline-none"
          style="background: var(--md-bg-secondary); color: var(--md-text-primary)"
          @keydown="handleKeydown"
        />
      </div>

      <div class="w-1/2 preview-panel">
        <div class="panel-header">
          <span>Preview</span>
          <button
            @click="exportMarkdown"
            class="toolbar-btn flex items-center justify-center"
            title="Download"
          >
            <svg
              class="w-4 h-4"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2"
            >
              <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4" />
              <polyline points="7,10 12,15 17,10" />
              <line x1="12" y1="15" x2="12" y2="3" />
            </svg>
          </button>
        </div>
        <div class="flex-1 overflow-auto p-6">
          <article
            class="prose prose-sm max-w-none dark:prose-invert prose-headings:font-semibold prose-h1:text-2xl prose-h2:text-xl prose-h3:text-lg prose-a:text-blue-400 prose-a:no-underline hover:prose-a:underline prose-code:px-1.5 prose-code:py-0.5 prose-code:rounded prose-code:text-sm prose-pre:rounded-lg prose-pre:border prose-blockquote:border-l-4 prose-blockquote:not-italic prose-li:marker:text-slate-500"
            :class="isLight ? '' : 'prose-invert'"
            style="
              --tw-prose-bullets: var(--md-text-muted);
              --tw-prose-quote-borders: var(--md-accent);
            "
            v-html="renderedHtml"
          />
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
import { computed, onMounted, ref, watch } from 'vue';

marked.setOptions({
  breaks: true,
  gfm: true,
});

const renderer = new marked.Renderer();

renderer.link = (token: any) => {
  return `<a href="${token.href}" target="_blank" rel="noopener noreferrer">${token.text}</a>`;
};

renderer.codespan = (token: any) => {
  return `<code style="background: var(--md-bg-tertiary); color: var(--md-accent);">${DOMPurify.sanitize(
    token.text
  )}</code>`;
};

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

const editorRef = ref<HTMLTextAreaElement | null>(null);
const markdown = ref(`# Bem-vindo ao MDViewer

Um editor Markdown moderno e limpo, com visualização em tempo real.

## Funcionalidades

- **Visualização ao vivo** - Veja seu conteúdo formatado em tempo real
- **Modo claro/escuro** - Alterne entre temas
- **Suporte completo a GFM** - Compatível com GitHub Flavored Markdown
- **Realce de sintaxe** - Blocos de código bonitos
- **Exportar** - Baixe seus arquivos Markdown

## Formatação de texto

Este texto é **negrito**, este é *itálico*, e este é ***ambos***. Você também pode usar ~~tachado~~.

## Listas

**Lista não ordenada:**
- Primeiro item
- Segundo item
  - Item aninhado

**Lista ordenada:**
1. Primeiro passo
2. Segundo passo
3. Terceiro passo

**Lista de tarefas:**
- [x] Tarefa concluída
- [ ] Tarefa pendente
- [ ] Outra tarefa

## Código

Código inline \`code\` fica assim.

\`\`\`javascript
function cumprimentar(nome) {
  console.log(\`Olá, \${nome}!\`)
}

cumprimentar('MDViewer')
\`\`\`

## Tabelas

| Funcionalidade | Status | Observações |
|----------------|--------|------------|
| Tabelas | Suportadas | Full GFM |
| Listas de tarefas | Suportadas | Com checkboxes |
| Blocos de código | Suportados | Realce de sintaxe |

## Citações

> "A melhor maneira de prever o futuro é criá-lo."
> - Peter Drucker

## Links e imagens

Visite [GitHub](https://github.com) para mais informações.

---

Comece a editar para ver a mágica acontecer!
`);

const history = ref<string[]>([]);
const isLight = ref(false);
const copyMessage = ref('Copy Markdown');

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

const toggleTheme = () => {
  isLight.value = !isLight.value;
  localStorage.setItem('mdviewer-theme', isLight.value ? 'light' : 'dark');
};

const clearContent = () => {
  history.value.push(markdown.value);
  markdown.value = '';
};

const undoAction = () => {
  if (history.value.length > 0) {
    markdown.value = history.value.pop() || '';
  }
};

const copyMarkdown = async () => {
  try {
    await navigator.clipboard.writeText(markdown.value);
    copyMessage.value = 'Copied!';
    setTimeout(() => {
      copyMessage.value = 'Copy Markdown';
    }, 2000);
  } catch {
    const textarea = document.createElement('textarea');
    textarea.value = markdown.value;
    document.body.appendChild(textarea);
    textarea.select();
    document.execCommand('copy');
    document.body.removeChild(textarea);
    copyMessage.value = 'Copied!';
    setTimeout(() => {
      copyMessage.value = 'Copy Markdown';
    }, 2000);
  }
};

const exportMarkdown = () => {
  const blob = new Blob([markdown.value], { type: 'text/markdown' });
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'document.md';
  a.click();
  URL.revokeObjectURL(url);
};

const handleKeydown = (e: KeyboardEvent) => {
  if (e.key === 'Tab') {
    e.preventDefault();
    const target = e.target as HTMLTextAreaElement;
    const start = target.selectionStart;
    const end = target.selectionEnd;
    markdown.value = markdown.value.substring(0, start) + '  ' + markdown.value.substring(end);
    setTimeout(() => {
      target.selectionStart = target.selectionEnd = start + 2;
    }, 0);
  }
};

watch(markdown, (newVal, oldVal) => {
  if (oldVal && newVal !== oldVal) {
    const lastHistory = history.value[history.value.length - 1];
    if (lastHistory !== oldVal) {
      history.value.push(oldVal);
      if (history.value.length > 50) history.value.shift();
    }
  }
});

onMounted(() => {
  const savedTheme = localStorage.getItem('mdviewer-theme');
  if (savedTheme === 'light') {
    isLight.value = true;
  }
});
</script>

<style scoped>
textarea::placeholder {
  color: var(--md-text-muted);
}

:deep(.prose pre) {
  padding: 1rem;
  border-radius: 0.5rem;
  overflow-x: auto;
}

:deep(.prose code) {
  font-size: 0.875rem;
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
