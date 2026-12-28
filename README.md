<div align="center">

<img src="assets/images/banner-gather-hub.png" alt="Mascote do Gather Hub, um balão de conversa sorridente cercado por ícones de chat, chamada, calendário e aceno" width="100%">

# Gather Hub

**Saiba quando alguém te chama no Gather, mesmo com a aba em segundo plano.**

![Licença MIT](https://img.shields.io/badge/licen%C3%A7a-MIT-green.svg)
![Manifest V3](https://img.shields.io/badge/manifest-V3-blue.svg)
![Chrome 109+](https://img.shields.io/badge/Chrome-109%2B-yellow.svg)

[Recursos](#recursos) • [Instalação](#instalação) • [Como usar](#como-usar) • [Privacidade](#privacidade) • [Desenvolvimento](#desenvolvimento)

</div>

O Gather Hub é uma extensão para Chrome que transforma os avisos do [Gather](https://www.gather.town/) em notificações do sistema, com som. Você escolhe o que quer ouvir, silencia tudo quando precisa de foco e consulta depois o que chegou.

![Popup do Gather Hub em três telas: notificações, áudio e histórico](docs/popup.png)

## Recursos

| Aviso | Quando aparece |
| --- | --- |
| **Aceno** | Alguém acena para você |
| **Chat** | Chega uma mensagem, com o nome e o texto de quem enviou |
| **Chamada** | Alguém inicia uma chamada |
| **Calendário** | O Gather mostra o lembrete de um evento, de 0 a 5 minutos antes |

- **Sons por tipo de aviso:** cinco opções de áudio, com teste e controle de volume.
- **Modo concentração:** silencia tudo por 15 min, 30 min, 1 h, 2 h ou até você desligar.
- **Histórico:** guarda os últimos 30 avisos, com filtro por tipo.
- **Contador no ícone:** mostra quantos avisos chegaram desde a última vez que você abriu o popup.
- **Aparência e idioma:** tema claro ou escuro, em português, inglês ou espanhol.

> [!NOTE]
> Os avisos que chegam durante o modo concentração são descartados e não entram no histórico.

## Instalação

A extensão ainda não está na Chrome Web Store. Para instalar manualmente:

1. Baixe o [código em .zip](https://github.com/PedroDRT/gather-hub/archive/refs/heads/master.zip) e extraia, ou clone o repositório:

   ```bash
   git clone https://github.com/PedroDRT/gather-hub.git
   ```

2. Abra `chrome://extensions` e ative o **Modo do desenvolvedor**.
3. Clique em **Carregar sem compactação** e selecione a pasta do projeto, a que contém o `manifest.json`.

Requer Chrome 109 ou mais recente.

## Como usar

1. Abra o Gather em [app.v2.gather.town](https://app.v2.gather.town/) e deixe a aba aberta.
2. Clique no ícone do Gather Hub para escolher os avisos e os sons.
3. Para ativar o modo concentração, abra o menu de engrenagem. O ícone mostra um **C** laranja enquanto ele estiver ligado.

Clicar em uma notificação leva você de volta à aba do Gather.

### Não recebeu um aviso?

- Confira se o modo concentração está desligado e se o tipo de aviso está ativado.
- Veja se o sistema operacional permite notificações do Chrome.
- Recarregue a aba do Gather depois de instalar ou atualizar a extensão.
- Nas telas de atividades do Gather, os avisos ficam pausados para que mensagens antigas não notifiquem de novo.

A extensão reconhece os avisos pelo texto que o Gather mostra na tela. Se o Gather mudar esses textos, a detecção pode falhar: [abra uma issue](https://github.com/PedroDRT/gather-hub/issues) com o texto exato do aviso.

## Privacidade

Configurações e histórico, incluindo o texto das mensagens, ficam salvos no seu navegador. O Gather Hub não tem servidor próprio nem coleta dados de uso.

| Permissão | Para que serve |
| --- | --- |
| `notifications` | Mostrar as notificações do sistema |
| `storage` | Salvar configurações e histórico |
| `offscreen` | Tocar os sons |
| `alarms` | Encerrar o modo concentração no horário |
| `tabs` e `activeTab` | Encontrar e abrir a aba do Gather |
| Acesso a `app.v2.gather.town` | Detectar os avisos na página |

## Desenvolvimento

Feito com JavaScript puro e Manifest V3, sem etapa de build. O Node.js 18+ é necessário só para o lint e a formatação:

```bash
npm install
npm run lint          # verifica o código
npm run lint:fix      # corrige o que for possível
npm run format        # formata com Prettier
npm run format:check  # verifica a formatação
```

Depois de alterar o código, recarregue a extensão em `chrome://extensions` e a aba do Gather.

### Como funciona

```text
Página do Gather → content.js → background.js → notificação, histórico e contador
                                      └→ offscreen.js → som
```

| Caminho | Função |
| --- | --- |
| `content.js` | Observa a página e detecta os avisos |
| `background.js` | Cria notificações e controla contador e modo concentração |
| `offscreen.js` | Toca os sons |
| `popup/` | Configurações e histórico |
| `welcome/` | Página de boas-vindas |
| `assets/shared/` | Constantes, padrões de texto e utilitários |
| `_locales/` | Traduções |

## Contribuindo

Sugestões e correções são bem-vindas. Para mudanças maiores, abra antes uma [issue](https://github.com/PedroDRT/gather-hub/issues) para combinarmos a ideia.

1. Faça um fork e crie uma branch a partir da `master`.
2. Rode `npm run lint` e teste a extensão no Gather.
3. Use [Conventional Commits](https://www.conventionalcommits.org/pt-br/), como `feat:` ou `fix:`.
4. Abra um pull request explicando o que mudou e como testar.

## Licença

Distribuído sob a [licença MIT](LICENSE). Criado por [Pedro Dutra](https://github.com/PedroDRT).

O Gather Hub é um projeto independente, sem vínculo com o Gather.
