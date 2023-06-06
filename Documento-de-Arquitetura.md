# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação das questões relacionadas à implementação arquitetural do projeto Delivery, desenvolvido nas disciplinas de Métodos de Desenvolvimento de Software e Gestão de Portfólios e Projetos de Software, que possui como cliente principal o dono da hamburgueria senhor burguer.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.
## 2. Visão dos Casos de Uso
![Diagrama sem nome drawio](https://github.com/RitaCassia303/delivery/assets/127904122/cc4153cd-4064-4e32-a751-2e2ee12d9743)
## 2.1 Atores de Casos de Uso
<html><body>
<!--StartFragment-->

Ator | Descrição
-- | --
Adm (proprietário) | O adm irá manter os dados da hamburgeria, dos clientes e dos funcionarios.
Cliente| O cliente irá registrar seu pedido e poderá consultar seus pedidos anteriores.
Funcionário | O funcionário pode consultar os pedidos realizados e notifica sua entrada e saída
Entregador | O entregador pode listar consulatar os pedidos entregue.

<!--EndFragment-->
</body>
</html>

##  2.2 Descrições de Casos de Uso
<html><body>
<!--StartFragment-->

Caso de Uso | Descrição
-- | --
UC01  - Manter cliente | Criar, alterar ou deletar um cliente.
UC02  - Registrar cancelamento | Registrar cancelamento de um pedido .
UC03  - Registrar notificação | Registrar notificação de um pedido.
UC04  - Manter funcionário | Criar, alterar ou deletar um funcinário.
UC05  - Consultar pedidos | Fazer a busca pelo o histórico de um pedido.
UC06  - Visualizar número de pedidos  | Acessar o número de pedidos de realizado.
UC07  - Dar avaliação | Adicionar avaliação dos pedidos.
UC08  - Registrar entrada/saída | Registrar a hora de entrada e saída dos pedidos.
UC09  - manter o entregador | Criar, altera ou deletar um cliente.
UC10  - Manter o gerente| Criar, alterar ou deletar um gerente.
UC11  - Vizualizar reclamações| Acessar o número de reclamações.
UC12  - Fazer login | Acessar funcionalidades do sistema.

<!--EndFragment-->
</body>
</html>

# 3. Visão Lógica
## 3.1 Classe
![Cópia do Cópia do diagrama de classes delivery drawio](https://github.com/RitaCassia303/delivery/assets/127904122/7c625d66-1681-4267-befe-bc466998bdc0)


![Diagrama sem nome drawio](https://github.com/RitaCassia303/delivery/assets/127904122/6612f787-f2ca-45f1-9df1-5702eaf2ea51)
