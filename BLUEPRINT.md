Quero desenvolver o **[NOME DO APP]** (`short_name`: **[NOME CURTO]**), um aplicativo web *mobile-first*, *offline-first* e *privacy-first* (PWA) hospedado no GitHub Pages.

### 1. Identidade & Propósito do Projeto
- **Nome do aplicativo:** [NOME DO APP]
- **Descrição / Objetivo:** [DESCREVA EM 2-3 FRASES O QUE O APP FAZ E QUEM É O PÚBLICO-ALVO]
- **Repositório GitHub:** `https://github.com/[SEU-USUARIO]/[NOME-DO-REPO]`
- **URL de produção (GitHub Pages):** `https://[SEU-USUARIO].github.io/[NOME-DO-REPO]/`
- **Subcaminho base (`BASE_PATH`):** `/[NOME-DO-REPO]`
- **Direção visual e paleta de cores:**
  - Fundo principal: `[HEX FUNDO, ex: #121216]`
  - Superfícies / Cards: `[HEX CARD, ex: #1c1c22]`
  - Elevação / Inputs: `[HEX ELEVATED, ex: #26262f]`
  - Cor de destaque (Accent): `[HEX ACCENT, ex: #f59e0b]`
  - Atmosfera desejada: [EX: Noturna de alto contraste / Editorial clara / Orgânica]

### 2. Arquitetura & Estrutura de Arquivos (Obrigatória)
Entregue todos os arquivos prontos para serem salvos diretamente na **raiz da branch `main`**, sem frameworks pesados, sem etapas de *build* (Vite/Webpack) e sem dependências externas obrigatórias:

1. **`index.html`**:
   - Marcação HTML5 semântica, *mobile-first* (`viewport-fit=cover`, `theme-color`, meta tags Apple/Android PWA).
   - Links relativos explícitos (`./manifest.json`, `./styles.css`, `./app.js`).
   - **Botão de Instalação PWA (`#install-btn`)** no cabeçalho, oculto por padrão (`display: none`) e exibido automaticamente ao capturar o evento `beforeinstallprompt`, disparando o prompt nativo de instalação (`deferredInstallPrompt.prompt()`) e ocultando o botão após aceite.
   - Overlays de **Onboarding inicial** (configuração rápida no primeiro acesso) e **Tela de Bloqueio por PIN** (opcional).
   - Caixa de diagnóstico visual (`#runtime-error-box`) com botões de recarregar e resetar estado local em caso de exceção.
   - Navegação inferior fixa (`bottom-nav`) respeitando `env(safe-area-inset-bottom)`.

2. **`styles.css`**:
   - Variáveis CSS (`:root`) centralizadas para tema, espaçamento e raios de borda.
   - Responsividade *mobile-first* (`max-width: 520px` centralizado em telas maiores), `touch-action: manipulation` em todos os controles interativos e `pointer-events` explícitos nos overlays (`.overlay:not(.active) { pointer-events: none; }`).
   - Estilos dedicados `@media print` caso o app possua exportação de relatório limpo em PDF.

3. **`app.js`**:
   - **Armazenamento 100% local (`localStorage`):** estado versionado com função `loadState()` defensiva (mesclando valores padrão para evitar `undefined` após atualizações de schema) e `persistState()` protegido por `try/catch`.
   - **Delegação centralizada de eventos:** usar `document.addEventListener('click', ...)` e `document.addEventListener('change', ...)` com `event.target.closest(...)` e atributos `data-action` / `data-view`, evitando *listeners* inline ou que se perdem após re-renderizações.
   - **Renderização resiliente:** cada seção/aba renderizada de forma isolada dentro de `try/catch` para que um erro pontual nunca deixe a tela preta ou trave os botões.
   - **Privacidade & Segurança Local:**
     - Bloqueio opcional por PIN de 4 dígitos (hash SHA-256 via `crypto.subtle.digest` com fallback determinístico).
     - Exportação e importação de backup local criptografado ponta a ponta (**PBKDF2 + AES-GCM 256-bit** via Web Crypto API) ou JSON.
   - **Registro do Service Worker:** registrar `./sw.js` no evento `window.load` e chamar `reg.update()`.

4. **`manifest.json`**:
   - Configurar `"start_url": "/[NOME-DO-REPO]/"` e `"scope": "/[NOME-DO-REPO]/"`.
   - `"display": "standalone"`, `"orientation": "portrait"`, `"lang": "pt-BR"`.
   - Ícones `192x192` e `512x512` em SVG inline (`data:image/svg+xml,...`) com `"purpose": "any maskable"`, dispensando arquivos PNG externos.

5. **`sw.js` (Service Worker *Offline-First* Blindado)**:
   - `CACHE_NAME` versionado (ex.: `'[NOME-DO-REPO]-cache-v1'`) e `BASE_PATH = '/[NOME-DO-REPO]'`.
   - Pré-cachear na instalação (`install` + `self.skipWaiting()`): `${BASE_PATH}/`, `${BASE_PATH}/index.html`, `${BASE_PATH}/styles.css`, `${BASE_PATH}/app.js`, `${BASE_PATH}/manifest.json`.
   - Limpar caches antigos automaticamente no evento `activate` (`self.clients.claim()`).
   - Estratégia **Network-First** para arquivos locais (`.html`, `.css`, `.js` e navegação) com fallback para cache offline (`ignoreSearch: true`), evitando que deploys no GitHub Pages fiquem presos em versões antigas.
   - Ignorar requisições externas de API (ex.: `firebaseio.com`, `firebasedatabase.app`) no cache.

6. **`README.md`**:
   - Documentação completa do repositório contendo: visão geral do projeto, principais funcionalidades, arquitetura *privacy-first*, estrutura de arquivos, passo a passo de deploy no GitHub Pages (branch `main` / pasta `/root`), instruções de instalação como PWA no Android/iOS e licença.

### 3. Funcionalidades Específicas deste Aplicativo
[LISTE AQUI AS TELAS, CALCULADORAS, FORMULÁRIOS E REGRAS DE NEGÓCIO DO NOVO APP]
- **Aba 1 ([Nome da Aba Principal]):** [Descreva o que o usuário vê e faz aqui]
- **Aba 2 ([Nome da Aba Secundária]):** [Descreva]
- **Aba 3 ([Nome da Aba de Histórico/Insights]):** [Descreva]
- **Aba 4 ([Nome da Aba de Ajustes/Privacidade]):** [Descreva]

### 4. Módulo Opcional: Compartilhamento Entre Dois Dispositivos (Zero-Knowledge E2EE)
*(Mantenha esta seção se o app precisar compartilhar dados entre duas pessoas sem login; caso contrário, remova-a antes de enviar o prompt)*
- Implementar sincronização assíncrona via **Firebase Realtime Database REST API (`fetch` direto em `.json`, sem SDK externo)**.
- Gerar localmente um código de pareamento `[PREFIXO]-[ROOM_ID_10_CHARS]-[SECRET_16_CHARS]` e um link de convite onde o segredo trafega apenas no fragmento `#pair=...` da URL (nunca enviado a servidores HTTP) e é limpo via `history.replaceState()`.
- Criptografar o *snapshot* autorizado com **PBKDF2 + AES-GCM** antes do `PUT` no Firebase, mantendo o dispositivo receptor em modo somente leitura com *polling* periódico e opção de revogar/apagar a sala (`DELETE`) a qualquer momento.

### 5. Formato da Entrega
Entregue o código **completo e sem omissões** (sem `// ... resto do código`) de todos os 6 arquivos (`index.html`, `styles.css`, `app.js`, `manifest.json`, `sw.js` e `README.md`) prontos para copiar e colar.
