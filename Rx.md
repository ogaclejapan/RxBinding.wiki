## Rx&lt;T&gt;

* [Rx&lt;T&gt;][rx_java]
  * [RxObject&lt;T&gt;][rxobject_java]
  * [RxWeakRef&lt;T&gt;][rxweakref_java]
    * [RxView&lt;T&gt;][rxview_java]
    * [RxActivity&lt;T&gt;][rxactivity_java]
    * [RxFragment&lt;T&gt;][rxfragment_java]
    * [RxSupportFragment&lt;T&gt;][rxsupportfragment_java]

### Instantiation

```java

//All Rx<T> implementation class `of(T t)` static methods has been defined
Rx<Point> point = RxObject.of(new Point());
Rx<Toolbar> toolbar = RxWeakRef.of(getToolbar());
Rx<TextView> text = RxView.of(getTextView());
Rx<Activity> activity = RxActivity.of(getActivity());
Rx<Fragment> fragment = RxFragment.of(getFragment());

//RxView only can use the `RxView#findById()` method
Rx<TextView> text = RxView.findById(view, R.id.text);
Rx<ListView> listview = RxView.findById(view, android.R.id.list);

```

### Binding

```java

//Can bindings from such RxProperty<T> and RxEvent<T>, Observable<T>
RxProperty<String> name = RxProperty.create();
Rx<TextView> text = RxView.findById(view, R.id.text);
text.bind(name, RxActions.setText());

name.set("ogaclejapan");
System.out.println(text.getText()); //-> "ogaclejapan";

```

[rx_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/Rx.java
[rxobject_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxObject.java
[rxweakref_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxWeakRef.java
[rxview_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxView.java
[rxactivity_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxActivity.java
[rxfragment_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxFragment.java
[rxsupportfragment_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxSupportFragment.java
