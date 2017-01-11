### Configurando o RxJava/RxAndroid

1. Primeiramente adicione a dependência do RxJava (e seu respectivo adapter para o Retrofit):
  ```gradle
  compile "com.squareup.retrofit2:adapter-rxjava:${retrofitLibVersion}"

  // RxJava (by ReactiveX)
  compile 'io.reactivex:rxandroid:1.2.1'
  // Because RxAndroid releases are few and far between, it is recommended you also
  // explicitly depend on RxJava's latest version for bug fixes and new features.
  compile 'io.reactivex:rxjava:1.1.6'
  ```

### Links Úteis

1. [RxAndroid](https://github.com/ReactiveX/RxAndroid)
1. [RxJava](https://github.com/ReactiveX/RxJava)
1. [Party tricks with RxJava, RxAndroid & Retrolambda](https://medium.com/swlh/party-tricks-with-rxjava-rxandroid-retrolambda-1b06ed7cd29c)