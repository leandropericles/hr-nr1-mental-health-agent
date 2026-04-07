# Guia de Uso — Agente RH NR-1

> Passo a passo para configurar e utilizar o Agente RH NR-1 no Google AI Studio.
> Tempo estimado para colocar no ar: **menos de 15 minutos**.
> Nenhum conhecimento técnico em IA é necessário.

---

## Pré-requisitos

- Conta Google (Gmail) — gratuita
- Acesso ao navegador (Chrome recomendado)
- Os arquivos deste repositório baixados ou abertos no GitHub

---

## Passo 1 — Acesse o Google AI Studio

1. Abra o navegador e acesse: [aistudio.google.com](https://aistudio.google.com)
2. Faça login com sua conta Google
3. Na tela inicial, clique em **"Create new prompt"**
4. Selecione o tipo **"Chat prompt"**

---

## Passo 2 — Configure as System Instructions

As System Instructions definem quem é o agente e como ele se comporta. Esse é o passo mais importante.

1. No canto superior direito há um botão de engrenagem ele abre o painel lateral direito, localize o campo **"System Instructions"**
2. Clique no campo para ativá-lo
3. Abra o arquivo [`agent/SYSTEM_INSTRUCTIONS.md`](./agent/SYSTEM_INSTRUCTIONS.md) deste repositório
4. Copie **todo o conteúdo** do arquivo (exceto o cabeçalho de instrução no topo)
5. Cole no campo **"System Instructions"** do Google AI Studio

> ⚠️ **Atenção:** Cole apenas o conteúdo das instruções, a partir da seção **IDENTIDADE**. Não inclua o cabeçalho explicativo do arquivo `.md`ou `.txt`.

---

## Passo 3 — Escolha o modelo

1. No painel lateral, localize o campo **"Model"**
2. Selecione **Gemini 3 Flash Preview** ou **Gemini Flash Pro Preview** (ambos disponíveis na versão gratuita)
3. Mantenha os demais parâmetros no padrão

> 💡 **Dica:** O Gemini Flash é mais rápido para conversas longas. O Gemini Pro oferece respostas mais elaboradas para relatórios e planos de ação.

---

## Passo 4 — Ative o agente

1. Abra o arquivo [`agent/CREATION_PROMPT.md`](./agent/CREATION_PROMPT.md)
2. Copie o **Prompt de Ativação** (o bloco de texto em destaque)
3. Cole na caixa de mensagem do chat
4. Pressione **Enter** ou clique no botão de envio

O agente deve responder com uma apresentação confirmando sua identidade, missão e as etapas disponíveis.

---

## Passo 5 — Inicie a sessão

Com o agente ativo, escolha por onde deseja começar:

| Etapa | Quando usar |
|---|---|
| **Diagnóstico** | Primeira vez — você ainda não sabe quais são os riscos |
| **Mapeamento** | Você já tem riscos identificados e quer categorizá-los |
| **Plano de Ação** | Você tem riscos mapeados e precisa de medidas de controle |
| **Relatório** | Você quer estruturar um documento de conformidade |

Use os **Prompts de Continuidade** do arquivo `CREATION_PROMPT.md` para guiar cada etapa.

---

## Passo 6 — Salve os resultados

O Google AI Studio não salva automaticamente o conteúdo das conversas de forma exportável. Ao final de cada sessão:

1. Peça ao agente um **resumo final estruturado** (use o prompt de resumo do `CREATION_PROMPT.md`)
2. Selecione e copie a resposta completa
3. Cole em um documento Word, Google Docs ou similar
4. Salve com identificação da empresa, setor e data da sessão

> Esse documento pode ser usado como **evidência inicial de conformidade** nos processos internos de gestão de risco.

---

## Boas práticas

- **Uma sessão por empresa ou departamento** — inicie uma nova conversa para cada contexto analisado
- **Seja descritivo** — quanto mais contexto você fornecer sobre o ambiente de trabalho, mais preciso será o diagnóstico
- **Não insira dados pessoais identificáveis** — evite nomes completos de colaboradores ou informações sensíveis na conversa
- **Revise os resultados com um especialista** — o agente orienta o processo, mas a validação final deve ser feita por profissional habilitado

---

## Solução de problemas

| Problema | Solução |
|---|---|
| O agente não se apresentou corretamente | Verifique se as System Instructions foram coladas no campo correto |
| O agente respondeu fora do escopo | Reinicie a conversa e refaça a ativação com o Prompt de Ativação |
| O agente não está respondendo em português | Adicione ao final das System Instructions: *"Responda sempre em português do Brasil."* |
| A resposta ficou incompleta | Envie a mensagem: *"Continue de onde parou."* |
| Mande o Google IA Studio atualizar a data | Envie a mensagem no prompt de desenvolviemnto: *"Atualize a data do app, ele está apontando para 2024 e já estamos em (colocque a data atual). A data errada gera respostas erradas."* |

---

## Próximos passos

Este template cobre o uso básico e standalone do agente. Para organizações que precisam de:

- **Suporte** na configuração e implantação
- **Treinamento** da equipe de RH para uso contínuo
- **Personalização** do agente para o contexto específico da empresa
- **Integração** com arquiteturas multiagente de maior escala

> Entre em contato:
>
> **Leandro Péricles Fabrício** · Strategic Architecture & AI Consultant
> [linkedin.com/in/leandropericles](https://www.linkedin.com/in/leandropericles) · [contato@leandropericles.com.br](mailto:contato@leandropericles.com.br)

---

*Desenvolvido com base no FAII — framework proprietário de solução criado por Leandro Péricles Fabrício - Strategic Architecture & AI Consultant.*

*Este projeto é open-source e pode ser utilizado livremente conforme os termos da licença MIT. A metodologia FAII aplicada neste projeto é de propriedade intelectual de Leandro Péricles Fabrício.*
