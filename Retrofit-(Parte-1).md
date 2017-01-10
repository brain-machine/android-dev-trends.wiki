Aula onde a biblioteca [Retrofit](https://github.com/square/retrofit) será aplicada no consumo das seguintes API's: [GitHub Status](https://status.github.com/api) e [GitHub](https://developer.github.com/v3). Para isso, as seguintes atividades serão desenvolvidas:

#### Novo Projeto

1. Criar um novo projeto no Android Studio (versão de referência 2.2.3);
2. Entender a estrutura inicial criada pelo IDE;
3. Substituir seu .gitignore por um gerado via [gitignore.io](https://www.gitignore.io) (opcional);
4. Versionar o projeto no GitHub:
    4. Criar a chave SSH (Settings -> SSH and GPG keys);
    4. Criar um novo repositório e seguir as seguintes instruções (no diretório do projeto):
    ```shell
    git init
    git config user.name "Venilton FalvoJr"
    git config user.email falvojr@gmail.com
    git add -A
    git commit -m "Commit inicial"
    git remote add origin git@github.com:falvojr/android-dev-trends.git
    git push -u origin master
    ```

#### Configurando o Retrofit

Antes de configurar o Retrofit, iremos criar uma nova branch, responsável por toda a implementação relacionada a esse tópico. A ideia é explorar as principais características do versionamento via Git.

```shell
git checkout -b retrofit
```

1. Adicionar as dependências do Retrofit no arquivo build.gradle (app-level):

    ```gradle
    compile 'com.squareup.retrofit2:retrofit:2.1.0'
    compile 'com.squareup.retrofit2:converter-gson:2.1.0'
    ```
2. Adicionar a permissão de acesso a Internet no AndroidManifest.xml:

    ```xml
    <uses-permission android:name="android.permission.INTERNET" />
    ```
3. A partir da [GitHub Status API](https://status.github.com/api), criar a entidade `Status.java` considerando o endpoint `GET /api/last-message.json`;
4. O Retrofit interpreta sua API HTTP como uma interface Java. Portanto, configure o endpoint em questão da seguinte maneira:

    ```java
    public interface GitHubStatusApi {

        String BASE_URL = "https://status.github.com/api/";

        @GET("last-message.json")
        Call<Status> lastMessage();
    }
    ```
5. Construir um objeto do tipo Retrofit usando seu respectivo Builder. Além disso, criar a implementação a partir da interface previamente definida:

    ```java
    final Retrofit retrofit = new Retrofit.Builder()
        .addConverterFactory(GsonConverterFactory.create())
        .baseUrl(GitHubStatusApi.BASE_URL)
        .build();

    GitHubStatusApi statusApiImpl = retrofit.create(GitHubStatusApi.class);
    ```

6. Agora é possível realizar chamadas síncronas ou assíncronas aos métodos/endpoints definidos pela interface:

    ```java
    Call<Status> call = statusApiImpl.lastMessage();

    // Sync call syntax
    Status status = call.execute().body();
    
    // Async call syntax
    call.enqueue(new Callback<Status>() {
        @Override
        public void onResponse(Call<Status> call, Response<Status> response) {
            // handle success HTTP request
        }

        @Override
        public void onFailure(Call<Status> call, Throwable t) {
            // handle failure HTTP request
        }
    });
    ```
7. Utilizar o objeto do tipo Response para para verificar o sucesso da chamada e refinar seu tratamento de erros;
8. [Hands On] Como atividade final, adicione em sua interface visual um ImageView e um TextView. Esses componentes devem representar através de diferentes cores o Status da API: `good` (verde), `minor` (laranja, uma delícia de cor) e `major` (vermelho). Além disso, pense em maneiras de melhorar/refatorar sua implementação.

#### Links Úteis

1. [Retrofit](https://square.github.io/retrofit)
2. [Android Dashboard](https://developer.android.com/about/dashboards/index.html?hl=en-US)
3. [Add Multi-Density Vector Graphics](https://developer.android.com/studio/write/vector-asset-studio.html)