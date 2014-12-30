## RxProperty&lt;T&gt;

* [RxObservable&lt;T&gt;][rxobservable_java]
  * [RxReadOnlyProperty&lt;T&gt;][rxreadonlyproperty_java]
    * [RxProperty&lt;T&gt;][rxproperty_java]

### Instantiation

```java

RxProperty<String> name = RxProperty.create();

//Define the initial value
RxProperty<String> name = RxProperty.of("ogaclejapan");

//RxProperty<T> can be converted to RxReadOnlyProperty<T>
RxReadOnlyProperty<String> notWritableName = name;

```

### Reference and update of value

```java

RxProperty<String> name = RxProperty.of("ogaclejapan");

//Property can be converted to Observable<T>
Observable<String> nameObservable  = name.asObservable();
nameObservable.subscribe(new Action1<String>() {
  @Override
  public void onNext(String s) {
    System.out.println(s); // -> "ogaclejapan"
  }
});


//Can also get the value in the synchronous method
System.out.println(name.get()); // -> "ogaclejapan"


//Update the value
name.set("rxbinding");
//If subscribe to the Observable<T> will be notified of the change value.
//nameObservable.subscribe(action) -> "rxbinding"


//Synchronous method you can get the latest values If you call again
System.out.println(name.get()); //-> "rxbinding"

```

_Note: `get` method will blocking the process until it is `set` when the value does not exist._

### Synchronization of property

```java

//Can be used to link the value from other RxProperty<T> and Observable<T>
RxProperty<String> name = RxProperty.of("ogaclejapan");
RxProperty<String> otherName = RxProperty.create();

name.bind(otherName);
System.out.println(name.get()); //-> "ogaclejapan" 

otherName.set("rxbinding");
System.out.println(name.get()); //-> "rxbinding" 

otherName.bind(Observable.just("github"));
System.out.println(name.get()); //-> "github" 


//Can convert by using the Func1<T, R> in different types
RxProperty<String> dateString = RxProperty.create();
RxProperty<Date> date = RxProperty.create();
dateString.bind(date, new Func1<Date, String>() {
  @Override
  public String call(Date d) {
    SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
    return sdf.format(d); 
  }
});


date.set(new Date());
System.out.println(dateString.get()); //-> e.g. "2014-12-22" 

```

[rxobservable_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxObservable.java
[rxreadonlyproperty_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxReadOnlyProperty.java
[rxproperty_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxProperty.java