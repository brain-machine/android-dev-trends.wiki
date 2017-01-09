Aula onde a biblioteca [Retrofit](https://github.com/square/retrofit) será aplicada no consumo das seguintes API's: [GitHub](https://developer.github.com/v3) e [GitHub Status](https://status.github.com/api). Para isso, as seguintes atividades serão desenvolvidas:

#### Novo Projeto

1. Criar um novo projeto no Android Studio (versão de referência 2.2.3);
2. Entender a estrutura inicial criada pelo IDE;
3. Configurar o usuário global do Git: `$ git config --global user.name "Venilton"`
4. Configurar o email global do Git: `$ git config --global user.email falvojr@gmail.com`
5. Versionar o projeto no GitHub:
    5. Criar a chave SSH (Settings -> SSH and GPG keys);
    5. Criar um novo repositório e seguir as instruções de inicialização via SSH;
    5. Inicializar o git na raiz do projeto: `git init`
    5. Substituir seu .gitignore por um gerado via [gitignore.io](www.gitignore.io);
    5. Adicionar todos os arquivos ao índice do Git: `git add -A`
    5. Comitar suas alterações: `git commit -m "Seu comentário"`
    5. Associar o repositório remoto ao seu diretório local: `git remote add origin git@github.com:user/repo.git`
    5. Atualizar o repositório remoto: `git push -u origin master`

#### Configurando o Retrofit

Antes de configurar o Retrofit, iremos criar uma nova branch (`git checkout -b retrofit`), responsável por toda a implementação relacionada a esse tópico. A ideia é explorar as principais características do versionamento via Git.