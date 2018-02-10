Static utility methods used for java collections

<b>1- Partition Method:</b>

  public static <T> java.util.List<java.util.List<T>> partition(java.util.List<T> inputList,
                                                              int subListMaxSize)
      Partition the List inputList into subLists using the subListMaxSize parameter.
      <br><br>For example:
       <br>partitioning [1, 2, 3, 4, 5] with a subListMaxSize of 1 will return a list of [1], [2], [3], [4], [5].
       <br>partitioning [1, 2, 3, 4, 5] with a subListMaxSize of 2 will return a list of [1, 2], [3, 4], [5].
       <br>partitioning [1, 2, 3, 4, 5] with a subListMaxSize of 3 will return a list of [1, 2, 3], [4, 5].

      Type Parameters:
        T - The object type.
      Parameters:
        inputList - The original list.
        subListMaxSize - The subList max size.
      Returns:
        List of consecutive subLists composed from a split of inputList using subListMaxSize parameter.
      Throws:
        java.lang.IllegalArgumentException - if inputList is null or if subListMaxSize is negative or 0.

Benchmarks Unit Test For ListUtils#partition method with ArrayList, Vector and LinkedList instances:

test_bench_partition_array_list    Average Time(s): 0,1
test_bench_partition_linked_list   Average Time(s): 0,1
test_bench_partition_vector        Average Tile(s): 0,12