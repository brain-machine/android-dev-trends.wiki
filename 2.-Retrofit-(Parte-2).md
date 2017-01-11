### Basic Authetication

1. Dando continuidade às atividades desenvolvidas na [Parte 1](https://github.com/brain-machine/android-dev-trends/wiki/Retrofit-(Parte-1)), incluir dois EditText's e um Button ao seu layout. Para que os padrões de visuais sejam seguidos, adicione a dependência da [Design Support Library](https://developer.android.com/topic/libraries/support-library/features.html#design) em seu build.gradle (app-level). Com isso, será possível utilizar o conceito de _Floating Labels_ em seus campos de texto.

    ```xml
    compile "com.android.support:design:${supportLibVersion}"
    ```

    ```xml
    <android.support.design.widget.TextInputLayout
        android:id="@+id/tilUsername"
        android:layout_width="match_parent"
        android:hint="@string/txt_username"
        android:layout_height="wrap_content">

        <android.support.design.widget.TextInputEditText
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:inputType="text" />
    </android.support.design.widget.TextInputLayout>
    ```
2. [Hands On] Realizar os _binds_ dos componentes criados em sua respectiva Activity;
3. [Hands On] Adicionar um _listener_ de click no botão criado;
4. [Hands On] Validar a obrigatoriedade dos dois campos de texto criados;
5. [Hands On] Fazer a internacionalização (i18n) das strings para Português do Brasil;
6. [Hands On] A partir da [GitHub API](https://developer.github.com/v3/), criar a entidade User.java (somente com o atributo login por enquanto) considerando o endpoint [`GET /user`](https://developer.github.com/v3/auth/#basic-authentication);
7. [Hands On] Criar uma nova interface Java com a `BASE_URL` e endpoint em questão;
8. [Hands On] Consumir o endpoint `GET /user`, passando o _Header_ de autorização usando _Basic Authetication_:

  ```http
  Authorization: Basic HASH_BASE64
  ```
  8. O hash _**Base64**_ deve ser gerado a partir da string "**_username_**:**_password_**", onde _username_ e _password_ representam o usuário e senha digitados. Com isso sua credencial ficará parecida com isso: `Basic aHR0cHdhdGNoOmY=`;
  8. Para adicionar o _Header_ de autorização em seu endpoint, basta adicionar um parâmetro do tipo String (que representará sua credencial) e anotá-lo com `@Header("Authorization")`. Outra alternativa interessante é utilizar um `Interceptor`, como [neste artigo](https://futurestud.io/tutorials/android-basic-authentication-with-retrofit);
  8. Finalmente, para gerar sua credencial _Basic Authetication_ use o método útil `Credentials.basic(username, password)`.
9. [Hands On] Por fim, realize o tratamento dos erros utilizando a estrutura de callback do Retrofit e, em caso de sucesso, armazene a credencial utilizada através de [SharedPreferences](https://developer.android.com/training/basics/data-storage/shared-preferences.html).

### OAuth

1. [Hands On] Para a autenticação via OAuth, adicione outro botão em seu layout;
2. [Hands On] Realizar o _bind_ e adicionar seu respectivo fluxo de click;
3. Antes de continuar, é necessário [Registrar uma nova Aplicação OAuth em seu GitHub](https://github.com/settings/developers);
4. O passo anterior deve gerar um Client ID e um Client Secret, os quais iremos registrar em nosso arquivo de strings, além do _host_ e _schema_ de sua "Authorization callback URL":

  ```xml
  <string name="oauth_client_id">CLIENT_ID</string>
  <string name="oauth_client_secret">CLIENT_SECRET</string>
  <string name="oauth_host">brainmachine.io</string>
  <string name="oauth_schema">http</string>
  ```
5. Nessa estratégia, o processo de autorização terá dois passos, ambos executados em uma nova URL base. Por isso, prepare uma nova interface para a [API OAuth do GitHub](https://developer.github.com/v3/oauth/):

  ```java
  public interface GitHubOAuthApi {
    String BASE_URL = "https://github.com/login/oauth/";
  }
  ```
6. Para que seu App tenha a capacidade de interceptar a URL de callback cadastrada, adicione os seguintes elementos na tag _intent-filter_ de sua activity no AndroidManifest.xml:

  ```xml
  <!-- OAuth Intent Filters -->
  <action android:name="android.intent.action.VIEW" />
  <category android:name="android.intent.category.DEFAULT" />
  <category android:name="android.intent.category.BROWSABLE" />
  <data android:host="@string/oauth_host" android:scheme="@string/oauth_schema" />
  ```
7. No evento de click do seu novo botão, adicione o seguinte código:

  ```java
  final String baseUrl = GitHubOAuthApi.BASE_URL + "authorize";
  final String clientId = getString(R.string.oauth_client_id);
  final String redirectUri = this.getOAuthRedirectUri();
  final Uri uri = Uri.parse(baseUrl + "?client_id=" + clientId + "&redirect_uri=" + redirectUri)
  Intent intent = new Intent(Intent.ACTION_VIEW, uri);
  startActivity(intent);
  ```

 ```java
  private String getOAuthRedirectUri() {
    return getString(R.string.oauth_schema) + "://" + getString(R.string.oauth_host);
  }
  ```
8. Adicionar a chamada ao seguinte código no método onResume de sua activity. Ele será chamado no momento em que o browser redirecionar para a URL de callback:

  ```java
  private void processOAuthRedirectUri() {
    // Os intent-filter's permitem a interação com o ACTION_VIEW
    final Uri uri = getIntent().getData();
    if (uri != null && uri.toString().startsWith(this.getOAuthRedirectUri())) {
      String code = uri.getQueryParameter("code");
      if (code != null) {
        //TODO Pegar o access token (Client ID, Client Secret e Code)
      } else if (uri.getQueryParameter("error") != null) {
        //TODO Tratar erro
      }
      // Limpar os dados para evitar chamadas múltiplas
      getIntent().setData(null);
    }
  }
  ```
9. A partir da [GitHub OAuth API](https://developer.github.com/v3/oauth/), criar a entidade AccessToken.java  considerando o endpoint [`POST /access_token`](https://developer.github.com/v3/oauth/#2-github-redirects-back-to-your-site):

  ```java
  public class AccessToken {
    public String access_token;
    public String token_type;

    public String getAuthCredential() {
        final char firstChar = token_type.charAt(0);
        if (!Character.isUpperCase(firstChar)) {
            final String first = Character.toString(firstChar).toUpperCase();
            token_type = first + token_type.substring(1);
        }
        return token_type + " " + access_token;
    }
  }
  ```

10. Adicionar o endpoint responsável por recuperar o token de acesso em sua interface:

  ```java
  @Headers({"Accept: application/json"})
  @FormUrlEncoded
  @POST("access_token")
  Call<AccessToken> accessToken(
    @Field("client_id") String clientId,
    @Field("client_secret") String clientSecret,
    @Field("code") String code);
  ```
11. [Hands On] Por fim, realize o tratamento dos erros utilizando a estrutura de callback do Retrofit e, em caso de sucesso, armazene a credencial obtida pelo objeto AccessToken reaproveitando a SharedPreference utilizada anteriormente. Isso garantirá que nossa aplicação se autorize independentemente da estratégia de autenticação, pois o _Header_ `Authorization` enviará a credencial de acordo com a SharedPreference armazenada: `Basic HASH_BASE64` ou `Bearer TOKEN_OAUTH`.

### Extras

+ [Retrolambda](https://medium.com/android-dev-br/configurando-retrolambda-no-android-74f4a631c286)
+ [Butter Knife](http://jakewharton.github.io/butterknife/)
+ [Adding and Handling Actions](https://developer.android.com/training/appbar/actions.html)
+ [How to make phone call using intent in android?](http://stackoverflow.com/questions/4275678/how-to-make-phone-call-using-intent-in-android)

### Links Úteis

1. [Basic Athentication](https://futurestud.io/tutorials/android-basic-authentication-with-retrofit)
1. [Token Authentication](https://futurestud.io/tutorials/retrofit-token-authentication-on-android)
3. [OAuth](https://futurestud.io/tutorials/oauth-2-on-android-with-retrofit)