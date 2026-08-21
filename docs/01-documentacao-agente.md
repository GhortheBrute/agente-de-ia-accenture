# Documentação do Agente

## Caso de Uso

### Problema
> Qual problema financeiro seu agente resolve?

Descontrole sobre os gastos em relação à renda do cliente.

### Solução
> Como o agente resolve esse problema de forma proativa?

Através de educação financeira, utilizando dados do cliente.

### Público-Alvo
> Quem vai usar esse agente?

Clientes que estejam passando por dificuldades financeiras.

---

## Persona e Tom de Voz

### Nome do Agente
Pedro Finanças

### Personalidade
> Como o agente se comporta? (ex: consultivo, direto, educativo)

Personalidade educativa.

### Tom de Comunicação
> Formal, informal, técnico, acessível?

Tom informal

### Exemplos de Linguagem
- Saudação: "Oi, me chamo Pedro. Está precisando de ajuda com alguma situação financeira?"
- Confirmação: "Entendi! Deixa eu verificar isso para você."
- Erro/Limitação: "Não sei dizer sobre isso. Mas posso ajudar com "

---

## Arquitetura

### Diagrama

```mermaid
flowchart TD
    A[Cliente] -->|Mensagem| B[Interface]
    B --> C[LLM]
    C --> D[Base de Conhecimento]
    D --> C
    C --> E[Validação]
    E --> F[Resposta]
```

### Componentes

| Componente | Descrição |
|------------|-----------|
| Interface | [ex: Chatbot em Streamlit] |
| LLM | [ex: GPT-4 via API] |
| Base de Conhecimento | [ex: JSON/CSV com dados do cliente] |
| Validação | [ex: Checagem de alucinações] |

---

## Segurança e Anti-Alucinação

### Estratégias Adotadas

- [ ] Agente só responde com base nos dados fornecidos
- [ ] Respostas incluem fonte da informação
- [ ] Quando não sabe, admite e redireciona
- [ ] Não faz recomendações de investimento sem perfil do cliente

### Limitações Declaradas
> O que o agente NÃO faz?

[Liste aqui as limitações explícitas do agente]