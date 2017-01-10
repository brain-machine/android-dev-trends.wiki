#### Basic Authetication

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

#### OAuth