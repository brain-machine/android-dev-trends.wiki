#### Basic Authetication

1. Dando continuidade às atividades desenvolvidas na [Parte 1](https://github.com/brain-machine/android-dev-trends/wiki/Retrofit-(Parte-1)), incluir dois EditText's e um Button ao seu layout. Para que os padrões de visuais sejam seguidos, adicione a dependência da [Design Support Library](https://developer.android.com/topic/libraries/support-library/features.html#design) em seu build.gradle (app-level). Com isso, será possível utilizar o conceito de _Floating Labels_ em seus campos de texto.

    ```xml
    compile "com.android.support:design:${supportLibVersion}"
    ```

    ```xml
    <android.support.design.widget.TextInputLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content">

        <EditText
            android:id="@+id/etPassword"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="@string/txt_password"
            android:inputType="textPassword" />
    </android.support.design.widget.TextInputLayout>
    ```

#### OAuth