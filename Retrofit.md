Aula onde a biblioteca [Retrofit](https://github.com/square/retrofit) será aplicada no consumo das seguintes API's: [GitHub Status](https://status.github.com/api) e [GitHub](https://developer.github.com/v3). Para isso, as seguintes atividades serão desenvolvidas:

#### Novo Projeto

1. Criar um novo projeto no Android Studio (versão de referência 2.2.3);
2. Entender a estrutura inicial criada pelo IDE;
3. Configurar o usuário global do Git: `git config --global user.name "Venilton"`
4. Configurar o email global do Git: `git config --global user.email falvojr@gmail.com`
5. Substituir seu .gitignore por um gerado via [gitignore.io](www.gitignore.io) (opcional);
6. Versionar o projeto no GitHub:
    6. Criar a chave SSH (Settings -> SSH and GPG keys);
    6. Criar um novo repositório e seguir as instruções via SSH (no diretório do projeto):
    ```
    git init
    git add -A
    git commit -m "Commit inicial"
    git remote add origin git@github.com:falvojr/android-dev-trends.git
    git push -u origin master
    ```

#### Configurando o Retrofit

Antes de configurar o Retrofit, iremos criar uma nova branch, responsável por toda a implementação relacionada a esse tópico. A ideia é explorar as principais características do versionamento via Git.

`git checkout -b retrofit`