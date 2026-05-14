# Diagrama de Sequência: Gerar Pedido de Entrega Recorrente (Fluxo Principal)

Este diagrama ilustra o **fluxo principal** de geração automática de uma entrega no sistema Frucasa, ou seja, o processo que ocorre quando chega o dia programado para enviar uma nova cesta ao assinante.

<img width="1640" height="638" alt="image" src="https://github.com/user-attachments/assets/bb834124-834a-4666-9085-46530d2cf0e8" />

### Objetivo do Fluxo
Representar como o sistema, a partir de uma **Assinatura ativa**, gera automaticamente um `PedidoEntrega`, monta a cesta correspondente, cria os itens e registra o pagamento pendente.

---

### Descrição do Fluxo

#### Início do Processo
O **Cliente** acessa a área do assinante no sistema. O **Sistema Frucasa** então verifica se a assinatura do cliente está ativa (`verificarAssinaturaAtiva()`).

#### Verificação da Assinatura
A entidade **Assinatura** consulta seu **Plano** vigente e verifica se chegou a data da próxima entrega (`verificarDataProximaEntrega()`). Caso positivo, o sistema prossegue com a geração da entrega.

#### Geração da Cesta
A **Assinatura** solicita a criação da cesta para aquela entrega (`criarCestaParaEntrega(plano)`).  
A **Cesta** cria seus itens (`criarItensDaCesta()`) consultando a disponibilidade dos **Produtos**.

#### Criação do Pedido de Entrega
Com a cesta pronta, a **Assinatura** cria o objeto **`PedidoEntrega`**, associando-o à cesta gerada.

#### Registro do Pagamento
O sistema registra um pagamento pendente (`registrarPagamentoPendente()`) relacionado àquela entrega.

#### Finalização
O sistema retorna uma confirmação ao cliente informando que a entrega foi gerada com sucesso e envia a notificação:  
*"Sua cesta está sendo preparada!"*

---

### Observações Importantes
- O fluxo demonstra uma **operação recorrente** típica de um sistema de assinatura.
- A **Assinatura** atua como o **Aggregate Root**, coordenando todo o processo de geração da entrega.
- O diagrama utiliza um `loop` para demonstrar a criação dos itens da cesta.
- O fluxo enfatiza a separação de responsabilidades entre as entidades do domínio.

---

### Participantes Principais

- **Cliente**: Usuário final do sistema.
- **Sistema Frucasa**: Controlador/orquestrador do fluxo.
- **Assinatura**: Entidade central que gerencia o ciclo de vida da assinatura.
- **Plano**: Define as regras, frequência e quantidade sugerida de itens.
- **Cesta / ItemCesta**: Representam o conteúdo concreto a ser entregue.
- **PedidoEntrega**: Registro específico de cada entrega.
- **Pagamento**: Controle financeiro da entrega.
- **Produto**: Itens disponíveis para compor a cesta.

---

## Links:

Link da próxima página sugerida: https://github.com/icexsilent/Frucasa/wiki/Diagrama-de-casos-de-uso