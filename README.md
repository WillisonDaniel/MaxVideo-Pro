# 🎬 MaxVideo Pro — Maximizador de Vídeos, Baixador de Vídeos (Instagram, Twitter, Youtube) & Ferramentas de Mídia

> Uma extensão avançada e ultraleve para navegadores baseados em Chromium (Microsoft Edge, Google Chrome, Brave, Opera) que transforma qualquer reprodutor de vídeo da web em uma experiência imersiva, produtiva e sem distrações.

---

## 🌟 Visão Geral

O **MaxVideo Pro** foi desenvolvido para oferecer controle total sobre qualquer reprodutor de vídeo HTML5 na web. Seja para estudar assistindo a uma videoaula lado a lado com seu editor de texto, assistir a streams em monitores ultrawide ou salvar mídias com máxima qualidade e fidelidade, o MaxVideo Pro entrega recursos avançados com zero dependências externas e 100% de processamento local no seu navegador.

---

## 🚀 Principais Recursos

### 🗖 1. Modo Janela Limpa (*Clean Window* — `Alt + W`)
Transforma a aba atual em uma janela desktop flutuante e independente onde o navegador **remove totalmente**:
* A barra de abas e guias
* O campo de endereço / URL
* A barra de favoritos
* Ícones de extensões e botões do navegador

**Vantagens:**
* **Produtividade Máxima:** O vídeo ocupa 100% da área da janela.
* **Multitarefa Inteligente:** A janela é livremente redimensionável e se integra ao *Windows Snap* (`Win + Seta Esquerda/Direita`), permitindo dividir a tela lado a lado com anotações, código ou documentos.
* **Perfeito para Múltiplos Monitores:** Mantenha o vídeo em um segundo monitor sem nenhuma barra de navegação consumindo espaço útil da tela.
* **Retorno Imediato:** Pressione `Alt + W` novamente para restaurar a aba para a janela principal com abas normais.

---

### 🔲 2. Modo Maximizar na Janela (`Alt + M`)
Expande o vídeo para preencher toda a área de visualização da página (viewport fill), ocultando menus laterais, comentários, rodapés e anúncios, mantendo a aba do navegador aberta.

---

### 🖼️ 3. Picture-in-Picture Avançado (`Alt + P`)
Destaque o vídeo em uma janela suspensa flutuante (*Always on Top*) que permanece visível sobre qualquer outro aplicativo do seu computador.

---

### 📺 4. Tela Cheia Imersiva (`Alt + F`)
Ativa o modo de tela cheia do navegador com um toque, proporcionando uma experiência de cinema com total imersão e foco no conteúdo.

---

### ⚡ 5. Barra Flutuante Inteligente (HUD)
Um menu elegante em *Shadow DOM* encapsulado surge suavemente ao passar o cursor sobre o vídeo:
* **Posicionamento Adaptativo:** No player principal, posiciona-se no canto superior direito. Em pré-visualizações de miniaturas (feeds de início e busca), posiciona-se automaticamente no canto superior esquerdo para nunca cobrir botões nativos de áudio ou legendas.
* **Zona de Proteção:** Concede prioridade imediata aos controles nativos caso o cursor se aproxime dos botões da página.

---

### 📥 6. Motor Universal de Mídia & Downloader Integrado (`Alt + D`)
* **Download Universal com Detecção Híbrida:** Detecta automaticamente vídeos em qualquer site da web combinando varredura do DOM com interceptação de fluxos de rede em tempo real.
* **Multiplexador de MP4 Padrão ISO (Zero-External Dependencies):** Une canais separados de vídeo em alta definição (1080p Full HD / 720p HD) e áudio estéreo em um arquivo MP4 padrão de mercado, com sincronia audiovisual contínua do primeiro ao último segundo.
* **Suporte Completo a Streams HLS (.m3u8):** Baixa e concatena automaticamente segmentos de transmissões HLS em arquivos prontos para reprodução.
* **Extratores Otimizados:** Suporte especializado para plataformas populares (como YouTube, Twitter/X, Instagram, Facebook, TikTok, Reddit e Twitch) e mecanismo universal de contingência para qualquer reprodutor HTML5.
* **Compatibilidade Universal de Reprodução:** Gera arquivos compatíveis nativamente com players de mídia convencionais, TVs e suítes de edição.

---

### 🎛️ 7. Controles de Reprodução e Áudio
* **Controle Universal de Velocidade:** Ajuste fino de 0.25x a 5.0x com atalhos de teclado rápidos (`[` para diminuir e `]` para aumentar).
* **Amplificador de Volume (Audio Boost):** Aumente o som de vídeos com áudio baixo em até **600%** usando a Web Audio API com ganho limpo e limitador anti-distorção.
* **Ajuste de Proporção (Aspect Ratio):**
  * *Ajustar:* Proporção original com barras pretas.
  * *Cortar Barras (Cover):* Zoom inteligente para preencher a tela.
  * *Modo Ultrawide 21:9:* Expansão panorâmica para monitores ultrawide.
  * *Esticar:* Preenchimento total da área.
* **Espelhar e Girar:** Espelhamento horizontal (ideal para videoaulas de dança, treinos ou escrita) e rotação de 90° para vídeos em orientação vertical.

---

## ⌨️ Atalhos de Teclado

| Atalho | Ação |
| :--- | :--- |
| **`Alt + W`** | **Alternar Janela Limpa** (Oculta abas, URL e favoritos) |
| **`Alt + M`** | **Maximizar / Restaurar Vídeo** na página |
| **`Alt + F`** | **Tela Cheia Imersiva** |
| **`Alt + P`** | **Picture-in-Picture** |
| **`Alt + D`** | **Baixar Vídeo / Modal de Mídia** |
| **`Alt + Z`** | **Alternar Modo de Ajuste / Zoom** |
| **`[`** | **Diminuir velocidade** em 0.25x |
| **`]`** | **Aumentar velocidade** em 0.25x |
| **`Esc`** | **Sair** do modo maximizado / Janela Limpa |

---

## 📦 Como Instalar no Navegador

### Microsoft Edge:
1. Abra o Edge e acesse: `edge://extensions/`
2. No menu lateral esquerdo, ative a chave **"Modo de desenvolvedor"**.
3. Clique no botão **"Carregar extensão descompactada"** e selecione a pasta raiz deste repositório.
4. Fixe o ícone do **MaxVideo Pro** na sua barra de ferramentas!

### Google Chrome / Brave / Opera:
1. Abra o navegador e acesse `chrome://extensions/` (ou `brave://extensions/`).
2. No canto superior direito, ative o **"Modo do desenvolvedor"**.
3. Clique em **"Carregar sem compactação"** e selecione a pasta deste repositório.

---

## 🔒 Privacidade e Segurança

* **100% Local:** Todo o código é executado estritamente no seu computador.
* **Zero Rastreamento:** Não há coleta de dados, análise de navegação, telemetria nem comunicação com servidores externos.
* **Código Transparente:** Desenvolvido no padrão moderno **Manifest V3**.

Consulte a [Política de Privacidade Completa](PRIVACY.md) para mais detalhes.

---

## 📄 Licença

Distribuído sob a licença MIT. Consulte o arquivo de licença para mais informações.
