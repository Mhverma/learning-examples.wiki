Here I created base Class `Dispatcher` that picks all subclass method - with given name- assuming one parameter and sort them internally with respect to the parameter type. A public method

`Object dispatch(Object param)`

will be offered, that it will accepts one parameter and will call the best matching method of subclass.

## Example : 
[Dispatcher Class](https://github.com/Mhverma/learning-examples/blob/master/src/main/java/com/manoj/learning/Dispatcher.java)

[Test Class](https://github.com/Mhverma/learning-examples/blob/master/src/main/java/com/manoj/learning/Test.java)

