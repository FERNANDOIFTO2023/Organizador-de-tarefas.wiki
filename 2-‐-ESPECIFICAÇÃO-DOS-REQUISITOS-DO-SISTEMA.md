# # 2 - Especificação dos Requisitos do Sistema

### Atores do Sistema

| Nome do Autor | Descrição |
| --- | --- |
|  `Usuário Não Autenticado` | Indivíduo que acessa a plataforma, mas ainda não realizou o login. Suas responsabilidades limitam-se a criar uma nova conta de usuário ou solicitar a redefinição de senha da conta |
|  `Usuário Comum (Membro)` | Usuário devidamente autenticado no sistema. É responsável por gerenciar suas próprias anotações (criar, editar, mover, favoritar, pesquisar) e interagir em quadros de terceiros onde foi adicionado como colaborador |
|  `Administrador do Quadro (Dono)` |Usuário que criou um quadro específico. Além de todas as funções do usuário comum, ele tem a responsabilidade exclusiva de configurar o quadro, gerenciar permissões, adicionar ou expulsar colaboradores e excluir o quadro ou suas listas |
|  `Sistema (Automatizado)` | O próprio software agindo de forma autônoma. Suas responsabilidades incluem processar as ações dos usuários, disparar a verificação de duas etapas e executar as rotinas de notificar o usuário e notificar os colaboradores sobre prazos e atualizações |

### Requisitos Funcionais

| Requisitos | Descrição |
| --- | --- |
|  `Criar uma conta de usuário` | Permitir que novos usuários se cadastrem no sistema fornecendo dados básicos (como nome, e-mail e senha) |
|  `Desativar uma conta de usuário` |  Possibilitar que o usuário (ou um administrador) suspenda temporariamente o acesso à conta |
|  `Realizar login` |  Permitir que o usuário acesse sua conta no sistema informando suas credenciais de acesso (como e-mail e senha) previamente cadastradas |
|  `Realizar Logout` | Encerrar a sessão ativa do usuário com segurança, impedindo acessos não autorizados após a saída |
|  `Redefinir senha da conta` |  Oferecer a opção de recuperar o acesso à conta enviando um link ou código de redefinição para o e-mail cadastrado caso o usuário esqueça a senha |
|  `Adicionar verificação de duas etapas` |  Permitir que o usuário ative uma camada extra de segurança (2FA), exigindo um código temporário (via e-mail ou app de autenticação) além da senha padrão |
|  `Criar um quadro` |  Permitir a criação de um novo espaço de trabalho temático (ex: "Projetos", "Estudos") para organizar as listas e cartões |
|  `Editar um quadro` |  Possibilitar a alteração do nome, descrição, cor de fundo ou outras configurações visuais do quadro |
|  `Excluir um quadro` |  Permitir a exclusão permanente de um quadro e de todo o conteúdo contido nele, mediante confirmação do usuário |
|  `Criar uma lista de anotações` |  Permitir adicionar colunas/listas dentro de um quadro para categorizar as anotações (ex: "A Fazer", "Em Andamento", "Concluído")  |
|  `Editar uma lista de anotações` |  Possibilitar a alteração do título ou a reordenação da posição da lista dentro do quadro  |
|  `Excluir uma lista de anotações` |  Permitir apagar uma lista específica (e decidir se as anotações dentro dela serão arquivadas ou excluídas permanentemente)  |
|  `Criar uma anotação` |  Permitir a criação de um novo cartão de anotação contendo título, descrição textual e anexos |
|  `Visualizar uma anotação` |  Permitir abrir o cartão para ler seu conteúdo detalhado, histórico de alterações ou comentários |
|  `Editar uma anotação` |  Possibilitar a alteração do texto, tags, prazos ou anexos do cartão a qualquer momento |
|  `Mover uma anotação` |  Permitir arrastar e soltar (ou acionar um comando para) mudar a anotação de uma lista para outra ou reordená-la na mesma lista |
|  `Excluir uma anotação` |  Remover o cartão do quadro de forma definitiva após a confirmação do usuário |
|  `Pesquisar uma anotação` |  Oferecer uma barra de busca para localizar anotações rapidamente por meio de palavras-chave no título, descrição ou tags |
|  `Compartilhar uma anotação` |  Gerar um link de visualização pública ou privada para enviar a pessoas que não estão no quadro |
|  `Favoritar uma anotação` |  Permitir marcar cartões importantes para que fiquem fixados ou acessíveis rapidamente em uma aba de destaques |
|  `Notificar o usuário` |  PEnviar alertas internos ou por e-mail sobre prazos vencendo, menções ou atualizações importantes nas suas próprias tarefas |
|  `Notificar os colaboradores` |  Disparar avisos automáticos para a equipe sempre que houver modificações relevantes, comentários ou movimentações de cartões no quadro compartilhado |
|  `Visualizar os colaboradores` |  Exibir uma lista com o nome e foto de perfil de todos os usuários que têm acesso ao quadro ou à anotação |
|  `Adicionar colaboradores` |  Permitir convidar novos membros para o quadro através do e-mail ou nome de usuário |
|  `Expulsar colaboradores` |  Permitir que o criador ou administrador remova o acesso de um membro do quadro instantaneamente |
|  `Gerenciar as permissões dos colaboradores` |  Definir o nível de controle de cada membro (ex: "Apenas Leitura", "Editor" que pode alterar cartões, ou "Administrador" com controle total) |

### Requisitos Não-Funcionais
| Requisitos | Descrição |
| --- | --- |
|  `Segurança de Dados e Autenticação` | O sistema deve criptografar todas as senhas dos usuários utilizando algoritmos robustos (como Bcrypt) e garantir conexões seguras via HTTPS |
|  `Desempenho e Tempo de Resposta (Interface Fluida)` | A movimentação de cartões (arrastar e soltar) e a atualização de listas devem ocorrer em tempo real ou com um tempo de resposta inferior a 1 segundo |
|  `Escalabilidade do Sistema` | A arquitetura do sistema deve ser capaz de suportar um aumento simultâneo de usuários e o crescimento no volume de dados sem perda de performance |
|  `Usabilidade e Design Responsivo` | A interface do sistema deve ser intuitiva, limpa e adaptável a diferentes tamanhos de tela (computadores, tablets e smartphones) |
|  `Disponibilidade e Confiabilidade` | O sistema deve possuir uma taxa de disponibilidade (Uptime) de, no mínimo, 99.5%, operando em regime 24/7 |
|  `Integridade e Privacidade das Permissões` | O sistema deve validar estritamente as regras de acesso no servidor (Back-end) para garantir que um usuário não possa modificar ou visualizar dados de quadros aos quais não pertence|


# 2.1 - Histórias de Usuários e Cenários de Comportamento

https://drive.google.com/file/d/1mth6FDpmwnmle3jfyw-mGDoG24rOLPjL/view?usp=sharing
