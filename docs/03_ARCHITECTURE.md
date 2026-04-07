# Arquitetura — Agente RH NR-1

---

## Visão Geral

O Agente RH NR-1 é um agente conversacional de propósito específico, construído sobre um modelo de linguagem de grande escala (LLM) via **Google AI Studio**, utilizando os modelos da família **Gemini**.

Sua arquitetura é **standalone** — funciona de forma independente, sem integração com sistemas externos — e foi projetada para ser simples o suficiente para uso por profissionais não técnicos, e robusta o suficiente para entregar resultados aplicáveis ao contexto real de conformidade NR-1.

---

## Camadas da Arquitetura

```
┌─────────────────────────────────────────────────────┐
│                   USUÁRIO (RH / Gestor)             │
└──────────────────────┬──────────────────────────────┘
                       │ Conversa em linguagem natural
┌──────────────────────▼──────────────────────────────┐
│              INTERFACE DE CHAT                      │
│           Google AI Studio (gratuito)               │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│             CAMADA DE INSTRUÇÕES                    │
│                                                     │
│  ┌─────────────────────────────────────────────┐    │
│  │         SYSTEM INSTRUCTIONS                 │    │
│  │  Identidade · Missão · Comportamento        │    │
│  │  Contexto Normativo · Limites · Formato     │    │
│  └─────────────────────────────────────────────┘    │
│                                                     │
│  ┌─────────────────────────────────────────────┐    │
│  │         CREATION PROMPT                     │    │
│  │  Ativação · Prompts de Continuidade         │    │
│  └─────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼──────────────────────────────┐
│              MODELO DE LINGUAGEM                    │
│       Gemini 3 Flash Preview / Gemini 3 Pro Preview │
│              Google AI Studio API                   │
└──────────────────────┬──────────────────────────────┘
                       │
┌──────────────────────▼───────────────────────────────┐
│              SAÍDA ESTRUTURADA                       │
│  Diagnóstico · Mapeamento · Plano de Ação · Relatório│
└──────────────────────────────────────────────────────┘
```

---

## Fluxo de Operação

O agente opera em quatro etapas sequenciais, cada uma com entrada, processamento e saída definidos:

### Etapa 1 — Diagnóstico
- **Entrada:** Informações sobre o ambiente de trabalho fornecidas pelo usuário
- **Processamento:** Identificação de fatores de risco psicossocial via perguntas estruturadas
- **Saída:** Lista preliminar de riscos identificados com breve contextualização

### Etapa 2 — Mapeamento
- **Entrada:** Riscos identificados no diagnóstico ou informados diretamente pelo usuário
- **Processamento:** Categorização e priorização conforme critérios da NR-1
- **Saída:** Matriz de riscos organizada por categoria e nível de atenção

### Etapa 3 — Plano de Ação
- **Entrada:** Riscos mapeados + contexto da empresa (porte, setor, recursos disponíveis)
- **Processamento:** Geração de medidas preventivas e de controle adequadas ao contexto
- **Saída:** Plano de ação estruturado com medidas, responsáveis sugeridos e prazo

### Etapa 4 — Documentação
- **Entrada:** Resultado das etapas anteriores
- **Processamento:** Organização das informações em formato de relatório de conformidade
- **Saída:** Documento estruturado pronto para uso como evidência documental interna

---

## Decisões de Design

### Por que Google AI Studio?
- Plataforma gratuita, acessível a qualquer empresa com conta Google
- Não requer instalação ou infraestrutura técnica
- Interface de chat familiar para usuários não técnicos
- Suporta System Instructions — mecanismo central do template

### Por que agente standalone?
- Reduz a barreira de adoção para PMEs sem equipe técnica
- Facilita a replicação e adaptação do template
- Permite uso imediato sem integrações ou configurações complexas

### Por que uma pergunta por vez?
- Evita sobrecarga cognitiva do usuário
- Garante respostas mais precisas e contextualizadas
- Melhora a qualidade do diagnóstico ao aprofundar cada ponto

---

## Potencial de Expansão

Este agente foi projetado como **módulo standalone**, mas sua arquitetura permite evolução para cenários mais complexos:

- **Integração multiagente:** O Agente RH NR-1 pode atuar como agente especializado dentro de uma arquitetura maior, recebendo contexto de outros agentes (ex: agente de onboarding, agente de clima organizacional) e devolvendo outputs estruturados
- **Personalização por setor:** As System Instructions podem ser adaptadas para setores específicos (saúde, educação, varejo, indústria)
- **Expansão de escopo:** Novos módulos podem ser adicionados para cobrir outras NRs ou aspectos de compliance trabalhista

> A arquitetura de sistemas multiagente aplicada ao contexto de RH e compliance é uma das especialidades de **Leandro Péricles Fabrício**. Para soluções de maior escala, entre em contato.
>
> [linkedin.com/in/leandropericles](https://www.linkedin.com/in/leandropericles) · [contato@leandropericles.com.br](mailto:contato@leandropericles.com.br)

---

## Framework Metodológico

> *Desenvolvido com base no FAII — framework proprietário de solução criado por Leandro Péricles Fabrício - Strategic Architecture & AI Consultant.*

---

*Este projeto é open-source e pode ser utilizado livremente conforme os termos da licença MIT. A metodologia FAII aplicada neste projeto é de propriedade intelectual de Leandro Péricles Fabrício.*
