# AI Agent Pro - VS Code Extension (Baseado no OpenClaude)

Uma extensão poderosa para Visual Studio Code focada em produtividade. O AI Agent Pro traz um agente de Inteligência Artificial completo diretamente para o seu editor, permitindo que você conecte as melhores APIs do mercado (OpenAI, Anthropic, Gemini, DeepSeek e Ollama).

## 🚀 Para que ele serve?
O AI Agent Pro serve para **automatizar e acelerar o desenvolvimento de software**.
Com ele você pode:
- Conversar com a IA usando o código do seu arquivo atual como contexto de forma automática.
- Refatorar códigos complexos sem precisar copiar e colar (a IA tem um botão **"Apply to Editor"** que escreve a resposta diretamente no seu arquivo aberto).
- Não ficar preso a uma única IA! Você pode usar o ChatGPT hoje, o Claude amanhã, ou rodar uma IA 100% gratuita na sua máquina usando o DeepSeek via Ollama.

---

## 💻 Como Instalar

Esta extensão não está disponível na loja oficial da Microsoft, então você precisa instalar manualmente usando o arquivo `.vsix`.

### Opção 1: Baixar o arquivo pronto (Recomendado)

1. **Baixe o arquivo de instalação:**
   - Acesse: https://github.com/BrunoTipster/openclaude-agent-3_0_0.vsix
   - Clique no arquivo `openclaude-agent-3_0_0.vsix`
   - Clique no botão **"Download"** para baixar

2. **Instale no VS Code:**
   - Abra o Visual Studio Code
   - Vá no menu lateral de **Extensões** (Ctrl+Shift+X)
   - Clique nos 3 pontinhos `...` no canto superior direito do menu de extensões
   - Selecione **"Install from VSIX..."** (Instalar a partir do VSIX)
   - Navegue até a pasta onde você baixou o arquivo `openclaude-agent-3_0_0.vsix` e selecione-o
   - Aguarde a instalação concluir e reinicie o VS Code se solicitado

### Opção 2: Compilar do código-fonte

Se você preferir compilar a extensão você mesmo:

1. Clone este repositório
2. Abra o terminal na pasta do projeto
3. Execute os comandos:
   ```bash
   npm install
   npm run build
   npx vsce package
   ```
4. Siga os passos 2-5 da Opção 1 acima

---

## 🛠️ Como Usar

1. **Abrindo o Agente:** Após a instalação, você verá um novo ícone de "brilho" / estrela na barra lateral esquerda do VS Code. Clique nele para abrir a interface do painel do AI Agent Pro.
   
2. **Configurando a API:**
   - Na janela do chat, clique no ícone da **Engrenagem** (Settings).
   - Você pode editar o provedor padrão (ex: selecionar `OpenAI`), colar a sua **API Key**, e definir o modelo (ex: `gpt-4o`).
   - Se quiser usar uma IA gratuita local, selecione a opção **Custom (Ollama/DeepSeek)** e coloque o Base URL como `http://localhost:11434/v1`.

3. **Conversando e Usando o Contexto:**
   - Digite o que você precisa na caixa de texto.
   - Antes de enviar, tem um botão pequeno de "chip/processador". Se você clicar nele antes de enviar a mensagem, a IA **vai ler o arquivo que está aberto no meio da sua tela** para entender do que você está falando.

4. **Aplicando Código:**
   - Quando a IA responder com um código, você verá um botão pequeno chamado **"Apply to Editor"**. Se você clicar nele, o código do seu VS Code será substituído automaticamente pela sugestão da IA!
