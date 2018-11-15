# What is JSIndex?

JSIndex is a *medium*-weight library for improving the performance of common tasks involving ***collections***.

Notably it provides the following benefits:

 - Filtering a collection of length `n` on `m` separate keys is reduced
    - from:
        - O(n^m) for the "dumb" solution of calling `.filter` once per key
        - O(n) for the "better" solution of calling `.filter` once and checking all keys
    - to:
        - O(log(n)) when `m` > 1
        - O(1) when `m` = 1
 - Merging / joining two collections of lengths `m` and `n` on a common key is reduced
    - from:
        - O(nm) for a solution which calls `m.filter` once for each element of collection `n`
    - to:
        - O(n)

The library also provides the following features without any performance improvement over standard solutions:

 - Building a collection from a CSV
 - Writing a collection to a CSV

## What is a Collection?

A "collection", in this context, is an array of objects of the same type. For example, the following is a collection:

```js
[
    {name: "Alice", gpa: 4.0, language: "English"},
    {name: "Bob", gpa: 2.5, language: "Spanish"},
    {name: "Charlie", gpa: 3.2, language: "English"},
    ...
]
```

The following are ***not*** collections:

```js
// Not an array:
{instrument: "Piano", type: "percussion", difficulty: 7}

// Array elements are not objects
[1, 3, 5, 7]

// Array elements do not have the same type
[
    {name: "Alice", gpa: 4.0, langauge: "English"},
    {product: "Shoes", price: 25.00, quantity: 5}
]
```

If you attempt to utilize this library with an invalid collection, an error will be thrown:

```js
const books = ["Harry Potter", "The Giving Tree", "To Kill a Mocking Bird"];
books.index(); // Throws: CollectionError: Non-object in collection
```

## How Does It Work?

There's no magic behind JSIndex. In fact, the code is 100% open source, so you're encouraged to read through it and understand how I implemented some of the features. But at the end of the day, there's one simple trick I used. I built a JavaScript Object whose keys match the values in the collection, and whose values are arrays of objects in the collection.

In other words, I did the following:

```js
const products = [
    {product: "Hat", price: 10.00, quantity: 3},
    {product: "Shirt", price: 25.00, quantity: 9},
    {product: "Shoes", price: 25.00, quantity: 5}
];

const index = {};

for (var i = 0; i < products.length; i++)
    if (products[i] in index)
        index[products[i].price].push(products[i]);
    else
        index[products[i].price] = [products[i]];

// Filter for all products with a price of 25.00:
console.log(index[25.00]);
```

This has a one-time cost to build the index, and then we can filter on our single indexed key in constant time by doing an object property lookup. Filtering on multiple keys is just a matter of finding the union between several indexes. Merging is done by performing one object property lookup per row of the collection we're merging with.

The real meat of this library doesn't lie in this one trick, but in ensuring the trick works for all situations. For instance, suppose we started selling a new item:

```
// ... Assume we built the `products` array and `index` object as in the previous example
products.push({product: "Pants", price: 10.00, quantity: 5});

console.log(index[10.00]); // Only displays hats!
```

Whenever an array method is called (`push`, `pop`, `shift`, `unshift`, `splice`, `concat`, etc) we must ensure the indexes remain valid. To do this, we override the default array methods.

*Furthermore*, if any single record within the collection is updated then we must ensure the indexes are updated, as well. What if we had a sale on shoes?

```
// ... Same `products` and `index` from before:
products[2].price = 15.00;

console.log(index[15.00]); // Returns undefined!
```

To do ***this***, we wrap all elements of a collection in a `Proxy` so that we can trap the `set` method and update our indexes.

## ... "medium"-weight?

Most libraries can be divided into two categories:

 - **Light-weight**: These libraries do one thing, and do it well. They are streamlined and fast but only operate under a limited set of assumptions. For instance, think of Lodash.
 - **Heavy-weight**: These libraries try to do **everything**, and can make your life a lot easier at the cost of some performance. For instance, think of jQuery.

This library primarily does one thing (indexing a collection), but also provides several helper functions that facilitate working with a collection or implement some common algorithms you may want to utilize after indexing has been done. For this reason, I think of it as "medium"-weight. I'm not trying to do as much as jQuery, but I'm certainly doing a bit more than Lodash.