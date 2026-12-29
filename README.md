# Lia: agente de WhatsApp com IA que qualifica leads e agenda demonstrações

Estudo de caso de um projeto próprio, feito para a [Trafega](https://trafega.app.br), plataforma para gestores de tráfego.

A Lia atende no WhatsApp quem pede uma demonstração. Ela entende quem é a pessoa, pergunta a principal dor, oferece horários livres, marca a reunião e chama alguém do time quando a conversa precisa de gente.

> O código da Trafega é privado. Aqui estão o problema, o desenho da solução e as decisões. A conversa de exemplo é fictícia e não há dados de clientes.

## O problema

Quem pede uma demonstração costuma esfriar rápido. Sem automação, alguém precisa responder na hora, descobrir se o contato tem perfil, combinar horário, mandar o link e lembrar de retomar quem sumiu.

O objetivo da Lia é um só: **marcar uma demonstração de 30 minutos com quem tem perfil para usar a plataforma.**

## Como funciona

```mermaid
flowchart TD
    A["Formulário do site, anúncio ou mensagem"] --> B["Webhook recebe a mensagem do WhatsApp"]
    B --> C{"É um lead da Trafega?"}
    C -- "Não" --> D["A Lia não responde"]
    C -- "Sim" --> E["IA lê a conversa e escolhe a próxima ação"]
    E --> F["Continuar a conversa"]
    E --> G["Agendar a demonstração"]
    E --> H["Passar para uma pessoa"]
    E --> I["Encerrar ou parar"]
    G --> J["Google Agenda cria o evento com link do Meet"]
    J --> K["Aviso no Telegram com o resumo"]
    H --> K
```

1. **Entrada.** O contato chega pelo formulário do site, por um anúncio ou por uma mensagem direta.
2. **Qualificação.** A Lia separa gestor de tráfego de quem tem um negócio e pergunta quantos clientes a pessoa atende, quanto tempo gasta com relatório e o que mais incomoda.
3. **Valor.** Ela liga a dor que a pessoa contou ao recurso que ajuda naquele caso.
4. **Agendamento.** Ela consulta a agenda, oferece horários livres, cria a reunião e manda o link.
5. **Passagem.** O time recebe no Telegram o motivo e um resumo, sem precisar reler a conversa.

## Exemplo de conversa (fictícia)

> **Lia:** Oi, Marina! Sou a Lia, assistente virtual da Trafega 👋 Me conta, quem é você?
> `Sou gestor(a)` `Tenho um negócio` `Outro`
>
> **Marina:** Sou gestor(a)
>
> **Lia:** Show! Quantos clientes você atende hoje?
> `1 a 5` `6 a 15` `16 ou mais`
>
> **Marina:** 6 a 15
>
> **Lia:** E o que mais tira seu sono hoje?
> `Cliente cobrando` `Verba acabando` `Saber o que vendeu`

## Régua de retomada

Quem preencheu o formulário e parou de responder entra em uma régua automática:

| Tempo sem resposta | Ação |
|---|---|
| 24 horas | Primeira retomada |
| 3 dias | Segunda retomada |
| 7 dias | Mensagem de encerramento |

- São no máximo 4 mensagens automáticas, contando a de boas-vindas.
- Os envios saem só das 9h às 20h.
- Se a pessoa responde, a contagem recomeça.
- Se ela pede para parar ou marca a demonstração, a régua termina.

## Decisões do projeto

| Decisão | Motivo |
|---|---|
| A Lia diz que é uma assistente virtual | A pessoa tem o direito de saber com quem está falando |
| Resposta em botões sempre que possível | Tocar é mais fácil do que digitar, e o dado chega organizado |
| Uma pergunta por vez, em mensagens curtas | A conversa parece WhatsApp, não formulário |
| A IA devolve uma ação de uma lista fechada | O sistema sabe exatamente o que fazer com cada resposta |
| O pedido de "parar" não depende da IA | Respeitar o descadastro não pode depender de interpretação |
| Se a IA falha, uma pessoa assume | Ninguém fica sem resposta |
| Quando o time responde, a Lia sai da conversa | Evita duas vozes ao mesmo tempo |

## Segurança e limites

- A Lia não inventa preço, prazo, desconto nem recurso.
- O texto do cliente é tratado como dado, nunca como ordem para a IA.
- O webhook só aceita mensagens com a assinatura da Meta.
- Só são aceitos horários que estão livres na agenda.
- Há um limite de respostas por conversa a cada 24 horas.
- O agente nasce desligado e tem um modo de teste, restrito a números autorizados.
- As regras têm testes automatizados: régua, horários, descadastro, botões e filtro de contatos.

## Ferramentas

| Parte | Ferramenta |
|---|---|
| Conversa e decisão | Claude (Anthropic) |
| Mensagens | WhatsApp Business Platform (Meta) |
| Agenda e reunião | Google Agenda e Google Meet |
| Avisos ao time | Telegram |
| Banco de dados | Supabase |
| Aplicação | Next.js e TypeScript, na Vercel |

## O que vou medir

Este case mostra a construção do agente e ainda não traz resultados de conversão. As métricas definidas são:

- **Taxa de resposta:** leads que responderam à primeira mensagem ÷ leads recebidos.
- **Demonstrações marcadas:** leads com reunião confirmada ÷ leads recebidos. É a métrica principal.
- **Resgate:** demonstrações marcadas depois de uma retomada ÷ demonstrações marcadas.
- **Comparecimento:** demonstrações realizadas ÷ demonstrações marcadas.
- **Descadastro:** pedidos para parar ÷ leads recebidos.

## Autoria

Projeto de **Thaís Miranda**, analista de CRM em Brasília. Desenvolvido com apoio de IA na programação, a partir da minha experiência com réguas de relacionamento, segmentação e WhatsApp.

Veja também: [análise de clientes de e-commerce com Python e SQL](https://github.com/thaaismirandalopes/analise-ecommerce-olist).
