## RxProperty&lt;T&gt;

* [RxObservable&lt;T&gt;][rxobservable_java]
  * [RxReadOnlyProperty&lt;T&gt;][rxreadonlyproperty_java]
    * [RxProperty&lt;T&gt;][rxproperty_java]

### Instantiation

```java

RxProperty<String> mName = RxProperty.create();

//Define the initial value
RxProperty<String> mName = RxProperty.of("ogaclejapan");

//RxProperty<T> can be converted to RxReadOnlyProperty<T>
RxReadOnlyProperty<String> mNotWritableName = mName;

```

### Reference and update of value

```java

RxProperty<String> mName = RxProperty.of("ogaclejapan");

//Property can be converted to Observable<T>
Observable<String> nameObservable  = mName.asObservable();
nameObservable.subscribe(new Action1<String>() {
  @Override
  public void onNext(String name) {
    System.out.println(name); // -> "ogaclejapan"
  }
});


//Can also get the value in the synchronous method
String name = mName.get();
System.out.println(name); // -> "ogaclejapan"


//Update the value
mName.set("rxbinding");
//If subscribe to the Observable<T> will be notified of the change value.
//nameObservable.subscribe(action) -> "rxbinding"


//Synchronous method you can get the latest values If you call again
System.out.println(mName.get()); //-> "rxbinding"

```

_Note: `get` method will blocking the process until it is `set` when the value does not exist._

### Synchronization of property

```java

//Can be used to link the value from other RxProperty<T> and Observable<T>
RxProperty<String> mName = RxProperty.of("ogaclejapan");
RxProperty<String> mOtherName = RxProperty.create();

mName.bind(mOtherName);
System.out.println(mName.get()); //-> "ogaclejapan" 

mOtherName.set("rxbinding");
System.out.println(mName.get()); //-> "rxbinding" 

mOtherName.bind(Observable.just("github"));
System.out.println(mName.get()); //-> "github" 


//Can convert by using the Func1<T, R> in different types
RxProperty<String> mDateString = RxProperty.create();
RxProperty<Date> mDate = RxProperty.create();
mDateString.bind(mDate, new Func1<Date, String>() {
  @Override
  public String call(Date d) {
    SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");
    return sdf.format(d); 
  }
});


mDate.set(new Date());
System.out.println(mDateString.get()); //-> e.g. "2014-12-22" 

```

[rxobservable_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxObservable.java
[rxreadonlyproperty_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxReadOnlyProperty.java
[rxproperty_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxProperty.java