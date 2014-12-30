## RxListAdapter&lt;T&gt;

* android.widget.BaseAdapter
  * [RxListAdapter&lt;T&gt;][rxlistadapter_java]


### Instantiation

```java

//Define the inherited class. Because RxListAdapter is an abstract class.
public class RxStringListAdapter extends RxListAdapter<String> {
  public RxStringListAdapter(Context context) {
    super(context);
  }
}


RxStringListAdapter listAdapter = new RxStringListAdapter();

```

### Synchronization of list

```java

//Can synchronize the same way as RxList.
RxList master = RxList.create();
RxStringListAdapter listAdapter = new RxStringListAdapter();
listAdapter.bind(master);

master.add("one");
master.add("two");
master.add("three");

System.out.println(master); //-> ["one", "two", "three"]
System.out.println(listAdapter.getCount()); //-> 3

master.clear();

System.out.println(listAdapter.getCount()); //-> 0

```

[rxlistadapter_java]: https://github.com/ogaclejapan/RxBinding/raw/master/rxbinding/src/main/java/com/ogaclejapan/rx/binding/RxListAdapter.java
