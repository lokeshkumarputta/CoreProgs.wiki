Collections

An object that groups multiple elements into a single unit is called. 
Collection Framework is mainly used to store, retrieve and manipulate the data.

Set - A collection that cannot contain duplicate elements
List - An ordered collection that can contain duplicate elements. 
Map - An object that maps keys to values. A Map cannot contain duplicate keys; 
each key can map to at most one value. If we are throwing any exceptions those should 
be sub type of exceptions 


declared in super class method - See more at: 
http://www.javabeat.net/handle-exceptions-in-overriding-methods/#sthash.JpbHXkG0.dpuf


Traversing Collections:
3 ways to traverse. 
1) Aggregate : JDK 8 onwards we are going to use streams and perform aggregate.
2) For each  : It allows you to concisely traverse a collection or array using a for loop.
3) Iterators : An Iterator is an object that enables you to traverse through a 
collection and to remove elements from the collection selectively.

Ex: we have a list of Animals like "Monkey, donkey, Cat, dog". 
I want to traverse collection of animals list using forEach and Iterators.

List<String> someList = new ArrayList<String>();

Using For each:
for(String animals: someList)
{
         System.out.println("animals list are" : +animals);
}
Limitations: cannot be used to add, remove, or modify elements.



Using Iterators: 
for(Iterators<String> i = someList.iterator(); i.hasNext();)
{
String item = i.next();
System.out.println("animals list :" + item);
}
Limitations: cannot be used to modify elements.
Here main use of Iterator is, we can remove the items using iterator but we cant do it using forEach loop.

Using ListIterator:
List<String> list;
for (ListIterator<String> i = list.iterator(); i.hasNext(); )
{ String thing = it.next(); } Limitations: none.

SET
Set is an interface which is used to store the set of object data. 
Set wont allow the duplicated values. 
No two values are same i.e, e1.equals(e2) -> false
Set Implementation : HashSet , TreeSet and Linked HashSet classes.

HashSet:

UnOrdered set 
Not Synchronized 
Allow null values 
HashSet uses hashMap internally 

TreeSet:

Ordered set 
Not Synchronized 
Null values not allowed 


Linked HashSet:

Maintains order. 
Not Synchronized 
Allow Null values 
Faster than TreeSet
LIST
List is an interface which is used to store the list of object data.
Allow Duplicate values.
List allows the null values
Ordered Collection

Linked List:

Not Synchronized.
Easy to add & Remove the elements.
Adding elements @ first and @ last frequently then Linked List gives best performance because ArrayList needs to shuffle all the values so.
Removing the elements also easy by using Linked List.
Linked List will give extra method descendingIterator() which will give the desc order of elements after iterating, which is not there in Array List.


ArrayList:

Not Synchronized.
Increase the size dynamically.
Performance wise very good.
For retrieving the elements ArrayList is good compare the Linked List.

Vector :

Synchronized.
Increase the size 100%.
Performance wise bad and its legacy.
MAP
HashMap :

Allow one null key and no. of Null values.
Allow Duplicate keys and but override with new value of key.
Not Synchronized.
Adding the values in mid position is not possible will get concurrentHashMap issues.
Wont maintain order.

Hash Table :

Wont allow null keys and null values.
Synchronized.
Adding the values in Mid position is possible with Enumerator.

LinkedHashMap :

It is same as HashMap but it will maintain the insertion order.