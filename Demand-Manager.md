Demand Manager é uma aplicação web focada para o gerenciamento de demandas diárias para qualquer tipo de equipe.
Neste sistemas teremos 2 tipos de usuários, sendo eles: admin(líder da equipe) e usuários(membros da equipe). Tanto o admin quanto os usuários precisarão fazer login no sistema(com email e password), e ambos terão acessos a telas restritas na sistema, como por exemplo telas para gerenciar todas as atividades no caso do admin e telas para gerenciar as próprias atividades no caso do usuários.
O sistema conta com um CRUD de atividades, sendo o principal responsável por isso o admin, que poderá criar uma atividade com os seguintes campos:
* Membros responsáveis pela atividade(select):
   - validar se foi selecionado ao menos 1 usuário válido.
* Data a ser realizada (input date):
  - validar se a data não é retroativa, só serão permitidas datas atuais e futuras.
* Título e descrição (input text);
  - validar se há algo no campo título e mais de 10 caracteres na descrição.
* Anexos (input file);
  - validar se o tipo é png ou jpeg.
* Status da atividade (input radio).
  - no momento da criação será setado um valor default "Em aberto", no edit será verificado se é "Em aberto", "Em andamento", "Finalizada"

Na perspectiva do admin, os campos supracitados serão utilizados tanto para create quanto para edit. O admin também poderá visualizar todas as atividades e excluir qualquer atividade(independente de qualquer que seja o estado da atividade).
Na perspectiva do usuário, ele poderá apenas visualizar as atividades destinadas a ele e alterar o status da atividade entre "Em aberto", "Em andamento" ou "Finalizada".

O sistema contará com uma relação 1xN tendo em vista que uma atividade estará vinculada a apenas um status e um status estará vinculado a várias atividades. A definição de status se dá de duas formas, sendo a primeira por cada usuário decidindo o status que cada atividade está para ele mesmo, e outra forma será o status da atividade levando em consideração o status de todos os membros da equipe, por exemplo, se a atividade foi destinada ao usuarioA e ao usuarioB e para ambos o status é "Em aberto", então o status será geral será "Em aberto"; se o status para algum dos usuários já é em "Em andamento" ou "Finalizada, então o status geral será "Em andamento"; se o status para ambos é "Finalizada", então o status geral é "Finalizada"
Também contará com uma relação NxN tendo em vista que uma atividade pode estar vinculada a vários usuários e um usuário pode estar vinculado a várias atividades.




https://drive.google.com/file/d/1A3_8-BgEywu-ZDnJsTMnc5pjJ2hUDUXl/view?usp=sharing