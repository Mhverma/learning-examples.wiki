Here I created base Class `Dispatcher` that picks all subclass method - with given name- assuming one parameter and sort them internally with respect to the parameter type. A public method

`Object dispatch(Object param)`

will be offered, that it will accepts one parameter and will call the best matching method of subclass.

## Example :
