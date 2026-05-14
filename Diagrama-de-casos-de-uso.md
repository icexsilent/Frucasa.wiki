# Diagrama de Casos de Uso - Frucasa

## Visão Geral

O **Diagrama de Casos de Uso** apresenta as principais funcionalidades do sistema **Frucasa - Sistema de Assinatura de Cestas**. Ele identifica os atores envolvidos e como eles interagem com o sistema, destacando o fluxo central do negócio.

---

### Diagrama de Casos de Uso

<img width="1599" height="325" alt="DiagramaCasosUso" src="https://github.com/user-attachments/assets/ae4c96ad-d52f-4039-b987-6f04394ba436" />

---

## Atores do Sistema

| Ator                    | Descrição |
|-------------------------|---------|
| **Cliente / Assinante** | Usuário final que contrata, personaliza e acompanha suas assinaturas e entregas. |
| **Administrador**       | Responsável pela gestão interna do sistema (produtos, planos e configurações). |
| **Fornecedor**          | Parceiro externo que fornece os produtos (frutas, legumes e verduras). |

---

## Principais Casos de Uso

### Para o **Cliente / Assinante**:
- Realizar Nova Assinatura
- Gerenciar Assinatura
- Personalizar Cesta
- Visualizar Cestas Disponíveis
- Acompanhar Entregas
- Receber Notificação de Entrega
- **Gerar Pedido de Entrega** ← *Caso de Uso Principal*
- Realizar Pagamento
- Visualizar Histórico de Pagamentos
- Pausar/Reativar Assinatura
- Cancelar Assinatura

### Para o **Administrador**:
- Gerenciar Produtos
- Gerenciar Planos
- Gerenciar Fornecedores

---

## Descrição dos Relacionamentos

- **<<include>>** (Inclusão): Indica que um caso de uso **obrigatoriamente** inclui outro.  
  Exemplo: `Gerar Pedido de Entrega` inclui `Realizar Pagamento`.

- **<<extend>>** (Extensão): Indica um comportamento **opcional** ou condicional.  
  Exemplo: `Gerenciar Assinatura` pode se estender para `Cancelar Assinatura` ou `Pausar/Reativar Assinatura`.

---

## Caso de Uso Principal

**Gerar Pedido de Entrega**  
É o caso de uso mais importante do sistema. Ele representa o processo recorrente no qual o sistema, automaticamente, gera o pedido de entrega da cesta para o assinante quando chega a data programada. Este caso de uso foi detalhado no **Diagrama de Sequência**.

---

## Observações

- O sistema é centrado no conceito de **assinatura recorrente**.
- O ator **Cliente/Assinante** é o principal usuário do sistema.
- Existe uma forte integração entre os casos de uso de **Assinatura**, **Cesta** e **Entrega**.

---

**Próximos artefatos:**
- Diagrama de Classes de Domínio
- Diagrama de Sequência (já desenvolvido)
- Diagramas de Atividade
