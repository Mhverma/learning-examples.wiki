Welcome to the learning-examples wiki!


# Example 1 : Sort the List of Classes based on Super Classes
 Example1.java class have an alogrithm to sort the list of java classes and sort them in a way, that whenever
 * Class A is subclass of Class B
*  Class A implements interface B
 the index of B is smaller than A.
## Sample code

>Compare and sort the list of classes and their super classes. If class don't have any relationship will not be sorted and its position will not change.
> 	 
>  @param list  - {list of classes}
>  @return list - {sorted list of classes in such way the super class index is before than sub class index.}
>

public static List<Object> sortListOfClasses(List<Class<?>> list) {

		return list.stream().sorted(new Comparator<Class<?>>() {
			public int compare(Class<?> o1, Class<?> o2) {

				if (o1.equals(o2)) {
					return 0;

				}
				if (o1.isAssignableFrom(o2)) {
					return -1;
				} else {
					if (!o2.isAssignableFrom(o2)) {
						throw new IllegalArgumentException("Class have not relations");
					}
					return 1;
				}
			}
		}).collect(Collectors.toList());

	}
`