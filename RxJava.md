### Configurando o RxJava/RxAndroid

Antes de configurar o RxJava/RxAndroid, iremos criar uma nova branch, responsável por toda a implementação relacionada a esse tópico:

```bash
git checkout -b rxjava
```

1. Primeiramente adicione a dependência do RxJava (e seu respectivo adapter para o Retrofit):
  ```gradle
  compile "com.squareup.retrofit2:adapter-rxjava:${retrofitLibVersion}"

  // RxJava (by ReactiveX)
  compile 'io.reactivex:rxandroid:1.2.1'
  compile 'io.reactivex:rxjava:1.1.6'
  ```

2. Abaixo seguem alguns exemplos estáticos que exploram algumas das features do RxJava:

  ```java
  public static void main(String[] args) {

    // 1. Creates a list
    final List<String> list = Arrays.asList("Android", "Ubuntu", "Mac OS");
    // 2. Creates the Observable
    final Observable<List<String>> listObservable = Observable.just(list);
    // 3. Registers the Observer
    listObservable.subscribe(new Observer<List<String>>() {
      @Override
      public void onCompleted() {}

      @Override
      public void onError(Throwable e) {}

      @Override
      public void onNext(List<String> list) {
        System.out.println(list);
      }
    });

    // Filter even numbers
    Observable.just(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
      .filter(integer -> integer % 2 == 0)
      .subscribe(System.out::println);

    // Iterating with "forEach"
    Observable.just(1, 2, 3, 4, 5, 6, 7, 8, 9, 10)
      .forEach(System.out::println);

    // Group by
    Observable.just(1, 2, 3, 4, 5)
      .groupBy(integer -> integer % 2 == 0)
      .subscribe(grouped -> {
        grouped.toList().subscribe(integers -> {
          String out = integers + " (" + grouped.getKey() + ")"
          System.out.println(out);
        });
      });

    // Take only the first N values emitted
    Observable.just(1, 2, 3, 4, 5)
      .take(2)
      .subscribe(System.out::println);

    // First
    Observable.just(1, 2, 3, 4, 5)
      .first()
      .subscribe(System.out::println);

    // Last
    Observable.just(1, 2, 3, 4, 5)
      .last()
      .subscribe(System.out::println);

    // Map
    Observable.just("Hello world!")
      .map(String::hashCode)
      .subscribe(i -> System.out.println(Integer.toString(i)));

    // Map/Reduce
    Observable.from(Arrays.asList("Hello", "Streams", "Not")).
      filter(s -> s.contains("e")).
      map(String::toUpperCase).
      reduce(new StringBuilder(), StringBuilder::append).
      subscribe(System.out::print, e -> {}, () -> System.out.println("!"));

  }
  ```

### Links Úteis

1. [RxAndroid](https://github.com/ReactiveX/RxAndroid)
1. [RxJava](https://github.com/ReactiveX/RxJava)
1. [RxBinding](https://github.com/JakeWharton/RxBinding)
1. [RxLifecycle](https://github.com/trello/RxLifecycle)
1. [Programação Funcional Reativa no Android com RxJava/RxAndroid](https://www.infoq.com/br/presentations/programacao-funcional-reativa-rxjava)
1. [Party tricks with RxJava, RxAndroid & Retrolambda](https://medium.com/swlh/party-tricks-with-rxjava-rxandroid-retrolambda-1b06ed7cd29c)