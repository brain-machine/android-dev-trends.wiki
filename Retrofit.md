Aula onde a biblioteca [Retrofit](https://github.com/square/retrofit) será aplicada no consumo das seguintes API's: [GitHub](https://developer.github.com/v3) e [GitHub Status](https://status.github.com/api). Para isso, as seguintes atividades serão desenvolvidas:

1. Criar um novo projeto no Android Studio (versão de referência 2.2.3);
2. Entender a estrutura inicial criada pelo IDE;
3. Versionar o projeto no GitHub:
    3. Configurar o usuário global: `$ git config --global user.name "Venilton FalvoJr"`
    3. Configurar o email global: `$ git config --global user.email falvojr@gmail.com`
    3. Criar a chave SSH (Settings -> SSH and GPG keys);
    3. Criar um novo repositório e seguir as instruções de inicialização via SSH;
    3. Inicializar o git na raiz do projeto: `git init`
    3. Substituir seu .gitignore por um gerado via [gitignore.io](www.gitignore.io);
    3. Adicionar todos os arquivos ao índice do Git: `git add -A`
    3. Comitar suas alterações: `git commit -m "Seu comentário"`
    3. Associar o repositório remoto ao seu diretório local: `git remote add origin git@github.com:user/repo.git`
    3. Atualizar o repositório remoto: `git push -u origin master`