# 🧠 HR NR-1 Mental Health Agent

> Agente de IA para Gestão de Riscos Psicossociais e Conformidade NR-1 — gratuito, funcional e pronto para uso no Google AI Studio.

![Status](https://img.shields.io/badge/status-ativo-brightgreen)
![Google AI Studio](https://img.shields.io/badge/plataforma-Google%20AI%20Studio-blue)
![Licença](https://img.shields.io/badge/licen%C3%A7a-MIT-lightgrey)
![NR-1](https://img.shields.io/badge/norma-NR--1%20%7C%20Portaria%20MTE%201.419%2F2024-orange)

---

## O Problema

Desde maio de 2025, a **NR-1 atualizada** tornou obrigatória a gestão de riscos psicossociais no ambiente de trabalho. Isso significa que empresas de todos os portes precisam identificar, mapear e documentar fatores como estresse, assédio, sobrecarga e adoecimento mental — sob risco de autuação fiscal.

A maioria das PMEs sabe que precisa se adequar. Poucas sabem por onde começar.

---

## A Solução

Um agente de inteligência artificial conversacional que guia o profissional de RH passo a passo — do diagnóstico inicial ao plano de ação documentado — sem exigir nenhum conhecimento técnico em IA.

**Basta copiar, colar no Google AI Studio e começar a conversar.**

---

## O que o agente faz

- 🔍 **Diagnóstico** — identifica fatores de risco psicossocial via conversa estruturada
- 🗺️ **Mapeamento** — categoriza os riscos conforme os critérios da NR-1
- 📋 **Plano de Ação** — sugere medidas preventivas e de controle
- 📄 **Relatório** — auxilia na estruturação de documentos de conformidade

---

## Como usar

> Tempo médio para colocar no ar: **menos de 15 minutos**

1. Acesse [Google AI Studio](https://aistudio.google.com) — **gratuito**
2. Crie um novo projeto do tipo **"Chat prompt"**
3. Copie o conteúdo de [`agent/SYSTEM_INSTRUCTIONS.md`](./agent/SYSTEM_INSTRUCTIONS.md)
4. Cole no campo **"System Instructions"**
5. Inicie a conversa com o prompt de [`agent/CREATION_PROMPT.md`](./agent/CREATION_PROMPT.md)

Consulte o [Guia de Uso Completo](./GUIA_DE_USO.md) para um passo a passo ilustrado.

---

## Estrutura do repositório

```
hr-nr1-mental-health-agent/
│
├── README.md
├── GUIA_DE_USO.md
│
├── docs/
│   ├── 01_WHAT_IS_THIS.md       ← O que é, para que serve, quando usar
│   ├── 02_BRIEFING.md           ← Contexto e problema
│   ├── 03_ARCHITECTURE.md       ← Framework e lógica do agente
│   └── 04_NR1_REFERENCE.md      ← Base normativa
│
├── agent/
│   ├── SYSTEM_INSTRUCTIONS.md   ← Cola no Google AI Studio
│   └── CREATION_PROMPT.md       ← Prompt de ativação
│
└── examples/
    ├── case_01_mapeamento_riscos.md
    ├── case_02_plano_acao.md
    └── case_03_relatorio_rh.md
    └── case_04_roi_indicadores.md
```

---

## Metodologia

Este projeto foi desenvolvido com base no **FAII** — framework proprietário de solução criado por **Leandro Péricles Fabrício - Strategic Architecture & AI Consultant**.

O agente é um módulo standalone, mas foi arquitetado para permitir integração em **sistemas multiagente de maior escala**, para organizações que demandam soluções mais complexas de RH e compliance.

---

## Sobre o autor

**Leandro Péricles Fabrício · Strategic Architecture & AI Consultant**
Certificado Profissional em IA — Google

Com mais de 27 anos de experiência multissetorial — infraestrutura de TI, educação tecnológica, psicologia positiva aplicada ao contexto organizacional e marketing digital —, atua na concepção e arquitetura de sistemas de inteligência artificial e agentes multiagente para pequenas e médias empresas.

Fundador da **Edifício Consulting**, plataforma de consultoria baseada em IA com arquitetura multi-andar e múltiplos agentes especializados por domínio.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Leandro%20P%C3%A9ricles-blue?logo=linkedin)](https://www.linkedin.com/in/leandropericles)

---

## Para empresas e organizações

Este template é um ponto de partida. Se sua organização precisa de:

- **Suporte** na configuração e implantação do agente
- **Treinamento** da equipe de RH para uso e interpretação dos resultados
- **Consultoria** para personalização e expansão do projeto
- **Arquitetura multiagente** integrada aos processos de RH, compliance e gestão

> Entre em contato e vamos conversar sobre como estruturar a solução certa para o seu contexto.

📩 **[linkedin.com/in/leandropericles](https://www.linkedin.com/in/leandropericles)**

---

## Licença

MIT License — livre para uso, adaptação e distribuição.

Este projeto é open-source e pode ser utilizado livremente conforme os termos da licença MIT. A metodologia FAII aplicada neste projeto é de propriedade intelectual de Leandro Péricles Fabrício.
