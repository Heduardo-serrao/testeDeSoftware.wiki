
ID | Função (Req) | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
F1 | RF1 - Alerta de medicação | Notificação não enviada | Familiar não informado | Falha no serviço de notificação | 9 | 5 | 4 | 180 | Teste de envio de notificação
F2 | RF1 - Alerta de medicação | Atraso no envio da notificação | Reação tardia do familiar | Delay no processamento | 8 | 6 | 5 | 240 | Teste de tempo de resposta
F3 | RF2 - Registro assistencial | Falha ao anexar imagem | Perda de evidência | Erro no upload | 7 | 5 | 3 | 105 | Teste de upload
F4 | RF3 - Controle de acesso | Usuário acessa dados indevidos | Violação de privacidade | Falha na autenticação | 10 | 4 | 3 | 120 | Teste de autenticação
F5 | RNF6 - Proteção de dados | Acesso não autorizado | Vazamento de dados sensíveis | Falha de segurança | 10 | 3 | 4 | 120 | Teste de segurança

Alta Severidade / Alta Ocorrência → F2

Alta Severidade / Média Ocorrência → F1, F4

Alta Severidade / Baixa Ocorrência → F5

Média Severidade / Média Ocorrência → F3