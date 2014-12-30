## RxEvent&lt;T&gt;

* [RxObservable&lt;T&gt;][rxobservable_java]
  * [RxEvent&lt;T&gt;][rxevent_java]


### Instantiation

```java

RxEvent<String> onNameChanged = RxEvent.create();

```

### Publish and subscribe of value

```java

RxEvent<String> onNameChanged = RxEvent.create();

//Event can be converted to Observable<T>
Observable<String> nameObservable  = onNameChanged.asObservable();
nameObservable.subscribe(new Action1<String>() {
  @Override
  public void onNext(String name) {
    System.out.println(name);
  }
});

onNameChanged.post("ogaclejapan");
//If subscribe to the Observable<T> will be notified of the post value.
//nameObservable.subscribe(action) -> "ogaclejapan"

```


### Synchronization of event

```java

//Can be used to link the value from other RxEvent<T> and Observable<T>
RxEvent<String> onNameChanged = RxEvent.create();
RxEvent<String> onOtherNameChanged = RxEvent.create();

onNameChanged.bind(onOtherNameChanged);

onOtherNameChanged.post("rxbinding");
//If subscribe to the Observable<T> will be notified of the post value.
//onNameChanged.asObservable().subscribe(action) -> "ogaclejapan"

onOtherNameChanged.bind(Observable.just("github"));
//If subscribe to the Observable<T> will be notified of the post value.
//onNameChanged.asObservable().subscribe(action) -> "github"
  

//Can convert by using the Func1<T, R> in different types
RxEvent<Date> date = RxEvent.create();
onNameChanged.bind(date, new Func1<Date, String>() {
  @Override
  public String call(Date d) {
    SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
    return sdf.format(d);
  }
});

date.post(new Date());
//If subscribe to the Observable<T> will be notified of the post value.
//onNameChanged.asObservable().subscribe(action) -> e.g. "2014-12-22"

```

### RxEvent vs RxProperty

RxEvent does not hold the value.
So, the difference appears when you subscribe.

```java

RxProperty<String> property = RxProperty.create();
RxEvent<String> event = RxEvent.create();

property.set("ogaclejapan");
event.post("ogaclejapan");

Action1<String> printlnAction = new Action1<String>() {
  @Override
  public void call(String s) {
    System.out.println(s);
  }
};

property.asObservable().subscribe(printlnAction); // -> "ogaclejapan"
event.asObservable().subscribe(printlnAction); // Action is not called

```


[rxobservable_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxObservable.java
[rxevent_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxEvent.java
