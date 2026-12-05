# Endereço do servidor pessoal

`servidor.json` registra somente o endereço temporário do túnel, a disponibilidade
informada pelo celular e a hora da última atualização. Não verifica a disponibilidade
em tempo real: se o Android ou a rede parar, o registro pode continuar indicando ligado.

Nenhuma senha, certificado privado, conteúdo de banco ou código dos projetos é
publicado aqui. Cada projeto usa suas próprias credenciais, guardadas separadamente,
e verifica o certificado TLS do banco no celular.

O celular atualiza esse arquivo ao executar `banco internet` ou `banco desligar`.
Os projetos podem consultar:

https://raw.githubusercontent.com/davipoe/banco-celular-endereco/main/servidor.json

A propagação pode levar alguns minutos por causa dos caches. Esta configuração
depende de serviços gratuitos, da rede e de o Android manter os processos ativos.
