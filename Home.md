Welcome to the Algorithms wiki! This is JAVA implementation of various algorithms. [TestNG](http://testng.org/doc/download.html) is required to run the unit tests in the project. For detailed discussion about the available algorithms, please read my blog [Geek's Pearls](http://geekspearls.blogspot.com.au/search/label/Algorithm)

# Available algorithms

## Sorting algorithms
Package geekspearls.sorting
### Selection sort
Class file geekspearls.sorting.SelectionSort.java<br/>
Unit test file geekspearls.sorting.SelectionSortTest.java<br/>

public void sort(E[] array)<br/>
Sorting an array of objects in natural order.<br/>
It calls compareTo method to decide the order of two objects, so the object class must implement Comparable interface.

public static void sort(int[] intArray)<br/>
A convenient method to sort an array of primitive int.  

### Insertion sort
Class file geekspearls.sorting.InsertionSort.java<br/>
Unit test file geekspearls.sorting.InsertionSortTest.java<br/>

public void sort(E[] array)<br/>
Sorting an array of objects in natural order.<br/>
It calls compareTo method to decide the order of two objects, so the object class must implement Comparable interface.

public static void sort(int[] intArray)<br/>
A convenient method to sort an array of primitive int.

### Merge sort
Class file geekspearls.sorting.MergeSort.java<br/>
Unit test file geekspearls.sorting.MergeSortTest.java<br/>

public void sort(E[] array)<br/>
Sorting an array of objects in natural order.<br/>
It calls compareTo method to decide the order of two objects, so the object class must implement Comparable interface.

### Quick sort
Class file geekspearls.sorting.QuickSort.java<br/>
Unit test file geekspearls.sorting.QuickSortTest.java<br/>

public void sort(E[] array)<br/>
Sorting an array of objects in natural order.<br/>
It calls compareTo method to decide the order of two objects, so the object class must implement Comparable interface.

### Heap sort
Class file geekspearls.sorting.HeapSort.java<br/>
Unit test file geekspearls.sorting.HeapSortTest.java<br/>

public void sort(E[] array)<br/>
Sorting an array of objects in natural order using PriorityQueue. It requires extra space and the space complexity is O(n).<br/>
It calls compareTo method to decide the order of two objects, so the object class must implement Comparable interface.

public void heapSort(E[] array)<br/>
Sorting an array of objects in natural order by creating a heap in place. The space complexity is O(1).<br/>
It calls compareTo method to decide the order of two objects, so the object class must implement Comparable interface.