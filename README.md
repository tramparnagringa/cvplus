# CV+ Optimization Specialist

Assistente de otimização de currículos pelo método **CV+**, do [Trampar na Gringa](https://cvplus.tramparnagringa.com.br). Ele analisa, reorganiza e reescreve seu currículo destacando as habilidades e experiências mais relevantes para a vaga que você quer.

## Jeito mais rápido: peça para a sua IA

Abra uma conversa nova na IA que você usa e cole isto:

> Instala a skill CV+ disponível em https://github.com/tramparnagringa/cvplus e depois me ajuda a otimizar meu currículo pelo método CV+.

Em agentes que executam comandos ou importam plugins do GitHub, como Claude Code, Codex, OpenCode e Cursor, ela instala de verdade e a skill fica salva para as próximas conversas. Em chats comuns, como ChatGPT, Claude e Gemini no navegador, ela lê as instruções do repositório e já trabalha com o método naquela conversa, mas não fica instalada para depois. Para deixar instalado nesses chats, siga o passo a passo da sua ferramenta abaixo, leva menos de 2 minutos.

Quem usa agente de código também pode instalar direto no terminal, para todos os agentes detectados na máquina:

```bash
npx skills add tramparnagringa/cvplus -g
```

É uma única skill, em [`skills/cv-plus/SKILL.md`](skills/cv-plus/SKILL.md), empacotada para cada ferramenta. Escolha a sua:

| Ferramenta | Arquivo | Como instala |
| --- | --- | --- |
| ChatGPT | `cv-plus-chatgpt.zip` | Plugins → Add ZIP file |
| Claude | `cv-plus-skill.zip` | Customize → Skills → Upload skill |
| Gemini | `cv-plus-skill.zip` | Customize → Skills → Create → Upload |
| OpenCode e agentes de código | pasta `skills/cv-plus/` | copiar para a pasta de skills |

Baixe os arquivos na [release mais recente](https://github.com/tramparnagringa/cvplus/releases/latest). Os links diretos, que sempre apontam para a versão mais nova:

- ChatGPT: https://github.com/tramparnagringa/cvplus/releases/latest/download/cv-plus-chatgpt.zip
- Claude e Gemini: https://github.com/tramparnagringa/cvplus/releases/latest/download/cv-plus-skill.zip

> O link antigo do Assistente CV+ no ChatGPT parou de funcionar porque a OpenAI aposentou os GPTs personalizados em dezembro de 2026. Agora ele é instalado como plugin ou skill, seguindo os passos da sua ferramenta. Leva menos de 2 minutos.

## ChatGPT

1. Baixe o **cv-plus-chatgpt.zip**. Não descompacte o arquivo.
2. No ChatGPT pelo navegador, abra **Plugins**.
3. Escolha **Add ZIP file** e selecione o arquivo baixado.
4. Abra uma conversa nova, selecione o plugin **CV+ Optimization Specialist** e envie seu currículo em arquivo ou texto.

A disponibilidade da importação depende do seu plano e da sua conta. Se a opção não aparecer, use o plano B no fim desta página.

## Claude

1. Baixe o **cv-plus-skill.zip**. Não descompacte o arquivo.
2. No Claude, abra **Customize → Skills** (em algumas contas, **Plugins → Add → Upload plugin**).
3. Escolha **Upload skill** e selecione o arquivo baixado.
4. Peça normalmente, por exemplo: "analise meu currículo" e envie o arquivo. O Claude reconhece a skill pela descrição, ou você pode chamá-la com `/cv-plus`.

No Claude Code, copie a pasta `skills/cv-plus/` para `~/.claude/skills/` (todos os projetos) ou `.claude/skills/` dentro de um projeto.

## Gemini

1. Baixe o **cv-plus-skill.zip**. Não descompacte o arquivo.
2. Em gemini.google.com, abra **Customize → Skills** (se não aparecer, clique em **More** antes).
3. Escolha **Create → Upload** e selecione o arquivo baixado. O upload funciona no navegador e no app do Gemini para Mac.
4. Numa conversa, digite `/` e escolha a skill, ou peça direto: o Gemini aplica a skill quando o pedido combina com a descrição dela.

## OpenCode e outros agentes de código

A skill segue o formato aberto Agent Skills (`SKILL.md` com `name` e `description`), então a mesma pasta funciona em OpenCode, Claude Code, Codex, Cursor e agentes compatíveis.

```bash
git clone https://github.com/tramparnagringa/cvplus.git
mkdir -p ~/.config/opencode/skills
cp -R cvplus/skills/cv-plus ~/.config/opencode/skills/
```

Para instalar só num projeto, copie para `.opencode/skills/` dentro dele. O OpenCode também lê `~/.claude/skills/` e `~/.agents/skills/`, então se você já instalou para o Claude Code, não precisa copiar de novo. Abra uma sessão nova para a skill ser descoberta e chame com `@cv-plus` ou peça a análise do currículo.

## Plano B, para qualquer ferramenta

Se a sua conta não tiver importação de skill ou plugin, crie um projeto ou conversa fixa chamada "CV+", cole o conteúdo de [`skills/cv-plus/SKILL.md`](skills/cv-plus/SKILL.md) nas instruções e envie seu currículo ali dentro. Funciona em qualquer LLM que aceite instruções personalizadas.

## Como usar bem

Envie seu currículo em arquivo ou texto. Se você tiver a descrição da vaga que quer, envie junto: o assistente prioriza as habilidades que a vaga pede, sem inventar nada que você não tenha feito. Ele nunca cria experiências, cargos, datas ou números que você não informou. Se faltar informação importante, ele pergunta.

## Atualizações

A instalação é uma cópia na sua conta e não atualiza sozinha. Quando sair uma versão nova, baixe o arquivo mais recente pelos mesmos links e importe de novo. No OpenCode e agentes de código, basta dar `git pull` no clone e copiar a pasta outra vez.

## Estrutura do repositório

- `skills/cv-plus/SKILL.md` — a skill, fonte única das instruções para todas as ferramentas, incluindo a especificação do template CV+.
- `skills/cv-plus/assets/template-cv-plus.docx` — o template editável do currículo, preto e branco, uma coluna, hierarquia por tamanho e negrito.
- `.codex-plugin/plugin.json` — o manifesto do plugin do ChatGPT.
- `.agents/plugins/marketplace.json` e `.claude-plugin/` — manifestos para importar o repositório direto pela URL.
- `assets/icon.png` — o ícone do plugin.

Para gerar os arquivos de uma nova release, a partir da raiz do repositório:

```bash
zip -r cv-plus-chatgpt.zip .codex-plugin skills assets
cd skills && zip -r ../cv-plus-skill.zip cv-plus
```

Anexe os dois ZIPs à release, sempre com os mesmos nomes, para os links de download continuarem válidos.
