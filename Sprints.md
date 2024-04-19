Easy Speak - Sprint 1 (2 semanas)
---

Objetivo: Desenvolver o núcleo do aplicativo e validar o conceito com usuários.

Histórias de Usuário Prioritárias:

1. Gerenciamento de Usuários:

1.1 Criar perfil e acessar o aplicativo (User Point: 5):

1.1.1 Tarefa: Desenvolver interface de login e cadastro de usuários (Duração: 3 dias)

 * Implementar tela de login com campos para email e senha.
 * Criar tela de cadastro de novos usuários com campos para nome, idade, diagnóstico e perfil (criança, familiar, fonoaudiólogo).
 * Integrar a interface de login e cadastro com a camada de apresentação.

1.1.2 Tarefa: Implementar autenticação e autorização de acesso (Duração: 2 dias)

 * Criar sistema de autenticação para verificar email e senha dos usuários.
 * Implementar autorização de acesso para controlar o acesso às funcionalidades do aplicativo de acordo com o perfil do usuário.
 * Integrar o sistema de autenticação e autorização com a camada de negócios.

1.1.3 Tarefa: Gerenciar perfis de usuários (Duração: 2 dias)
 * Permitir que os usuários editem suas informações de perfil (nome, idade, diagnóstico).
 * Implementar funcionalidades para visualizar e gerenciar perfis de usuários (crianças, familiares, fonoaudiólogos) por administradores do sistema.
 * Integrar a funcionalidade de gerenciamento de perfis com a camada de negócios e dados.

2. Criação e Gerenciamento de Atividades de Sopro:

2.1 Criar e gerenciar atividades de sopro (User Point: 8):

2.1.1 Tarefa: Desenvolver interface para criação de atividades (Duração: 2 dias)
Criar tela para criação de novas atividades de sopro com campos para título, descrição, dificuldade, tipo (sopro labial, diafragmático, nasal) e instruções.

 * Permitir que os fonoaudiólogos selecionem imagens ou vídeos para ilustrar as atividades.
 * Integrar a interface de criação de atividades com a camada de apresentação.

2.1.2 Tarefa: Implementar lógica de criação e armazenamento de atividades (Duração: 2 dias)

 * Validar as informações inseridas pelos fonoaudiólogos durante a criação das atividades.
 * Armazenar as atividades de sopro no banco de dados, incluindo título, descrição, dificuldade, tipo, instruções e imagens/vídeos.
 * Integrar a lógica de criação e armazenamento de atividades com a camada de negócios e dados.

2.1.3 Tarefa: Permitir a visualização e edição de atividades (Duração: 2 dias)

 * Implementar tela para visualização de todas as atividades de sopro criadas pelo fonoaudiólogo.
 * Permitir que os fonoaudiólogos editem as informações das atividades (título, descrição, dificuldade, tipo, instruções e imagens/vídeos).
 * Integrar a funcionalidade de visualização e edição de atividades com a camada de apresentação, negócios e dados.

3. Realização de Exercícios de Sopro e Feedback:

3.1 Realizar exercícios de sopro e receber feedback (User Point: 10):

3.1.1 Tarefa: Desenvolver interface para seleção de atividades e exercícios (Duração: 2 dias)

 * Criar tela para que as crianças selecionem as atividades de sopro que desejam realizar.
 * Exibir instruções claras e concisas para cada exercício de sopro.
 * Integrar a interface de seleção de atividades e exercícios com a camada de apresentação.

3.1.2 Tarefa: Implementar lógica de seleção e execução de atividades (Duração: 2 dias)

 * Permitir que as crianças iniciem, finalizem e registrem o desempenho em sessões de treino.
 * Carregar as instruções e imagens/vídeos da atividade selecionada para a tela de treino.
 * Integrar a lógica de seleção e execução de atividades com a camada de negócios e dados.

3.1.3 Tarefa: Fornecer feedback em tempo real durante os exercícios (Duração: 3 dias)

 * Implementar sistema de monitoramento do desempenho das crianças durante os exercícios de sopro.
 * Fornecer feedback em tempo real para as crianças sobre sua respiração, ritmo e postura.
 * Integrar o sistema de feedback com a camada de apresentação e negócios.

4. Visualização do Progresso nos Exercícios de Sopro:

4.1 Visualizar o progresso nos exercícios de sopro (User Point: 7):

4.1.1 Tarefa: Desenvolver interface para visualização de progresso (Duração: 2 dias)

 * Criar tela para que as crianças e fonoaudiólogos visualizem o progresso nos exercícios de sopro.
 * Exibir gráficos e relatórios com informações sobre a frequência, duração e desempenho das atividades realizadas.
 * Integrar a interface de visualização de progresso com a camada de apresentação.
4.1.2 Tarefa: Implementar lógica de cálculo e armazenamento do progresso (Duração: 2 dias)
Registrar o desempenho das crianças em cada exercício de sopro.
Calcular indicadores de progresso (frequência, duração, desempenho) com base nos dados registrados.
Armazenar os dados de progresso no banco de dados.
Integrar a lógica de cálculo e armazenamento do progresso com a camada de negócios e dados.
4.1.3 Tarefa: Permitir a visualização de relatórios personalizados (Duração: 3 dias)
Implementar filtros para que os fonoaudiólogos possam visualizar o progresso de seus pacientes por período, atividade e tipo de sopro.
Permitir que os fonoaudiólogos gerem relatórios personalizados em formato PDF para compartilhar com os familiares das crianças.
Integrar a funcionalidade de visualização de relatórios personalizados com a camada de apresentação, negócios e dados.
5. Acesso a Materiais Informativos sobre a Gagueira:

5.1 Acessar materiais informativos sobre a gagueira (User Point: 6):
5.1.1 Tarefa: Desenvolver interface para acesso a materiais informativos (Duração: 2 dias)
Criar tela para que os usuários (crianças, familiares e fonoaudiólogos) acessem materiais informativos sobre a gagueira.
Permitir que os usuários pesquisem por materiais por tipo (texto, vídeo, imagem) e assunto.
Integrar a interface de acesso a materiais informativos com a camada de apresentação.
5.1.2 Tarefa: Integrar materiais informativos ao aplicativo (Duração: 2 dias)
Incluir textos informativos sobre a gagueira, causas, tratamento e exercícios de sopro.
Adicionar vídeos explicativos sobre os exercícios de sopro e técnicas de respiração.
Integrar os materiais informativos com a camada de negócios e dados.
5.1.3 Tarefa: Permitir o download de materiais informativos (Duração: 2 dias)
Permitir que os usuários baixem os materiais informativos em formato PDF para leitura offline.
Integrar a funcionalidade de download de materiais informativos com a camada de apresentação, negócios e dados.
6. Interação com Outros Usuários no Fórum:

6.1 Interagir com outros usuários no fórum (User Point: 5):
6.1.1 Tarefa: Desenvolver interface para o fórum (Duração: 2 dias)
Criar tela para que os usuários (familiares e fonoaudiólogos) participem de um fórum online.
Permitir que os usuários criem tópicos de discussão sobre a gagueira, tratamento e experiências.
Integrar a interface do fórum com a camada de apresentação.
6.1.2 Tarefa: Implementar lógica de criação e gerenciamento de tópicos (Duração: 2 dias)
Permitir que os usuários publiquem mensagens nos tópicos de discussão.
Moderar o conteúdo do fórum para garantir um ambiente seguro e respeitoso.
Integrar a lógica de criação e gerenciamento de tópicos com a camada de negócios e dados.
6.1.3 Tarefa: Permitir a notificação de novas mensagens (Duração: 1 dia)
Implementar sistema de notificação para que os usuários sejam avisados quando novas mensagens forem postadas em tópicos que estão seguindo.
Integrar o sistema de notificação com a camada de apresentação e negócios.
Tarefas Adicionais:

Testes e validação:
Realizar testes unitários e de integração para garantir o funcionamento correto das funcionalidades implementadas.
Validar o aplicativo com usuários reais para identificar problemas e áreas de melhoria.
Documentação:
Documentar a arquitetura do aplicativo, as APIs e os casos de uso.
Criar tutoriais e guias para os usuários do aplicativo.
Critérios de Aceitação da Sprint 1:

O aplicativo deve atender aos requisitos funcionais das histórias de usuário priorizadas.
O aplicativo deve apresentar uma interface de usuário amigável e intuitiva.
O aplicativo deve ser estável e livre de erros graves.
O aplicativo deve ter sido validado com usuários reais.
A documentação do aplicativo deve estar completa e atualizada.
Observações:

O tempo estimado para cada tarefa é uma estimativa inicial e pode variar de acordo com a complexidade da tarefa e a experiência da equipe de desenvolvimento.
É importante que a equipe de desenvolvimento se reúna regularmente para acompanhar o progresso das tarefas e identificar possíveis problemas.
No final da Sprint 1, a equipe de desenvolvimento deve avaliar os resultados e definir as prioridades para a próxima Sprint.

Easy Speak - Sprint 2 (2 semanas)
---

Objetivo: Refinar o aplicativo baseado no feedback da Sprint 1 e incluir funcionalidades para familiares.


Histórias de Usuário Prioritárias:

1. Gerenciamento de Perfis de Familiares:
1.1 Criar perfil de familiar e associar à criança (User Point: 4):
1.1.1 Tarefa: Desenvolver interface para criação de perfil de familiar (Duração: 1 dia)
Permitir que os familiares criem seus próprios perfis com informações como nome, email e telefone.
Integrar a interface de criação de perfil de familiar com a camada de apresentação.
1.1.2 Tarefa: Implementar lógica de associação entre familiar e criança (Duração: 1 dia)
Permitir que os familiares associem seus perfis aos perfis de suas crianças.
Validar a relação entre familiar e criança para garantir a segurança do aplicativo.
Integrar a lógica de associação entre familiar e criança com a camada de negócios e dados.
2. Auxílio na Realização de Exercícios de Sopro:
2.1 Familiar auxiliar na realização de exercícios de sopro (User Point: 6):
2.1.1 Tarefa: Desenvolver interface para auxiliar na realização de exercícios (Duração: 2 dias)
Permitir que os familiares visualizem as instruções dos exercícios de sopro.
Fornecer recursos para que os familiares auxiliem as crianças na respiração, ritmo e postura durante os exercícios.
Integrar a interface para auxiliar na realização de exercícios com a camada de apresentação.
2.1.2 Tarefa: Implementar lógica de auxílio na realização de exercícios (Duração: 2 dias)
Registrar o desempenho das crianças durante os exercícios com a ajuda dos familiares.
Ajustar o feedback em tempo real com base na presença do familiar.
Integrar a lógica de auxílio na realização de exercícios com a camada de negócios e dados.
3. Geração de Relatórios para Fonoaudiólogos:
3.1 Fonoaudiólogo gerar relatórios sobre o progresso dos pacientes (User Point: 8):
3.1.1 Tarefa: Desenvolver interface para geração de relatórios (Duração: 2 dias)
Criar tela para que os fonoaudiólogos selecionem os pacientes e o período para gerar relatórios.
Permitir que os fonoaudiólogos personalizem os relatórios com os indicadores de progresso desejados (frequência, duração, desempenho, etc.).
Integrar a interface para geração de relatórios com a camada de apresentação.
3.1.2 Tarefa: Implementar lógica de geração de relatórios (Duração: 3 dias)
Extrair dados de progresso dos pacientes do banco de dados.
Processar os dados de acordo com os filtros e indicadores selecionados pelo fonoaudiólogo.
Gerar relatórios em formato PDF com gráficos e tabelas que representem o progresso dos pacientes.
Integrar a lógica de geração de relatórios com a camada de negócios e dados.
3.1.3 Tarefa: Permitir o compartilhamento de relatórios (Duração: 2 dias)
Implementar funcionalidade para que os fonoaudiólogos possam compartilhar os relatórios gerados com os familiares dos pacientes.
Permitir que os relatórios sejam enviados por email ou baixados em formato PDF.
Integrar a funcionalidade de compartilhamento de relatórios com a camada de apresentação, negócios e dados.
Tarefas Adicionais:

Testes e validação:
Realizar testes unitários e de integração para garantir o funcionamento correto das novas funcionalidades.
Validar as funcionalidades com usuários reais, incluindo fonoaudiólogos e familiares, para identificar problemas e áreas de melhoria.
Documentação:
Documentar as novas funcionalidades e alterações na arquitetura do aplicativo.
Atualizar os tutoriais e guias para os usuários do aplicativo.
Critérios de Aceitação da Sprint 2:

O aplicativo deve atender aos requisitos funcionais das histórias de usuário priorizadas da Sprint 2.
O aplicativo deve apresentar uma interface de usuário amigável e intuitiva para as novas funcionalidades.
O aplicativo deve ser estável e livre de erros graves.
As novas funcionalidades devem ter sido validadas com usuários reais.
A documentação do aplicativo deve estar completa e atualizada.