Aula onde a biblioteca [Retrofit](https://github.com/square/retrofit) será aplicada no consumo das seguintes API's: [GitHub](https://developer.github.com/v3) e [GitHub Status](https://status.github.com/api). Para isso, as seguintes atividades serão desenvolvidas:

#### Novo Projeto

1. Criar um novo projeto no Android Studio (versão de referência 2.2.3);
2. Entender a estrutura inicial criada pelo IDE;
3. Configurar o usuário global do Git: `git config --global user.name "Venilton"`
4. Configurar o email global do Git: `git config --global user.email falvojr@gmail.com`
5. Versionar o projeto no GitHub:
    5. Criar a chave SSH (Settings -> SSH and GPG keys);
    5. Criar um novo repositório e seguir as instruções de inicialização via SSH (no diretório do projeto):
    5. Substituir seu .gitignore por um gerado via [gitignore.io](www.gitignore.io) (opcional);
    5. `git init`
    5. `git add -A`
    5. `git commit -m "Seu comentário"`
    5. `git remote add origin git@github.com:user/repo.git`
    5. `git push -u origin master`

#### Configurando o Retrofit

Antes de configurar o Retrofit, iremos criar uma nova branch, responsável por toda a implementação relacionada a esse tópico. A ideia é explorar as principais características do versionamento via Git.

`git checkout -b retrofit`