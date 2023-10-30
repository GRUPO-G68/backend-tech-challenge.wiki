## Domínios

|Subdomínio                 | Classificação|
|---------------------------|--------------|
| Gestão de Pedidos         | Principal    |
| Gerenciamento de Cardápio | Principal    |
| Sistema de Pagamento      | Genérico     |
| Auto Atendimento          | Suporte      |
| Marketing                 | Suporte      |
| Gerenciamento de clientes | Suporte      |

## Mapa de Contextos
![bounded context drawio](https://github.com/GRUPO-G68/backend-tech-challenge/assets/7833418/474a3467-c1f6-4dcb-a051-53d806d72fc3)

Em uma segunda fase, onde saímos de um monolito para micro serviços, o mapa de contexto passa a ser o da imagem abaixo
![Screenshot 2023-10-30 095207](https://github.com/GRUPO-G68/backend-tech-challenge/assets/7833418/6b6f14df-29dc-47d0-bd87-e696da8ccf6b)


Por se tratar de um único time, a estratégia para todos os contexto é de parternship, salvo é claro o Gateway de pagamento, mantido por terceiros e definido por eles, provavelmente sendo conformismo.

## Lista de Abreviaturas
* U: Upstream
* D: Downstream
* ACL: Anti Corruption Layer
* PL: Published Language