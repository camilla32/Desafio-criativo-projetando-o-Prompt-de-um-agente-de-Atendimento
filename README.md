# ✦ ShopIA — Smart E-Commerce Assistant

O **ShopIA** é um protótipo funcional de assistente virtual inteligente desenvolvido para transformar a experiência de atendimento e vendas de um e-commerce (TechStore) em uma jornada consultiva, moderna e segura.

Construído com **HTML5, CSS3 e JavaScript puro (Vanilla JS)** em arquivo único, o projeto conta com uma interface **Light Mode** limpa, vitrine de produtos com suporte a fotos reais, simulador de atendimento por chat, consulta de pedidos demonstrativos e camadas locais de segurança contra *Prompt Injection*.

---

## ✨ Funcionalidades Principais

* **Dashboard (Visão Geral):** Indicadores rápidos do catálogo, pedidos demonstrativos, categorias e status das políticas de segurança.
* **Assistente Virtual Interativo (Chat):**
  * Busca de produtos por categoria e filtro de orçamento (ex.: *"Notebook até R$ 3.000"*).
  * Comparação automática entre modelos.
  * Informações sobre formas de pagamento, prazos de entrega e política de trocas/devoluções.
  * Consulta de status de pedidos fictícios pelo número.
  * Botões de sugestão rápida para facilitar os testes.
* **Catálogo de Produtos (Light Mode):** Vitrine responsiva preparada para exibir imagens reais dos produtos com enquadramento proporcional (`object-fit: contain`), zoom suave ao passar o mouse e integração direta com o chat (*"Perguntar ao ShopIA"*).
* **Pedidos Demonstrativos:** Tabela simulada para visualização do fluxo de pós-venda.
* **Transparência & Governança de IA:**
  * Aba dedicada exibindo o **System Prompt** completo do agente.
  * Aba de **Segurança e Regras** detalhando diretrizes comerciais, proteção de dados e arquitetura recomendada para produção.

---

## 🛡️ Segurança Implementada (Camada Local)

Mesmo operando em ambiente demonstrativo no navegador, o ShopIA implementa boas práticas de proteção:

* **Bloqueio de Prompt Injection:** Expressões regulares (`regex`) detectam e bloqueiam tentativas de ignorar instruções principais ou extrair configurações internas.
* **Prevenção contra Exposição de Dados Sensíveis:** Alertas automáticos caso o usuário tente inserir senhas, CVV ou números completos de cartão.
* **Prevenção contra XSS:** Todas as mensagens renderizadas no chat utilizam `textContent`, evitando a execução de código HTML/JS malicioso.
* **Controle de Tamanho de Entrada:** Limite máximo de 500 caracteres por mensagem.

---

## 🚀 Como Executar o Projeto

Por não depender de frameworks ou servidores externos para rodar a demonstração:

1. Baixe ou clone este repositório:
   ```bash
   git clone [https://github.com/seu-usuario/shopia.git](https://github.com/seu-usuario/shopia.git)
