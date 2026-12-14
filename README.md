# ▣ Dobradinha 2048 (`dobradinha.exe`)

Uma reimaginação retrô do clássico quebra-cabeça numérico **2048**, estilizada como um aplicativo rodando dentro de um computador clássico (**DOBRA-PC**), desenvolvido inteiramente em um único arquivo HTML, CSS e JavaScript puro (Vanilla JS), sem dependências ou arquivos externos.

---

## 🎮 Como Jogar

O objetivo do jogo é deslizar as peças numeradas em um tabuleiro **4×4** para combinar números iguais e alcançar a peça **2048** (ou continuar jogando para bater o seu próprio recorde!).

### Controles
* **Teclado:** Use as **Setas direcionais** (`↑`, `↓`, `←`, `→`) ou as teclas **`W`, `A`, `S`, `D`**.
* **Touch / Mouse:** Clique e arraste (ou deslize o dedo) na direção desejada sobre o tabuleiro.

---

## ✨ Funcionalidades

* **Visual Retrô "DOBRA-PC":** Interface emoldurada em um monitor clássico com efeito *scanline* CRT, janela estilo anos 90 (`dobradinha.exe`), LED indicador de energia e relógio funcional na barra de tarefas.
* **Áudio 100% Sintetizado (Web Audio API):**
  * Efeitos sonoros dinâmicos para movimentos, fusões (cujo tom sobe conforme o valor da peça aumenta), vitória e derrota.
  * Trilha sonora original em *loop* gerada proceduralmente em tempo real, com botões independentes para ligar/desligar **Sons** e **Música**.
* **Função Desfazer:** Permite voltar exatamente uma jogada caso você cometa um erro estratégico.
* **Progresso Salvo Automaticamente:** O estado atual do tabuleiro, a pontuação, o recorde e as preferências de áudio são salvos no `localStorage` do navegador (com tratamento de erro caso o navegador bloqueie o armazenamento).
* **Design Responsivo e Acessível:**
  * Adapta-se automaticamente a telas de celulares (modo retrato) e monitores largos (modo paisagem, reorganizando os controles ao lado do tabuleiro).
  * Suporte a navegação por teclado e respeito à preferência do sistema para redução de movimento (`prefers-reduced-motion`).

---

## 🚀 Como Executar

Como o projeto é autocontido e não exige compilação, servidores ou instalação de pacotes:

1. Baixe ou clone este repositório.
2. Abra o arquivo `index.html` diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).

> **Nota sobre o áudio:** Devido às políticas de reprodução automática dos navegadores modernos, a música de fundo e os efeitos sonoros são iniciados automaticamente após o seu primeiro clique ou pressionamento de tecla na tela.

---

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estrutura semântica e atributos ARIA para acessibilidade.
* **CSS3:** Variáveis CSS (`--custom-properties`), CSS Grid, Flexbox, Container Queries (`cqw`) para ajuste dinâmico da fonte das peças e animações `@keyframes`.
* **JavaScript (ES6+):** Lógica de movimentação/fusão em matriz, manipulação do DOM, `Pointer Events` para gestos unificados de mouse/toque e síntese sonora com `AudioContext`.

---

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

---

## 📜 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.
