# KontrolLux - interface remota

Interface de controle remoto da fechadura inteligente desenvolvida no
Trabalho Final de Fundamentos de Sistemas Embarcados (FGA0109), UnB/FCTE,
2026/2.

A página não se conecta à fechadura diretamente: as duas pontas conversam
através de um broker MQTT público, por WebSocket sobre TLS. É isso que
permite comandar o equipamento de qualquer lugar sem abrir porta no
roteador.

Nenhuma credencial está embutida aqui. O endereço do broker, o
identificador da fechadura e o token de comando são informados por quem
usa, e ficam apenas no navegador.

O repositório do projeto, com firmware e documentação, é privado por
orientação da disciplina.
