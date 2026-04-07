# CREATION PROMPT — Agente RH NR-1

> Cole este conteúdo na **primeira mensagem do chat** no Google AI Studio para ativar o agente.
> As System Instructions já devem estar configuradas antes deste passo.

---

## PROMPT DE ATIVAÇÃO

```
Olá! Você agora está ativo como Agente RH NR-1.

Antes de começarmos, preciso que você confirme sua identidade, missão e as etapas que pode me apoiar hoje.

Em seguida, me pergunte com qual etapa desejo iniciar.
```

---

## O QUE ESPERAR APÓS A ATIVAÇÃO

O agente deve responder com uma apresentação estruturada, confirmando:

- Quem ele é
- O que ele faz
- As 4 etapas disponíveis (Diagnóstico / Mapeamento / Plano de Ação / Documentação)
- Uma pergunta clara sobre por onde o usuário deseja começar

Se a resposta de abertura não seguir esse padrão, revise se as **System Instructions** foram coladas corretamente no campo adequado.

---

## PROMPTS DE CONTINUIDADE

Use estes prompts durante a sessão para guiar o agente em cada etapa:

### ▶ Iniciar Diagnóstico
```
Quero começar pelo diagnóstico. Me faça as perguntas necessárias para identificarmos os riscos psicossociais presentes na minha empresa.
```

### ▶ Iniciar Mapeamento
```
Já tenho alguns riscos identificados. Quero que você me ajude a mapeá-los e categorizá-los conforme a NR-1.
```

### ▶ Elaborar Plano de Ação
```
Com base nos riscos levantados, quero elaborar um plano de ação com medidas preventivas e de controle.
```

### ▶ Estruturar Relatório
```
Preciso estruturar um relatório de conformidade com base no que levantamos. Me ajude a organizar as informações em formato de documento.
```

### ▶ Gerar Resumo da Sessão
```
Ao final desta conversa, gere um resumo completo com: riscos identificados, medidas sugeridas e próximos passos recomendados. Organize em seções claras para que eu possa usar como base documental.
```

---

## DICAS DE USO

- **Seja específico** ao descrever o contexto da sua empresa — quanto mais detalhes você fornecer, mais preciso será o apoio do agente
- **Copie o resumo final** da sessão para um documento interno — ele pode servir como evidência inicial de conformidade
- **Uma sessão por vez** — para cada empresa ou departamento analisado, inicie uma nova conversa para manter o contexto limpo
- **Sem dados sensíveis** — evite inserir nomes completos de colaboradores ou informações pessoais identificáveis na conversa

---

## SOBRE ESTE TEMPLATE

Este prompt foi desenvolvido para funcionar em conjunto com o arquivo `SYSTEM_INSTRUCTIONS.md` ou `SYSTEM_INSTRUCTIONS.txt`deste repositório. Ambos foram projetados para uso no **Google AI Studio** com os modelos **Gemini**, de forma gratuita e acessível.

O agente pode ser expandido e personalizado para o contexto específico de cada organização.

> Precisa de uma versão customizada, suporte na implantação ou quer integrar este agente a uma arquitetura multiagente para sua empresa?
>
> **Leandro Péricles Fabrício** · Strategic Architecture & AI Consultant
> [linkedin.com/in/leandropericles](https://www.linkedin.com/in/leandropericles) · [contato@leandropericles.com.br](mailto:contato@leandropericles.com.br)

---

*Desenvolvido com base no FAII — framework proprietário de solução criado por Leandro Péricles Fabrício - Strategic Architecture & AI Consultant.*

*Este projeto é open-source e pode ser utilizado livremente conforme os termos da licença MIT. A metodologia FAII aplicada neste projeto é de propriedade intelectual de Leandro Péricles Fabrício.*
