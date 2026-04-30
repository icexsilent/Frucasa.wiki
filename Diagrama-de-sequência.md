<img width="1600" height="708" alt="WhatsApp Image 2026-04-30 at 00 00 05" src="https://github.com/user-attachments/assets/b423214a-9ac6-4c3a-90cf-62c8d9976e8a" />

# Diagrama de Sequência: Gerar Pedido de Entrega (Fluxo Principal)
Este diagrama ilustra o fluxo principal de geração automática de uma entrega no sistema Frucasa, ou seja, o processo que ocorre quando chega o dia de enviar uma nova cesta para o assinante.

### Objetivo do Fluxo
Representar como o sistema, a partir de uma Assinatura ativa, gera automaticamente um PedidoEntrega, monta a cesta correspondente, verifica a disponibilidade de estoque e registra o pagamento pendente.

# Descrição do Fluxo

### Início do Processo
O Cliente acessa a área do assinante no sistema. O Sistema Frucasa então verifica se a assinatura do cliente está ativa (verificarAssinaturaAtiva()).

### Verificação da Assinatura
A entidade Assinatura consulta seu Plano atual e verifica se chegou a data da próxima entrega (verificarDataProximaEntrega()). Caso positivo, o sistema prossegue com a geração da entrega.

### Geração da Cesta
A Assinatura solicita a criação da cesta para aquela entrega (criarCestaParaEntrega()).
A Cesta cria seus itens (criarItens()) e consulta a disponibilidade dos Produtos junto ao Estoque.

### Verificação de Estoque
O sistema verifica se há quantidade suficiente em estoque para os itens da cesta. Se tudo estiver disponível, o fluxo continua normalmente.
Criação do Pedido de Entrega
Com a cesta pronta, a Assinatura cria o objeto PedidoEntrega, associando-o à cesta gerada.

### Registro do Pagamento
O sistema registra um pagamento pendente (registrarPagamentoPendente()) relacionado àquela entrega.

### Finalização
O sistema retorna uma confirmação ao cliente informando que a entrega foi gerada com sucesso.


# Observações Importantes

* O fluxo demonstra uma operação recorrente típica de um sistema de assinatura.

* Caso haja indisponibilidade de algum produto no estoque, o sistema pode acionar regras de substituição ou suspensão da entrega (fluxo alternativo não detalhado neste diagrama).

* O diagrama enfatiza a separação de responsabilidades entre as entidades do domínio.


# Participantes Principais

* Cliente: Usuário final do sistema.
* Sistema Frucasa: Controlador/orquestrador do fluxo.
* Assinatura: Entidade central que gerencia o ciclo de vida da assinatura.
* Plano: Define as regras e frequência da assinatura.
* Cesta: Representa o conteúdo concreto a ser entregue.
* PedidoEntrega: Registro específico de cada entrega.
* Estoque / Produto: Responsáveis pela disponibilidade física dos itens.