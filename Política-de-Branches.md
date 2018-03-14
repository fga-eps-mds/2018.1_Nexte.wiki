### Histórico da Revisão
| Data | Versão | Descrição | Autor |
|---|---|---|---|
| 10/03/2018| 0.1 |Criação do documento | Geovanni Oliveira |  
| 13/03/2018| 0.2 |Criação do proposta inicial da política de branches| Geovanni Oliveira |  
-------------------------------------------------------------------------------------------------
### Padrão de criação de Branches

Haverá a branch principal, onde ficará a versão estável do projeto, a **Master**
A branch **Development**  será responsável por receber versões beta, antes de ir para a **Master**, é nela em que acontecerão os _Merges_ das funcionalidades feitas em outras _branches_.
Para cada funcionalidade a ser desenvolvida deve haver uma branch para ela.  
Por exemplo desenvolver a funcionalidade de **Login**, deverá ser criada uma branch com o nome dela. Ao final da _Sprint_, antes de realizar a  reunião de revisão e retrospectiva da _Sprint_ com a funcionalidade pronta, o _merge_ entre a branch Login e Development deve acontecer.

![Esquema de branches](https://i.imgur.com/jYdcxKi.png) 
_Figura 1 - Esquema de branches para o projeto_