# Casos de Uso Resumidos

1. **Criar Conta de Usuário**
   - Ator: Usuário
   - Descrição: Um usuário pode criar uma conta fornecendo informações básicas, como nome, e-mail e senha.

2. **Visualizar Lista de Competições**
   - Ator: Usuário
   - Descrição: Um usuário pode ver uma lista resumida de competições disponíveis, incluindo o nome e a descrição de cada competição.

3. **Registrar Resultado da Partida**
   - Ator: Administrador
   - Descrição: O administrador pode registrar rapidamente o resultado de uma partida, incluindo o placar final e o momento da pontuação.

4. **Editar Perfil de Usuário**
   - Ator: Usuário
   - Descrição: Um usuário pode editar seu perfil, incluindo nome, e-mail, avatar e senha.

# Casos de uso informais

**Criar Competição:**

**Ator:** Administrador

**Descrição:** Um administrador, que possui privilégios especiais na aplicação, pode criar uma nova competição. Para fazer isso, o administrador acessa o painel de administração, onde encontra a opção "Criar Competição". Ele preenche os campos obrigatórios, como nome, descrição, forma de competição (por exemplo, mata-mata, pontos corridos) e premiação. Após confirmar os detalhes, a competição é criada e listada na plataforma, tornando-se visível para os usuários.

**Visualizar Detalhes da Partida:**

**Ator:** Usuário

**Descrição:** Um usuário, interessado em acompanhar os detalhes de uma partida específica, navega pela aplicação até a seção de "Partidas Agendadas" ou "Partidas Realizadas". Ao selecionar uma partida de seu interesse, ele acessa uma página detalhada da partida. Nessa página, o usuário encontra informações como data, horário, local da partida, bem como estatísticas de jogadores, placar final e um registro dos momentos em que ocorreram os pontos. Isso permite que os fãs e espectadores fiquem informados sobre o desempenho das equipes e jogadores.

**Organizar Sorteio de Grupos:**

**Ator:** Administrador

**Descrição:** Um administrador, responsável pela organização da competição, realiza o sorteio automático dos grupos. Ele acessa a ferramenta de sorteio no painel de administração e configura as regras de distribuição dos times em grupos. O sistema então gera aleatoriamente a composição dos grupos, garantindo que as equipes sejam distribuídas de maneira justa. Após o sorteio, o administrador pode revisar e ajustar os grupos, se necessário, antes de finalizar a configuração da competição.

**Excluir Conta de Usuário:**

**Ator:** Usuário

**Descrição:** Um usuário que deseja encerrar sua participação na plataforma tem a opção de solicitar a exclusão permanente de sua conta. Para fazer isso, o usuário acessa suas configurações de perfil e encontra a opção "Excluir Conta". Ao selecionar essa opção, ele é solicitado a confirmar a exclusão, pois isso resultará na remoção completa de todos os dados associados à sua conta, incluindo informações de perfil, histórico de partidas e competições. Após a confirmação, a conta é excluída e o usuário é desconectado permanentemente da aplicação.

# Casos de Uso Completos

**Nome do Caso de Uso:** Remover Conta de Usuário

**Escopo:** Sistema de Gerenciamento de Contas

**Nível:** Objetivo do Usuário

**Ator Principal:** Usuário

**Interessados e Interesses:**
- Usuário: Deseja remover permanentemente sua conta no sistema.
- Administradores: Precisam garantir que a solicitação de remoção seja autêntica e que todas as informações associadas à conta do usuário sejam devidamente excluídas.

**Pré-condições:**
- O usuário deve estar autenticado no sistema.
- O usuário deve confirmar sua intenção de remover a conta.

**Garantia de Sucesso:**
- A conta do usuário é permanentemente removida do sistema.
- Todas as informações associadas à conta do usuário, incluindo dados pessoais e histórico de atividades, são excluídas de forma segura.

**Cenário de Sucesso Principal:**
1. O usuário acessa suas configurações de perfil.
2. O usuário encontra a opção "Remover Conta" e seleciona essa opção.
3. O sistema exibe uma mensagem de confirmação para garantir que o usuário realmente deseja excluir sua conta.
4. O usuário confirma sua intenção de remover a conta.
5. O sistema verifica a autenticidade da solicitação e a confirmação do usuário.
6. O sistema remove permanentemente a conta do usuário e todas as informações associadas.

**Extensões:**
- Se o sistema não conseguir verificar a autenticidade da solicitação ou encontrar problemas técnicos durante a remoção, ele exibe uma mensagem de erro e não remove a conta. O usuário é instruído a entrar em contato com o suporte.

**Requisitos Especiais:**
- A remoção de contas deve ser realizada de acordo com as regulamentações de privacidade de dados, garantindo a exclusão segura e definitiva de informações pessoais.

**Lista de Variantes Tecnológicas e de Dados:**
- Os dados da conta do usuário, incluindo informações pessoais, histórico de atividades e preferências, devem ser excluídos de todas as bases de dados e backups.

**Métodos de Entrada e Saída e Formatos de Dados Variáveis:**
- Entrada: Confirmação da intenção do usuário.
- Saída: Mensagem de sucesso ou mensagem de erro.

**Frequência de Ocorrência:**
- A frequência de ocorrência deste caso de uso depende das solicitações dos usuários para removerem suas contas.

**Diversos:**
- Certifique-se de que o processo de remoção de conta seja reversível apenas mediante uma ação explícita do usuário, para evitar exclusões acidentais.
