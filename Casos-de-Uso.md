# Casos de Uso Resumidos

## 1. **Criar Conta de Usuário**
   - Ator: Usuário
   - Descrição: Um usuário pode criar uma conta fornecendo informações básicas, como nome, e-mail e senha.

## 2. **Visualizar Lista de Competições**
   - Ator: Usuário
   - Descrição: Um usuário pode ver uma lista resumida de competições disponíveis, incluindo o nome e a descrição de cada competição.

## 3. **Registrar Resultado da Partida**
   - Ator: Administrador
   - Descrição: O administrador pode registrar rapidamente o resultado de uma partida, incluindo o placar final e o momento da pontuação.

## 4. **Editar Perfil de Usuário**
   - Ator: Usuário
   - Descrição: Um usuário pode editar seu perfil, incluindo nome, e-mail, avatar e senha.

# Casos de uso informais

## 5. **Criar Competição:**

- **Ator:** Administrador

- **Descrição:** Um administrador, que possui privilégios especiais na aplicação, pode criar uma nova competição. Para fazer isso, o administrador acessa o painel de administração, onde encontra a opção "Criar Competição". Ele preenche os campos obrigatórios, como nome, descrição, forma de competição (por exemplo, mata-mata, pontos corridos) e premiação. Após confirmar os detalhes, a competição é criada e listada na plataforma, tornando-se visível para os usuários.

## 6. **Visualizar Detalhes da Partida:**

- **Ator:** Usuário

- **Descrição:** Um usuário, interessado em acompanhar os detalhes de uma partida específica, navega pela aplicação até a seção de "Partidas Agendadas" ou "Partidas Realizadas". Ao selecionar uma partida de seu interesse, ele acessa uma página detalhada da partida. Nessa página, o usuário encontra informações como data, horário, local da partida, bem como estatísticas de jogadores, placar final e um registro dos momentos em que ocorreram os pontos. Isso permite que os fãs e espectadores fiquem informados sobre o desempenho das equipes e jogadores.

## 7. **Organizar Sorteio de Grupos:**

- **Ator:** Administrador

- **Descrição:** Um administrador, responsável pela organização da competição, realiza o sorteio automático dos grupos. Ele acessa a ferramenta de sorteio no painel de administração e configura as regras de distribuição dos times em grupos. O sistema então gera aleatoriamente a composição dos grupos, garantindo que as equipes sejam distribuídas de maneira justa. Após o sorteio, o administrador pode revisar e ajustar os grupos, se necessário, antes de finalizar a configuração da competição.

## 8. **Excluir Conta de Usuário:**

- **Ator:** Usuário

- **Descrição:** Um usuário que deseja encerrar sua participação na plataforma tem a opção de solicitar a exclusão permanente de sua conta. Para fazer isso, o usuário acessa suas configurações de perfil e encontra a opção "Excluir Conta". Ao selecionar essa opção, ele é solicitado a confirmar a exclusão, pois isso resultará na remoção completa de todos os dados associados à sua conta, incluindo informações de perfil, histórico de partidas e competições. Após a confirmação, a conta é excluída e o usuário é desconectado permanentemente da aplicação.

# Casos de Uso Completos

## 9. Remover Conta de Usuário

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


Aqui está um exemplo de caso de uso para o sorteio de times em uma partida em um sistema:

## 10.Sortear Times para uma Partida

**Escopo:** Sistema de Gerenciamento de Competição Esportiva

**Nível:** Objetivo do Usuário

**Ator Principal:** Administrador

**Interessados e Interesses:**
- Administrador: Deseja realizar o sorteio justo dos times que participarão de uma partida.
- Times Participantes: Esperam ser sorteados de maneira justa e aleatória para as partidas.

**Pré-condições:**
- O administrador deve estar autenticado no sistema.
- A partida deve estar agendada e pronta para o sorteio.
- Os times participantes devem estar registrados no sistema.

**Garantia de Sucesso:**
- Os times são sorteados de forma justa e aleatória para a partida.

**Cenário de Sucesso Principal:**
1. O administrador acessa o painel de administração.
2. O administrador seleciona a opção "Sortear Times para Partida".
3. O sistema lista todas as partidas disponíveis para sorteio.
4. O administrador seleciona o campeonato para a qual deseja realizar o sorteio.
5. O sistema verifica a lista de times participantes registrados para a partida.
6. O sistema realiza o sorteio aleatório dos times de acordo com as regras definidas.

**Extensões:**
- Se ocorrerem problemas técnicos durante o sorteio, o sistema exibe uma mensagem de erro e permite que o administrador tente o sorteio novamente.

**Requisitos Especiais:**
- O sorteio deve ser realizado de maneira verdadeiramente aleatória e justa, sem viés ou manipulação.

**Lista de Variantes Tecnológicas e de Dados:**
- O sistema deve ser capaz de gerar números aleatórios ou usar um algoritmo confiável para garantir o sorteio justo.

**Métodos de Entrada e Saída e Formatos de Dados Variáveis:**
- Entrada: Seleção da partida para sorteio.
- Saída: Times sorteados.

**Frequência de Ocorrência:**
- A frequência de ocorrência deste caso de uso depende do agendamento de partidas e da necessidade de realizar sorteios para determinar os times participantes. Geralmente, isso ocorre antes do início de cada partida.

Aqui está um exemplo de caso de uso para a edição de um time já cadastrado em um sistema:

## 11. Editar Dados de Time

**Escopo:** Sistema de Gerenciamento de Times

**Nível:** Objetivo do Usuário

**Ator Principal:** Usuario

**Interessados e Interesses:**
- Usuario: Deseja atualizar as informações do time, incluindo nome, imagem do escudo, abreviação e lista de competidores.

**Pré-condições:**
- O Usuario deve estar autenticado no sistema.
- O time que deseja editar deve estar cadastrado no sistema.

**Garantia de Sucesso:**
- As informações do time são atualizadas com sucesso no sistema.
- As informações do time refletidas no sistema estão precisas e em conformidade com as políticas do sistema.

**Cenário de Sucesso Principal:**
1. O Usuario acessa seu painel de controle.
2. O Usuario seleciona a opção "Editar Dados do Time".
3. O sistema exibe um formulário com os dados atuais do time, incluindo nome, imagem do escudo, abreviação e lista de competidores.
4. O Usuario faz as edições desejadas nos campos relevantes.
5. O Usuario envia as alterações ao sistema.
6. O sistema verifica as informações atualizadas e as salva no banco de dados.
7. O sistema exibe uma mensagem de confirmação informando que as alterações foram bem-sucedidas.

**Extensões:**
- Se ocorrerem erros durante a edição, como dados inválidos ou falta de permissão, o sistema exibe uma mensagem de erro e impede a atualização.

**Requisitos Especiais:**
- O sistema deve garantir que a imagem do escudo do time seja formatada corretamente e tenha um tamanho aceitável.
- As atualizações devem ser refletidas em todas as instâncias relevantes do sistema, como páginas de perfil do time e listagens de competições.

**Lista de Variantes Tecnológicas e de Dados:**
- O sistema deve ser capaz de processar as atualizações de dados do time e armazená-las com segurança no banco de dados.

**Métodos de Entrada e Saída e Formatos de Dados Variáveis:**
- Entrada: Dados atualizados do time, como nome, imagem do escudo, abreviação e lista de competidores.
- Saída: Mensagem de confirmação ou mensagem de erro.

**Frequência de Ocorrência:**
- A frequência de ocorrência deste caso de uso depende da necessidade de atualizar informações do time, como mudanças na lista de competidores ou na imagem do escudo. Geralmente, os times podem precisar editar suas informações periodicamente.

Claro, aqui está um exemplo de caso de uso para a filtragem de times no momento do cadastro de um campeonato por um usuário autenticado:

## 12.Filtrar Times para o Cadastro de Campeonato

**Escopo:** Sistema de Gerenciamento de Campeonatos

**Nível:** Objetivo do Usuário

**Ator Principal:** Usuário Autenticado (Organizador do Campeonato)

**Interessados e Interesses:**
- Usuário Autenticado: Deseja selecionar os times que participarão do campeonato a ser criado.

**Pré-condições:**
- O usuário autenticado deve estar logado no sistema.
- O sistema deve conter uma lista de times disponíveis para o cadastro no campeonato.

**Garantia de Sucesso:**
- O usuário autenticado seleciona os times desejados para o campeonato.
- A lista de times selecionados é registrada com sucesso para o campeonato.

**Cenário de Sucesso Principal:**
1. O usuário autenticado acessa a página de criação de um novo campeonato.
2. O sistema lista todos os times disponíveis para o cadastro.
3. O usuário autenticado utiliza opções de filtragem, como esporte, região geográfica, classificação ou outros critérios, para reduzir a lista de times exibidos.
4. O usuário autenticado marca os times desejados para o campeonato.
5. O sistema registra os times selecionados para o campeonato.
6. O usuário autenticado continua o processo de criação do campeonato, fornecendo outras informações necessárias, como datas, formato e regras.
7. O campeonato é criado com os times selecionados.

**Extensões:**
- Se o usuário autenticado não encontrar os times desejados na lista ou os critérios de filtragem não produzirem resultados, o sistema deve informar ao usuário que nenhum time atende aos critérios selecionados.

**Requisitos Especiais:**
- O sistema deve ser capaz de suportar a filtragem eficiente de times com base em diversos critérios, dependendo das necessidades do usuário organizador do campeonato.
- A interface do usuário deve ser intuitiva e amigável, facilitando a seleção e a filtragem dos times.

**Lista de Variantes Tecnológicas e de Dados:**
- O sistema deve ser capaz de lidar com grandes listas de times e aplicar filtragens eficientes em tempo real.

**Métodos de Entrada e Saída e Formatos de Dados Variáveis:**
- Entrada: Critérios de filtragem selecionados pelo usuário e seleção dos times desejados.
- Saída: Lista dos times selecionados para o campeonato.

**Frequência de Ocorrência:**
- A frequência de ocorrência deste caso de uso depende da criação de novos campeonatos pelos usuários organizadores. Isso pode acontecer com frequência variável, dependendo da dinâmica do sistema.