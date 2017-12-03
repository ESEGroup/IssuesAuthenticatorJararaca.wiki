# Dívida Técnica
- ~~[Issues Monitoring API] Criar rota  (/authenticator/notificacoes)  conforme especificado na [documentação de interoperabilidade](https://github.com/ESEGroup/IssuesAuthenticatorJararaca/wiki/Documenta%C3%A7%C3%A3o-de-Interoperabilidade)~~
- [Aplicativo] Criar entrada "Condições atuais no menu"

# Requisitos

## RF06 - O aplicativo deverá notificar o responsável pelo laboratório autenticado caso o laboratório não esteja em conformidade com a zona de conforto por mais de 5 minutos em intervalos de tempo predefinidos pelo responsável.
- ~~[Aplicativo] O aplicativo deve verificar as notificações em intervalos de no máximo 5 min"~~

## RF05 - O aplicativo deve notificar os usuários autenticados caso tenha desligado uma máquina automaticamente no mesmo laboratório em que esses usuários estão.
- Parte feita no RF06 (relativo a atualizar as notificações periodicamente)
- [Issues Monitoring] Gerar notificação para usuários autenticados caso alguma máquina tenha sido desligada

## RF07 - O aplicativo deve notificar aos responsáveis autenticados caso seja detectada uma falha de comunicação entre os componentes do Issues Monitoring.
- [Issues Monitoring] Gerar notificação para usuários autenticados caso alguma falha de comunicação entre os componentes do Issues Monitoring seja detectada

