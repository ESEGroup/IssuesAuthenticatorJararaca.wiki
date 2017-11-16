# Requisitos

## RF01 - O aplicativo deverá realizar a autenticação do usuário e registro de entrada quando o mesmo entrar no laboratório através de um botão no aplicativo.
- ~~[Aplicativo] Criar aba de registro no menu início do aplicativo com essa funcionalidade~~
- ~~[Aplicativo] Obter dados dos laboratórios disponíveis para usuário selecionar onde quer se registrar~~
- ~~[Aplicativo] Adicionar botão para registro de entrada conforme especificado na [documentação de interoperabilidade](https://github.com/ESEGroup/IssuesAuthenticatorJararaca/wiki/Documenta%C3%A7%C3%A3o-de-Interoperabilidade)~~
- [Issues Monitoring API] Criar rota (/authenticator/entrada) conforme especificado na [documentação de interoperabilidade](https://github.com/ESEGroup/IssuesAuthenticatorJararaca/wiki/Documenta%C3%A7%C3%A3o-de-Interoperabilidade) **Dívida técnica para próxima release**

## RF02 - O aplicativo deverá realizar a desautenticação do usuário e o registro de saída do mesmo quando o mesmo sair do laboratório.
- ~~[Aplicativo] Adicionar botão para registro de saída conforme especificado na [documentação de interoperabilidade](https://github.com/ESEGroup/IssuesAuthenticatorJararaca/wiki/Documenta%C3%A7%C3%A3o-de-Interoperabilidade)~~
- [Issues Monitoring API] Criar rota (/authenticator/saida) conforme especificado na [documentação de interoperabilidade](https://github.com/ESEGroup/IssuesAuthenticatorJararaca/wiki/Documenta%C3%A7%C3%A3o-de-Interoperabilidade) **Dívida técnica para próxima release**

## RF03 - O aplicativo deverá manter os registros de entrada e saída do usuário no laboratório atualizados no servidor.
- Implementado junto com RF02


